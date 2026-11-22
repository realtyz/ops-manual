---
tags:
  - Linux
  - CPU调度
  - EEVDF
  - CFS
  - taskset
  - RLIMIT
  - prlimit
created: 2026-11-22
updated: 2026-11-22
---

# CPU 调度、EEVDF 直觉与进程资源边界

一台 8 核主机的平均 CPU 利用率还停在 `55%` ，后台报表一跑起来，在线接口的 P99 延迟就能甩出几十毫秒毛刺；另一边，服务报 `Too many open files` ，管理员改完 `/etc/security/limits.conf` 再敲 `ulimit -n 65535` ，重启后报错照旧。

把平均算力当成延迟保障、把登录会话上限当成守护进程上限，是运行期最常见的两处直觉错位。本篇从 Linux 6.6+ 默认调度器 **EEVDF** 讲到单进程 **`RLIMIT` 生效链** ，把这两层运行期机制彻底对齐。

---

## 一、就绪队列、上下文切换与 `nice` 权重

Linux 为每颗逻辑核维护独立的 **就绪队列（Per-CPU Runqueue）** ，避免多核争抢同一把全局调度锁，同时让任务尽量留在原核心复用热的 L1/L2 缓存；只有核心间负载明显失衡时，负载均衡器才跨核迁移任务。

### 上下文切换的代价：不止寄存器，更在缓存变冷

CPU 从任务 A 切去执行任务 B 时发生 **上下文切换（Context Switch）** 。保存与恢复寄存器本身只需 `1–5 µs` ，真正的隐形税在于缓存失效： **跨进程切换** 须切换页表基址，打冷 L1/L2 缓存并冲击 TLB； **同进程线程切换** 共享地址空间，省去页表切换，但高频抢占仍会冲刷缓存。

排障时必须区分两类切换计数（见 `pidstat -w` 与 `/proc/<pid>/status` ）：

- **自愿切换（`cswch/s` / `voluntary_ctxt_switches`）** ：任务主动让出 CPU 等磁盘 I/O、`epoll` 或互斥锁——偏高指向 **外部等待或锁竞争** 。
- **非自愿切换（`nvcswch/s` / `nonvoluntary_ctxt_switches`）** ：任务还在计算就被调度器强行剥夺 CPU——持续偏高才是 **CPU 争抢或核数饱和** 的铁证。

### `nice` 值与权重分配

普通分时任务（`SCHED_OTHER`）用 **`nice` 值** 调节相对权重，范围 **`-20`（最高）到 `+19`（最低）** ，默认 `0`（权重 `1024` ）。每调低 1 级权重约放大 $1.25$ 倍，两任务同核满载竞争时的 CPU 占比为：

$$
\text{CPU 占比}_A = \frac{w_A}{w_A + w_B}, \qquad \frac{w(n - 1)}{w(n)} \approx 1.25
$$

例如在线服务 `nice = 0`（权重 `1024` ）与后台任务 `nice = +5`（权重 `335` ）同核竞争时，前者拿到约 $75.3\%$ 、后者退让到 $24.7\%$ 。注意 **`nice` 仅在 CPU 发生争抢时生效** ；核有空闲时，`nice = +19` 的任务仍可跑满一颗核。

普通分时之上还有实时调度类（`SCHED_FIFO`、`SCHED_RR`、`SCHED_DEADLINE`），它们无条件抢占普通进程。业务服务切忌随手挂 `SCHED_FIFO` ，否则死循环极易饿死监控代理甚至 SSH。

---

## 二、Linux 6.6+ 默认调度器：EEVDF 核心直觉与 CFS 对照

Linux 2.6.23 到 6.5 长期采用 **CFS（Completely Fair Scheduler，完全公平调度器）** ：仅按 **虚拟运行时间（`vruntime`）** 记账，永远挑 `vruntime` 最小的任务上核。

这套模型守住了长期吞吐公平，却在延迟敏感任务与批处理混跑时陷入瓶颈：CFS 不得不叠加睡眠补偿、唤醒粒度等启发式补丁，参数间互相牵制，仍难杜绝短耗时请求在高负载下偶发饥饿。

从 **Linux 6.6** 起（包括本系列基线 **Ubuntu 24.04 + Linux 6.8+** ），内核以 **EEVDF（Earliest Eligible Virtual Deadline First，最早合格虚拟截止时间优先）** 正式取代传统 CFS。

### EEVDF 的三个直觉原语：`lag`、`slice` 与 `virtual deadline`

在经典运维实用视角下，不必深钻红黑树源码，只要掌握 EEVDF 新增的三个原语就能看懂它的行为演进：

1. **滞后量（`lag`）与合格性** ：衡量任务实际拿到的 CPU 相对公平份额落后了多少。只有 **`lag >= 0`** （未被超发）才 **合格（Eligible）** 入选；超支者（`lag < 0`）必须先等待，从而守住长期公平。
2. **时间片请求（`slice`）** ：每个任务都有明确的执行时间片（默认值源于 `base_slice_ns` ，8 核节点上典型为 `3 ms` ）。延迟敏感任务倾向较短 `slice` ，批处理吞吐任务倾向较长 `slice` 。
3. **虚拟截止时间（Virtual Deadline，`vd`）** ：在所有 **合格** 任务中，EEVDF 总是挑出 **虚拟截止时间最早** 的先上核：

$$
\text{vd}_i = \text{ve}_i + \text{slice}_i \times \frac{w_0}{w_i}
$$

其中 $\text{ve}_i$ 为合格虚拟时刻（对应 `vruntime` ）， $\text{slice}_i$ 为时间片长度， $w_0 = 1024$ 为基准权重（`NICE_0_LOAD`）， $w_i$ 为任务当前 `nice` 权重。当 `nice = 0` 时 $w_i = w_0 = 1024$ ，虚拟时间与物理时间呈 `1:1` 推进。

```mermaid
flowchart TD
  accDescr: Linux 6.6+ EEVDF 调度器的核心选核循环：筛选 lag 大于等于零的合格任务，按最早虚拟截止时间挑中任务上 CPU，执行并更新虚拟运行时间与滞后量后重新入队。
  A["就绪队列可运行任务"] --> B{"检查合格性 · lag ≥ 0 ?"}
  B -- "否（已超支）" --> A
  B -- "是（合格候选）" --> C["计算虚拟截止时间 · vd = ve + slice × (w0 / w)"]
  C --> D["挑选 vd 最早的任务上 CPU"]
  D --> E["执行并更新 vruntime 与 lag"]
  E --> A
```
*图 03-04-01：EEVDF 调度核心直觉——先用 `lag ≥ 0` 守住公平门槛，再用较短 `slice` 换来更早的 `vd` ，天然减少延迟敏感任务饥饿。*

一句话带走直觉： **同样处于合格队列里，`slice` 越短或 `nice` 权重越高，`vd` 就越靠前，短耗时任务天然优先插队；而 `lag` 卡住了总配额，它跑完短活后绝不会饿死批处理。**

### 传统 CFS 与现代 EEVDF 对照

| 对比维度 | 传统 CFS（Linux ≤ 6.5） | 现代 EEVDF（Linux 6.6+ 默认） |
| --- | --- | --- |
| **选核依据** | 挑 `vruntime` 最小的任务 | 在 `lag ≥ 0` 的合格任务中挑 **`se.deadline` 最早** 者 |
| **低延迟保障** | 依赖睡眠补偿与唤醒粒度等启发式补丁 | 把 **`slice` 与虚拟截止时间** 纳入统一模型，抗饥饿 |
| **`/proc/<pid>/sched`** | 主要看 `se.vruntime` 与切换计数 | 新增 **`se.deadline`、`se.slice`、`se.vlag`** 展示调度节奏 |
| **DebugFS 基础参数** | `latency_ns`、`min_granularity_ns` 等多旋钮 | 收敛为简洁的 **`base_slice_ns`** （旧粒度参数已废弃） |

> [!note] 发行版内核差异：RHEL 9 / Rocky 9 仍使用 CFS
> RHEL 9 与 Rocky 9 主线基于 **Linux 5.14** 内核，默认调度器仍为传统 **CFS** ，`/proc/<pid>/sched` 中不含 EEVDF 的 `se.deadline` / `se.slice` 与 `base_slice_ns` 。
> 不过两代调度器对上层暴露的 `nice`、`renice`、`taskset`、`pidstat` 及运行队列饱和判据完全一致，排障路径完全通用。

---

## 三、CPU 亲和性与单进程资源边界（`RLIMIT` / `prlimit`）

### 1. CPU 亲和性（`taskset`）

**CPU 亲和性（CPU Affinity）** 是一张允许任务运行的逻辑核位图。用 `taskset` 将核心进程绑定到固定核心子集，可保持 L1/L2 缓存热度；在双路 64 核 `db-node-01` 上将线程约束在单 Socket 内，还能避开跨 NUMA 延迟（见 [大页机制与 NUMA 内存亲和](../05_虚拟内存、页表与OOM/04_大页机制与NUMA内存亲和.md) ）。

绑核切忌走极端：把高并发线程池强行挤到一两颗核或一对超线程兄弟核上，反而会人为制造局部单核排队。

### 2. 单进程资源边界：`RLIMIT` 软硬限制与生效链

内核通过 **`RLIMIT_*`** （`setrlimit(2)`）为单个进程设立资源红线，每项分 **软限制** （当前生效警戒线）与 **硬限制** （软限制上界； **无 `CAP_SYS_RESOURCE` 时调低硬限制不可逆，只能重启恢复** ）。

| 限制项（`ulimit`） | 约束对象 | 撞顶表现与关键边界 |
| --- | --- | --- |
| **`RLIMIT_NOFILE`（`-n`）** | 单进程最大打开句柄数 | 报 **`EMFILE`** （区别于整机 `ENFILE`）；上限不得超 `fs.nr_open` |
| **`RLIMIT_NPROC`（`-u`）** | **同一 real UID 下** 全部 task | `fork` 报 `EAGAIN` ； **real UID 0 与特权进程完全豁免** |
| **`RLIMIT_AS`（`-v`）** | 单进程虚拟地址空间总量 | `mmap`/`brk` 报 `ENOMEM` ；管虚拟地址不管物理内存 |
| **`RLIMIT_STACK`（`-s`）** | 主线程栈空间上限 | 栈溢出触发 **`SIGSEGV`** （非 `ENOMEM`） |
| **`RLIMIT_CORE`（`-c`）** | core 转储最大字节数 | `0` 表示不落盘（经管道收集器转发时不受此限） |
| **`RLIMIT_MEMLOCK`（`-l`）** | 允许锁定的物理内存字节数 | 影响 `mlock`、数据库锁页及 eBPF / RDMA 场景 |

牢记三条生效边界，根治“改完不生效”：

1. **`ulimit` 只改当前 shell 及后续子进程** ，对已运行的守护进程零影响。
2. **`/etc/security/limits.conf` 对 systemd 服务无效** ——它仅在 PAM 登录会话生效，systemd 托管服务须在 unit 中写 `LimitNOFILE=` 等指令（见 [服务资源约束与安全沙箱](../10_systemd、服务托管与定时任务/03_服务资源约束与安全沙箱.md) ）。
3. **边界划清** ：`RLIMIT` 只管单进程或单一 UID，多进程共享的 CPU、内存与任务组级隔离（Namespace 与 cgroup v2）交给 **第 04 章** 专题展开。

---

## 四、现场实证：观测 EEVDF 调度、亲和性与 `prlimit`

在参考主机 `app-node-01`（8 vCPU，Ubuntu 24.04，Linux 6.8+）上，对 `api-server`（PID `2418`）执行三组只读核验与应急动作：

### 1. 观测上下文切换与 Linux 6.8+ EEVDF 字段

```bash
# 按线程采样自愿 / 非自愿上下文切换速率（只读）
pidstat -w -t -p 2418 1 2

# 查看 Linux 6.8+ EEVDF 核心调度字段（单位为毫秒，只读）
grep -E '^(se\.vruntime|se\.deadline|se\.slice|se\.vlag|nr_.*switches)' /proc/2418/sched
```

典型输出解读：

```text
# pidstat -w -t 节选（第 2 次采样）
10:30:02   UID      TGID       TID   cswch/s nvcswch/s  Command
10:30:02  1001         -      2422      18.0     640.0  |__api-server  # 非自愿切换飙高：CPU 争抢！

# /proc/2418/sched 节选（Linux 6.8+ EEVDF，单位 ms）
se.vruntime                  :     1842910.421800
se.deadline                  :     1842913.421800   # deadline = vruntime + slice（nice=0 时 1:1）
se.slice                     :           3.000000   # 8 核节点默认基准时间片 3 ms
se.vlag                      :           0.184200   # 正值代表滞后于理想份额，处于合格态
nr_voluntary_switches        :             142810
nr_involuntary_switches      :              28490
```

发现 `nvcswch/s` 冲高时，联动 `mpstat -P ALL 1` 核清是全机饱和还是单核热点，再决定绑核或降权。

### 2. 核对亲和性并动态隔离后台任务

```bash
# 查看进程允许运行的逻辑核列表（多路机先用 lscpu 核对 NUMA 归属）
taskset -cp 2418                 # 示例输出：current affinity list: 0-7

# 将后台批处理（PID 4810）约束在 6-7 号核并降权，保护 0-5 号核上的在线服务
sudo taskset -cp 6-7 4810
sudo renice -n 10 -p 4810
```

### 3. 用 `prlimit` 核对并在线调整 `RLIMIT`

```bash
# 查看运行中进程真实生效的软硬限制，并与整机句柄上限对照
prlimit --pid 2418 --nofile --nproc --as
sysctl fs.nr_open fs.file-max
```

典型输出节选与在线应急调高（后续同步持久化到 systemd unit）：

```text
# prlimit 与 sysctl 输出节选
RESOURCE DESCRIPTION               SOFT      HARD UNITS
NOFILE   max number of open files  1024      4096 files    # 软上限仅 1024，高并发下易报 EMFILE
NPROC    max number of processes 127306    127306 processes
fs.nr_open = 1048576                                       # 单进程 NOFILE 不可逾越的硬顶
```

```bash
# 应急操作：无需重启服务，在线提升 PID 2418 的打开文件数上限至 65535
sudo prlimit --pid 2418 --nofile=65535:65535
prlimit --pid 2418 --nofile      # 复核生效值（也可读 /proc/2418/limits）
```

> [!warning] 第一反应不要做什么
> - **不要改完 `/etc/security/limits.conf` 或敲完 `ulimit -n` 就以为运行中服务生效了** ：唯一验收点是 `/proc/<pid>/limits` 或 `prlimit --pid <pid>` 。
> - **不要随手用 `chrt -f` 把业务挂上 `SCHED_FIFO`** ：优先用 `nice`、亲和性与第 04 章 cgroup 权重，避免实时死循环拖死整机。
> - **不要拿整机平均 CPU 否定单核拥塞** ：8 核机单线程跑满核时整机仅显示 `12.5%` ，务必查 `mpstat -P ALL` 与 `pidstat -t` 。

---

> [!summary] 本篇骨架结论
> 1. 排查 CPU 争抢应看每核占用与 `nvcswch/s`（非自愿切换）；Linux 6.6+ 默认 **EEVDF** 通过 `lag ≥ 0` 守住公平、以 `vd = ve + slice × (w0 / w)` 优先调度短时间片任务，缓解混跑尾延迟（RHEL 9 仍为 CFS）。
> 2. `taskset` 管核间亲和，`RLIMIT` 管单进程硬软边界；线上核验一律看 `/proc/<pid>/limits` 与 `prlimit` ，应急可用 `prlimit` 热调，多进程组隔离交由下一章 Namespace 与 cgroup v2 承接。

任务模型、回收链、信号位图与调度边界都在纸面上站稳了，下面换成不给提示的现场诊断——翻开 [进程状态、信号与调度异常的综合检验](99_进程状态、信号与调度异常的综合检验.md) ，直接对着僵尸风暴、批量 `D` 态与容器 30 秒强杀三组证据推演根因。

> [!info]- 参考资料
> - **EEVDF 调度器官方文档** ：[Linux Kernel EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html)
> - **传统 CFS 调度器设计文档** ：[Linux Kernel 6.8 CFS Scheduler](https://docs.kernel.org/6.8/scheduler/sched-design-CFS.html)
> - **CPU 调度策略与 `nice` 权重** ：[sched(7) — Linux manual page](https://man7.org/linux/man-pages/man7/sched.7.html)
> - **亲和性与实时限制工具** ：[taskset(1)](https://man7.org/linux/man-pages/man1/taskset.1.html) · [prlimit(1)](https://man7.org/linux/man-pages/man1/prlimit.1.html)
> - **`RLIMIT` 系统调用与 `/proc` 接口** ：[getrlimit(2)](https://man7.org/linux/man-pages/man2/getrlimit.2.html) · [proc_pid_limits(5)](https://man7.org/linux/man-pages/man5/proc_pid_limits.5.html)
> - **PAM 登录会话限制规范** ：[limits.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/limits.conf.5.html)
