---
tags:
  - Linux
  - 网络协议栈
  - TCP
  - 排障
  - 综合检验
created: 2026-11-21
updated: 2026-11-21
---

# 协议栈与 TCP 连接异常的综合检验

本篇不依赖实机环境。下面给出 **3 套完整的脱敏生产现场证据包** ，串联起网卡收包计数、全连接队列溢出、BDP 窗口受限、`app_limited` 辨析、双网卡非对称路由与 `CLOSE_WAIT` 泄漏等全章核心判据。

建议先逐套独立阅读证据，在脑中明确写下你的根因判断、下一步只读验证命令以及 **「第一反应不要做什么」** ，再展开折叠块核对参考推理。

---

## 演练一：高并发建连偶发 1 秒 / 3 秒超时，服务端应用却零报错

### 现场背景与证据包

参考节点 `app-node-01`（8 vCPU / 32 GiB 内存，网卡 `eth0` `10.20.0.10/24`）承载核心订单网关 `api-server.service`（监听 `:8080`）。早高峰突发流量期间，上游调用方 `app-node-02`（`10.20.0.11`）每分钟约有几十次建连耗时精确卡在 `1.0 s` 或 `3.0 s`，甚至偶发建连超时。

值班同事查看 `api-server.service` 业务日志未见任何报错，顺手敲了 `ss -lntp` 见 `Recv-Q` 为 `0`，于是回复“服务端队列是空的，肯定是交换机丢包，先联系网络组查链路”。以下是事发窗口采集的完整现场证据：

**证据 1：服务端监听快照与内核建连参数（`app-node-01`）**

```text
# ss -lntp 'sport = :8080'
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       128     0.0.0.0:8080        0.0.0.0:*          users:(("api-server",pid=2418,fd=7))

# sysctl net.core.somaxconn net.ipv4.tcp_max_syn_backlog net.ipv4.tcp_syncookies net.ipv4.tcp_abort_on_overflow
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 1024
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_abort_on_overflow = 0
```

**证据 2：事发高峰 30 秒间隔的 `nstat -az` 协议栈计数差值（`app-node-01`）**

```text
TcpExtListenOverflows           +186
TcpExtListenDrops               +186
TcpExtTCPReqQFullDoCookies      +0
TcpExtTCPReqQFullDrop           +0
TcpExtSyncookiesSent            +0
TcpExtTCPRcvQDrop               +0
```

**证据 3：链路与收包软中断核查（同 30 秒窗口增量）**

```text
# ip -s link show eth0（30 秒增量）
RX errors: +0   RX dropped: +0   RX missed: +0

# /proc/net/softnet_stat（全部 8 核 30 秒增量）
dropped: +0     time_squeeze: +0

# 上游调用方 app-node-02 同期客户端统计：
TcpExtTCPSynRetrans             +214
```

### 请你作答

1. 这起“客户端偶发 `1 s` / `3 s` 建连超时、服务端零日志”的真正根因是什么？为什么链路层丢包与半连接队列问题都可以直接排除？
2. 为什么同事敲 `ss -lntp` 看到的 `Recv-Q` 是 `0`，却依然在持续溢出？为什么把 `net.core.somaxconn` 从 `4096` 再调大到 `65535` 毫无作用？
3. 给出正确的治本整改顺序、复测验证指标以及「第一反应不要做什么」。

> [!example]- 参考推理
> **1. 铁证指向全连接队列（Accept Queue）瞬时溢出，而非链路丢包或半连接队列**
> - 30 秒增量中 `TcpExtListenOverflows` 与 `TcpExtListenDrops` 同步跃升 `+186`，而 `TCPReqQFull*`、`SyncookiesSent`、`RX dropped/missed` 与 `softnet_stat` 全为 `0`，干净排除网卡丢包、软中断卡死与半连接队列溢出。
> - 默认 `tcp_abort_on_overflow = 0` 下，全连接队列满时内核静默丢弃第三次 `ACK`，客户端因建连未就绪触发 `SYN` / `SYN+ACK` 指数退避重试（`1 s → 2 s`，累计 `1 s` / `3 s` 尖刺），而连接从未被 `accept()` 交付应用，因此应用日志一片空白。
>
> **2. 为什么 `Recv-Q = 0` 且调大 `somaxconn` 无效**
> - `ss -lnt` 只是单次瞬时快照，微突发或进程短暂 GC 停顿导致的队列溢出往往在几十毫秒内发生又排空；判断偶发溢出必须以 `nstat` 累计差值为准。
> - 全连接队列上限为 $\min(\text{somaxconn}, \text{backlog})$ 。`somaxconn` 已高达 `4096`，但 `Send-Q` 卡在 `128`，证明短板在 **应用程序 `listen()` 传入的 `backlog = 128`** ，单调内核参数完全无法抬升上限。
>
> **3. 正确治理顺序与「第一反应不要做什么」**
> - **第一步（扩短板）** ：修改 `api-server.service` 监听配置或代码中的 `backlog`（如调至 `2048` 或 `4096`，与 `somaxconn` 对齐），滚动重启生效后用 `ss -lnt` 确认 `Send-Q` 真实抬升。
> - **第二步（查消费）** ：同步排查 `api-server` 在早高峰是否存在 GC Stop-The-World、主线程阻塞或单线程 `accept()` 过慢，防止扩完队列依然积压。
> - **复测验收** ：同等高峰流量下复采 30 秒 `nstat` 差值，确认 `ListenOverflows` / `ListenDrops` 归零且上游 `1 s` / `3 s` 建连尾延迟消失。
> - **第一反应不要做什么** ：不要用单次 `Recv-Q = 0` 否定队列溢出；不要只调 `somaxconn` 或 `tcp_max_syn_backlog` 而不看 `Send-Q`；不要盲目把 `tcp_abort_on_overflow` 改成 `1` 把抖动放大成即时 `RST` 报错。

---

## 演练二：跨地域长肥管道吞吐跑不满，该扩容带宽还是切 BBR？

### 现场背景与证据包

参考节点 `app-node-01` 经一条 `10 Gb/s` 跨地域专线（端到端 `RTT = 40 ms`）向异地机房传数据。备份任务 `Stream A`（`10.80.0.20:9000`）单流卡在 `~940 Mb/s`；同步流 `Stream B`（`10.80.0.21:9001`）仅 `~14 Mb/s`。

运维评审会上出现两种声音：A 方案提议把专线从 `10 Gb/s` 升级到 `25 Gb/s`；B 方案提议立刻把全机拥塞算法从 `cubic` 切到 `bbr`。请先审视现场证据再表态：

**证据 1：传输高峰期的 `ss -tinp` 两条流对照快照（`app-node-01`）**

```text
# Stream A（大文件备份流，持续满载写入）
ESTAB 0 4718592 10.20.0.10:51204 10.80.0.20:9000 users:(("backup-sync",pid=4102,fd=9))
	 cubic wscale:7,7 rto:242 rtt:40.1/0.3 mss:1448 pmtu:1500
	 cwnd:3260 segs_out:682140 send 942.0Mbps pacing_rate 1130.4Mbps
	 delivered:682138 rcv_space:14480 minrtt:40.0 snd_wnd:4718592

# Stream B（业务同步流，吞吐仅 14 Mb/s）
ESTAB 0 0 10.20.0.10:51208 10.80.0.21:9001 users:(("order-sync",pid=4188,fd=14))
	 cubic wscale:7,7 rto:243 rtt:40.4/0.4 mss:1448 pmtu:1500
	 cwnd:48 segs_out:18420 send 14.2Mbps pacing_rate 28.4Mbps
	 delivered:18420 app_limited minrtt:40.1 snd_wnd:4718592
```

**证据 2：双端内核缓冲配置、60 秒重传计数与 MTU 核验**

```text
# app-node-01（发送端）与对端（接收端）一致的 sysctl 配置：
net.ipv4.tcp_wmem = 4096	16384	6291456        # max = 6 MiB
net.ipv4.tcp_rmem = 4096	131072	6291456        # max = 6 MiB（扣除元开销后可用窗口约 4.5 MiB）
net.core.wmem_max = 212992
net.core.rmem_max = 212992
net.ipv4.tcp_window_scaling = 1

# 60 秒 nstat 增量与大包检测：
TcpOutSegs: +712000    TcpRetransSegs: +1    # 重传率约 0.00014%，几乎零丢包
# ping -M do -s 1472 -c 5 10.80.0.20 => 5 transmitted, 5 received, 0% packet loss
```

### 请你作答

1. 请定量计算这条 `10 Gb/s`、`RTT = 40 ms` 专线的带宽时延积（BDP），并用公式解释为什么 `Stream A` 在零丢包下依然死锁在 `~940 Mb/s`？
2. `Stream B` 吞吐只有 `14.2 Mb/s`，它和 `Stream A` 是同一个根因吗？依据是哪几个关键字段？
3. 评审会上的 **A 方案（扩带宽到 `25 Gb/s`）** 与 **B 方案（立刻切 BBR）** 分别能解决这两条流的问题吗？给出正确的分治动作。

> [!example]- 参考推理
> **1. `Stream A` 是典型的长肥管道（BDP）窗口受限**
> - 计算专线 BDP： $BDP = (10 \times 10^9\text{ bit/s} \div 8) \times 0.04\text{ s} = 50\text{ MB} \approx 47.7\text{ MiB}$ 。
> - `Stream A` 的 `Send-Q` 与对端通告窗口 `snd_wnd` 双双顶在约 `4.5 MiB`（`4718592 B`），且重传率仅 `0.00014%`、`ping -M do -s 1472` 全通，彻底排除丢包与 MTU 黑洞。
> - 按单流上限公式估算： $4.5\text{ MiB} \times 8 \div 0.04\text{ s} \approx 944\text{ Mb/s}$ ，与实测 `942 Mb/s` 严丝合缝，根因是双端 `tcp_wmem`/`tcp_rmem` 的 `max` 远小于 BDP。
>
> **2. `Stream B` 不是网络或窗口瓶颈，而是发送端应用自己没喂满**
> - `Stream B` 的 `ss -ti` 明确挂着 **`app_limited`** 标志，且发送队列 `Send-Q = 0`、对端通告窗口 `snd_wnd` 达 `4.5 MiB`（`4718592 B`）完全空余。
> - 这说明内核管道根本没吃饱，瓶颈在 `order-sync` 应用层本身（例如串行同步 RPC、每发一小块就等一次 40 ms 应用层回执，或本地磁盘读速慢）。
>
> **3. 两个提议均不对症，应精准分治**
> - **否决 A 方案（扩带宽）** ：当前 10 Gb/s 连 10% 都没用到，扩到 25 Gb/s 后窗口仍卡在 `4.5 MiB`，吞吐一比特都不会涨。
> - **暂缓 B 方案（切 BBR）** ：当前链路几乎零丢包且 `rtt ≈ minrtt` 无缓冲膨胀，限制 `Stream A` 的是 `tcp_rmem`/`tcp_wmem` 上限而非 CUBIC 丢包降速；限制 `Stream B` 的是 `app_limited`。换 BBR 无法突破 `snd_wnd` 封顶。
> - **正确动作（`Stream A`）** ：在 **发送端与接收端两端同步** 放宽 `tcp_wmem`/`tcp_rmem` 的 `max` 及 `core.wmem_max`/`rmem_max` 至 `64–128 MiB`（保持 `default` 精简），复测单流吞吐与 `snd_wnd` 抬升。
> - **正确动作（`Stream B`）** ：交由开发改造批量异步流水线发送或增加并发流，消除 `app_limited`。
> - **第一反应不要做什么** ：不要见“吞吐低”就申购更高带宽；不要在看到 `app_limited` 时盲调内核参数或切换全机拥塞算法；不要只改发送端 `tcp_wmem` 忘了改接收端 `tcp_rmem`。

---

## 演练三：双网卡回包黑洞与 `CLOSE_WAIT` 堆积并发排查

### 现场背景与证据包

参考节点 `app-node-01` 接入双网卡：管理口 `eth0`（`10.20.0.10/24`，默认网关 `10.20.0.1`）与新挂载的独立采集口 `eth1`（`10.30.0.10/24`，网关 `10.30.0.1`）。上线当天同时爆发两起异常：

- **异常一** ：跨网段拨测机 `10.50.0.8` 请求 `10.30.0.10:8080` 全部超时。值班同事把 `net.ipv4.conf.eth1.rp_filter` 改成了 `0`，结果依然毫无反应，并准备停掉 `eth0` 测试。
- **异常二** ：`order-worker.service`（PID `3142`）连向 `app-node-02`（`10.20.0.11:3306`）频报 `Too many open files`。同事准备把 `tcp_fin_timeout` 调成 `15` 并开 `tcp_tw_reuse = 1` 加速回收。

**证据 1：接口、路由、策略规则与 `rp_filter` 核查（`app-node-01`）**

```text
# ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.20.0.10/24
eth1             UP             10.30.0.10/24

# ip route show table main
default via 10.20.0.1 dev eth0 proto static
10.20.0.0/24 dev eth0 proto kernel scope link src 10.20.0.10
10.30.0.0/24 dev eth1 proto kernel scope link src 10.30.0.10

# ip rule show
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default

# ip route get 10.50.0.8 from 10.30.0.10
10.50.0.8 from 10.30.0.10 via 10.20.0.1 dev eth0 uid 0

# sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.eth1.rp_filter
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.eth1.rp_filter = 0

# 拨测期间 nstat 差值：
TcpExtIPReversePathFilter       +92
```

**证据 2：连接状态分布与进程句柄核查（`app-node-01`）**

```text
# ss -tan | awk 'NR>1{print $1}' | sort | uniq -c | sort -rn
   3840 CLOSE-WAIT
    412 TIME-WAIT
    126 ESTAB
      8 LISTEN

# ss -tanp state close-wait | head -4
Recv-Q Send-Q Local Address:Port  Peer Address:Port   Process
0      0      10.20.0.10:44812    10.20.0.11:3306     users:(("order-worker",pid=3142,fd=812))
0      0      10.20.0.10:44816    10.20.0.11:3306     users:(("order-worker",pid=3142,fd=813))
0      0      10.20.0.10:44820    10.20.0.11:3306     users:(("order-worker",pid=3142,fd=814))

# 进程 3142 文件描述符用量与软硬上限（每隔 1 分钟递增约 80 个）
# ls /proc/3142/fd | wc -l  => 4088
# grep 'Max open files' /proc/3142/limits  => Max open files  4096  4096  files
```

### 请你作答

1. 针对 **异常一** ：为什么已经把 `conf.eth1.rp_filter` 设成 `0`，`10.50.0.8` 发往 `eth1` 的包还是被丢进了黑洞（`TcpExtIPReversePathFilter +92`）？请写出不关闭严格安全校验、标本兼治的策略路由配置思路。
2. 针对 **异常二** ：同事提议调整 `tcp_fin_timeout = 15` 与 `tcp_tw_reuse = 1` 能不能压低那 `3840` 条 `CLOSE-WAIT`？为什么服务会报 `Too many open files`？
3. 针对这两起并发异常，列出正确的操作步骤与「第一反应不要做什么」。

> [!example]- 参考推理
> **1. 异常一是双网卡非对称路由撞上了 `rp_filter` 的 `max(all, iface)` 规则**
> - 证据显示 `ip rule show` 仅有默认三条规则，没有为 `eth1` 单独配策略路由。`10.50.0.8` 从 `eth1` 入站，但内核反查其回程路由（`ip route get 10.50.0.8`）指向了 `eth0`。
> - 生效校验模式取 $\max(\text{all},\ \text{eth1}) = \max(1, 0) = 1$ ，严格模式照旧生效，入站包在路由层被静默丢弃并推高 `TcpExtIPReversePathFilter`（开 `log_martians = 1` 可在 `dmesg` 见 `martian source`）。
> - **治本方案（策略路由）** ：为 `eth1` 建自定义路由表 `100`（配默认网关 `10.30.0.1` 与直连路由），加规则 `ip rule add from 10.30.0.10/32 table 100 pref 1000` 并持久化，再用 `ip route get` 验证出口变为 `eth1`。
>
> **2. 异常二是 `order-worker` 应用代码泄漏文件描述符，`tcp_fin_timeout` 与 `tcp_tw_reuse` 完全无效**
> - 堆积的是 `3840` 条 **`CLOSE-WAIT`** （`TIME-WAIT` 只有正常的 `412` 条）。`CLOSE-WAIT` 表示对端 `10.20.0.11:3306` 已经发来 `FIN` 主动断连（常见于数据库空闲超时断连），而本地进程 `order-worker`（PID `3142`）在收到关闭事件后未调用 `close()` 归还套接字。
> - `tcp_fin_timeout` 只管 `FIN_WAIT_2`，`tcp_tw_reuse` 只管 `TIME_WAIT` 出向复用， **没有任何内核参数能帮应用关闭 `CLOSE-WAIT`** 。每条未关闭的 `CLOSE-WAIT` 都死死占着 1 个 fd，导致进程打开句柄涨到 `4088` 逼近 `4096` 上限，最终触发 `Too many open files`。
>
> **3. 正确处置顺序与「第一反应不要做什么」**
> - **处置异常一** ：配置 `eth1` 策略路由表 `100` 与 `ip rule`，确认 `ip route get` 对称回包且 `TcpExtIPReversePathFilter` 停止增长；若确需临时兜底非对称路由，也应评估宽松模式 `2`（$\max(1, 2)=2$ ）而非盲设 `0`。
> - **处置异常二** ：留存 `ss -tanp state close-wait` 样本与进程线程栈/连接池指标交开发修复未 `close()` 缺陷（如校验数据库连接池空闲驱逐与异常分支释放逻辑）；必要时在取证完毕后按预案平滑重启止损，不可仅靠调大 `LimitNOFILE=` 掩盖单调泄漏。
> - **第一反应不要做什么** ：绝对不要为了测试回包直接 `down` 掉管理口 `eth0`（会踢断运维连接与主业务）；不要把 `CLOSE-WAIT` 当内核参数问题瞎调 `tcp_fin_timeout` / `tcp_tw_reuse`；不要未留证就直接重启抹掉句柄泄漏现场。

---

三套演练把本章的建连双队列、长肥管道 BDP 与 `app_limited` 辨析、策略路由及 `CLOSE_WAIT` 定位完整串联了一遍。下一章将视野延伸到主机防火墙（Netfilter / `nftables`）、`conntrack` 连接跟踪与跨层抓包丢包排障，详见 [第 08 章：防火墙、连接跟踪与网络排障](../08_防火墙、连接跟踪与网络排障/00_内容大纲.md)。

> [!info]- 参考资料
> - **全连接队列、缓冲与 `rp_filter` 内核参数规范** ：[IP Sysctl — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/ip-sysctl.html)
> - **协议栈溢出与地址丢包计数器定义** ：[SNMP counter — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/snmp_counter.html)
> - **路由、策略路由与套接字观测手册** ：[ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html) · [ip-rule(8)](https://man7.org/linux/man-pages/man8/ip-rule.8.html) · [ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html) · [nstat(8)](https://man7.org/linux/man-pages/man8/nstat.8.html)
