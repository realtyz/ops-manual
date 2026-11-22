---
tags:
  - Linux
  - 内存管理
  - 大页
  - THP
  - NUMA
created: 2026-11-21
updated: 2026-11-21
---

# 大页机制与 NUMA 内存亲和

随着单机内存迈入 `128 GiB`、`256 GiB` 乃至 TB 级，两件在小型虚拟机上几乎感觉不到的物理约束开始暴露：一是标准 `4 KiB` 小页把页表撑大、把 TLB 击穿；二是双路服务器里内存分属不同 CPU 插槽，整机明明还空着上百 GiB，业务却已经触发局部回收或性能腰斩。

这一篇专门讲透大页（Huge Pages）与 NUMA 的收益、代价和排查证据。

---

## 一、大页究竟省下了什么：用 TLB 覆盖面算清数量级

第 01 篇提到，TLB 的容量按 **表项数** 计而非字节数。现代 x86_64 处理器二级 TLB（STLB）通常在 `1,024` 至 `2,048` 项左右（具体随微架构变化）。拿一个典型值 `1,536` 项来算 TLB 能直接覆盖多大的热工作集：

$$
\text{4 KiB 标准页 TLB 覆盖面} = 1536 \times 4\text{ KiB} = 6\text{ MiB}
$$

$$
\text{2 MiB 大页 TLB 覆盖面} = 1536 \times 2\text{ MiB} = 3\text{ GiB}
$$

仅仅把页粒度从 `4 KiB` 放大到 `2 MiB`（512 倍），就能同时换来三项收益：

- **TLB 覆盖面暴涨 512 倍** ：从几 MiB 跃升至数 GiB，随机访问大内存工作集（如数据库缓冲池、JVM 大堆、内存索引）时的页表遍历次数锐减；
- **页表体积缩为约 1/512** ：`2 MiB` 页直接由页目录项（PMD）映射，省去了整张最底层的 PT 页表；
- **缺页次数缩为 1/512** ：填充同样容量触发的软缺页中断大幅减少。

> [!tip] 理性看待大页提速：通常是“百分之几十”，不是“快几倍”
> 大页省下的是地址翻译次数， **并不缩短物理 DRAM 本身的访问延迟** 。加上现代 CPU 能够并行挂起多个访存请求，只有在工作集极大且随机跨页的负载上，大页才会带来可观的吞吐或尾延迟改善（常见 10%–30%）；普通小工作集或顺序读写服务几乎感知不到差别。

---

## 二、显式大页（HugeTLB）与透明大页（THP）的取舍

Linux 提供两套截然不同的大页实现，千万不要混为一谈：

| 对比维度 | 显式大页（HugeTLB / `hugetlbfs`） | 透明大页（THP，Transparent Huge Pages） |
| --- | --- | --- |
| **分配时机与方式** | 管理员通过 `vm.nr_hugepages` 或启动参数 **预先划定** ，应用通过 `MAP_HUGETLB` 或 `hugetlbfs` 显式申请 | 内核在缺页时或后台 `khugepaged` 线程 **自动合并** 连续小页，应用无需改代码 |
| **能否被普通进程借用或换出** | **不能** ；预留出来就专款专用且不可换出，用超直接申请失败 | 可以；本质仍是常规匿名页（或支持的 shmem），内存不足时可拆分为小页回收或换出 |
| **整理停顿风险** | 无运行期合并整理，延迟极其可预测 | 碎片化时可能触发同步内存整理（compaction），引发毫秒级延迟尖刺 |
| **典型适用对象** | 数据库共享缓冲池（PostgreSQL/Oracle）、KVM 虚拟机、DPDK | 大堆科学计算、长驻大块连续内存且能接受内核自动管理的通用服务 |

### 为什么大页不是“全开就好”：三项真实代价

1. **内存放大（最易踩坑）** ：按 `2 MiB` 粒度落地意味着只要写入其中 1 个字节，整整 `2 MiB` 物理页就会占实。对于稀疏访问或高写入 `fork()` 写时复制场景（如 Redis `BGSAVE`），一次极小的键修改都会把 COW 复制粒度从 `4 KiB` 放大 512 倍到 `2 MiB`，在容器 cgroup 限额内极易直接撞穿 `memory.max`。
2. **内存整理停顿（Compaction Stall）** ：物理内存运行久了会产生碎片，为了凑出一块连续对齐的 `2 MiB` 物理页框，内核可能被迫迁移已有小页。若 `defrag` 配置激进，应用线程会在缺页路径上被同步卡住。
3. **默认 `madvise` 下的“假启用”** ：多数现代发行版把 THP 的 `enabled` 设为 `madvise`，意思是 **仅对应用显式调用 `madvise(MADV_HUGEPAGE)` 的区域生效** ；如果应用没发提示，即使系统显示支持 THP，实际大页占用仍为 `0`。

### 现场核验：到底有没有用上大页？

```bash
# 1. 查看透明大页策略与整理模式（方括号 [] 内为当前生效值，只读）
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/defrag

# 2. 查看整机显式大页与透明大页实际占用（只读）
grep -E '^(AnonHugePages|ShmemPmdMapped|HugePages_Total|HugePages_Free|Hugepagesize):' /proc/meminfo

# 3. 查看单个进程实际落地的透明大页（只读，切勿用 VmPTE 判断）
grep -E '^(Rss|AnonHugePages):' /proc/2418/smaps_rollup

# 4. 检查是否因碎片发生过整理停顿或大页回退（连续采样看差值）
grep -E '^(thp_fault_alloc|thp_fault_fallback|compact_stall|compact_fail)' /proc/vmstat
```

典型输出解读（以 `db-node-01` 为例）：

```text
always [madvise] never             # 仅对 madvise 显式声明区域启用 THP
always defer [defer+madvise] madvise never

AnonHugePages:   12582912 kB       # 约 12 GiB 已真正以 2 MiB 透明大页落地
HugePages_Total:     4096          # 预留了 4096 个 2 MiB 静态大页（共 8 GiB）
HugePages_Free:       512          # 池中剩余 512 个空闲大页（1 GiB 尚未被应用领走，但仍从普通内存扣除）
Hugepagesize:        2048 kB
```

---

## 三、NUMA：多路服务器上物理位置如何决定容量与延迟

在单路服务器或普通云虚拟机上，所有 CPU 访问任意物理内存的延迟都一致。但在双路或多路物理服务器（如参考节点 `db-node-01`：2 个 CPU Socket、共 `256 GiB` 内存，分属 `node 0` 与 `node 1` 各 `128 GiB`）上，每个 CPU 都有直接挂在自己内存控制器下的 **本地内存** 。

当 `node 0` 上的 CPU 去读写挂在 `node 1` 上的内存时，请求必须跨过处理器间互联总线（如 Intel UPI / AMD xGMI），延迟更高、有效带宽更低。这种非对称物理拓扑就是 **NUMA（Non-Uniform Memory Access，非统一内存访问）** 。

```mermaid
flowchart LR
  accDescr: 双路 NUMA 服务器架构示意图，展示 Socket 0 与 Socket 1 各自直连 128 GiB 本地内存，跨节点访问必须经过互联总线带来额外延迟，且默认本地优先分配可能导致单节点提前耗尽。
  subgraph N0["NUMA Node 0"]
    C0["CPU Socket 0 (逻辑核 0-31)"] --- M0["本地内存 128 GiB (距离 10)"]
  end
  subgraph N1["NUMA Node 1"]
    C1["CPU Socket 1 (逻辑核 32-63)"] --- M1["本地内存 128 GiB (距离 10)"]
  end
  C0 <-->|"跨节点互联总线 (距离 21: 延迟更高)"| C1
```
*图 05-04-01：双路 NUMA 节点内存拓扑——本地访问距离通常标为 `10`，跨节点跳数常在 `20` 以上；跨节点不仅降速，还会诱发单节点容量失衡。*

### 线上最常见的两种 NUMA 病症

1. **总量还空着，单个节点先满（容量问题）** ：Linux 默认“本地优先”分配——进程跑在哪个核上，就优先从所属节点要内存。若大内存实例把 `node 0` 塞满，即便 `node 1` 空着上百 GiB，在 `vm.zone_reclaim_mode = 1` 或强绑节点时也会直接触发局部回收甚至 OOM。
2. **CPU 和内存都很闲，延迟却始终不达标（性能问题）** ：进程被调度到 `node 1` 上执行，但它的热数据页全留在 `node 0` 上，大量访存被迫反复跨互联总线往返。

### 现场核验与四条控制手段

```bash
# 1. 查看服务器 NUMA 节点分布、每节点容量与相对访问距离（只读）
numactl --hardware

# 2. 查看每个 NUMA 节点的内存使用明细与跨节点分配统计（只读）
numastat -m
numastat
```

`numactl --hardware` 与 `numastat` 关键输出解读（以 `db-node-01` 为例）：

```text
available: 2 nodes (0-1)
node 0 size: 128940 MB
node 0 free:   4210 MB     # Node 0 几乎耗尽！
node 1 size: 129012 MB
node 1 free: 112640 MB     # Node 1 空闲约 110 GiB，典型单节点失衡
node distances:
node   0   1
  0:  10  21
  1:  21  10
```

在 `numastat` 输出中，重点盯三行统计指标：

- **`numa_hit` / `local_node`** ：如愿在本地节点分配成功的页数，越高越健康；
- **`numa_miss`** ：原本想在本地分配，因本地不足被迫溢出到远端节点的页数；
- **`numa_foreign`** ：本节点被其他节点溢过来占用的页数。若某节点 `numa_miss` 持续猛增，说明该节点已局部吃紧。

处理 NUMA 失衡与跨节点访问，主要有四项控制手段：

1. **分清绑核与绑内存** ：`taskset` 或 `numactl --physcpubind=0-31` **只限制 CPU** ；控制内存落点必须用 `numactl --membind=0`（严格只用 node 0，满则 OOM）或 `numactl --preferred=0`（优先 node 0，满后允许溢出）。
2. **大内存单实例采用交错分配** ：对于单个进程占用超过单个 NUMA 节点容量的数据库或缓存（如 `180 GiB` 实例跑在双路 `256 GiB` 节点上），用 `numactl --interleave=all` 启动，把物理页轮询均匀铺在两个节点上，换取容量均衡与稳定带宽。
3. **核对 `vm.zone_reclaim_mode` 与自动平衡** ：现代 Linux 默认 `vm.zone_reclaim_mode = 0`（本地节点满后优先向远端借页，而不是死磕本地回收）；`kernel.numa_balancing = 1` 会定期检测并把跨节点热页迁回近端，对多数服务有益，但极致低延迟服务若观测到周期性迁移抖动，可在压测对比后评估关闭。
4. **容器环境看 `cpuset.mems`** ：容器内的 NUMA 可见节点受 cgroup 的 `cpuset.mems` 约束，容器里看到的拓扑与宿主机不一致属于正常现象，容量规划必须回到宿主机视角核对。

> [!warning] 第一反应不要做什么
> - **不要把 THP 当成“全局性能开关”随手切 `always` 或 `never`** ：没有同一套基准指标的前后对比（吞吐、P99 延迟、`AnonHugePages`、`compact_stall`），贸然改动往往把问题从 TLB 未命中换成内存放大或整理卡顿。
> - **不要以为用 `taskset` 绑了 CPU 就顺带绑了内存** ：CPU 亲和与内存策略相互独立，必须显式核对 `numactl` 策略或进程 `/proc/<pid>/numa_maps`。
> - **不要在单 NUMA 节点先满时直接盲目申请扩容** ：先看 `numactl --hardware` 与 `numastat -m`，确认是否只是把大进程全挤在了 `node 0`。

---

> [!summary] 本篇骨架结论
> 1. `2 MiB` 大页将 TLB 覆盖面扩大 512 倍、页表与缺页降为 1/512，代价是 `2 MiB` 粒度下的内存放大、COW 放大与内存整理停顿；显式大页用规划换可预测延迟，THP 用自动化换省心，确认生效看 `AnonHugePages` 而非 `VmPTE`。
> 2. 多路服务器的 NUMA 既是性能边界也是容量边界：遇到“整机还有余量却局部回收/抖动”，立刻用 `numactl --hardware` 与 `numastat` 查单节点失衡，并记住绑核与绑内存是两件独立的事。

理解了从页表到回收、再到大页与 NUMA 的单机物理规律后，最后一道兜底防线就是隔离与裁决：当失控服务真的撞穿内存上限，内核 OOM Killer 与 cgroup v2 如何执行查杀与留证？下一篇 [主机 OOM 与 cgroup v2 内存治理](05_主机OOM与cgroup%20v2内存治理.md) 将把整机与容器的内存防线完整串起。

> [!info]- 参考资料
> - **透明大页（THP）策略与统计字段** ：[Linux Kernel 6.8 Transparent Hugepage Support](https://docs.kernel.org/6.8/admin-guide/mm/transhuge.html)
> - **显式静态大页（HugeTLB）手册** ：[Linux Kernel 6.8 HugeTLB Pages](https://docs.kernel.org/6.8/admin-guide/mm/hugetlbpage.html)
> - **NUMA 内存分配策略与 `zone_reclaim_mode`** ：[Linux Kernel 6.8 NUMA Memory Policy](https://docs.kernel.org/6.8/admin-guide/mm/numa_memory_policy.html) · [sysctl/vm](https://docs.kernel.org/6.8/admin-guide/sysctl/vm.html)
> - **`madvise` 大页提示语义** ：[madvise(2) — Linux manual page](https://man7.org/linux/man-pages/man2/madvise.2.html)
> - **NUMA 观测与绑定命令** ：[numactl(8)](https://man7.org/linux/man-pages/man8/numactl.8.html) · [numastat(8)](https://man7.org/linux/man-pages/man8/numastat.8.html)
