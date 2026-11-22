---
tags:
  - Linux
  - 内存管理
  - OOM
  - cgroup-v2
  - systemd
created: 2026-11-21
updated: 2026-11-21
---

# 主机 OOM 与 cgroup v2 内存治理

**内存上限首先是故障域隔离手段，其次才是容量规划工具。** 在真实排障中，进程退出码 `137` 并不自动等于 OOM，而宿主机 `MemAvailable` 还剩 `8 GiB` 时，单个 systemd 服务或容器依然可能反复触发 `OOMKilled`。

只有把整机 OOM Killer、cgroup v2 边界与 systemd 默认行为放在同一张图里看，才能既准确区分“撞谁的墙”，又在查杀发生后保住现场证据。

---

## 一、内存限制的四层防线：先搞清撞的是哪一堵墙

一个进程触碰到内存上限时，表现形式截然不同，取决于它撞上了四层中的哪一层：

| 限制层级 | 控制载体 | 触顶后的行为 |
| --- | --- | --- |
| **进程自身** | `RLIMIT_AS` / `RLIMIT_DATA`（`ulimit` 或 `LimitAS=`） | 申请直接失败返回 `ENOMEM`，由应用自己决定报错还是退出 |
| **systemd 服务单元** | Unit 属性 `MemoryHigh=` / `MemoryMax=` | 底层即写入该服务对应 cgroup v2 的 `memory.high` / `memory.max` |
| **cgroup v2 控制组** | 内核接口文件 `memory.high` / `memory.max` | 超 `high` 同步节流不杀进程；撞 `max` 仅在该组内触发 cgroup OOM |
| **整机物理容量** | 物理内存 + swap + 内核水位线 | 回收彻底无果后触发整机 OOM，内核在全机范围内挑进程发送 `SIGKILL` |

出事时必须先定性属于哪一层：进程自报 `ENOMEM`、被 cgroup 限额击杀、还是整机耗尽，三者对应的处置路径完全不同。

---

## 二、整机 OOM Killer 怎么挑人，以及为什么 `137` 不等于 OOM

当直接回收（Direct Reclaim）拼尽全力仍腾不出哪怕一页空闲页框，且无可用 swap 空间时，内核会唤醒 **OOM Killer** ，给候选进程逐一打分（`/proc/<pid>/oom_score`，范围 `0` 至 `1000`），向得分最高者发出 `SIGKILL` 强行回收其独占物理内存。

内核的基础评分思路非常直观： **物理内存（含页表与 swap）占整机（或当前 cgroup）总配额的比例，再叠加人工偏移值 `oom_score_adj`** ：

$$
\text{oom\_score} \approx \text{clamp}_{[0, 1000]}\!\left(\frac{\text{进程物理占用} + \text{swap} + \text{页表}}{\text{可用总内存（整机或 cgroup）}} \times 1000 + \text{oom\_score\_adj}\right)
$$

其中 `/proc/<pid>/oom_score_adj` 的合法范围是 `-1000` 到 `1000`：设为 `-1000` 表示 **彻底豁免 OOM 查杀** （常见于关键守护进程如 `sshd`），设为正值则提高优先被杀概率。但要牢记： **`oom_score_adj` 只调整“出事后谁先死”的概率，不能防止服务吃光整机内存；真正划定边界必须靠 cgroup。**

### 退出码 `137` 的三源取证纪律

Linux 约定进程被信号 $N$ 终止时，退出码记为 $128 + N$。由于 `SIGKILL` 的信号编号为 `9`，所以 **`137 = 128 + 9` 只证明一件事——这个进程死于 `SIGKILL`** 。

人工 `kill -9`、容器运行时强制超时清理、健康检查重启以及内核 OOM 都会产生 `137`。在把事故定性为 OOM 前，必须交叉核实三类证据：

1. **内核日志（`dmesg -T` / `journalctl -k`）** ：查找 `Out of memory: Killed process`。若日志中出现 `constraint=CONSTRAINT_MEMCG` 与 `oom_memcg=/system.slice/...`，就能坐实是 **cgroup OOM** 而非整机耗尽。
2. **cgroup 事件计数差分** ：读取对应控制组的 `memory.events`，核对 `oom_kill` 计数在事发前后是否真实递增（而非残留的历史累计值）。
3. **外部干预记录** ：排除 `journalctl`、审计日志、人工终端操作或编排层（如 kubelet 探针/驱逐事件）主动发出的 `SIGKILL`。

---

## 三、cgroup v2 内存四道边界与 systemd 留证陷阱

在 cgroup v2 统一层级（挂载于 `/sys/fs/cgroup`）下，内核为每个服务或容器提供四道由低到高的内存防线，以及一组只读观测接口：

![cgroup v2 内存四道边界、systemd-oomd 与内核 OOM Killer 取证链路图](images/fig-05-05-01-cgroup-memory-boundaries.png)
*图 05-05-01：cgroup v2 内存四道边界与 OOM 处置——`memory.min`/`low` 负责保护，`memory.high` 负责温和节流，`memory.max` 是硬上限；触顶后由内核 OOM Killer 或用户态 `systemd-oomd` 介入。*

### 1. 核心控制与观测接口速查

| 接口文件 | 性质与工程用法 |
| --- | --- |
| `memory.min` | **硬保护线** ：整机内存紧张时，内核绝不回收低于此值的页，用于兜底最核心组件 |
| `memory.low` | **软保护线** ：回收时内核优先挤压其他未受保护的 cgroup，尽量不动本组内存 |
| `memory.high` | **软上限（节流线）** ：超过后内核对本组进程强行同步回收并限速，但 **不杀进程** ；适合给延迟可容忍但怕失控的服务设预警缓冲 |
| `memory.max` | **硬上限** ：回收仍压不下来时立刻触发本组 cgroup OOM；默认值为 `max`（无上限） |
| `memory.swap.max` | 限制本组可用的 swap 额度；设为 `0` 表示禁止本组换页 |
| `memory.oom.group` | 设为 `1` 时，一旦组内发生 OOM，内核一并终结整个 cgroup 内所有进程，避免多进程服务处于“死一半活一半”的残缺状态 |
| `memory.current` / `memory.peak` | 当前用量与历史峰值（字节）； **`memory.peak` 是给服务校准上限的最核心依据** |
| `memory.stat` | 拆解组内消耗构成：`anon`（匿名页）、`file`（页缓存）、`slab`（内核对象）、`kernel_stack`、`pagetables` |
| `memory.events` | 累计事件计数：`low`、`high`、`max`、`oom`、`oom_kill`、`oom_group_kill`；判断本次是否触发必须取两次读数的 **差值** |

### 2. systemd 映射与两个极易踩中的坑

在 systemd 托管的服务中，unit 文件的 `MemoryAccounting=yes`（默认开启）、`MemoryLow=`、`MemoryHigh=`、`MemoryMax=` 与 `MemorySwapMax=` 会直接映射写入该服务对应的 cgroup v2 目录。有两个默认机制线上极易让人扑空：

- **`OOMPolicy=stop` 导致复盘时读不到 `memory.events`** ：默认策略下，组内任意进程被 OOM 击杀后，systemd 会立刻停掉整单元并 **销毁 cgroup 目录** ，导致 `memory.events` 与 `memory.peak` 蒸发。如需事后留证，应提前采集或配置 `OOMPolicy=continue`（systemd ≥ 243）。
- **`systemd-oomd` 的日志签名与内核 OOM 不同** ：Ubuntu 24.04 支持的用户态 `systemd-oomd` 会基于内存 PSI 提前终止卡死控制组。其记录落在 `journalctl -u systemd-oomd`，不会在 `dmesg` 留下内核 OOM 堆栈。

---

## 四、容器环境里绕不开的六个内存坑

容器共享宿主机内核，只是在视图和配额上被 Namespace 与 cgroup 框住。站在宿主机与容器两头排障，下面六个坑最常引发误判：

1. **容器内执行 `free` 或读 `/proc/meminfo` 看到的仍是宿主机总量** ：判断容器还剩多少额度，必须读容器对应 cgroup 的 `memory.current` 与 `memory.max`（或已挂载的 `lxcfs` 视图）。
2. **容器读写文件产生的 Page Cache 计入该容器的 cgroup** ：`memory.current` 贴近 `memory.max` 不一定是应用泄漏，先查 `memory.stat` 里的 `file` 占比；页缓存在压力下可回收，但大量冷热文件混合读写仍可能触发频繁回收抖动。
3. **`/dev/shm` 在多数容器运行时默认只有 `64 MiB`** ：使用共享内存的业务（如多进程数据传递、部分数据库与推理框架）一旦写超，报错是磁盘满 `ENOSPC` 而非 `ENOMEM`，需用 `df -h /dev/shm` 核对并按需放宽。
4. **页表与内核栈同样记在容器账上** ：海量线程或超多小段 `mmap` 会推高 `memory.stat` 中的 `pagetables` 与 `kernel_stack`，同样消耗 `memory.max`。
5. **`OOMKilled` 标签不区分“撞自己上限”还是“整机施压”** ：即使宿主机还有 `8 GiB` 余量，容器撞上自己的 `memory.max` 一样会被杀；反过来，若整机本身 PSI 飙高、频繁换页，则是宿主容量或邻居挤压问题。
6. **容器内的 CPU 与 NUMA 视图受 `cpuset` 约束** ：不要直接拿容器内读出的拓扑推演宿主机全局容量。

---

## 五、现场实证与安全治理动作

### 1. 事发后三步锁定 OOM 真凶

```bash
# 第一步：查内核日志，确认是否发生内核 OOM 及是整机还是某个 cgroup（只读）
journalctl -k --since "1 hour ago" | grep -E 'Out of memory|Killed process|oom-kill|oom_memcg'

# 第二步：确认是否由用户态 systemd-oomd 提前介入（只读）
journalctl -u systemd-oomd --since "1 hour ago"

# 第三步：定位目标服务的 cgroup 路径并核对限额、峰值、构成与事件（只读）
CG=$(systemctl show -p ControlGroup --value order-worker.service)
cat /sys/fs/cgroup"${CG}"/memory.max
cat /sys/fs/cgroup"${CG}"/memory.current
cat /sys/fs/cgroup"${CG}"/memory.peak
cat /sys/fs/cgroup"${CG}"/memory.events
grep -E '^(anon|file|slab|kernel_stack|pagetables) ' /sys/fs/cgroup"${CG}"/memory.stat
```

典型 `journalctl -k` 判据片段（以 `app-node-01` 上 `order-worker.service` 撞限为例）：

```text
kernel: oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=order-worker.service,mems_allowed=0,oom_memcg=/system.slice/order-worker.service,task_memcg=/system.slice/order-worker.service,task=order-worker,pid=4192,uid=1001
kernel: Memory cgroup out of memory: Killed process 4192 (order-worker) total-vm:2481200kB, anon-rss:512480kB, file-rss:1024kB, shmem-rss:0kB, UID:1001 pgtables:1280kB oom_score_adj:0
```

这段日志一口气交代了四条铁证：
- `constraint=CONSTRAINT_MEMCG`：明确是 **cgroup 内存上限触发** ，与宿主机总剩余内存无关；
- `oom_memcg=/system.slice/order-worker.service`：精确指向撞墙的控制组路径；
- `anon-rss:512480kB` 对比 `file-rss:1024kB`：确认是应用自身匿名页把 `512 MiB` 上限吃穿，而非页缓存误占；
- 若此时 `memory.events` 的 `oom_kill` 差值同步 `+1`，即可完整坐实定性。

### 2. 如何安全地为历史无上限服务补配限额

如果巡检发现宿主机上几十个服务都是 `MemoryMax=infinity`， **绝不要一次性全部设限** ——同时给几十个服务加上未校准的硬上限，等于同时引爆几十颗未知 OOM 雷。稳妥的推进路径是四步：

1. **按风险排序** ：按“当前内存占用 × 业务影响面”排优先级，优先锁定核心链路与内存大户。
2. **先采集 `memory.peak` 基线** ：覆盖一个完整业务峰谷周期，记录真实峰值及 `memory.stat` 构成。
3. **先设 `MemoryHigh=` 观察，再加 `MemoryMax=`** ：初值取实测峰值乘以安全系数（如 `1.3–1.5` 倍），切勿照抄其他服务的配置，并通过 drop-in 片段写入：

```bash
# 推荐方式：用 systemctl set-property 立即热更新运行态 cgroup 限额并持久化写入 drop-in（变更操作）
systemctl set-property order-worker.service MemoryAccounting=yes MemoryHigh=800M MemoryMax=1G

# 若同时需要配置非热生效属性（如 OOMPolicy=continue），可通过 drop-in 写入并择机重启服务
systemctl edit order-worker.service
```

```ini
[Service]
MemoryAccounting=yes
MemoryHigh=800M
MemoryMax=1G
OOMPolicy=continue
```

4. **分批灰度与验收回滚** ：变更后先读 `memory.{high,max}` 确认内核已生效（手改 drop-in 仅跑 `daemon-reload` 不保热刷新，须用 `systemctl set-property` 或 `restart`）。若 `high` 节流频发，立刻用 `set-property` 调回 `infinity` 回退。

> [!warning] 第一反应不要做什么
> - **不要仅凭退出码 `137` 就把事故定性为 OOM** ：没有 `dmesg` / `systemd-oomd` 日志或 `memory.events` 增量佐证前，结论只能写“死于 `SIGKILL`，来源尚待核查”。
> - **不要拿宿主机的 `MemAvailable` 去否定容器的 `OOMKilled`** ：先读 `oom_memcg=` 对应的 `memory.max`、`memory.peak` 与 `memory.stat`。
> - **不要为了省资源把 `MemoryMax=` 压到历史峰值以下，也不要只设 `MemoryHigh=` 就以为拦得住泄漏** ：`high` 只限速不兜底，防拖垮整机必须配合合理的 `MemoryMax=`。

---

> [!summary] 本篇骨架结论
> 1. `137 = 128 + 9` 只证明进程死于 `SIGKILL`；坐实 OOM 必须交叉核对内核日志（区分整机还是 `CONSTRAINT_MEMCG`）、`systemd-oomd` 日志与 `memory.events` 的 `oom_kill` 差值。
> 2. cgroup v2 通过 `memory.min`/`low`（保护）、`memory.high`（节流）与 `memory.max`（硬上限）划清故障域；给服务定限必须基于 `memory.peak` 与 `memory.stat` 构成，并留意 `OOMPolicy=stop` 销毁现场计数文件的默认行为。

至此，本章从虚拟地址翻译到 cgroup v2 OOM 治理的五段核心机制已经全部打通。接下来可以通过 [内存回收与 OOM 定位的综合检验](99_内存回收与OOM定位的综合检验.md) 中的 3 套脱敏现场证据包，脱离实机独立检验你是否真正掌握了整章的联动判据。

> [!info]- 参考资料
> - **cgroup v2 Memory 控制器完整接口规范** ：[Linux Kernel 6.8 Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)
> - **systemd 资源控制与 `OOMPolicy=`** ：[systemd.resource-control(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)
> - **用户态 OOM 守护进程 `systemd-oomd`** ：[systemd-oomd.service(8) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html)
> - **`oom_score` 与 `oom_score_adj` 口径** ：[proc_pid_oom_score_adj(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc_pid_oom_score_adj.5.html)
