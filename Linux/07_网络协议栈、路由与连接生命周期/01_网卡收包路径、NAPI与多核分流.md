---
tags:
  - Linux
  - 网络协议栈
  - NAPI
  - SoftIRQ
  - RSS
  - RPS
created: 2026-11-21
updated: 2026-11-21
---

# 网卡收包路径、NAPI 与多核分流

值班时常会撞见一个反直觉的现场：一台配备万兆网卡的业务节点上，整机 CPU 使用率只有 `15%`，内存和磁盘都风平浪静，接口却在流量高峰期频频出现 50 ms 抖动与莫名重传。

切到 `mpstat -P ALL` 才真相大白：整台机器 8 个逻辑核里，7 个核几乎全空，唯独 CPU 0 的 `%soft` 死死顶在 `100%`。只盯着 `top` 总览或 `ss` 连接列表，根本看不见数据包在踏入内核的第一步就被卡在了收包软中断里。

---

## 一、为什么高速网卡绝不能“每包一次硬中断”

早期低速网络时代，网卡每收到一帧就向 CPU 发一次硬件中断（HardIRQ），CPU 暂停手头工作保存现场、读取数据再恢复现场。这套朴素机制在现代高速链路上会瞬间崩溃。

按以太网标准，最小帧长 64 字节加上前导码与帧间距共占 `84 B`（`672 bit`）。在一条满载的 `10 Gb/s` 链路上，每秒抵达的极限小包速率与单包处理预算可以直接算出来：

$$
\text{极限包速率} = \frac{10 \times 10^9\text{ bit/s}}{84\text{ B} \times 8\text{ bit/B}} \approx 1.488 \times 10^7\text{ pps} \approx 14.88\text{ Mpps}
$$

$$
\text{单包 CPU 时间预算} = \frac{1\text{ s}}{1.488 \times 10^7\text{ pps}} \approx 67.2\text{ ns}
$$

哪怕全按 `1500 B` 大帧估算，满速也高达约 `81.2 万 pps`，单包预算仅约 `1.23 µs`。一次完整硬件中断的上下文切换本身就要消耗微秒级开销；若每包都打断 CPU，处理器会彻底陷入 **接收活锁（Receive Livelock）** ——100% 时间都在响应中断，应用进程一字节也读不到。

Linux 给出的经典解法叫 **NAPI（New API）** ：平时低负载靠硬中断唤醒，一旦流量上来就 **临时屏蔽网卡硬中断，切换为软中断上下文下的批量轮询（Polling）** 。等积压的包抽干后，再重新打开中断等待下一波数据。

---

## 二、数据包从网线到用户态 Socket 的完整路径

把视角拉近到单次收包过程，一个以太网帧并不是“网卡递给应用”，而是依次跨越硬件环缓冲、DMA、硬中断、软中断轮询、协议栈解封装与 Socket 接收缓冲区六道接力站。

![Linux 网卡收包到用户态 Socket 完整路径与各段观测点](images/fig-07-01-01-nic-rx-path.png)
*图 07-01-01：Linux 网卡收包与多核分流路径——数据帧经 PHY、RX Ring Buffer 与 DMA 写入主存，由硬中断唤醒 NAPI 在 NET_RX SoftIRQ 中批量上送协议栈与 Socket 接收队列。*

顺着这条路径逐站拆解，每一站都在解决一个特定问题，也各自留下一组专属丢包证据：

1. **PHY / MAC 与 RX Ring Buffer** ：网卡物理层解码比特流，MAC 校验帧尾并过滤目的 MAC。驱动在主存预分配好 `sk_buff` 缓冲区，并把物理地址登记进 **RX Ring Buffer** 描述符环。
2. **DMA 直接写入主存** ：网卡经 **DMA** 把帧载荷直接搬进主存，全程不占 CPU。若驱动来不及归还新描述符，网卡 FIFO 写满后会在硬件侧直接丢帧。
3. **HardIRQ（硬中断上半部）** ：DMA 完成后网卡触发 MSI-X 硬中断。中断函数极短：屏蔽该队列后续硬中断、将 `napi_struct` 挂入本核轮询链表并拉起 **`NET_RX_SOFTIRQ`** 即返回。
4. **NAPI 轮询与 `NET_RX` SoftIRQ** ：内核 `net_rx_action()` 循环调用驱动 `poll()` 批量摘包（默认 `weight = 64`），同时由 **GRO** 合并同流相邻 TCP 分段，减少逐包穿栈开销。
5. **协议栈解封装与路由分发** ：数据包依次穿过链路层、网络层（IP 校验与路由；防火墙与连接跟踪见第 08 章）和传输层（按四元组匹配目标 `struct sock`）。
6. **Socket 接收队列与用户态 `recv()`** ：传输层将载荷入队 `sk_receive_queue` 并唤醒业务线程；待应用调用 `recv()` 拷贝至用户态后收包才算结束。

### NAPI 预算耗尽与 `time_squeeze`

软中断不能无限霸占 CPU 饿死业务进程，因此内核给每次 `net_rx_action()` 设了双保险上限：最多处理 **`net.core.netdev_budget`** 个包（默认 `300`），且单次执行时长不超过 **`net.core.netdev_budget_usecs`** （默认 `2000 µs`）。

如果包还没抽完就撞上了数量或时间上限，内核不会强行丢包，而是把本核的 **`time_squeeze`** 计数器加 `1`，把剩余工作留到下一轮软中断，或转交给内核线程 `ksoftirqd/<cpu>` 继续消化。若 `time_squeeze` 持续高速增长，往往意味着软中断正在追不上网卡来包速率，紧接着就会诱发 Ring Buffer 溢出。

### 分段丢包与观测口径对照

收包链路上的“丢包”发生在不同站点，对应的命令与治本动作完全不同：

| 所在站点 | 典型成因 | 权威观测入口 | 常见治理方向 |
| --- | --- | --- | --- |
| **物理链路 / MAC 层** | 光模块劣化、CRC 错帧、双工失配 | `ip -s link` 的 `RX errors`、`ethtool -S` 的 CRC / frame 计数 | 排查线缆、光模块与交换机端口 |
| **网卡 RX Ring Buffer** | 突发洪峰下 CPU 来不及回收描述符 | `ethtool -S`（如 `rx_missed_errors`、`rx_no_buffer_count`） | 排维护窗用 `ethtool -G` 调大 Ring，或优化多核分流 |
| **软中断收包队列** | 开启 RPS 或非 NAPI 路径时软件队列溢出 | `/proc/net/softnet_stat` 第 2 列（`dropped`） | 调大 `net.core.netdev_max_backlog`、优化分核 |
| **NAPI 软中断预算** | 单核包量过高，软中断频繁撞上预算线 | `/proc/net/softnet_stat` 第 3 列（`time_squeeze`）、`mpstat` `%soft` | 开启 RSS 多队列并合理绑核，谨慎微调 `netdev_budget` |
| **Socket 接收缓冲** | 应用 `recv()` 消费太慢，吃满接收窗口 | `ss -tan` 的 `Recv-Q`、`nstat` 的 `TcpExtTCPRcvQDrop` | 优化应用读取逻辑，或评估 `tcp_rmem` 上限 |

---

## 三、多核分流：RSS 硬件多队列与 RPS 软件分核

当单核 `%soft` 撞上 `100%` 上限时，单靠调大缓冲区只能推迟丢包，真正治本的是把流量均匀摊到多个 CPU 核心上。Linux 提供了硬件与软件两套主力分流机制。

```mermaid
flowchart TD
  accDescr: 对比 RSS 硬件多队列与 RPS 软件分核的收包路径，RSS 在网卡硬件侧直接哈希分流到多条队列和多个 CPU，RPS 在单队列场景下由首核软件哈希并通过跨核中断分发到目标 CPU。
  subgraph RSS["RSS 硬件多队列（物理多队列网卡首选）"]
    direction TB
    N1["物理网卡硬件哈希"] --> Q0["RX 队列 0 与 IRQ 0"]
    N1 --> Q1["RX 队列 1 与 IRQ 1"]
    Q0 --> C0["CPU 0 处理 NAPI 与协议栈"]
    Q1 --> C1["CPU 1 处理 NAPI 与协议栈"]
  end
  subgraph RPS["RPS 软件分核（单队列或虚拟网卡补位）"]
    direction TB
    N2["单队列网卡与单一 IRQ"] --> C2["CPU 0 软中断哈希计算"]
    C2 -->|"跨核 IPI 投递至 input_pkt_queue"| C3["CPU 1 执行协议栈"]
    C2 -->|"跨核 IPI 投递至 input_pkt_queue"| C4["CPU 2 执行协议栈"]
  end
```
*图 07-01-02：RSS 硬件多队列与 RPS 软件分核对比——RSS 在硬件入口即并行化，零跨核拷贝；RPS 在单队列受限时通过软件队列与跨核中断分摊协议栈开销。*

### 1. RSS（Receive Side Scaling，硬件接收端扩展）

现代万兆及以上网卡普遍支持 **RSS** ：网卡硬件直接提取数据包的 IP 与端口四元组做 Toeplitz 哈希，按重定向表（Indirection Table）把不同连接的数据帧送进多条独立的 **RX 硬件队列** 。

每条 RX 队列绑定一个独立的 MSI-X 硬中断号，再通过 `/proc/irq/<IRQ>/smp_affinity_list` 映射到不同的 CPU 核心。同属一条 TCP 连接的数据包哈希结果一致，天然保证 **单流保序** ，同时不同连接在多个 CPU 上彻底并行处理，没有任何软件转发开销。

### 2. RPS（Receive Packet Steering）与 RFS（Receive Flow Steering）

在部分老旧网卡、单队列虚拟网卡或受限云实例上，硬件只暴露 1 条 RX 队列（执行 `ethtool -l` 会返回 `Operation not supported` 或通道数固定为 1）。此时硬中断只能落在一个核上，Linux 用 **RPS** 在软件层补位：

- 首个核收到包后，先对报文头做软件哈希，算出目标 CPU，把 `sk_buff` 塞进目标 CPU 的 `backlog` 队列（容量上限由 `net.core.netdev_max_backlog` 控制），再发一次跨核中断（IPI）唤醒目标核继续走协议栈。
- **RFS** 延伸了 RPS 的思路：它追踪哪颗 CPU 正在运行调用 `recv()` 的业务线程，尽量把该流的协议栈处理也调度到同一颗核上，从而提高 CPU L1 / L2 缓存命中率，减少跨核缓存行失效。

> [!tip] 一眼分清网卡 Ring 丢包与软中断队列丢包
> 生产排障最容易混为一谈的是两个“backlog”：
> - **`ethtool -g` / `ethtool -S`** 看的是 **网卡硬件 RX Ring Buffer** ；调大它需要执行 `ethtool -G`，会触发网卡重置导致短暂断流，必须排维护窗。
> - **`/proc/net/softnet_stat` 第 2 列** 看的是 **内核每 CPU 软件队列 `input_pkt_queue`** （受 `net.core.netdev_max_backlog` 控制，主要在开启 RPS 或非 NAPI 驱动收包时生效）；调大它只增加少量内核内存，不中断业务。两者治的是不同层级的病，切勿张冠李戴。

---

## 四、现场实证：四条只读命令分段锁定收包瓶颈

下面以参考节点 `app-node-01`（8 vCPU、网卡 `eth0`）为例，演示如何在不触碰任何配置的前提下，用四组只读命令把硬件、软中断与多核分布核对清楚。

### 1. 核对网卡链路统计、Ring 规格与驱动私有计数

```bash
# 查看标准链路层统计（跨厂商统一口径，关注 RX errors / dropped / missed）
ip -s -s link show dev eth0

# 查看网卡当前 RX/TX Ring 描述符数量与硬件支持上限
ethtool -g eth0

# 过滤驱动私有丢包与无缓冲计数（字段名随网卡驱动而异，务必现场确认）
ethtool -S eth0 | grep -iE 'drop|err|miss|no_buffer|fifo|over'
```

典型输出关键行：

```text
# ip -s -s link show dev eth0 摘录
    RX:  bytes  packets errors dropped  missed   mcast
    8421094400  9120442      0      18    4210       0
    RX errors: length   crc     frame   fifo overrun
                    0     0         0      0    4210

# ethtool -g eth0 摘录
Pre-set maximums:
RX:             4096
TX:             4096
Current hardware settings:
RX:              256    # 当前环缓冲仅 256，面对微突发极易触发 rx_missed / overrun
TX:              256
```

这里 `missed` 与 `overrun` 在两次采样间持续同步跳升，且 `ethtool -g` 显示当前 RX Ring 仅设了 `256`（上限 `4096`），说明瓶颈实打实落在网卡硬件收包环缓冲消化不及，下一步应联动检查软中断是否被单核卡死。

### 2. 解码 `/proc/net/softnet_stat`（十六进制每 CPU 快照）

`/proc/net/softnet_stat` 每一行对应一颗逻辑 CPU，所有列均以 **十六进制** 展示。最关键的是第 1、2、3、10、12 列，用 Ubuntu 24.04 自带的 `python3` 即可零依赖换算为十进制阅读（避开默认 `mawk` 不兼容 GNU `awk` 十六进制扩展的问题）：

```bash
# 按十进制解析每颗 CPU 的收包总数、软件队列丢包、预算耗尽与 RPS 投递次数（Ubuntu 24.04 开箱即用）
python3 -c '
for i, line in enumerate(open("/proc/net/softnet_stat")):
    c = [int(x, 16) for x in line.split()]
    cpu = c[11] if len(c) > 11 else i
    print(f"CPU{cpu:<2d}  processed={c[0]:<10d} dropped={c[1]:<6d} time_squeeze={c[2]:<8d} rps={c[9]:<8d}")
'
```

典型输出（暴露典型单核倾斜）：

```text
CPU0   processed=89421050   dropped=0      time_squeeze=148290   rps=0
CPU1   processed=120410     dropped=0      time_squeeze=0        rps=0
CPU2   processed=98320      dropped=0      time_squeeze=0        rps=0
CPU3   processed=104210     dropped=0      time_squeeze=0        rps=0
```

这份快照一眼锁定两件事：其一，`dropped` 为 `0`，说明软件队列并未溢出；其二，所有收包几乎全挤在 `CPU0` 上，且 `time_squeeze` 高达 `148290` 且持续递增，说明单核软中断频繁撞穿 `netdev_budget` 上限，拖慢了描述符回收进而引发前一步看到的 `missed/overrun`。

### 3. 核对硬件多队列、中断亲和性与单核 `%soft`

```bash
# 查看网卡已启用的收发通道数与硬件上限（单队列虚拟网卡可能返回 Operation not supported）
ethtool -l eth0

# 查看 eth0 各队列中断在 8 颗 CPU 上的实时分布
grep -E 'CPU0|eth0' /proc/interrupts

# 查看每颗核的软中断 CPU 占比（采样 2 秒，看 %soft 列）
mpstat -P ALL 1 2
```

若 `ethtool -l eth0` 显示硬件支持 `Combined: 8` 而当前只启用了 `1`，说明多队列压根没开满；若通道数已是 `8`，但 `/proc/interrupts` 里所有队列都落在 `CPU0`，则需核查 `irqbalance` 服务状态或 `/proc/irq/<IRQ>/smp_affinity_list` 绑核配置。

对于仅支持单队列的虚拟网卡，可向 `/sys/class/net/eth0/queues/rx-0/rps_cpus` 写入十六进制位掩码（如 `fe` 表示分摊到 CPU 1–7）启用 RPS。启用后需联动观察 `/proc/net/softnet_stat` 的 `dropped` 列，必要时放宽 `net.core.netdev_max_backlog`。

> [!warning] 第一反应不要做什么
> - **不要在业务高峰直接敲 `ethtool -G` 或 `ethtool -L`** ：修改 Ring Buffer 大小或硬件通道数会触发网卡驱动重建队列并瞬时断流，必须提前评估并排维护窗口。
> - **不要照搬别的机型的 `ethtool -S` 告警字段** ：`ethtool -S` 输出的是网卡驱动私有计数器，换硬件型号或驱动版本后字段名会完全变化；跨机型通用告警应锚定 `ip -s link` 与 `/proc/net/softnet_stat`。
> - **不要看到网卡丢包就盲目调大 `net.core.netdev_max_backlog`** ：在纯 NAPI + RSS 路径下，该参数几乎不介入收包；先分清丢包在硬件 Ring、软中断预算还是软件队列，再动对应载体。

---

> [!summary] 本篇骨架结论
> 1. 高速链路下每包硬中断会导致接收活锁，Linux 依靠 **NAPI** 在硬中断唤醒后切换至 `NET_RX` SoftIRQ 批量轮询收包，并受 `netdev_budget` 与 `netdev_budget_usecs` 保护。
> 2. 排查收包异常必须分段对账：`ip -s link` 与 `ethtool -S/-g` 定位硬件链路与 RX Ring 溢出，`/proc/net/softnet_stat` 第 2/3 列定位软件队列丢包与 `time_squeeze`，`mpstat` 与 `/proc/interrupts` 定位单核 `%soft` 倾斜。
> 3. 解除单核软中断瓶颈优先启用 **RSS 硬件多队列** 并分散中断亲和性；单队列受限环境再用 **RPS / RFS** 软件分核，且所有涉及网卡队列重建的动作均须排窗口执行。

数据包顺利穿过网卡与 NAPI 进入协议栈后，内核马上要回答下一组核心问题：这个包是发给本机还是需要转发？出站时该选哪张网卡、哪个源 IP、下一跳的 MAC 地址又在哪？下一篇 [地址、邻居表、路由与策略路由](02_地址、邻居表、路由与策略路由.md) 我们顺着二三层寻址链路继续拆解。

> [!info]- 参考资料
> - **Linux 6.8 NAPI 收包与轮询机制** ：[NAPI — The Linux Kernel 6.8 documentation](https://docs.kernel.org/6.8/networking/napi.html)
> - **RSS / RPS / RFS / XPS 多核分流官方文档** ：[Scaling in the Linux Networking Stack](https://docs.kernel.org/6.8/networking/scaling.html)
> - **网卡与驱动统计口径规范** ：[Interface statistics — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/statistics.html)
> - **网络核心 sysctl 参数（`netdev_budget` / `netdev_max_backlog`）** ：[Documentation for /proc/sys/net/core](https://docs.kernel.org/6.8/admin-guide/sysctl/net.html)
> - **网卡与链路观测工具手册** ：[ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html) · [ip-link(8)](https://man7.org/linux/man-pages/man8/ip-link.8.html) · [proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html)
