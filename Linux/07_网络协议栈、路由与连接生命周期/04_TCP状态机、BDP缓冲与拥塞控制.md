---
tags:
  - Linux
  - 网络协议栈
  - TCP
  - BDP
  - 拥塞控制
  - TIME_WAIT
  - CLOSE_WAIT
created: 2026-11-21
updated: 2026-11-21
---

# TCP 状态机、BDP 缓冲与拥塞控制

生产环境里，有两类最容易引发“病急乱投医”的网络工单。

第一类发生在连接关闭阶段：反向代理上出现两万条 `TIME_WAIT`，值班同事立刻提议调小 `tcp_fin_timeout`；另一台业务节点堆起四千条 `CLOSE_WAIT`，却没人去查应用代码。第二类发生在跨地域传输阶段：花大价钱拉了一条 `10 Gb/s` 跨城专线（往返时延 `40 ms`），链路零丢包，单条 TCP 流却死活卡在 `1 Gb/s` 左右，团队正准备花钱扩容带宽。

拆开 TCP 四次挥手状态机、带宽时延积（BDP）与拥塞控制直觉，这两个现场的误判都会迎刃而解。

---

## 一、四次挥手状态机：`TIME_WAIT` 与 `CLOSE_WAIT` 的本质分野

与三次握手不同，TCP 是全双工协议，两个方向的发送通道必须 **各自独立关闭** 。一端发出的 `FIN` 只代表“我不再发新数据”，不代表“我不能再收你的数据”，因此断开连接需要四次挥手。

```mermaid
sequenceDiagram
  accDescr: TCP 四次挥手状态流转时序图，明确区分主动关闭方经历 FIN_WAIT_1、FIN_WAIT_2 到 TIME_WAIT 等待 2MSL，以及被动关闭方进入 CLOSE_WAIT 等待本端应用 close() 再经 LAST_ACK 关闭的过程。
  participant A as 主动关闭方（先调用 close）
  participant P as 被动关闭方（后调用 close）
  A->>P: ① FIN（我发完了）
  Note over A: 进入 FIN_WAIT_1
  P-->>A: ② ACK（已收到关闭请求）
  Note over A: 进入 FIN_WAIT_2（受 tcp_fin_timeout 约束）
  Note over P: 进入 CLOSE_WAIT（等待本地应用调用 close）
  P->>A: ③ FIN（本地应用终于 close）
  Note over P: 进入 LAST_ACK
  A-->>P: ④ ACK（确认对方关闭）
  Note over A: 进入 TIME_WAIT（Linux 固定 60 秒）
  Note over P: 收到 ACK，进入 CLOSED
```
*图 07-04-01：TCP 四次挥手与状态归属——`TIME_WAIT` 属于主动关闭方的协议保护状态，`CLOSE_WAIT` 属于被动关闭方等待应用释放句柄的状态。*

排障时，只要看清哪个状态在堆积，责任归属立刻一分为二：

| 挥手状态 | 所在一方 | Linux 停留时长 | 能否靠内核参数消除 | 异常堆积的真实指向 |
| --- | --- | --- | --- | --- |
| **`FIN_WAIT_1`** | 主动关闭方 | 依赖重传超时 | 极少调整 | 本端发出的 `FIN` 没收到 `ACK`（对端宕机或链路丢包） |
| **`FIN_WAIT_2`** | 主动关闭方 | 受 `tcp_fin_timeout` 约束（常见 `60 s`） | 可调，仅管半关闭 | 对端收到 `FIN` 后迟迟不发回自己的 `FIN` |
| **`TIME_WAIT`** | 主动关闭方 | **内核常量写死 `60 s`** | **不能调短** | 短连接高频主动关闭；先查源端口是否逼近上限 |
| **`CLOSE_WAIT`** | 被动关闭方 | **无上限** （直到进程 `close()` 或退出） | **完全不能** | **100% 应用代码未关闭文件描述符** （连接池/异常分支泄漏） |
| **`LAST_ACK`** | 被动关闭方 | 秒级重传超时 | 无需干预 | 发出的 `FIN` 未收到最后的 `ACK` |

### 1. 为什么 `TIME_WAIT` 必须存在，以及 `tcp_tw_reuse` 的严格边界

`TIME_WAIT` 不是协议缺陷，而是 TCP 可靠性的两道安全阀：

1. **确保最后一个 `ACK` 靠谱送达** ：如果主动关闭方发出的第 ④ 个 `ACK` 在半路丢了，被动方会重传 `FIN`；主动方停留在 `TIME_WAIT` 就能优雅重回 `ACK`，而不是回一个刺眼的 `RST`。
2. **让迷途旧报文在网络中彻底消散** ：等待 `2MSL`（Linux 在 `include/net/tcp.h` 中将 `TCP_TIMEWAIT_LEN` 硬编码为 `60 s`），防止上一条连接的延迟数据包串扰复用同一四元组的新连接。

围绕 `TIME_WAIT` 存在三个流传最广的排障误区，必须一次清零：

- **误区一：“调小 `net.ipv4.tcp_fin_timeout` 能缩短 `TIME_WAIT`”** ：`tcp_fin_timeout` 只控制 **`FIN_WAIT_2`** 超时，与 `TIME_WAIT` 毫无关系。
- **误区二：“打开 `net.ipv4.tcp_tw_reuse` 能减少 `TIME_WAIT` 条数”** ：该项（`0` 关、`1` 全局、`2` 仅回环）仅允许 **本机主动发起的出向连接** 在启用 `tcp_timestamps` 时复用旧四元组，只救客户端源端口耗尽，对入向连接无效，也 **不会减少 `TIME_WAIT` 数量** 。
- **误区三：“打开 `tcp_tw_recycle` 加速回收”** ：该项在 NAT 环境下会引发随机丢包， **已在 Linux 4.12 移除** 。另需警惕 `tcp_max_tw_buckets` 触顶（`TcpExtTCPTimeWaitOverflow`）会直接跳过 `TIME_WAIT`，那是以破坏 2MSL 保护为代价的兜底而非调优。

### 2. `CLOSE_WAIT` 堆积：内核已交卷，请立刻查应用

连接停在 `CLOSE_WAIT` 的唯一含义是： **对端已经发来 `FIN` 且内核已回 `ACK`，现在就差本端应用程序自己调用 `close()` 归还文件描述符。**

内核没有任何 sysctl 能替应用调用 `close()`。一旦发现 `CLOSE_WAIT` 单调攀升，立刻用 `ss -tanp state close-wait` 锁死 PID 并核对 `/proc/<pid>/fd` 数量与 `limits` 上限，转去查代码异常分支遗漏、响应体未关或连接池死锁。

---

## 二、带宽时延积（BDP）与 TCP 缓冲定量推导

为什么零丢包的 `10 Gb/s` 跨地域专线，单条 TCP 连接往往只能跑出几百 Mb/s？答案藏在 TCP 的 **滑动窗口** 与 **带宽时延积（BDP，Bandwidth-Delay Product）** 里。

把网络链路想象成一根自来水管： **带宽** 是水管的截面积， **RTT（往返时延）** 是水从龙头流到对端再带回确认回执的时间。水管里同一时刻最多能装下多少“在途字节（In-Flight Bytes）”，正好等于两者的乘积：

$$
BDP = \text{Bandwidth} \times \text{RTT}
$$

与此同时，发送方在未收到 ACK 前最多允许发出的在途字节数受两个窗口的最小值限制——接收方通告的接收窗口 `rwnd`（流量控制，避免撑爆对端内存）与发送方自己估算的拥塞窗口 `cwnd`（拥塞控制，避免压垮网络链路）：

$$
\text{单流理论吞吐上限} \approx \frac{\min(\text{cwnd},\ \text{rwnd})}{\text{RTT}}
$$

带入真实的跨城专线数字算一笔账：链路带宽 `10 Gb/s`（换算为字节速率是 `1.25 GB/s`），端到端 `RTT = 40 ms`（`0.04 s`），跑满整条管道所需的在途数据量 BDP 为：

$$
BDP = \frac{10 \times 10^9\text{ bit/s}}{8\text{ bit/B}} \times 0.04\text{ s} = 50\text{ MB} \approx 47.7\text{ MiB}
$$

现在对照 Linux 常见默认 TCP 缓冲参数： **`net.ipv4.tcp_rmem`** 的第三项（单连接接收缓冲最大值）通常仅 `6 MiB`（`6291456 B`），而内核为了存放 `sk_buff` 元数据，还会按 `tcp_adv_win_scale` 扣留约四分之一，真正通告给对端的有效接收窗口仅约 `4.5 MiB`！把 `4.5 MiB` 代回吞吐公式：

$$
\text{默认缓冲下的单流吞吐上限} \approx \frac{4.5\text{ MiB} \times 8\text{ bit/B}}{0.04\text{ s}} \approx 944\text{ Mb/s} < 1\text{ Gb/s}
$$

哪怕链路一丝丢包都没有、应用全速灌数据，光靠默认 `6 MiB` 窗口，单条 TCP 流连万兆管道的 **十分之一** 都永远填不满——这正是经典的 **长肥管道（LFN，Long Fat Network）窗口受限** 。

### `tcp_rmem`、`tcp_wmem` 与动态自调谐

Linux 用三元组 `min default max` 管理 TCP 缓冲，并默认开启 **`net.ipv4.tcp_moderate_rcvbuf = 1`** 自动调谐：内核在 `min` 到 `max` 间按 RTT 弹性扩缩，配合 `tcp_window_scaling = 1`（`wscale`）突破原始 `64 KiB` 窗口上限。

在确认为高 BDP 场景调优时，须遵守两条底线：

- **放宽 `max`，慎动 `default`** ：把 `tcp_rmem` / `tcp_wmem` 的 `max` 以及 `net.core.rmem_max` / `wmem_max` 提升至 `1.5–2 × BDP`（例如上述 40 ms 万兆场景需到 `64–128 MiB`），同时保持 `default` 精简，以免海量空闲长连接白白吃干物理内存。
- **双端协同** ：发送端 `tcp_wmem` max 与接收端 `tcp_rmem` max 必须两端同时够大，单改一头会被另一头的短板锁死。

---

## 三、拥塞控制核心直觉：CUBIC 与 BBR 的取舍

窗口上限放宽后，决定发送方敢把油门踩多深的，就是 **拥塞控制算法** 。它经历慢启动（指数探测）、拥塞避免（线性爬坡）、拥塞响应与恢复四个阶段。Linux 6.8 上工程实战最核心的是 **CUBIC** 与 **BBR** 两条路线：

| 对比维度 | **CUBIC（Linux 默认）** | **BBR（瓶颈带宽与最小 RTT 模型）** |
| --- | --- | --- |
| **核心判据** | **基于丢包** ：把丢包视作链路已满，将 `cwnd` 乘以 `0.7` 回退后按三次函数爬升 | **基于模型** ：持续测量瓶颈交付速率（`BtlBw`）与最小传播时延（`RTprop`），精准控速 |
| **排队特征** | 倾向于把中间路由器缓冲区填满直到丢包，易引发 **缓冲膨胀（Bufferbloat）** 与延迟抖动 | 将在途数据量锚定在约 `2 × BDP` 附近，保持高吞吐的同时把排队延迟压到极低 |
| **最适场景** | 低丢包、低 RTT 的数据中心内网与局域网 | 存在轻微随机丢包（如 `0.1%–1%`）的跨城专线、公网接入与长肥管道 |
| **前提与代价** | 无需额外前置队列，生态最稳 | 强烈依赖 **`fq`（Fair Queue）** 队列提供精准 pacing（`tc` 队列详见第 08 章）；与 CUBIC 混跑同一瓶颈链路时可能存在抢占公平性争议 |

启用 BBR（`net.core.default_qdisc = fq` + `net.ipv4.tcp_congestion_control = bbr`）作用于 **全机新建连接** 。它绝不是“开了必加速的万灵药”：在零丢包的机房内网或受限于应用发送速率的场景下，切 BBR 几乎无收益，务必先用 `ss -ti` 确诊瓶颈再变更。

---

## 四、现场实证：用 `ss -ti` 一眼识破 `app_limited` 与四类瓶颈

不抓一个包，只需一条 **`ss -tinp`** 就能让内核把每条 TCP 连接的内部状态和盘托出。以下为 `app-node-01` 发起跨城传输时的两段典型输出：

```bash
# 查看发往目标端口 9000 的 TCP 连接内部窗口、RTT、重传与拥塞算法状态
ss -tinp 'dport = :9000'
```

```text
# 样本 A：窗口受限的满速流（无 app_limited、无重传，cwnd 被对端窗口锁顶）
ESTAB 0 4194304 10.20.0.10:49122 10.80.0.20:9000 users:(("sync-agent",pid=3105,fd=12))
	 cubic wscale:7,7 rto:244 rtt:40.2/0.4 ato:40 mss:1448 pmtu:1500 rcvmss:536 advmss:1448
	 cwnd:2896 bytes_sent:842109440 segs_out:581568 send 834.5Mbps
	 pacing_rate 1001.4Mbps delivered:581560 rcv_space:14480 minrtt:40.0 snd_wnd:4718592

# 样本 B：应用未喂满的流（醒目标记 app_limited！）
ESTAB 0 0 10.20.0.10:49130 10.80.0.21:9000 users:(("order-worker",pid=3142,fd=18))
	 cubic wscale:7,7 rto:242 rtt:40.3/0.5 mss:1448 pmtu:1500 cwnd:42
	 segs_out:12840 send 12.1Mbps pacing_rate 24.2Mbps delivered:12839
	 app_limited minrtt:40.1 snd_wnd:6291456
```

读懂这几行输出，四类“吞吐跑不满”的根因可以秒级分流：

| 瓶颈类别 | `ss -ti` 核心铁证 | 联动核对对象 | 正确治理方向 |
| --- | --- | --- | --- |
| **应用没喂满** | 出现 **`app_limited`** 且 `Send-Q` 多为 `0` | 应用吞吐、磁盘读速、单线程串行逻辑 | **别动网络参数** ，优化发送端应用并发与 I/O |
| **对端读太慢** | `snd_wnd` 极小甚至为 `0` | 对端 `ss -tan` 的 `Recv-Q` | 排查接收端应用消费阻塞 |
| **BDP / 窗口受限** | 无 `app_limited`、无 `retrans`，`minrtt` 大且 `cwnd × mss` 贴近 `snd_wnd` | `wscale`、双端 `tcp_rmem`/`tcp_wmem` max | 按 $1.5\text{–}2 \times BDP$ 放宽双端缓冲上限 |
| **链路丢包 / 拥塞** | `retrans`/`lost` 非零、`rtt` 显著高于 `minrtt` | `nstat` 重传率 `TcpRetransSegs / TcpOutSegs`、`ping -M do` | 先排 MTU 黑洞与链路错包，再评估切 BBR |

> [!tip] 看到 `app_limited` 就立刻停手别调内核
> `app_limited` 是内核亲口告诉你的诊断结论：“连接窗口和带宽都还空着，是应用程序自己没有往 Socket 里持续灌足够的数据。”这时无论把 `tcp_wmem` 扩到多大、把 CUBIC 换成 BBR，还是给专线升级十倍带宽，业务吞吐都不会提升一个百分点。

综合挥手状态机、BDP 窗口估算与 `ss -ti` 诊断，现场处置最容易踩空的三条动作红线务必提前记牢：

> [!warning] 第一反应不要做什么
> - **不要为了压低 `TIME_WAIT` 去改 `tcp_fin_timeout`，也不要照抄老教程去找早已移除的 `tcp_tw_recycle`** ：前者只管 `FIN_WAIT_2`，后者在 Linux 4.12+ 根本不存在。
> - **不要面对 `CLOSE_WAIT` 堆积去调任何 sysctl 或仅仅重启了事** ：重启只能掩盖几小时，必须抓出进程 PID、看 `/proc/<pid>/fd` 增长并修应用代码。
> - **不要没跑 `ss -ti` 就盲目申请扩容专线或全局切换 BBR** ：先分清是 `app_limited`、窗口 BDP 受限还是随机丢包，再对症下药。

至此，单机网络从网卡收包、二三层选路、建连双队列到传输拥塞与挥手释放的完整生命周期已全部贯通。下面凝练本篇核心结论，随后直接进入综合检验演练。

---

> [!summary] 本篇骨架结论
> 1. `TIME_WAIT` 是主动关闭方固定 `60 s` 的 `2MSL` 协议保护，与 `tcp_fin_timeout` 无关，`tcp_tw_reuse` 仅作用于带时间戳的出向建连；`CLOSE_WAIT` 则是被动关闭方应用未调用 `close()` 的句柄泄漏，内核参数无解。
> 2. 长肥管道单流吞吐受限于 $\min(\text{cwnd}, \text{rwnd}) / \text{RTT}$ ，须用 $BDP = \text{Bandwidth} \times \text{RTT}$ 定量核算双端 `tcp_rmem`/`tcp_wmem` 上限，并确认窗口缩放 `wscale` 生效。
> 3. CUBIC 基于丢包降速，适合干净内网；BBR 基于带宽与最小 RTT 建模，适合伴随随机丢包的长肥链路。调优前务必先用 `ss -ti` 排除 `app_limited` 与接收窗口卡死。

纸上推理走完一遍，真正检验功力的时刻是在脱离实机时，光凭监控与命令快照就能一步步剥离假象、锁死真凶。下一篇 [协议栈与 TCP 连接异常的综合检验](99_协议栈与TCP连接异常的综合检验.md) 用 3 套完整脱敏现场证据包，把全章知识串联落地。

> [!info]- 参考资料
> - **TCP 状态超时、缓冲与拥塞控制参数** ：[IP Sysctl — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/ip-sysctl.html)
> - **TCP 协议栈重传与溢出 SNMP 计数口径** ：[SNMP counter — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/snmp_counter.html)
> - **TCP 协议实现、状态机与套接字选项手册** ：[tcp(7) — Linux manual page](https://man7.org/linux/man-pages/man7/tcp.7.html)
> - **`ss -ti` 字段与协议统计工具手册** ：[ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html) · [nstat(8)](https://man7.org/linux/man-pages/man8/nstat.8.html) · [proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html)
