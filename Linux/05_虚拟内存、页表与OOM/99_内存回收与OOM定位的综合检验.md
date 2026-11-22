---
tags:
  - Linux
  - 内存管理
  - OOM
  - 综合检验
created: 2026-11-21
updated: 2026-11-21
---

# 内存回收与 OOM 定位的综合检验

本篇不要求实机环境。下面给出 **3 套完整的脱敏生产现场证据包** ，串联起虚拟地址、写时复制、Page Cache、`Shmem`、脏页回写、大页/NUMA 与 cgroup v2 OOM 全章核心判断。

建议先独立通读证据包并写下你的判断、下一步只读命令以及 **「第一反应不要做什么」** ，再展开折叠块对照参考推理。

---

## 演练一：宿主机还有 14 GiB 可用，服务却以退出码 `137` 反复重启

### 现场背景与证据包

参考节点 `app-node-01`（8 vCPU / 32 GiB 内存 / 4 GiB swap）上，负责报表导出的 `report-worker.service` 在 09:00 批量任务启动后连续崩溃 3 次。值班同事贴出了以下现场快照，并提出两个怀疑：“节点还剩 14 GiB 内存，肯定不是 OOM，是不是被脚本 `kill -9` 了？或者先给主机扩容？”

**证据 1：宿主机内存总览（`free -m`）**

```text
               total        used        free      shared  buff/cache   available
Mem:           32094       15840        2180         320       14074       14620
Swap:           4096          12        4084
```

**证据 2：服务状态与内核日志（`systemctl status` 与 `journalctl -k`）**

```text
# systemctl status report-worker.service
Active: activating (auto-restart) (Result: oom-kill)
Process: 8821 ExecStart=/usr/local/bin/report-worker (code=killed, status=9/KILL)

# journalctl -k --since "30 min ago" | grep -E 'oom-kill|Killed process'
09:12:04 app-node-01 kernel: oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=report-worker.service,mems_allowed=0,oom_memcg=/system.slice/report-worker.service,task_memcg=/system.slice/report-worker.service,task=report-worker,pid=8821,uid=1001
09:12:04 app-node-01 kernel: Memory cgroup out of memory: Killed process 8821 (report-worker) total-vm:6420100kB, anon-rss:248120kB, file-rss:1782400kB, shmem-rss:0kB, UID:1001 pgtables:4620kB oom_score_adj:0
```

**证据 3：尝试读取 cgroup 事件失败，但重启前监控曾抓到该单元的配额与构成**

```text
# 事发 1 分钟后手工执行 ls /sys/fs/cgroup/system.slice/report-worker.service
ls: cannot access '.../report-worker.service': No such file or directory

# 监控在 09:11:58 采到的瞬时快照：
MemoryMax=2G  |  MemorySwapMax=0  |  OOMPolicy=(未显式配置)
memory.current = 2145386496 (约 1.998 GiB)
memory.stat: anon 253952000 (242 MiB), file 1824522240 (1.70 GiB), slab 41943040 (40 MiB)
```

### 请你作答

1. 这起退出码 `137` 的事故到底是不是 OOM？为什么宿主机还有 `14.3 GiB` 可用内存依然发生了查杀？
2. 为什么事发 1 分钟后连该服务的 cgroup 目录和 `memory.events` 都找不到了？
3. 仔细看日志里的 `anon-rss`、`file-rss` 与 `memory.stat`，该服务把 `2 GiB` 上限吃满的真正主因是什么？为什么此时“盲目给宿主机扩容”和“直接断定应用堆泄漏”都是错的？

> [!example]- 参考推理
> **1. 明确是 cgroup OOM，而非整机 OOM 或外部 `kill -9`**
> - 退出码 `137` 本身只代表 `SIGKILL`，但内核日志给出 `constraint=CONSTRAINT_MEMCG` 与 `oom_memcg=/system.slice/report-worker.service`，且 `systemctl status` 明确标出 `Result: oom-kill`，铁证坐实该服务撞穿了自己的 `MemoryMax=2G` 硬上限。
> - 容器或 systemd 服务的 cgroup 上限独立于宿主机余量；即便宿主机 `available` 还有 `14.3 GiB`（`14620 MiB / 1024`），只要单组超过 `2 GiB` 且无法及时回收，内核就会在该组内触发 OOM。
>
> **2. 为什么事后找不到 `memory.events`**
> - systemd 单元未显式配置 `OOMPolicy=` 时，默认值为 `OOMPolicy=stop`。发生 OOM 后，systemd 会立刻停掉整个单元并销毁其 cgroup 目录，导致 `memory.events` 与 `memory.peak` 随之清空。
> - 如需事后留证复盘，需提前由监控采集 cgroup 文件，或按业务语义评估配置 `OOMPolicy=continue`。
>
> **3. 真正主因是大量文件映射/页缓存计入 cgroup，而非匿名堆泄漏**
> - `memory.stat` 与内核日志均显示：`anon` 仅 `242 MiB`，而 `file`（页缓存 / `mmap` 文件映射）高达 `1.70 GiB`（且日志中 `file-rss: 1782400kB`，说明进程大概率对大报表文件做了大范围 `mmap` 或持续高频文件读取，导致活跃页缓存来不及回收，同时 `MemorySwapMax=0` 切断了匿名页换出缓冲）。
> - **处置方向** ：(a) 核查报表导出代码是否对大文件做全量 `mmap` 映射或短时间产生大量不可快速回收的脏页/活跃文件页，改用流式分块读写或在消费完后提示 `POSIX_FADV_DONTNEED`；(b) 若业务确需缓存大文件，应基于压测 `memory.peak` 合理调高 `MemoryMax=` 并先配 `MemoryHigh=` 缓冲，而不是给宿主机扩容。
> - **第一反应不要做什么** ：不要用宿主机 `free` 否定容器/服务 OOM；不要没看 `memory.stat` 的 `anon`/`file` 构成就让开发盲查堆内存泄漏；不要靠给整机加内存解决单服务配额撞墙。

---

## 演练二：`buff/cache` 占了 22 GiB、清缓存纹丝不动，随后写入严重卡顿

### 现场背景与证据包

参考节点 `app-node-01`（32 GiB 内存、 **已关闭 swap** ）运行数据中转服务。监控告警可用内存跌破 10%，同时磁盘写入延迟飙升。有人执行了 `echo 3 > /proc/sys/vm/drop_caches` 试图“清缓存救场”，结果不仅 `buff/cache` 几乎没降，业务读取响应反而瞬间雪崩。

**证据 1：`/proc/meminfo` 关键快照与挂载空间**

```text
# grep -E '^(MemTotal|MemFree|MemAvailable|Buffers|Cached|Shmem|Slab|SReclaimable|SUnreclaim|Dirty|Writeback):' /proc/meminfo
MemTotal:       32864256 kB   # 31.3 GiB
MemFree:          680400 kB   # 664 MiB
MemAvailable:    2410200 kB   # 2.3 GiB
Buffers:           48120 kB
Cached:         22649240 kB   # 21.6 GiB
Shmem:          18874368 kB   # 18.0 GiB !!
Slab:            1245184 kB
SReclaimable:     819200 kB
SUnreclaim:       425984 kB
Dirty:            860160 kB   # 840 MiB（已紧贴有效回写基数 20% 限速线）
Writeback:        196608 kB   # 192 MiB

# sysctl vm.dirty_background_ratio vm.dirty_ratio vm.dirty_background_bytes vm.dirty_bytes
vm.dirty_background_ratio = 10
vm.dirty_ratio = 20
vm.dirty_background_bytes = 0
vm.dirty_bytes = 0

# df -hT /dev/shm /run/staging
Filesystem     Type   Size  Used Avail Use% Mounted on
tmpfs          tmpfs   16G   20M   16G   1% /dev/shm
tmpfs          tmpfs   20G   18G  2.0G  90% /run/staging
```

**证据 2：`vmstat 1 4` 与 `iostat -xz 1 2`（已略去首行开机均值）**

```text
# vmstat 1 4（第 2–4 行实时采样；现代 vmstat 的 cache 列含 Cached + SReclaimable）
 r  b   swpd   free   buff    cache   si   so    bi    bo   in   cs us sy id wa st
 1  4      0 680400  48120 23468440    0    0  4120 77800 1820 3410 12  9 38 41  0
 2  5      0 672100  48120 23470200    0    0  3890 76400 1790 3290 11 10 35 44  0
 1  4      0 675300  48120 23469600    0    0  4050 78100 1805 3350 12  9 36 43  0

# iostat -xz 1 2（第 2 采样）
Device    r/s     w/s    wMB/s   r_await  w_await  aqu-sz  %util
nvme1n1  92.0   250.0     78.4      2.70    48.60   12.40  98.20
```

### 请你作答

1. 为什么 `Cached` 高达 `21.6 GiB`，执行 `drop_caches` 之后依然纹丝不动，反而把读业务拖垮了？这 `18 GiB` 内存真正被谁吃掉了？
2. 此时有人提议“把 `vm.dirty_ratio` 从 `20` 调降到 `5` 来加速写入”，结合 `Dirty`、可用可回写内存与 `iostat` 指标，判断这个提议对不对？
3. 给出正确的止损与排查顺序。

> [!example]- 参考推理
> **1. `Cached` 中有 `18.0 GiB` 是挂载在 `/run/staging` 的 `tmpfs`（`Shmem`），无 swap 时完全不可回收**
> - `/proc/meminfo` 的 `Cached` 包含 `Shmem`。由于主机已关闭 swap，`tmpfs` 目录 `/run/staging` 中堆积的 `18 GiB` 中转文件既没有后端磁盘可回写，又不能换出到 swap，`drop_caches` 对它们完全无效。
> - `drop_caches` 唯一干掉的是仅剩的那点可回收普通文件 Page Cache（约 `3.6 GiB`），导致原本命中内存的正常文件读取被迫回源读盘（表现为 `vmstat` 里 `bi` 冲高），在磁盘本就繁忙时雪上加霜。
>
> **2. 调低 `vm.dirty_ratio` 治标不治本，甚至会更早阻塞写进程**
> - `18.0 GiB` 的 `Shmem` 不计入内核可回写基数，当前有效基数仅剩 `MemFree + (Cached - Shmem)` $\approx 4.25\text{ GiB}$ ，`dirty_ratio = 20%` 的实际限速线被压缩至约 `870 MiB`，`Dirty`（`840 MiB`）已紧贴该线。
> - 同时 `nvme1n1` 的 `w/s = 250.0`、`w_await = 48.60 ms`、`aqu-sz = 12.40`（满足 Little 定律 $250 \times 0.0486 + 92 \times 0.0027 \approx 12.40$ ）证明块设备队列饱和，且 `drop_caches` 引发的回源读正争抢带宽。
> - 此时把 `vm.dirty_ratio` 强行降到 `5`（限速线腰斩至约 `218 MiB`），既不会凭空提升磁盘吞吐，反而会让写入进程更频繁撞上限速线而被挂起。
>
> **3. 正确止损与排查顺序**
> - 第一步：只读核查 `/run/staging` 下是哪些历史临时文件未清理（`ls -lhS /run/staging`），以及是否有进程仍持有已删除的 tmpfs 句柄（`lsof +L1 /run/staging`）；
> - 第二步：按业务留存规则清理过期中转文件，把 `18 GiB` 物理内存还给系统——可用内存恢复后，读缓存重新建立、`bi` 读风暴平息、磁盘队列自然下降；
> - 第三步：长期治理应把大体积中转目录迁出 `tmpfs`（改用真实块存储目录），或对 tmpfs 挂载设置合理的 `size=` 上限并纳入磁盘监控。
> - **第一反应不要做什么** ：绝对不要在生产机执行 `echo 3 > /proc/sys/vm/drop_caches`；不要只看 `buff/cache` 总量不拆 `Shmem`；不要在磁盘队列本身已满时靠调小 `dirty_ratio` 企图加速。

---

## 演练三：双路 256 GiB 节点在做内存快照时出现 40 ms 尾延迟与单节点吃紧

### 现场背景与证据包

双路 NUMA 节点 `db-node-01`（2 Socket、总内存 `256 GiB`，`node 0` 与 `node 1` 各 `128 GiB`）上运行单实例内存数据库 `redis.service`（常驻内存约 `94 GiB`）。每晚整点触发 `fork()` 持久化快照期间，业务接口 P99 延迟从 `2 ms` 飙升至 `40 ms`，同时监控显示整机已用物理内存瞬间暴涨近 `30 GiB`。

**证据 1：快照前（00:00:00）的 NUMA 分布、透明大页配置与主进程 `smaps_rollup`**

```text
# numactl --hardware | grep -E 'available|node [01] (size|free)|distances|^  [01]:'
available: 2 nodes (0-1)
node 0 size: 128940 MB
node 0 free:   2840 MB     # Node 0 濒临枯竭
node 1 size: 129012 MB
node 1 free: 118420 MB     # Node 1 空闲约 115.6 GiB

# cat /sys/kernel/mm/transparent_hugepage/enabled /sys/kernel/mm/transparent_hugepage/defrag
[always] madvise never
[always] defer defer+madvise madvise never

# grep -E '^(Rss|Pss|AnonHugePages):' /proc/5102/smaps_rollup
Rss:            98566144 kB   # 94.0 GiB
Pss:            98563200 kB   # 约 94.0 GiB
AnonHugePages:  92274688 kB   # 88.0 GiB 为 2 MiB 透明大页！
```

**证据 2：快照期间（00:00:10–00:00:35）的 `pidstat`、父子 `smaps_rollup`、`free -m` 与内核计数器增量**

```text
# pidstat -r -p 5102 1（快照期间父进程采样：RSS 保持约 94 GiB 且小于 VSZ，但 minflt/s 飙升）
00:00:15  UID   PID  minflt/s  majflt/s       VSZ       RSS  Command
00:00:16  999  5102   18420.0       0.0 104857600  98612224  redis-server
00:00:17  999  5102   21350.0       0.0 104857600  98648064  redis-server

# 00:00:35 父进程 (PID 5102) 与快照子进程 (PID 5198) smaps_rollup 对比：
# 父进程 /proc/5102/smaps_rollup（redis-server）
Rss:            98648064 kB   # 约 94.1 GiB（基本平稳）
Pss:            65093632 kB   # 约 62.1 GiB
Shared_Dirty:   67108864 kB   # 64.0 GiB（从 fork 瞬间的 94.0 GiB 持续下降）
Private_Dirty:  31539200 kB   # 30.1 GiB（COW 拆离出的父进程独占新页！）

# 子进程 /proc/5198/smaps_rollup（redis-rdb-bgsave）
Rss:            98566144 kB   # 94.0 GiB
Pss:            65011712 kB   # 约 62.0 GiB（父子 Pss 之和约 124.1 GiB，净增 ~30.1 GiB）
Shared_Dirty:   67108864 kB   # 64.0 GiB（同步下降）
Private_Dirty:  31457280 kB   # 30.0 GiB（父进程解绑旧页后，子进程独守旧页）

# free -m（快照前 00:00:00 vs 快照中 00:00:35）
# 00:00:00: total=257952  used=102480  free=121260  shared=320  buff/cache=34212  available=151200
# 00:00:35: total=257952  used=133260  free=93040   shared=320  buff/cache=31652  available=120420
# （同期 node 0 free 从 2840 MB 跌至 420 MB，node 1 free 从 118420 MB 降至 92620 MB）

# 快照窗口 25 秒 /proc/vmstat 与 numastat（node 0）增量：
compact_stall       +412
thp_fault_fallback  +1286
pgsteal_direct      +84210
numa_miss           +6420000
```

### 请你作答

1. 为什么业务写入流量并没有翻倍，快照期间父进程自身的 `RSS` 也几乎没涨，父子进程 `Pss` 之和与整机物理内存占用却在二十多秒内暴涨了近 `30 GiB`，且延迟飙升到 `40 ms`？指出叠加在一起的 **三个机制原因** 。
2. 为什么机器明明还有约 `115.6 GiB` 空闲内存（在 `node 1`），快照期间却出现了 `pgsteal_direct` 与 `compact_stall`？
3. 针对这三个根因，给出可验证的优化方案与改动前后的对照指标。

> [!example]- 参考推理
> **1. 三个机制叠加制造了“物理内存暴涨 + 延迟尖刺”**
> - **根因一：`fork()` COW 撞上 `2 MiB` THP 触发 512 倍写放大** ：`redis.service` 有 `88.0 GiB` 落在 `2 MiB` THP，父进程每次微改都复制整块 `2 MiB`，`minflt/s` 飙升、`Private_Dirty` 涨至 `30.1 GiB`、`Shared_Dirty` 降至 `64.0 GiB`。
>   单看父进程自身 `RSS` 仍停留在 `~94 GiB`，但父子 `Pss` 之和从 `94.0` 冲到 `124.1 GiB`（整机已用同增 `~30.1 GiB`），严密坐实 COW 写放大。
> - **根因二：THP `defrag=always` 引发同步内存整理停顿** ：在内存局部吃紧和碎片化时，内核为满足 `2 MiB` 连续块分配，在业务线程的缺页路径上同步执行内存整理（`compact_stall +412`）并伴随大量回退（`thp_fault_fallback +1286`），直接贡献了数十毫秒的尾延迟尖刺。
> - **根因三：单 NUMA 节点内存严重失衡** ：`94 GiB` 主进程全挤在 `node 0`（`free` 仅 `2.8 GiB`），新增约 `30 GiB` COW 页瞬间把 `node 0` 空闲压低至 `420 MB`，诱发局部直接回收（`pgsteal_direct +84210`）与大量跨节点溢出（`numa_miss +6420000`）。
>
> **2. 为什么总内存空余约 `115.6 GiB` 仍出现局部回收与整理停顿**
> - 默认本地优先分配让主进程长期只在 `node 0` 吃内存，导致 `node 0` 提前跌破本地水位线且难以找到连续 `2 MiB` 页框，进而触发本地 `compact_stall`、`pgsteal_direct` 并被迫溢出到 `node 1`。
>
> **3. 可验证的优化方案与对照基线**
> - **方案一（直接消除写放大与整理停顿）** ：针对依赖 `fork()` 持久化的大内存数据库实例，将 THP 策略调整为 `madvise` 或 `never`（或把 `defrag` 从激进的 `always` 改为 `defer+madvise`/`madvise`），消除 COW 的 `2 MiB` 写放大与同步整理毛刺。
> - **方案二（均衡双路容量）** ：用 `numactl --interleave=all` 启动 `redis.service`，使 `94 GiB` 内存及快照 COW 增量均匀分布在 `node 0` 与 `node 1` 上，避免单节点提前撞线。
> - **前后验证指标** ：改动前后分别采集同一写入负载下快照窗口的 5 组指标——业务 P99 延迟、父子进程 `Pss` 之和增量（及 `free -m` 已用增量）、`AnonHugePages`、`compact_stall` 差值以及 `numastat -m` 双节点空闲差。
> - **第一反应不要做什么** ：不要只用 `taskset` 绑核以为能解决 NUMA 内存分布；不要单看父进程 `RSS` 没涨就误判没有 COW 写放大；不要在未记录基线指标的情况下一次性盲改多项参数。

---

完成本章三套排障推演后，内存子系统的账本与隔离边界已全部贯通。下一章进入块设备、文件系统与刷盘链路，详见 [第 06 章：块设备、存储栈与文件系统](../06_块设备、存储栈与文件系统/00_内容大纲.md)。

> [!info]- 参考资料
> - **cgroup v2 Memory 控制器与 `memory.events` / `memory.stat`** ：[Linux Kernel 6.8 Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)
> - **`/proc/meminfo`、`smaps_rollup` 与页面回收统计** ：[Linux Kernel 6.8 proc filesystem](https://docs.kernel.org/6.8/filesystems/proc.html)
> - **脏页回写、水位线与 `drop_caches` 机制** ：[Linux Kernel 6.8 sysctl/vm](https://docs.kernel.org/6.8/admin-guide/sysctl/vm.html)
> - **透明大页（THP）与 NUMA 策略** ：[Linux Kernel 6.8 Transparent Hugepage Support](https://docs.kernel.org/6.8/admin-guide/mm/transhuge.html) · [NUMA Memory Policy](https://docs.kernel.org/6.8/admin-guide/mm/numa_memory_policy.html)
> - **systemd `OOMPolicy=` 行为定义** ：[systemd.service(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
