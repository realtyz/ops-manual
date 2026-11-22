---
tags:
  - Linux
  - 网络协议栈
  - Socket
  - TCP
  - 建连队列
  - 端口复用
created: 2026-11-21
updated: 2026-11-21
---

# 套接字、端口复用与 TCP 建连队列

大促峰值刚起，调用方就陆续报出偶发 `1 s` 甚至 `3 s` 的建连超时。值班工程师火速登录服务端查看应用日志，结果报错为零、CPU 只有 `25%`，顺手敲了一眼 `ss -lnt` 发现 `Recv-Q` 是 `0`，便拍板回复“请求压根没到本机”。

另一边，负责出向调用的网关节点频繁抛出 `Cannot assign requested address`，有人纳闷“单机明明有 65535 个端口，怎么才每秒几百个短连接就用光了？”这两个经典事故背后，站着同一套传输层账本： **四元组、端口复用与三次握手双队列。**

---

## 一、四元组唯一性、临时端口与两种 Socket

IP 层只管把数据包送到目标主机；至于这个包归哪个进程、哪条会话，全由传输层的 **套接字（Socket）** 与 **四元组** 决定。

一条 TCP 连接由 **四元组（源 IP、源端口、目的 IP、目的端口）** 唯一标识（加上协议号称为五元组）。由此直接推导出两条一线铁律：

- **服务端监听端口不是瓶颈** ：单个监听端口（如 `:8080`）可以同时承载几十万条并发连接，因为只要客户端 IP 或客户端源端口不同，四元组就互不冲突。
- **“端口耗尽”几乎总是客户端源端口耗尽** ：当本机主动向同一个目标 `IP:Port` 频繁建连并主动关闭时，每条连接都要独占一个本机临时端口，且关闭后还会在 `TIME_WAIT` 里滞留 `60 s`。

### 1. 临时端口范围：`ip_local_port_range` 与 QPS 容量估算

不要凭 IANA 教材里的 `49152–65535` 估算 Linux 容量——Linux 实际使用的出向临时端口区间由内核参数 **`net.ipv4.ip_local_port_range`** 控制（常见默认 `32768 60999`，共 `28232` 个端口），还可经 `ip_local_reserved_ports` 排除固定业务端口：

| 端口区间 | 归属与用途 | 运维要点 |
| --- | --- | --- |
| `0 – 1023` | 知名系统端口（`22`、`80`、`443`） | 非 root 进程绑定需具备 `CAP_NET_BIND_SERVICE` 能力 |
| `1024 – 49151` | 注册应用端口 | 业务常驻端口若落入临时端口段，应写入 `ip_local_reserved_ports` |
| `32768 – 60999` | Linux 常见默认 `ip_local_port_range` | 决定本机主动 `connect()` 可用的源端口池，必须现场读取 |

假设客户端对同一上游 `IP:Port` 每次请求都新建短连接并主动断开，单个源 IP 能支撑的可持续建连速率可以直接估算：

$$
\text{单目标可持续短连接 QPS 上限} \approx \frac{\text{可用临时端口数}}{60\text{ s}} = \frac{28232}{60\text{ s}} \approx 470\text{ QPS}
$$

超过这个速率，内核就会在 `connect()` 时直接返回 `EADDRNOTAVAIL`（`Cannot assign requested address`）。真正治本的手段是开启客户端 **长连接或连接池** ，而不是一上来就把临时端口段盲扩到低位区间。

### 2. 监听 Socket 与已连接 Socket：`ss(8)` 最致命的列语义坑

内核把 Socket 分成截然不同的两种身份，而 `ss(8)` 输出中同名的 `Recv-Q` 与 `Send-Q` 两列在它们身上含义 **完全相反** ：

| `ss(8)` 列名 | 监听 Socket（`State = LISTEN`） | 已连接 Socket（`State = ESTAB` 等） |
| --- | --- | --- |
| **`Recv-Q`** | 当前已完成三次握手、 **等待应用 `accept()` 的连接个数** | 接收缓冲区中 **尚未被应用 `recv()` 读走的字节数** |
| **`Send-Q`** | 全连接队列 **容量上限** （即 `min(somaxconn, backlog)`） | 发送缓冲区中 **已写入但尚未收到对端 ACK 的字节数** |

看到 `LISTEN` 行的 `Recv-Q` 持续逼近甚至超过 `Send-Q`，说明应用 `accept()` 消费不及正在丢建连；看到 `ESTAB` 行的 `Recv-Q` 居高不下，则说明业务线程读数据太慢。二者绝不能混读。

---

## 二、端口复用：`SO_REUSEADDR` 与 `SO_REUSEPORT` 的真实边界

开发与运维排障时常把两个名字相似的 Socket 选项混为一谈，实际上它们解决的是两类完全不同的问题：

| 维度 | `SO_REUSEADDR` | `SO_REUSEPORT`（Linux 3.9+） |
| --- | --- | --- |
| **核心目的** | 允许重启服务时快速重绑处于 `TIME_WAIT` 的原地址端口 | 允许多个进程/线程同时监听完全相同的 `IP:Port` 实现内核级负载均衡 |
| **队列模型** | 单一监听 Socket 与单一 Accept 队列 | 每个监听 Socket 拥有 **独立** 的接收与 Accept 队列，消除单锁竞争 |
| **安全约束** | 禁止两个常规监听 Socket 同时绑定完全相同的 `IP:Port` | 所有绑定同一 `IP:Port` 的进程必须具有相同有效 UID（EUID），防劫持 |
| **典型场景** | 几乎所有服务端程序标配（防重启报 `EADDRINUSE`） | 高并发多进程代理（如 Nginx `reuseport`）、高性能 DNS / 网关 |

使用 **`SO_REUSEPORT`** 时有一条容易忽略的运维边界：由于内核按四元组哈希把新连接静态分散到各个 Worker 各自的 Accept 队列里，在平滑重启或缩容关闭某个 Worker 的监听 Socket 时， **已经落进该 Worker 队列但尚未被 `accept()` 的连接会被直接重置** 。生产环境做无损重载，必须依赖优雅摘流或支持连接迁移的高级机制，不可粗暴杀进程。

---

## 三、TCP 三次握手与半连接 / 全连接双队列交接

很多工程师误以为“三次握手是应用进程做的”，实则 **整个三次握手与重传完全由 Linux 内核协议栈代劳** 。应用进程只负责启动时调用一次 `listen(fd, backlog)`，随后在循环里不断调用 `accept()` 把成品连接领走。

内核在监听 Socket 上为握手阶段维护了前后串联的两条队列： **半连接队列（SYN Queue）** 与 **全连接队列（Accept Queue）** 。

![TCP 三次握手、半连接队列与全连接队列交接及溢出丢包判据图](images/fig-07-03-01-tcp-handshake-queues.png)
*图 07-03-01：TCP 三次握手、双队列交接与溢出判据——SYN 进入半连接队列，收到第三次 ACK 后升级迁入全连接队列待应用 accept()，两级队列溢出分别留下截然不同的 nstat 计数。*

### 1. 半连接队列（SYN Queue）与 SYN Cookie

服务端收到客户端发来的 `SYN` 后，内核创建轻量级请求套接字（`request_sock`）放入半连接队列，状态记为 `SYN_RECV` 并回发 `SYN + ACK`。

老资料常说半连接队列上限只由 **`net.ipv4.tcp_max_syn_backlog`** 决定，这在现代内核中已不准确。Linux 6.x 下半连接队列容量主要由应用 `listen()` 传入的 `backlog`（受 `somaxconn` 截断）推导，单调前者而不改 `backlog` 往往无效。

当遭遇突发建连或 SYN 洪水打满半连接队列时，决定命运的开关是 **`net.ipv4.tcp_syncookies`** （现代发行版默认开启 `1`）：

- **`tcp_syncookies = 1`** ：队列满时内核不再占用队列槽位，而是把连接元数据加密编码进 `SYN + ACK` 的初始序列号（ISN）里发回；等合法客户端回传第三次 `ACK` 时再验签还原连接，直接跳过半连接队列交入全连接队列。其代价仅是无时间戳支持时可能丢失部分 TCP 扩展选项，远小于直接丢包的损失。
- **`tcp_syncookies = 0`** ：半连接队列一旦写满，后续 `SYN` 被无情丢弃，引发 `TcpExtTCPReqQFullDrop` 激增。

### 2. 全连接队列（Accept Queue）与“服务端零日志”之谜

当内核收到客户端发来的第三次 `ACK`，握手即告完成。内核把该连接从半连接队列移除，升级为完整的 `ESTABLISHED` 套接字并放进 **全连接队列** ，静候应用进程调用 `accept()` 取走。

全连接队列的长度上限严格遵守短板效应：

$$
\text{全连接队列上限（Send-Q）} = \min\!\big(\text{net.core.somaxconn},\ \text{listen() 传入的 backlog}\big)
$$

需留意一个小细节：内核判满函数 `sk_acceptq_is_full()` 使用的是严格大于号（`sk_ack_backlog > sk_max_ack_backlog`），因此队列满载时 `ss -lnt` 的 `Recv-Q` 会显示为 `Send-Q + 1`（例如 `Send-Q = 128` 时满载显示 `129`）。

全连接队列溢出时，内核行为由 **`net.ipv4.tcp_abort_on_overflow`** 控制：

- **默认 `0`（静默丢弃）** ：内核直接丢掉客户端的第三次 `ACK` 并递减重传计数，随后按退避周期重发 `SYN + ACK`（或导致客户端因新 `SYN` 无应答触发指数退避重试：`1 s → 3 s → 7 s`）。此时 **客户端看到的是 1 秒/3 秒建连超时，而服务端应用从未 `accept()` 到该连接，应用日志自然干干净净！**
- **设为 `1`（主动回 RST）** ：队列一满立刻向客户端返回 `RST` 报错 `Connection reset by peer`。虽然能让调用方快速失败并暴露问题，但在短时毛刺下会把原本重试一下就能自愈的请求直接放大成线上报错，需谨慎权衡。

> [!tip] 绝不能用一次 `ss -lnt` 看到 `Recv-Q = 0` 就排除队列溢出
> 应用 GC 停顿或瞬时锁竞争造成的全连接队列打满，持续时间往往只有几十到几百毫秒。人工敲 `ss -lnt` 看到 `Recv-Q = 0` 只是抓拍到瞬时已排空的画面； **必须联动 `nstat(8)` 采集间隔 10–30 秒的累计计数器增量** ，只有 `TcpExtListenOverflows` 与 `TcpExtListenDrops` 增量为 `0` 才能真正排除队列溢出。

---

## 四、现场实证：`ss(8)` 与 `nstat(8)` 联合锁定建连瓶颈

下面在参考节点 `app-node-01` 上针对监听 `:8080` 的 `api-server.service`，演示一套标准的只读取证流程，快速定位半连接、全连接还是源端口瓶颈。

### 1. 核对监听队列上限、绑定范围与关联 sysctl

```bash
# 核对监听状态、Recv-Q 当前深度、Send-Q 生效上限及进程归属（务必加 -n 禁反向解析）
ss -lntp 'sport = :8080'

# 一次性核对建连队列与临时端口相关的五大核心内核参数
sysctl net.core.somaxconn \
       net.ipv4.tcp_max_syn_backlog \
       net.ipv4.tcp_syncookies \
       net.ipv4.tcp_abort_on_overflow \
       net.ipv4.ip_local_port_range
```

典型输出与字段解读：

```text
# ss -lntp 'sport = :8080'
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  129     128     0.0.0.0:8080        0.0.0.0:*          users:(("api-server",pid=2418,fd=7))

# sysctl 输出
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 1024
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_abort_on_overflow = 0
net.ipv4.ip_local_port_range = 32768	60999
```

快照一眼锁定两个事实：其一，`Recv-Q = 129 > Send-Q = 128`，全连接队列此刻正在溢出；其二，系统 `somaxconn` 明明是 `4096`，`Send-Q` 却卡死在 `128`，铁证说明短板在 **应用 `listen()` 传入的 `backlog`** ——此时再调大 `somaxconn` 也是白费工夫。

### 2. 用 `nstat(8)` 取差值坐实双队列溢出归因

`/proc/net/snmp` 与 `/proc/net/netstat` 记录着开机以来的累计协议栈计数，直接用 `nstat -az` 隔 15 秒采两次做差值（或用 `nstat -r 2` 实时看 2 秒增量）：

```bash
# 过滤建连队列、SYN Cookie 与 SYN 重传相关计数器（取两次快照算差值）
nstat -az | grep -E 'ListenOverflows|ListenDrops|TCPReqQFull|SyncookiesSent|TCPSynRetrans'

# 辅以连接状态分布排行，观察 SYN-RECV 是否异常堆积
ss -tan | awk 'NR>1{print $1}' | sort | uniq -c | sort -rn
```

不同计数器增量组合对应的排障定性一目了然：

| `nstat` 增量组合 | 精准定性 | 下一步动作 |
| --- | --- | --- |
| `ListenOverflows` 与 `ListenDrops` 同步增长 | **全连接队列溢出** | 对照 `Send-Q` 与 `somaxconn` 补齐短板，并查进程 `accept()` 阻塞或 GC 停顿 |
| `TCPReqQFullDoCookies` / `SyncookiesSent` 增长、`ListenDrops` 不涨 | 半连接队列满，内核已自动启用 **SYN Cookie** 兜底 | 客户端仍可正常建连，排查是否遭遇大流量扫描或突发建连 |
| `TCPReqQFullDrop` 与 `ListenDrops` 同步增长 | 半连接队列满且 **`tcp_syncookies` 被关闭** ，真丢 SYN | 立即评估将 `net.ipv4.tcp_syncookies` 恢复为 `1` |
| 上述队列计数全为 0，仅客户端 `TCPSynRetrans` 飙高 | 丢包不在服务端建连队列 | 转向链路丢包、防火墙规则或 `conntrack` 表满（见第 08 章） |

> [!warning] 第一反应不要做什么
> - **不要为了“省一点 CPU 性能”把 `net.ipv4.tcp_syncookies` 设为 `0`** ：正常负载下它完全不触发，只有半连接队列打满时才兜底；关掉它会把可扛住的抖动变成硬丢包。
> - **不要没看 `ss -lnt` 的 `Send-Q` 就盲调 `somaxconn` 或 `tcp_max_syn_backlog`** ：队列上限取 `min(somaxconn, backlog)`，若应用代码或框架写死了 `backlog = 128`，改完还须同步调整应用配置并重启监听。
> - **不要在排障时省略 `ss` 的 `-n` 参数，也不要拿非 root 空 `users:` 列当成“无进程占用”** ：不加 `-n` 会触发缓慢的反向 DNS 解析，看全量进程归属需配合 `sudo ss -lntp`。

摸透四元组、端口复用与建连双队列后，一条连接终于稳稳握住了手并交付给了业务进程。接下来真正考验系统上限的，是连接建立之后的数据传输与最终挥手释放。

---

> [!summary] 本篇骨架结论
> 1. TCP 以四元组区分连接，监听端口可承载海量并发，真正易耗尽的是受 `ip_local_port_range` 与 `60 s` `TIME_WAIT` 共同约束的出向临时源端口。
> 2. `SO_REUSEADDR` 解决服务重启时的 `TIME_WAIT` 重绑冲突，`SO_REUSEPORT` 通过多进程独立监听队列分摊高并发 `accept()` 锁竞争。
> 3. `ss(8)` 的 `Recv-Q`/`Send-Q` 在 `LISTEN` 态分别表示待 `accept()` 深度与 `min(somaxconn, backlog)` 上限；排查偶发 1s/3s 建连超时必须联合 `nstat` 增量（`ListenOverflows`/`ListenDrops`/`TCPReqQFull*`）定性。

握手成功只是连接生命的开始：发数据时为什么带宽明明很空单流却跑不满？断连时 `TIME_WAIT` 与 `CLOSE_WAIT` 又各自指向谁的责任？下一篇 [TCP 状态机、BDP 缓冲与拥塞控制](04_TCP状态机、BDP缓冲与拥塞控制.md) 我们把连接的传输与谢幕讲透。

> [!info]- 参考资料
> - **TCP 建连队列、SYN Cookie 与端口范围参数** ：[IP Sysctl — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/ip-sysctl.html)
> - **`somaxconn` 核心网络参数说明** ：[Documentation for /proc/sys/net/core](https://docs.kernel.org/6.8/admin-guide/sysctl/net.html)
> - **`TcpExt*` 协议栈 SNMP 计数器口径** ：[SNMP counter — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/snmp_counter.html)
> - **套接字与监听系统调用手册** ：[listen(2)](https://man7.org/linux/man-pages/man2/listen.2.html) · [accept(2)](https://man7.org/linux/man-pages/man2/accept.2.html) · [bind(2)](https://man7.org/linux/man-pages/man2/bind.2.html) · [socket(7)](https://man7.org/linux/man-pages/man7/socket.7.html) · [tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html)
> - **现代连接与计数器观测工具手册** ：[ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html) · [nstat(8)](https://man7.org/linux/man-pages/man8/nstat.8.html)
