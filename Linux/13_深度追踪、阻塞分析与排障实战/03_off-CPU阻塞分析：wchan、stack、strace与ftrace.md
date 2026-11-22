---
tags:
  - Linux
  - off-CPU
  - wchan
  - strace
  - ftrace
  - 锁竞争
  - 阻塞分析
created: 2026-11-22
updated: 2026-11-22
---

# off-CPU 阻塞分析：wchan、stack、strace 与 ftrace

故障现场最容易让人怀疑人生的一幕，是监控和剖析器“集体沉默”：`app-node-01` 上的 `api-server.service` 吞吐暴跌一半、接口 P99 冲到 `820 ms` ，可登上机器一跑 `perf top` 和 on-CPU 火焰图，屏幕里全是稀稀拉拉的零星采样，整机 CPU 空闲率更是高达 `85%` 。

这不是 `perf` 坏了，而是 **你拿着专查“算得慢”的放大镜，去查一个“等得久”的故障** 。把一个请求拆成“在算”和“在等”两半，才能从盲区里把真凶揪出来。

---

## 一、为什么 on-CPU `perf` 抓不到锁等待与 I/O 阻塞

从业务感知的墙钟时间（Wall-Clock Time）看，任何一次请求的端到端耗时都严格由两个互斥部分拼成：

$$
T_{\text{wall}} = T_{\text{on-CPU}} + T_{\text{off-CPU}}
$$

- **`T_on-CPU`（在算）** ：线程正占着物理核心执行指令，属于 `perf record` 和 on-CPU 火焰图的覆盖区。
- **`T_off-CPU`（在等）** ：线程因为拿不到互斥锁、等待磁盘落盘、等待下游网络回包或等待定时器，主动或被动调用内核 `schedule()` 让出 CPU，转入 **`S`（可中断睡眠）** 或 **`D`（不可中断睡眠）** ，或者就绪却在运行队列里排队。

`perf record` 的采样中断只打在“此刻正在 CPU 上运行的任务”头上。一旦线程切下核进入睡眠，无论它在锁上枯等 `500 ms` 还是 `5 s` ，on-CPU 采样器收到的样本数都是 **零** 。

```mermaid
flowchart TD
  accDescr: 进程 on-CPU 与 off-CPU 分流及四把阻塞工具切入路径：先用 pidstat -w 确认高自愿切换与低 CPU，再依次使用零开销 wchan 多次切片、特权 stack 读完整内核栈、限时短采 strace 看系统调用分布，以及 ftrace 静态 tracepoint 与 perf sched 追踪调度与块层事件。
  A["业务慢但 perf top 安静"] --> B["1. pidstat -w -t 核对自愿切换 cswch/s"]
  B --> C["2. /proc/pid/task/*/wchan 多次采样切片"]
  C --> D{"是否需要完整内核路径或时长 ?"}
  D -- "看阻塞调用链 (需特权)" --> E["3. 读 /proc/pid/task/*/stack"]
  D -- "查系统调用占比与错误" --> F["4. 限时短采 strace -c -f -T (严控并发)"]
  D -- "低开销追踪内核调度与 IO" --> G["5. ftrace 静态 tracepoint / perf sched"]
```
*图 13-03-01：off-CPU 阻塞分层定位路径——先用自愿切换与 `wchan` 零成本定性“等什么”，再按权限与并发边界升级到 `stack`、`strace` 或 `ftrace` 。*

---

## 二、零侵入首诊：`pidstat -w`、`/proc/<pid>/wchan` 与 `stack`

面对“CPU 空闲却卡死”的目标服务，永远不要上来就挂拦截工具。先用三件近乎零开销的只读接口，三十秒把阻塞大类锁死：

### 1. 用 `pidstat -w -t` 坐实“主动让核”

先回接第 12 章的线程视角：对目标 PID 执行 `pidstat -h -u -w -t -p <pid> 1 3` 。如果大量工作线程同时呈现 **低 `%CPU` + 极高自愿上下文切换（`cswch/s`）+ 极低非自愿切换（`nvcswch/s`）** ，说明它们根本不是在抢核，而是在高频主动让出 CPU 等待某样外部条件或锁。

### 2. 用 `/proc/<pid>/wchan` 多次切片看阻塞函数

**`wchan`（Wait Channel）** 是内核暴露在 `/proc/<pid>/wchan` 与线程目录 `/proc/<pid>/task/<tid>/wchan` 里的只读文件，直接给出睡眠线程此刻停在 **哪一个内核等待函数** 里（`ps` 的 `WCHAN` 列读的也是它）。

下面五类高频 `wchan` 签名足以覆盖生产九成阻塞现场：

| `wchan` 内核等待函数 | 常见进程态 | 真实阻塞语义 | 下一步最该联动的线索 |
| --- | --- | --- | --- |
| **`futex_wait_queue`** / `futex_wait` | `S` | 线程在争抢用户态互斥锁、读写锁或条件变量 | 查应用线程栈定位锁名；查持锁线程是否同时卡在 I/O 上 |
| **`ep_poll`** / `do_epoll_wait` / `sk_wait_data` | `S` | 事件循环空闲，或正在同步等下游 RPC / 数据库回包 | 结合当前在途请求数与 `ss -ti` 区分“真闲”还是“等下游” |
| **`jbd2_log_wait_commit`** / `blk_mq_get_tag` / `balance_dirty_pages` | **`D`** | 陷入 ext4 日志刷盘、块层队列满或脏页硬限速 | 查 `iostat -xzy`、`pidstat -d` 与 `/proc/meminfo` `Dirty` |
| **`pipe_read`** / `unix_stream_read_generic` | `S` | 卡在本地管道或 Unix 域套接字对端未供数 | 查 `ls -l /proc/<pid>/fd` 找到对应管道/套接字另一端进程 |
| **`hrtimer_nanosleep`** | `S` | 显式定时休眠、退避重试或速率限制睡眠 | 核对应用重试退避策略与日志错误率 |

使用 `wchan` 必须牢记两条边界： **单次读取只是瞬间快照** ，必须隔半秒连采 5–10 轮看聚合分布，才能区分偶发睡眠与持续拥塞；此外 **用户态自旋锁与语言级 GC 停顿不在内核睡眠** ，不会出现在 `wchan` 里。

### 3. 用 `/proc/<pid>/stack` 补全完整内核调用链

`wchan` 只给出最内层那一个函数名，有时不够说明来龙去脉——比如看到 `io_schedule` ，你并不知道它是缺页读盘触发的，还是业务主动调 `fsync` 触发的。

此时读取 **`/proc/<pid>/task/<tid>/stack`** ，可直接拿到该线程当前的 **完整内核调用栈** ：

```text
# cat /proc/2418/task/2425/stack
[<0>] jbd2_log_wait_commit+0xb4/0x140       # 最内层：卡在等待 ext4 日志事务落盘
[<0>] ext4_sync_file+0x28e/0x3a0            # 中间层：ext4 同步刷盘路径
[<0>] __x64_sys_fdatasync+0x4a/0x80         # 源头系统调用：业务主动发起了 fdatasync()！
[<0>] do_syscall_64+0x87/0x180
[<0>] entry_SYSCALL_64_after_hwframe+0x78/0x80
```

一眼就能看穿：`wchan` 只能告诉你停在 `jbd2_log_wait_commit` ，而 `stack` 直接把“业务发起了 `fdatasync()` 同步刷盘”的因果链完整端到面前。

> [!note] `/proc/<pid>/stack` 的访问权限与时长盲区
> 内核对 `/proc/<pid>/stack` 施加了 `0400` 属主权限与 **`PTRACE_MODE_ATTACH_FSCREDS`** 检查（同时受 `yama.ptrace_scope` 约束），普通运维账号跨服务读取会报 `Permission denied` ，通常需 `root` 或 `CAP_SYS_PTRACE` 。另外 `wchan` 与 `stack` 均只给“此刻停在哪”， **无法直接量化累计阻塞时长** 。

---

## 三、`strace` 限时短采与生产风险控制

**`strace`** 是基于 `ptrace(2)` 的经典系统调用追踪器，站在用户态与内核态的交界线上，能原样记录每个系统调用的名称、参数、返回值、错误码与墙钟耗时。

我们在第 01 篇已经量化了它的代价公式 $T_{\text{overhead}} = N_{\text{syscall}} \times t_{\text{intercept}}$ 。因此在生产环境中， **`strace` 绝不是默认首诊工具** ，仅在两类场景下出场：

- 经典观测发现 **`%sys / (%usr + %sys)` 异常偏高** ，或怀疑代码在高频报错死循环（如疯狂返回 `EAGAIN`、`ENOENT`、`EMFILE`）；
- 目标是低中并发进程、已被隔离的单个工作线程或摘流后的灰度实例，需要快速看清系统调用的耗时排行。

一旦决定在生产机敲下 `strace` ，必须同时套紧 **四把安全锁** ：

1. **强制限时（`timeout`）** ：一律套上 `timeout 5` 或 `timeout 10` ，绝不依赖人工按 `Ctrl+C` 停止。
2. **先统计汇总（`-c`），再查明细（`-T`）** ：先用 `-c -f -p <pid>` 统计各类系统调用的耗时占比、次数与错误数（减少屏幕刷屏开销）；只有锁定某一个低频慢调用后，才用 `-T`（显示单次耗时）与 `-tt`（微秒时间戳）抽看几条样本。
3. **必须过滤调用族（`-e trace=`）** ：例如仅盯 `-e trace=futex,fsync,fdatasync,openat` 或 `-e trace=network` ，避免无关高频调用污染视线。
4. **单点挂载，严禁挂高 QPS 网关主进程** ：高频多线程服务上，`strace -c` 依然要逐次触发 `ptrace` 双停顿；现代 `strace` 在部分场景支持 `--seccomp-bpf` 过滤非目标调用以减轻扰动，但高并发主链路依然应优先让位给 `ftrace` 或现成 eBPF 工具。

下面是一份 `timeout 5 strace -c -f -p 2418` 的典型异常画像，一眼锁定阻塞占比：

```text
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 78.42    3.842100        4120       932       118 futex           # 近八成系统调用时间都在等锁！
 16.15    0.791350       21982        36           fdatasync       # 仅 36 次刷盘，单次竟耗时 22 ms！
  3.80    0.186200         310       600           epoll_wait
  1.63    0.079800          14      5700           read
------ ----------- ----------- --------- --------- ----------------
100.00    4.899450                  7268       118 total
```

这份表的含金量极高：`fdatasync` 只有区区 `36` 次，却次次耗时 `22 ms` ；而 `futex` 占了 `78.42%` 的耗时——线索直接指向“有线程抱着互斥锁去调用 `fdatasync` 刷盘，把其他等锁线程集体卡死”。

---

## 四、`ftrace` 静态 Tracepoint 与 `perf sched` 调度观测

当目标进程 QPS 很高、不敢碰 `strace` ，又需要比 `wchan` 更连续的内核事件轨迹时，Linux 内核原生的 **`ftrace`（Function Tracer）** 是安全得多的底座。

**`ftrace`** 内置在内核中，经挂载于 **`/sys/kernel/tracing`** 的 `tracefs` 交互（Linux 6.8+ 应首选该路径而非旧 `/sys/kernel/debug/tracing` ）。

它直接把事件写入 **每核无锁环形缓冲（Per-CPU Ring Buffer）** ，无需像 `strace` 那样每次系统调用都暂停业务线程并唤醒用户态追踪器，因此安全得多。

在生产环境操作 `ftrace` ，必须严守一条红线—— **首选静态 `tracepoint`，慎开动态 `function` / `function_graph`** ：

| `ftrace` 观测模式 | 控制入口 | 生产开销与稳定性 | 一线实用建议 |
| --- | --- | --- | --- |
| **静态 Tracepoint** | `/sys/kernel/tracing/events/<子系统>/<事件>/enable` | **极低开销、ABI 稳定** | 生产首选：如 `sched:sched_switch`、`block:block_rq_complete`、`syscalls:sys_enter_fdatasync` |
| **动态函数追踪** | `current_tracer` 设为 `function` / `function_graph` | 若不设 `set_ftrace_filter` 与 `set_ftrace_pid` ， **瞬间拖垮整机** | 仅在窄化单一目标函数与单 PID 时短时启用 |

此外，如果你只想直接量化 **线程就绪后在运行队列干等了多久（调度延迟）** ，无需手写 `tracefs` 文件，内核自带的 **`perf sched`** 已经把 `sched` 类 tracepoint 封装好了：`perf sched record -- sleep 3` 配合 `perf sched latency` 就能直接打印出每个任务的运行次数、平均等待与最大调度延迟。

> [!tip] 用完 `ftrace` 必须做“三清零复位”
> `tracefs` 开关是 **全机持久内核状态** ——即使按 `Ctrl+C` 退出终端，忘了关开关，内核仍会在后台持续写入追踪事件！
> 采完务必执行三清零：`tracing_on` 写 `0` 、已开事件 `enable` 写 `0` 、 **`set_event_pid`** （动态函数追踪为 `set_ftrace_pid`）与 `current_tracer` 复位为空和 `nop` （日常可用 `trace-cmd` 自动清理）。

---

## 五、现场实证：安全串联四把工具锁定 `api-server` 阻塞链

在 `app-node-01` 上面对 `perf top` 安静但 P99 飙升的 `api-server`（PID `2418`），按由轻到重的纪律执行以下取证流程：

```bash
# 1. 零开销确认高自愿切换与低 CPU（-h 单行合表，判断是否陷入阻塞等待）
pidstat -h -u -w -t -p 2418 1 3

# 2. 零侵入连采 10 轮所有线程的 wchan 分布（拒绝单次快照误判）
for i in $(seq 1 10); do
  awk '{print FILENAME, $0}' /proc/2418/task/*/wchan 2>/dev/null
  sleep 0.3
done | awk '{c[$2]++} END {for (k in c) printf "%4d  %s\n", c[k], k}' | sort -rn

# 3. 拿到 root 审批后，抽取卡在 D 态或核心锁上的线程读取完整内核栈
sudo cat /proc/2418/task/2425/stack

# 4. 仅在并发可控或单实例隔离时，限时 5 秒汇总系统调用耗时分布
sudo timeout 5 strace -c -f -e trace=futex,fsync,fdatasync,write,epoll_wait -p 2418

# 5. 高并发下用 ftrace 静态 tracepoint 短采 3 秒刷盘事件，随后立即三清零复位
# 注意：事件过滤文件为 set_event_pid（非函数追踪用的 set_ftrace_pid）；
# 多线程进程须写入各线程 TID（若需追踪新建子线程，另开启 options/event-fork）
T=/sys/kernel/tracing
sudo sh -c "echo 0 > $T/tracing_on; echo > $T/trace; echo > $T/set_event_pid"
for tid in /proc/2418/task/*; do echo "${tid##*/}" | sudo tee -a "$T/set_event_pid" >/dev/null; done
sudo sh -c "echo 1 > $T/events/syscalls/sys_enter_fdatasync/enable; echo 1 > $T/tracing_on"
sudo timeout 3 cat "$T/trace_pipe" | head -n 20
sudo sh -c "echo 0 > $T/tracing_on; echo 0 > $T/events/syscalls/sys_enter_fdatasync/enable; echo > $T/set_event_pid"
```

对照前 3 步与第 5 步，整条阻塞因果链已水落石出。唯一缺口在于：`wchan`/`stack` 不算耗时，`ftrace` 高频原始日志搬回用户态统计偏重——这正是 eBPF 的登场时机。

> [!warning] 第一反应不要做什么
> - **不要见 `perf top` 安静就断定主机无异常** ：它只看“在算”，对锁等待与 I/O 阻塞完全失明。
> - **不要凭单次 `wchan` 读数下结论** ：单次切片极易撞上正常空闲的 `ep_poll` ，须连采多轮看分布。
> - **不要无过滤开 `function_graph` 或忘关 `tracing_on`** ：前者瞬间拖垮主机，后者留下永久后台损耗。

---

> [!summary] 本篇骨架结论
> 1. 墙钟耗时分 **on-CPU（在算）** 与 **off-CPU（在等）** ；`perf record` 只采核上运行任务，等锁与 I/O 阻塞须切入 off-CPU 工具链。
> 2. 阻塞定位逐级加码：先 `pidstat -w`（高 `cswch/s`）与多轮 `wchan` 切片，特权下查 `stack` 还原调用链；低并发再限时 `strace -c -e` ；高并发优先 `ftrace` 静态 tracepoint 并清零复位。

想在高并发下免去 `strace` 停顿与海量日志搬运，直接拿到 off-CPU 微秒耗时、I/O 直方图与 TCP 丢包点？见下一篇 [eBPF 观测体系入口与生产止损闭环](04_eBPF观测体系入口与生产止损闭环.md) 。

> [!info]- 参考资料
> - **off-CPU 阻塞分析权威专题** ：[Brendan Gregg — Off-CPU Analysis](https://www.brendangregg.com/offcpuanalysis.html)
> - **`wchan` 与内核栈 `/proc` 手册** ：[proc_pid_wchan(5)](https://man7.org/linux/man-pages/man5/proc_pid_wchan.5.html) · [proc_pid_stack(5)](https://man7.org/linux/man-pages/man5/proc_pid_stack.5.html) · [proc_pid_status(5)](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html)
> - **`strace` 与 `perf sched` 官方手册** ：[strace(1)](https://man7.org/linux/man-pages/man1/strace.1.html) · [perf-sched(1)](https://man7.org/linux/man-pages/man1/perf-sched.1.html)
> - **Linux 6.8 `ftrace` 与静态 Tracepoint 官方文档** ：[Linux Kernel 6.8 — ftrace](https://docs.kernel.org/6.8/trace/ftrace.html) · [Linux Kernel 6.8 — Event Tracing](https://docs.kernel.org/6.8/trace/events.html)
