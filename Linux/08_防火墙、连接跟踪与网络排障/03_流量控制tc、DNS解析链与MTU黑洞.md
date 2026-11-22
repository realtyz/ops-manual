---
tags:
  - Linux
  - tc
  - DNS
  - systemd-resolved
  - MTU
  - MSS
  - 排障
created: 2026-11-21
updated: 2026-11-21
---

# 流量控制 tc、DNS 解析链与 MTU 黑洞

生产排障里有三类最容易让工程师兜圈子的“幽灵卡顿”：第一类是切了 BBR 拥塞控制，长连接吞吐却毫无起色、偶发出口丢包；第二类是 `dig` 两毫秒就拿到 IP，应用却频繁卡在 `5 s` 解析超时；第三类是 `ping` 畅通无阻、SSH 敲命令飞快，一发起稍大的 HTTP POST 或拉大 JSON 就彻底僵死。

这三起故障有一个共同特征：防火墙和 `conntrack` 往往全盘干净，真正卡住脖子的分别藏在 **出口流量控制 `tc`、名字解析链、以及路径 MTU 尺寸边界** 这三处最容易被跳过的缝隙里。

---

## 一、流量控制 `tc` 与队列规则（qdisc）模型

数据包离开协议栈与 `POSTROUTING` 之后、真正交给网卡驱动发送之前，必须经过内核的 **流量控制子系统（Traffic Control，`tc`）** 。挂在网卡出口上的调度组件叫 **队列规则（qdisc，Queueing Discipline）** 。

如果把网卡比作收费站闸口，qdisc 就是闸口前的分道栏杆与放行节奏器。没有合理的分道调度，一条传大文件的“大象流”就会把整条车道塞满，让后面短小的 RPC 和心跳包白白排队几十毫秒——这就是经典的 **缓冲膨胀（Bufferbloat）** 。

### 1. 三类高频无类 qdisc 与 BBR 配套关系

Linux 6.8 上日常运维最常碰到的出口队列规则集中在以下四类：

| 队列规则（qdisc） | 调度机制与核心目标 | 适用场景与运维要点 |
| --- | --- | --- |
| **`pfifo_fast`** | 老式三波段先入先出队列 | 容易在拥塞时引发严重缓冲膨胀，现代发行版已逐步淘汰 |
| **`fq_codel`** | **现代 Linux 默认 qdisc** ；哈希分流公平排队 + CoDel 主动队列管理 | 当包在队列驻留超 `target 5ms` 时从队头主动轻丢控延迟，兼顾高吞吐与低抖动 |
| **`fq`（Fair Queue）** | 按流哈希隔离，并严格执行内核 **TCP Pacing（发包平滑定速）** | **启用 BBR 拥塞控制的标准配套** ；把突发包按 `pacing_rate` 均匀吐出，防微突发冲垮交换机缓冲 |
| **`tbf` / `htb`** | 令牌桶限速（单速整形）与分层令牌桶（多业务分带宽配额） | 多租户或混合部署主机上，限制备份流量不超过固定带宽上限 |

[第 07 章](../07_网络协议栈、路由与连接生命周期/04_TCP状态机、BDP缓冲与拥塞控制.md) 指出开 BBR 需配 `fq`，因果就在这里：BBR 靠交付速率控速， **`fq`** 将 `sk_pacing_rate` 落到微秒级发包间隔，避免突发打爆浅缓冲交换机。

### 2. 读懂 `tc -s qdisc show` 与 `netem` 故障注入红线

在 `app-node-01` 上查看默认出口队列与统计完全只读：

```bash
# 查看 eth0 当前生效的 qdisc 类型、发包量、队列丢包与当前排队积压
tc -s qdisc show dev eth0

# 核对系统默认 qdisc 与拥塞算法是否配套
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control
```

典型输出摘录：

```text
qdisc fq_codel 0: dev eth0 root refcnt 2 limit 10240p flows 1024 quantum 1514 target 5ms interval 100ms memory_limit 32Mb ecn drop_batch 64
 Sent 1842904120 bytes 2184920 pkt (dropped 12, overlimits 0 requeues 48)
 backlog 0b 0p requeues 48
  maxpacket 1514 drop_overlimit 0 new_flow_count 98421 ecn_mark 0
```

排查出口限速或微突发时，重点连看三个数字： **`dropped`** 持续递增说明本机出口队列正在主动丢包； **`overlimits`** 飙升常见于配置了 `tbf` / `htb` 带宽硬限速并持续撞线； **`backlog`** 长期非零意味着出口持续拥塞排队。

此外，排障演练中常借助 **`tc netem`** （Network Emulator）人为注入延迟、抖动或丢包来复现偶发慢请求，但它有两条不可逾越的操作底线：

- **仅作用于出口（Egress）** ：在 A 机网卡挂 `netem delay 50ms`，只拖慢 A 发往 B 的单程包；要模拟回程慢或双向抖动，须在对应发送端注入。
- **绝对禁止在生产网卡或 `lo` 上执行** ：对 `lo` 注入延迟会连带拖垮本地 `127.0.0.53` DNS 存根与本机进程间通信！`netem` **只允许在实验机的独立 `ip netns` 命名空间** 里使用，实验完毕必须删除规则并复测 RTT 归位：

```bash
# 仅限实验机独立 netns 内复现：在 veth0 出口注入 50ms±10ms 延迟与 0.5% 随机丢包
sudo ip netns exec lab-client tc qdisc replace dev veth0 root netem delay 50ms 10ms loss 0.5%

# 实验结束务必清理并核验已无 netem 残留
sudo ip netns exec lab-client tc qdisc del dev veth0 root
sudo ip netns exec lab-client tc qdisc show dev veth0
```

---

## 二、DNS 完整解析链：`nsswitch`、`systemd-resolved` 与 `ndots`

“我刚在服务器上敲 `dig db.internal` 只用了 2 毫秒，DNS 好好的，肯定是你们代码写坏了！”——这是运维群里出现频率最高的误判之一。根源在于 **应用程序走的是整条 NSS 解析链，而 `dig` 直接绕过了它** 。

```mermaid
flowchart LR
  accDescr: 展示 Linux 应用程序调用 getaddrinfo 后的完整名字解析链路，依次经 /etc/nsswitch.conf 决定顺序、查询 /etc/hosts、读取 /etc/resolv.conf 的 search 与 ndots 规则、访问 127.0.0.53 的 systemd-resolved 本地存根缓存，最终转发至真实上游 DNS 服务器。
  A["应用调用 getaddrinfo()"] --> B["/etc/nsswitch.conf 顺序"]
  B -->|"1. files"| C["/etc/hosts 本地静态表"]
  B -->|"2. dns"| D["/etc/resolv.conf 读 search 与 ndots"]
  D --> E["127.0.0.53 本地存根缓存"]
  E -->|"缓存未命中"| F["真实上游 DNS 服务器"]
```
*图 08-03-01：Ubuntu 24.04 下应用视角名字解析全链路——`getent hosts` 完整走通整条链，而 `dig` 直连上游 DNS，天然看不到 `/etc/hosts`、`search` 域拼接与 `ndots` 放大。*

拆解这条链路，高频卡点主要集中在三处：

1. **`/etc/nsswitch.conf` 决定先后顺序** ：常见配置为 `hosts: files dns`，意味着 `/etc/hosts` 里的陈旧静态记录会优先覆盖线上 DNS，而 `dig` 根本不读 `/etc/hosts`。
2. **`127.0.0.53` 只是本地存根** ：Ubuntu 24.04 的 `/etc/resolv.conf` 常软链至 `/run/systemd/resolve/stub-resolv.conf`，`127.0.0.53` 是 **`systemd-resolved`** 本地缓存监听地址，真实上游需看 `resolvectl status`。
3. **`search` 域与 `ndots` 引发查询放大** ：若域名点号数 **小于 `ndots`** （宿主机默认 `1`，容器/K8s 默认 **`5`** ），解析器会先拼遍所有 `search` 后缀再查原名，且默认并发 `A` 与 `AAAA` 双栈查询：

$$
\text{单次域名解析最坏查询次数} = (\text{search 域个数} + 1) \times \text{地址族数（A / AAAA）}
$$

例如在拥有 3 个 `search` 域且 `ndots:5` 的容器内解析外部域名 `api.vendor.com`（只有 2 个点 `< 5`），一次请求会被瞬间放大为 $(3 + 1) \times 2 = 8$ 次 DNS 往返！更糟的是，若其中一个上游无响应，单次阻塞的最坏耗时将按 `nameserver` 数、重试次数与超时叠乘：

$$
\text{单次解析最坏超时} \approx \text{nameserver 数} \times \text{attempts} \times \text{timeout}
$$

默认 `attempts:2`、`timeout:5` 且配置了 2 个不可达上游时，单次卡顿可长达 $2 \times 2 \times 5 = 20\text{ s}$ 。治本手段包括：精简无用 `search` 域、对外部域名使用 **末尾带点的 FQDN** （如 `api.vendor.com.` 直接跳过后缀搜索），以及合理收紧 `timeout` 与启用本地缓存。

### 三重视角只读核验组合

```bash
# 1. 复现真实应用视角并量化耗时（完整走 NSS + hosts + search/ndots）
time getent hosts db.internal

# 2. 核对 NSS 顺序、resolv.conf 软链指向与选项（search / ndots / timeout）
grep -E '^hosts:' /etc/nsswitch.conf
ls -l /etc/resolv.conf && cat /etc/resolv.conf

# 3. 核对 systemd-resolved 的真实上游地址与本地缓存命中率
resolvectl status
resolvectl statistics
```

| 核验工具 | 覆盖路径 | 何时使用与判读重点 |
| --- | --- | --- |
| **`time getent hosts <域名>`** | 完整 NSS + `/etc/hosts` + `resolv.conf` | **排障第一工具** ；与 `dig` 结果不一致时，证明卡在本地配置而非上游 |
| **`resolvectl query / statistics`** | `systemd-resolved` 缓存与真实上游 | 看 `Current DNS Server`、`Cache Hits / Misses` 与 `Total Transactions` |
| **`dig @<上游IP> <域名> +stats`** | 纯 DNS 协议直连指定服务器 | 仅用来确认上游权威记录、TTL 与上游本身响应耗时 |

> [!note] Ubuntu 24.04 与 RHEL 9 名字解析管理差异
> - **Ubuntu 24.04 LTS** ：默认启用 `systemd-resolved` 存根模式，`/etc/resolv.conf` 指向 `127.0.0.53`，真实上游与缓存统计一律经 `resolvectl status` / `resolvectl statistics` 查看。
> - **RHEL 9 / Rocky 9** ：默认由 **`NetworkManager`** 直接把上游 DNS 写入 `/etc/resolv.conf`（未默认启用本地存根缓存），高并发短连接主机常需评估部署 `dnsmasq` 或 `systemd-resolved` 降低上游压力。

---

## 三、Path MTU 黑洞深度拆解与 `nftables` MSS Clamping

在 [第 07 章路由与路径边界](../07_网络协议栈、路由与连接生命周期/02_地址、邻居表、路由与策略路由.md) 我们已经建立了接口 MTU 与 TCP MSS 的基础概念。这里把数据包穿过隧道与防火墙时的完整“黑洞制造链”、`ping -M do` 探测与现代 `nftables` 治本手段彻底打通。

### 1. 为什么小包、`ping` 和三次握手全通，一传正文就死锁？

TCP 三次握手的 `SYN` / `SYN+ACK` 只有区区 60 字节左右，常规 `ping` 默认载荷 56 字节，TLS 握手前几帧也很小——它们都能轻松钻过变窄的隧道链路。真正的灾难在第一帧满载业务数据时爆发：

1. 发送端 `eth0` 的接口 MTU 是 `1500 B`，因此握手通告 `MSS = 1460 B`（带 12 B 时间戳为 `1448 B`），且 Linux 默认给 TCP 包打上 **`DF = 1`（Don't Fragment，禁止分片）** 标志。
2. 数据包走到中途的 VXLAN（吞掉约 `50 B` 封装头）或 VPN/WireGuard 网关（吞掉 `60–80 B`），遇到出口有效 MTU 仅 `1450 B` 或 `1420 B`。
3. 中间路由器因 `DF = 1` 拒绝分片，丢弃大包并按 RFC 标准向发送端回发 **`ICMP Type 3 Code 4（Fragmentation Needed）`** （IPv6 下为 **`ICMPv6 Type 2 Packet Too Big`** ），告知发送端下调路径 MTU。
4. **致命一击** ：如果沿途某台安全设备或主机防火墙“一刀切禁掉了所有 ICMP”，这封关键的降速通知被彻底吞掉！发送端收不到通知，在 `ss -ti` 里死守着 `pmtu:1500`，不断按原尺寸重传大包直到应用超时——这就是 **路径 MTU 黑洞（PMTUD Blackhole）** 。

### 2. 常见封装开销与 `-s` 载荷二分探测速查

| 链路或隧道类型 | 典型额外封装开销 | 常见有效 MTU | `ping -M do -s <载荷>` 极限值（IPv4） |
| --- | --- | --- | --- |
| **标准以太网** | `0 B` | `1500 B` | `1472`（$1472 + 20\text{ IP} + 8\text{ ICMP} = 1500$ ） |
| **IPIP 隧道** | `20 B` | `1480 B` | `1452` |
| **VXLAN 隧道** | `50 B`（含外层 UDP/IP/VXLAN/内以太头） | `1450 B` | `1422` |
| **WireGuard（IPv4 外层）** | `60 B` | `1420 B`（常见配置） | `1392` |

> IPv6 固定报头为 `40 B`（比 IPv4 多 `20 B`），同等 MTU 下的最大 ICMPv6 载荷需再减 `20 B`（例如 MTU `1500 B` 时 `-s 1452`）。

### 3. 三级治本方案与现代 `nftables` MSS Clamping

用 `ping -M do -s 1472` 全丢而 `-s 1422` 全通（配合 `ss -ti` 看到 `pmtu:1500` 且 `retrans` 飙升）坐实 MTU 黑洞后，按优先级从高到低分三层治理：

1. **最优治本（放通必要 ICMP + 对齐沿途 MTU）** ：在所有主机与网关的 `nftables` 规则中放行 `icmp type destination-unreachable` 与 `icmpv6 type packet-too-big`（切勿粗暴全禁 ICMP），并统一隧道两端接口 MTU。
2. **网关精准兜底（`nftables` MSS Clamping）** ：当终端主机数量庞大、无法逐台调小接口 MTU 时，直接在隧道网关的 `forward` 链里拦截 TCP `SYN` 包，按出口路由 MTU 动态钳制 MSS，让两端在握手阶段就主动约定更小的报文段：

```bash
# 在网关节点的 nftables forward 链启用动态 MSS 钳制（双向匹配 SYN 与 SYN+ACK，排除异常 RST）
sudo nft add rule inet host_filter forward tcp flags syn / syn,rst tcp option maxseg size set rt mtu

# 若中间更远一跳的窄链路未被本机路由感知，可显式钳制到固定安全值（如 1360）
sudo nft add rule inet host_filter forward tcp flags syn / syn,rst tcp option maxseg size set 1360
```

3. **终端无权改中间设备时的兜底（PLPMTUD）** ：若黑洞出在不可控的第三方运营商或外部防火墙，可在发送端开启 **`net.ipv4.tcp_mtu_probing = 1`** （默认 `0`）。内核在检测到疑似 MTU 黑洞重传卡死时，会自动尝试用更小的 `tcp_base_mss` 重新探测突破死锁。

> [!tip] 千万别在防火墙里一刀切 `drop` 所有 ICMP / ICMPv6
> 不少老旧脚本为“防 ping”整条丢弃 `icmp` / `icmpv6`，不仅毁掉 PMTUD（`frag-needed` / `packet-too-big`），在 IPv6 下还会掐死邻居发现（NDP）导致失联。精确放行必要差错类型才是现代加固姿势。

---

> [!warning] 第一反应不要做什么
> - **不要在生产网卡或 `lo` 上执行 `tc netem`** ：它会实时扭曲全机业务与本地存根通信，故障注入仅限实验机独立 `ip netns`。
> - **不要用 `dig` 正常就否定应用解析慢** ：先跑 `time getent hosts` 与 `resolvectl statistics`，排查 `/etc/hosts`、`search` 与 `ndots` 放大。
> - **不要在无维护窗口与带外控制台时远程改 MTU** ：改网卡 MTU 瞬时影响整口连通性，盲改极易失联。

---

> [!summary] 本篇骨架结论
> 1. `tc` qdisc 负责出口整形：默认 `fq_codel` 抑制缓冲膨胀，启用 BBR 需配套 **`fq`** 提供精确 Pacing；`netem` 仅作用于出口且严禁用于生产网口或 `lo`。
> 2. 查域名解析先用 `time getent hosts` 复现 NSS 路径，再用 `resolvectl` 查 `127.0.0.53` 背后上游，警惕容器 `ndots:5` 叠乘 `search` 域的查询放大。
> 3. “小包通、大包卡”是路径 MTU 黑洞，用 `ping -M do -s` 二分定性；治本应放通 ICMP `frag-needed` / `packet-too-big` 并对齐 MTU，网关可用 `nftables` 动态钳制 MSS。

当上述任意一层异常，现场往往只见同一句“接口超时”。如何不重启、不清空防火墙，自底向上用 `ip -s`、`ethtool`、`nstat`、`ss` 与 `tcpdump` 拼出证据链？下一篇 [分层网络排障与抓包证据链](04_分层网络排障与抓包证据链.md) 给出完整方法。

> [!info]- 参考资料
> - **`tc` 与 `fq_codel` 手册** ：[tc(8)](https://man7.org/linux/man-pages/man8/tc.8.html) · [tc-fq_codel(8)](https://man7.org/linux/man-pages/man8/tc-fq_codel.8.html)
> - **`fq` 与 `netem` 队列手册** ：[tc-fq(8)](https://man7.org/linux/man-pages/man8/tc-fq.8.html) · [tc-netem(8)](https://man7.org/linux/man-pages/man8/tc-netem.8.html)
> - **NSS 与 `resolv.conf` 规范** ：[nsswitch.conf(5)](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) · [resolv.conf(5)](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
> - **`systemd-resolved` 服务文档** ：[systemd-resolved.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
> - **`resolvectl` 查询手册** ：[resolvectl(1)](https://www.freedesktop.org/software/systemd/man/latest/resolvectl.html)
> - **Linux 6.8 IP 与核心参数** ：[IP Sysctl](https://docs.kernel.org/6.8/networking/ip-sysctl.html) · [Net Core Sysctl](https://docs.kernel.org/6.8/admin-guide/sysctl/net.html)
> - **`nftables` MSS Clamping 参考** ：[Mangling packet headers](https://wiki.nftables.org/wiki-nftables/index.php/Mangling_packet_headers)
