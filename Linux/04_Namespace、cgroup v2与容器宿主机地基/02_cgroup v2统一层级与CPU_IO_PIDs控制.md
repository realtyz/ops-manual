---
tags:
  - Linux
  - cgroup-v2
  - CPU节流
  - pids.max
  - io.max
  - 资源隔离
created: 2026-11-22
updated: 2026-11-22
---

# cgroup v2 统一层级与 CPU、I/O、PIDs 控制

**资源上限首先是收窄故障爆炸半径的可用性护栏，其次才是容量规划手段。** 在宿主机内核里，这道护栏由 **cgroup v2（Control Groups Version 2）** 统一记账并强制执行。

撞上不同性质的资源墙，现场症状截然不同：速率型限额会让平均 CPU 仅 `30%` 的服务每隔百毫秒甩出几十毫秒延迟毛刺；计数型限额则会在内存充裕、宿主机 `pid_max` 高达四百万时，直接用 `Resource temporarily unavailable` 拦下新线程创建。

---

## 一、三类资源性质与 cgroup v2 统一单树模型

内核可约束的资源按行为性质分为三类，撞顶后呈现三种完全不同的现场症状：

| 资源性质 | 典型控制器与代表文件 | 撞顶后的内核行为 | 现场首要症状 |
| --- | --- | --- | --- |
| **速率型** | `cpu`（`cpu.max`）、`io`（`io.max`） | 周期配额用尽即强制暂停调度或排队限速 | **变慢、尾延迟毛刺** （应用不报错） |
| **计数型** | `pids`（`pids.max`） | 新建任务请求立刻被内核拒绝返回 `EAGAIN` | **直接报错失败** （`fork` / 建线程失败） |
| **容量型** | `memory`（`memory.high` / `memory.max`） | 超软限同步回收降速，撞硬限触发组内 OOM | **回收抖动或 `SIGKILL`（退出码 `137`）** |

早期的 cgroup v1 允许 CPU、内存、I/O 各自挂载独立的目录树，同一进程可能分属几套互不关联的分支，导致“页缓存异步回写归不到原容器 I/O 账本上”等顽疾。自 **Ubuntu 24.04（Linux 6.8+）与现代发行版** 起，系统默认启用纯 **cgroup v2 统一层级** ，统一挂载于 `/sys/fs/cgroup` 。

### 统一层级树的两条核心规则

```mermaid
flowchart TD
  accDescr: cgroup v2 单一统一层级树与自顶向下控制器委派结构，展示根控制组通过 cgroup.subtree_control 逐级启用控制器，非叶子节点不直接挂载业务进程，进程归属在最底层叶子 cgroup 中。
  Root["/sys/fs/cgroup（根节点） · cgroup.subtree_control: +cpu +io +memory +pids"]
  Root --> Sys["system.slice（系统服务分支） · cgroup.subtree_control: +cpu +io +memory +pids"]
  Root --> Ctr["kubepods.slice / user.slice（容器/用户分支） · cgroup.subtree_control: +cpu +io +memory +pids"]
  Sys --> S1["api-server.service（叶子） · cgroup.procs: PID 2418"]
  Sys --> S2["order-worker.service（叶子） · cgroup.procs: PID 4192"]
  Ctr --> C1["container-a.scope（叶子） · cgroup.procs: PID 5820"]
```
*图 04-02-01：cgroup v2 统一单树模型——所有控制器共享同一棵目录树，进程只挂载在叶子节点，父节点配额构成所有子节点的共同上界。*

理解这棵树只需牢记两条核心规则：

1. **无内部进程规则（No Internal Processes）** ：除根节点外，只要一个目录通过 `cgroup.subtree_control` 向子节点启用了任意控制器，该目录自身就 **不能再直接放入进程** （往其 `cgroup.procs` 写 PID 会报 `EBUSY` ），进程必须落在最底层叶子组里。
2. **自顶向下逐级启用与委派** ：父目录的 `cgroup.controllers` 列出“可用控制器”，向 `cgroup.subtree_control` 写入 `+cpu +io +pids` 才会把对应接口下发给直接子目录；且 **父节点的硬上限自动覆盖整棵子树** ，子节点设得再大也冲不破父目录边界。

> [!tip] 为什么绝不要手工往 `cgroup.procs` 塞 PID
> 在 cgroup v2 下，每棵子树都有唯一“单一写入者”（宿主机默认由 systemd 统管，容器子树则通过 unit 的 `Delegate=yes` 委派给容器运行时）。绕过管理者直接 `echo <pid> > cgroup.procs` 会撕裂 systemd 的进程归属记录，导致服务停不干净、状态失真；临时跑受限任务应使用 `systemd-run --scope -p ...` 。

---

## 二、CPU 控制器：`cpu.max` 周期节流、`cpu.weight` 与毛刺真相

CPU 控制器最常让人掉坑的，是把 **“硬配额上限（`cpu.max`）”** 和 **“相对权重（`cpu.weight`）”** 混为一谈，或者拿“平均 CPU 利用率低”去否认 CPU 节流。

### 1. `cpu.max`：周期配额与“低均值高毛刺”公式

`cpu.max` 的格式为 `$MAX $PERIOD` （单位均为微秒 `µs` ，默认周期 `PERIOD` 为 `100000` 即 `100 ms` ，无限制时 `$MAX` 显示 `max` ）。例如写入 `200000 100000` ，含义是 **每 `100 ms` 窗口内，全组所有线程累计最多消耗 `200 ms` CPU 时间** （折合 2 核配额）。

关键陷阱就在 **“全组所有线程累加”** ：假设容器只配了 2 核配额（`200 ms / 100 ms`），但进程在 8 核宿主机上按宿主机核数开了 `8` 个工作线程。只要一波突发请求同时唤醒 8 条线程，它们跑满配额只需：

$$
t_{\text{exhaust}} = \frac{\text{MAX}}{N_{\text{threads}}} = \frac{200\text{ ms}}{8} = 25\text{ ms}
$$

这意味着 **前 `25 ms` 就花光了整个 `100 ms` 的额度** ！剩下整整 **`75 ms`** ，即使宿主机还有 6 颗核闲着，调度器也会把整个容器彻底冻结（Throttle），直等到下一个 `100 ms` 周期开始才放行。

如果这波请求每秒只来一次，监控里的 1 分钟平均 CPU 利用率甚至不到 `30%` ，用户却实打实挨了 `75 ms` 尾延迟尖刺！这就是为什么必须盯住 `cpu.stat` 的三个节流计数：

| `cpu.stat` 核心字段 | 它量度什么 | 异常判据与联动动作 |
| --- | --- | --- |
| `usage_usec` | 组内累计消耗 CPU 时间（`user_usec + system_usec`） | 取时间区间差值除以采样秒数，得到真实核数消耗 |
| `nr_periods` | 截至目前流逝的配额周期总数（仅配置 `cpu.max` 时递增） | 作为分母计算节流周期占比 $\frac{\Delta \text{nr\_throttled}}{\Delta \text{nr\_periods}}$ |
| `nr_throttled` | 组内因配额耗尽被强行冻结的周期次数 | 差值持续飙高（如占 `nr_periods` 超过 `10%–20%` ）即坐实严重限流 |
| `throttled_usec` | 跨所有被限流 per-CPU 队列累加的累计节流核时（微秒） | 与 P99 延迟尖刺对齐，勿直接除以 `nr_throttled` 当作单线程墙上冻结时长 |
| `nr_bursts` / `burst_usec` | 配合 `cpu.max.burst` 借用历史结余突发额度的次数与时长 | 面向偶发短突刺业务，可借未用完的余量平滑小毛刺 |

### 2. `cpu.weight` 与 `cpuset`：权重争抢与物理核圈定

- **`cpu.weight`** ：范围 **`1–10000`** （默认 `100` ），对应 `CPUWeight=` 。只在整机 CPU 饱和争抢时按比例生效，核有空闲时不限速也不制造周期毛刺。
- **`cpuset`** ：用 `cpuset.cpus` 与 `cpuset.mems` 圈定物理核心与 NUMA 节点，生效核集合读 `cpuset.cpus.effective` ——管的是 **“在哪些核上跑”** ，区别于 `cpu.max` 。

---

## 三、PIDs 与 I/O 控制器：任务数硬顶与写回限速前提

### 1. PIDs 控制器：揭开 `fork` 报 `EAGAIN` 的四层上限

`pids.max` 约束该控制组及其子树内 **所有进程与用户线程（task）的总数** （内核线程归属根 cgroup，不计入业务 `pids.max` ），是防御 fork 炸弹或线程泄漏拖垮整机的第一道闸门（对应 systemd 的 `TasksMax=` ）。

当应用创建进程或线程抛出 `Resource temporarily unavailable`（errno `EAGAIN` ）时，不要凭感觉乱调参数，内核里一共有 **四道独立上限** 都会给出同一个 `EAGAIN` ：

| 上限层级 | 核对接口 | 作用维度与关键特征 |
| --- | --- | --- |
| **1. cgroup `pids.max`** | `/sys/fs/cgroup/.../pids.max` 与 `pids.events` | 约束整个控制组（含 root 进程）；撞顶时 **`pids.events` 的 `max` 计数递增** |
| **2. `RLIMIT_NPROC`** | `/proc/<pid>/limits`（`Max processes`） | 按 **real UID** 计数； **UID 0（root）完全豁免** （见 [第 03 章](../03_进程、信号与调度/04_CPU调度、EEVDF直觉与进程资源边界.md) ） |
| **3. 整机 task 上限** | `sysctl kernel.threads-max` | 全机共享，由内核按物理内存规模动态推算 |
| **4. 全局 PID 编号池** | `sysctl kernel.pid_max` | 全机共享编号空间（现代 64 位发行版常高达 `4194304` ） |

排查容器 `fork` 失败时，由于大量容器进程以 UID `0` 运行，直接豁免 `RLIMIT_NPROC` ；若整机很空闲，十有八九撞的正是 **`pids.max`** 。

特别注意两个取证细节：一是内核在首次触发 `pids.max` 拒绝时通常只记少量日志甚至静默，真正可靠的铁证是读取 `pids.events` 中 `max` 字段的 **前后差值** ；二是所有 cgroup 事件文件均记录 **“该控制组创建以来的累计值”** ，服务重启重建目录即清零。

### 2. I/O 控制器：`io.max` 与缓冲写回的协同前提

`io.max` 按 **块设备主次设备号（`MAJOR:MINOR`，可通过 `lsblk -o NAME,MAJ:MIN` 查询）** 精准限制单组读写带宽（`rbps`/`wbps`，字节/秒）与 IOPS（`riops`/`wiops`），格式如下：

```text
259:0 rbps=104857600 wbps=52428800 riops=max wiops=2000
```

上述配置把设备 `259:0`（如 `nvme1n1` ）限制在读 `100 MiB/s` 、写 `50 MiB/s` 、写 IOPS `2000` 。此外，`io.weight`（`1–10000` ，默认 `100` ）按比例分权，`io.stat` 统计读写字节与次数。

但有一个极其关键的 **cgroup v2 专属工程前提** ：普通文件写入（非 `O_DIRECT` ）先落入 Page Cache，再由后台内核线程异步刷盘。

只有目标控制组路径上 **同时启用了 `memory` 与 `io` 两个控制器** ，内核才能经 **cgroup writeback** 把脏页回写准确记账并限速到原组；若只开 `io` 不开 `memory` ，`io.max` 仅能拦住直接 I/O，对缓冲写几乎失效。

### 3. Memory 控制器简述与跨章衔接

cgroup v2 通过四道水位（`memory.min` 硬保护、`memory.low` 软保护、`memory.high` 同步节流、`memory.max` 硬上限）与 `memory.swap.max` 管控内存边界。

关于内存构成、OOM 评分与 `OOMPolicy=stop` 陷阱，详见 [第 05 章主机 OOM 与 cgroup v2 内存治理](../05_虚拟内存、页表与OOM/05_主机OOM与cgroup%20v2内存治理.md) ；systemd 属性映射详见 [第 10 章服务资源约束与安全沙箱](../10_systemd、服务托管与定时任务/03_服务资源约束与安全沙箱.md) 。

---

## 四、现场实证：在宿主机核对配额、抓节流与验证 `pids.max`

在参考主机 `app-node-01`（Ubuntu 24.04，Linux 6.8+）上，用一组只读命令盘点目标容器或服务的 cgroup v2 实态：

```bash
# 1. 确认宿主机已运行在纯 cgroup v2 统一层级，并查看目标进程所属控制组路径（只读）
stat -fc %T /sys/fs/cgroup                     # 输出 cgroup2fs 即为纯 v2
cat /proc/2418/cgroup                          # 示例输出：0::/system.slice/api-server.service

# 2. 核对父目录启用了哪些控制器，以及本组的 CPU、PIDs 与 IO 限额（只读）
CG=/sys/fs/cgroup/system.slice/api-server.service
cat /sys/fs/cgroup/system.slice/cgroup.subtree_control
cat "${CG}/cpu.max" "${CG}/cpu.weight" "${CG}/pids.max" "${CG}/pids.current" "${CG}/pids.events"
cat "${CG}/io.max"
```

判断 CPU 节流是否正在发生，切忌只看单次静态值，必须采样 **前后两次差值** ：

```bash
# 间隔 10 秒读取两次 cpu.stat，计算本窗口的真实节流占比（只读）
cat "${CG}/cpu.stat"; sleep 10; cat "${CG}/cpu.stat"
```

典型 `cpu.stat` 10 秒差值判据示例（配额 `cpu.max = 200000 100000` ）：

```text
# 10 秒间隔前后增量（10 秒 = 100 个 100ms 周期）
Δusage_usec     = 6400000    # 10 秒耗 6.4 核秒 → 平均 0.64 核（占 2 核配额的 32%）
Δnr_periods     = 100        # 经过 100 个配额周期
Δnr_throttled   = 28         # 28 个突发周期耗 5.6 s + 其余 72 周期耗 0.8 s（节流率 28%）
Δthrottled_usec = 3920000    # 跨被限流 per-CPU 队列累加的 3.92 s 核时
```

留意 `Δthrottled_usec` 的真实含义：内核将每个被限流 per-CPU 队列的挂起时间 **累加** 进 `throttled_usec` ，多核并发节流时单周期累加值可远超 `100 ms` 。切勿直接除以 `Δnr_throttled` 当作单线程墙上冻结时长；单周期墙上冻结上限仍按上文 `cpu.max` 公式推算（本例 8 核为 `75 ms` ）。

若想在宿主机安全演练 `pids.max` 或 `io.max` 约束而不污染系统树，可直接借助 `systemd-run` 创建随用随毁的临时控制组：

```bash
# 临时起一个受限 scope：上限 10 个任务、0.5 核 CPU，退出即自动清理 cgroup 目录
sudo systemd-run --scope -p TasksMax=10 -p CPUQuota=50% -- /bin/bash
```

> [!warning] 第一反应不要做什么
> - **不要看到容器平均 CPU 只有 `20%–30%` 就排除 CPU 瓶颈** ：高并发多线程叠低 `cpu.max` 极易在周期前段耗尽额度触发严重节流，务必取 `cpu.stat` 中 `nr_throttled` 与 `throttled_usec` 的时间窗口差值。
> - **不要拿 `pids.events` 或 `cpu.stat` 的单次历史累计大数字直接定性当前故障** ：所有事件与统计文件均为建组以来累计值，必须看两次采样增量。
> - **不要在关闭 `memory` 控制器时指望 `io.max` 精准拦截普通文件缓冲写入** ，也不要绕开 systemd 手工往 `/sys/fs/cgroup/.../cgroup.procs` 塞业务 PID。

---

> [!summary] 本篇骨架结论
> 1. cgroup v2 以挂载于 `/sys/fs/cgroup` 的统一单树承接所有控制器，严格遵守“无内部进程”与父目录 `cgroup.subtree_control` 自顶向下委派规则；父上限天然兜底整棵子树。
> 2. 速率型上限（`cpu.max`、`io.max`）撞顶表现为 **节流与尾延迟毛刺** ，核验看 `cpu.stat` 增量与 `memory`+`io` 回写联动；计数型上限（`pids.max`）撞顶表现为 **`fork` 报 `EAGAIN`** ，核验看 `pids.current` 与 `pids.events` 增量。

视图边界与资源额度都已立稳，还剩容器宿主机地基的第三块拼图： **多个容器如何共享同一份只读系统文件，却又各自拥有互不干扰的可写根目录？** 下一篇 [OverlayFS 联合挂载的宿主机机制](03_OverlayFS联合挂载的宿主机机制.md) 将拆解底层目录层与写放大真相。

> [!info]- 参考资料
> - **cgroup v2 官方完整设计、单树规则与各控制器接口** ：[Linux Kernel 6.8 Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)
> - **Linux 控制组机制与版本演进总览** ：[cgroups(7) — Linux manual page](https://man7.org/linux/man-pages/man7/cgroups.7.html)
> - **进程所属 cgroup 视图文件说明** ：[proc_pid_cgroup(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc_pid_cgroup.5.html)
> - **systemd 资源控制属性映射与临时受限单元** ：[systemd.resource-control(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html) · [systemd-run(1)](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html)
> - **`fork` 返回 `EAGAIN` 的四类上限权威口径** ：[fork(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html)
