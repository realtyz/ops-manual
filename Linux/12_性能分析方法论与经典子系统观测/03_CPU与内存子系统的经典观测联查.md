---
tags:
  - Linux
  - CPU
  - 内存压力
  - EEVDF
  - vmstat
  - pidstat
  - PSI
created: 2026-11-22
updated: 2026-11-22
---

# CPU 与内存子系统的经典观测联查

排障现场常有这样一段令人惋惜的对话：有人敲了 `vmstat 1` ，扫了一眼最上面那行 `us=9, id=89, si=0` 就立刻关闭终端，却忘了 **首行速度类数字是自开机以来的历史平均** ；还有人看到内存 `free` 只剩几百 MiB 便急着清理缓存，压根没核对 `MemAvailable` 、回收停顿和 **PSI** 。

CPU 与内存是单机最紧密咬合的一对难兄难弟：内存紧缺触发同步直接回收时，会反手推高内核态 CPU（`%sys`）；而运行队列过深叠加 cgroup 配额节流，又会放大锁持有时间。这一篇把两者的经典工具链串成一套严密的联查方法。

---

## 一、`vmstat 1`：读懂首行陷阱与六大核心列

`vmstat 1` 是单机健康全景最轻量的听诊器，但刚上手极易踩进 **首行混合口径陷阱** ：

- **速率与占比列** （`si`、`so`、`bi`、`bo`、`in`、`cs`、`us`、`sy`、`id`、`wa`、`st`）： **第 1 行是自上次开机以来的全局平均** ，如果机器已稳定运行三个月，此刻突发 10 秒的卡顿会被摊薄到看不见； **必须从第 2 行起读实时采样** 。
- **状态与容量列** （`r`、`b`、`swpd`、`free`、`buff`、`cache`）：哪怕在第 1 行，它们也是 **当下瞬时值** 。

| 列名 | 精确物理含义 | 异常判据与口径避坑 | 下一步联动核对 |
| --- | --- | --- | --- |
| **`r`** | 正在 CPU 运行或就绪队列等待的任务总数 | 持续大于 **实际可用核数** （非盲看 `nproc`）即存在 CPU 排队 | `mpstat -P ALL`、`pidstat -u -w` |
| **`b`** | 处于不可中断睡眠（`D` 态）的阻塞任务数 | 持续非零说明存在磁盘 I/O、回写或内核锁阻塞 | `ps -eo stat,wchan`、`iostat -xzy` |
| **`us` / `sy`** | 用户态（ **含 `nice`** ）与内核态（ **含中断** ）占比 | 与 `mpstat` 口径不同：`mpstat` 会拆分 `%nice`、`%irq`、`%soft` | `mpstat -P ALL` 拆核与拆软中断 |
| **`wa`** | CPU 空闲且存在未完成块 I/O 请求的时间占比 | **`proc_stat(5)` 明示该值不可靠** ：逐核难算且偶发回退，仅作线索 | `iostat -xzy` `await`/`aqu-sz`、PSI `io` |
| **`st`** | Steal Time：虚拟机就绪却被宿主机抢走的时间占比 | 虚拟化主机持续 **`> 5%–10%`** 说明宿主机超卖争抢严重 | `mpstat -P ALL` `%steal`、云主机宿主机隔离 |
| **`si` / `so`** | Swap In / Swap Out（每秒从 swap 换入/换出 KiB） | 持续非零表明活跃内存正在换页颠簸（注意区别 `top` 软中断 `si`） | `free -m`、`/proc/pressure/memory`、`vmstat` |

```mermaid
flowchart TD
  accDescr: 基于 vmstat、mpstat、pidstat、cgroup 与 PSI 的 CPU 与内存经典联查分流树，从 vmstat 第 2 行起分别引向运行队列与 EEVDF 争抢、Steal Time 宿主机超卖、自愿与非自愿切换以及内存回收停顿。
  A["vmstat 1（跳过第 1 行）"] --> B{"st 持续偏高 ?"}
  B -- "是" --> C["宿主机虚拟化 CPU 超卖争抢 · 核对 mpstat %steal 与 cgroup cpu.stat"]
  B -- "否" --> D{"r 持续超可用核数 · 或单核 mpstat 满 ?"}
  D -- "是" --> E["CPU 争抢：查 pidstat -u -w · 看 nvcswch/s · EEVDF 队列 · cpu.stat"]
  D -- "否" --> F{"si/so 非零或 sy 高伴随内存吃紧 ?"}
  F -- "是" --> G["内存压力：查 MemAvailable · PSI total · pgscan_direct 与 workingset_refault"]
  F -- "否" --> H["转入存储 I/O（b 列 / iostat）与网络层联查"]
```
*图 12-03-01：CPU 与内存经典观测分流树——先排除虚拟化宿主机 `st` 偷核，再把 CPU 争抢、高切换等待与内存回收停顿干净拆分。*

---

## 二、`pidstat -u -w` 与 Linux 6.8+ EEVDF 运行队列争抢

确认 CPU 方向嫌疑后，立刻下钻到进程与线程级： **`pidstat -u -w -t 1`** 同时给出用户/内核态耗时与两类上下文切换，直接劈开三条不同病根：

1. **计算热点 vs 内核陷入** ：用占比 $\frac{\%\text{system}}{\%\text{usr} + \%\text{system}}$ 初步切分。纯计算密集型任务 `%usr` 占绝对大头（下钻方向是第 13 章 `perf` 火焰图）；若 `%system` 异常偏高，往往源自高频无效系统调用、大量 `futex` 竞争、网络软中断或内存直接回收。
2. **自愿切换 vs 非自愿切换** ：
   - **`cswch/s`（自愿切换）高** ：任务主动交出 CPU 等锁、等磁盘或等下游网络响应——结合低 `%CPU` 几乎直接坐实“卡在等上”。
   - **`nvcswch/s`（非自愿切换）高** ：任务还在猛算就被调度器强行换下核——这是 **运行队列争抢或核数严重不足** 的铁证。
   - 若直接读 `/proc/<pid>/status` 里的 `voluntary_ctxt_switches` 与 `nonvoluntary_ctxt_switches` ，注意它们是 **进程启动以来的累计值** ，必须相隔固定秒数取两次差分。

### 现代基线（Linux 6.8+ EEVDF）下的尾延迟非线性放大

在 Linux 6.5 及以前，资料常引用传统 CFS 的睡眠补偿与唤醒粒度启发式来解释延迟抖动。

但在本系列基线 **Ubuntu 24.04 + Linux 6.8+** 上，默认调度器已切换为 **EEVDF** （详见第 03 章 [CPU 调度、EEVDF 直觉与进程资源边界](../03_进程、信号与调度/04_CPU调度、EEVDF直觉与进程资源边界.md) ）。

EEVDF 用 **`lag ≥ 0`** 守住公平，以虚拟截止时间 $\text{vd}_i = \text{ve}_i + \text{slice}_i / w_i$ 优先调度短 `slice` 任务，有效压住了轻度混跑饥饿。 **但调度器变不出额外物理核心** ——当单核同时挤进 $n$ 个同等权重的满载任务，单轮排队等待量级仍为：

$$
T_{\text{wait}} \approx (n - 1) \times \text{slice}
$$

在 8 核节点默认 `base_slice_ns = 3 ms` 下，单核 `2` 任务仅多等约 `3 ms` ；并行度冲到 `16` 时单轮等待立刻飙至 `45 ms` 。叠加 **持锁线程被抢占** 引发的连锁推迟，即便 P50 尚稳，P99 与 Max 也会瞬间炸裂。

> [!note] 跨发行版提示：RHEL 9 / Rocky 9 仍运行 CFS
> RHEL 9 基于 Linux 5.14，仍采用 CFS，`/proc/<pid>/sched` 无 EEVDF 的 `se.deadline`/`se.slice`/`se.vlag`；但 `r`、`nvcswch/s` 与 cgroup 节流判据完全通用。

### 必查的旁路真凶：cgroup v2 CPU 节流交叉核对

对于容器与 systemd 托管服务，即使整机 `vmstat` `r` 不算大、宿主机也空着一半核心，只要服务撞上了 `cpu.max` / `CPUQuota=` 硬上限，照样会爆发周期性长尾。排查 CPU 抖动时务必养成顺手核对宿主侧 `cpu.stat` 的习惯，算出采样窗口内的 **节流周期占比** ：

$$
\text{节流周期占比} = \frac{\Delta\text{nr\_throttled}}{\Delta\text{nr\_periods}} \times 100\%
$$

只要 $\Delta\text{nr\_throttled}$ 与 $\Delta\text{throttled\_usec}$ 持续走高且时间点与接口 P99 尖刺完全对齐，就能一锤定音是配额掐住了喉咙，直接衔接第 04 章调优配额，而不必在代码里大海捞针。

---

## 三、内存经典观测联查：把“空间账”与“停顿账”拆开

我们在第 05 章打通了物理内存归属与 OOM，在第 11 章立住了 **PSI** 语义。落到性能观测联查时，只需牢记一条黄金法则： **“内存占得多”完全不等于“内存拖慢了业务”，必须把“还有多少空间”与“是否触发回收停顿”分开核对。**

| 观测维度 | 核心命令与接口 | 健康态表现 | 性能瓶颈铁证 |
| --- | --- | --- | --- |
| **可用空间** | `free -m`（`available`）、`/proc/meminfo` | `free` 很小但 `MemAvailable` 充裕（Page Cache 属可回收资产） | `MemAvailable` 持续贴低，且拆账发现不可回收 `Anon` / `Shmem` / `SUnreclaim` 暴涨 |
| **压力停顿** | `/proc/pressure/memory` 与 cgroup `memory.pressure` | `some`/`full` 均值低，且窗口内 `total` 增量极小 | `full` 持续抬升或短窗 `total` 差分剧增（哪怕 `avg10` 已回落为 `0.00`） |
| **回收路径** | `/proc/vmstat` 两次差分 | 仅 `pgscan_kswapd` 后台温和增长，`pgscan_direct` 为 `0` | **`pgscan_direct` / `pgsteal_direct`** 增长：分配线程被迫同步停顿回收 |
| **抖动与整理** | `/proc/vmstat` + `vmstat 1`（`si`/`so`） | `workingset_refault_*`、`compact_stall` 与 `si`/`so` 稳定为 `0` | 活跃页刚回收又缺页重读（thrashing）或 THP 同步整理引发几十毫秒毛刺 |

读 `/proc/pressure/*` 时有两处极易踩坑的细节（衔接第 11 章 [PSI 压力停顿与单机指标暴露边界](../11_单机日志链、历史基线与指标采集/04_PSI压力停顿与单机指标暴露边界.md) ）：

- **`avg` 与 `total` 必须联读** ：`avg10`/`avg60`/`avg300` 单位是 `%` ，会摊平 1–2 秒的回收毛刺；`total` 单位是 **微秒（`µs`）** ，两次采样相减才能抓出真实发生过的短暂停顿。
- **主机级 `/proc/pressure/cpu` 的 `full` 行无定义** ：自 Linux 5.13 起，系统级 CPU PSI 的 `full` 行仅为格式兼容固定输出 `0` ，千万别把它当成“CPU 从未全员停顿”的证据；查单服务全员受限应读该服务 cgroup v2 目录下的 `cpu.pressure` 。

> [!tip] 辨别真内存泄漏 vs 正常缓存增长的三联判据
> 进程内存上涨先别急着喊泄漏：先看长周期同口径趋势是否单调不回落，再核对增长的是私有匿名页 **`RssAnon`** 还是可回收 **`RssFile`** ，最后对照连接数与 GC 周期。
> 跨进程汇总物理占用一律用 `smaps_rollup` 的 `Pss` 而非 `Rss`（详见 [Page Cache、匿名页与页面回收](../05_虚拟内存、页表与OOM/03_Page%20Cache、匿名页与页面回收.md) ）。

---

## 四、现场实证：在 `app-node-01` 上联动取证 CPU 与内存

下面这套只读联查脚本一次覆盖 `vmstat`、EEVDF 调度字段、cgroup CPU 节流、PSI 差分与 `/proc/vmstat` 回收计数，适合任何“疑似算力或内存抖动”的现场：

```bash
# 1. 连续 4 秒采集整机状态（忽略首行开机均值，关注 r、b、sy、st、si、so）
vmstat 1 4

# 2. 按线程采样目标服务（假设 api-server PID=2418）的 CPU 与自愿/非自愿切换
pidstat -u -w -t -p 2418 1 2

# 3. 读取 Linux 6.8+ EEVDF 调度视图与 cgroup v2 CPU 节流累计值
grep -E '^(se\.vruntime|se\.deadline|se\.slice|se\.vlag|nr_.*switches)' /proc/2418/sched
CG=$(awk -F: '{print $3}' /proc/2418/cgroup)
cat /sys/fs/cgroup"${CG}"/cpu.max
cat /sys/fs/cgroup"${CG}"/cpu.stat

# 4. 间隔 5 秒取两次 /proc/vmstat 与内存 PSI 差分，直击同步直接回收与抖动
grep -E '^(pgscan_kswapd|pgscan_direct|pgsteal_direct|workingset_refault|compact_stall)' /proc/vmstat
cat /proc/pressure/memory
sleep 5
grep -E '^(pgscan_kswapd|pgscan_direct|pgsteal_direct|workingset_refault|compact_stall)' /proc/vmstat
cat /proc/pressure/memory
```

典型异常证据判读示例（内存直接回收连带推高 `%sys` 与业务 P99 尖刺）：

```text
# vmstat 1（第 2-3 行）：无宿主机偷核，但 sy 偏高、si/so 抬头、b 列非零
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 3  2 412000 184200  18400 842100  640 1280  3200  4100 4210 9840 24 28 32 16  0
 4  3 418400 176800  18200 831400  920 1560  4100  5200 4680 11200 22 31 28 19  0

# 5 秒差分结果：同步直接回收与活跃页重缺页同步爆发，内存 PSI full 明显抬头
pgscan_direct       +48210   # 分配线程被迫同步扫页，直接阻塞业务请求
pgsteal_direct      +12940   # 同步回收落地，解释了为何 vmstat sy 冲到 31%
workingset_refault_file +6840 # 刚逐出的热点文件页立刻二次读盘，已陷入 thrashing
memory PSI full: avg10=14.20  total 增量=+780000 us（5 秒内全员停顿 780 ms）
```

把这四组数字合起来看，因果链瞬间闭合：根因并不是 CPU 算力不足，而是可用内存跌穿低水位触发同步直接回收（`pgscan_direct`）叠加活跃页抖动（`workingset_refault_file`），进而连带拉高了 `sy`、`si`/`so` 与磁盘读入 `bi` 。

> [!warning] 第一反应不要做什么
> - **不要把 `vmstat 1` 第一行读数发进故障群当作现场结论** ：首行速率与占比列是开机以来的历史均值，只看第 2 行起。
> - **不要一见 `si`/`so` 非零或 `MemFree` 低就执行 `drop_caches` 或盲目把 `vm.swappiness` 改 `0`** ：清缓存会诱发更凶的读盘风暴，而 `swappiness=0` 是回收权重而非禁用开关（详见第 05 章）。
> - **不要只看到 `%sys` 飙升就断定代码系统调用死循环** ：必须同时核对 `pgscan_direct`、`compact_stall` 与中断分布，排除内存回收和软中断把内核态推高。

---

> [!summary] 本篇骨架结论
> 1. 读 `vmstat 1` 跳过首行开机均值，用 `r`（对比可用核）、`b`（`D` 态）、`st`（虚拟化偷核）与 `si`/`so` 快速分流；用 `pidstat -u -w` 的 `cswch/s`（等）与 `nvcswch/s`（抢）定性线程状态。
> 2. Linux 6.8+ **EEVDF** 虽改善了轻度混跑公平性，但高运行队列深度下的多轮时间片排队与持锁抢占仍会非线性放大 P99；容器与 systemd 服务必须同步核查宿主侧 `cpu.stat` 节流占比。
> 3. 内存排障把 **空间（`MemAvailable`）** 与 **压力（PSI `avg` + `total` 差分、`pgscan_direct`、`workingset_refault`）** 分开核对，避免把高缓存误判成内存枯竭，也避免漏掉短窗口直接回收停顿。

理清计算与内存两条经典脉络后，剩下的半壁江山就在存储块设备与网络协议栈。现代 NVMe `blk-mq` 多队列架构下，为什么沿用二十年的 `iostat %util` 频繁给出相反结论？怎么在三十秒内靠计数器干净排除网络层？下一篇 [存储 I/O 与网络瓶颈的经典工具联查](04_存储IO与网络瓶颈的经典工具联查.md) 我们继续向下拆解。

> [!info]- 参考资料
> - **Linux 6.8 EEVDF 调度器官方文档** ：[Linux Kernel 6.8 — EEVDF Scheduler](https://docs.kernel.org/6.8/scheduler/sched-eevdf.html)
> - **Linux 6.8 PSI 压力停顿机制与 `total` 单位规范** ：[Linux Kernel 6.8 — PSI](https://docs.kernel.org/6.8/accounting/psi.html)
> - **Linux 6.8 内存水位线与页面回收概念** ：[Linux Kernel 6.8 — Memory Management Concepts](https://docs.kernel.org/6.8/admin-guide/mm/concepts.html)
> - **cgroup v2 CPU 与内存控制器统计口径** ：[Linux Kernel 6.8 — Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)
> - **`vmstat` 与 `pidstat` 官方手册** ：[vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html) · [pidstat(1)](https://man7.org/linux/man-pages/man1/pidstat.1.html)
> - **`/proc/stat`（`iowait`/`steal` 口径）** ：[proc_stat(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
