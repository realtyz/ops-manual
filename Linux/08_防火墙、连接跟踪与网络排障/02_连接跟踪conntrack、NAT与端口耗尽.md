---
tags:
  - Linux
  - conntrack
  - Netfilter
  - NAT
  - 端口耗尽
  - 排障
created: 2026-11-21
updated: 2026-11-21
---

# 连接跟踪 conntrack、NAT 与端口耗尽

流量高峰来袭，充当反向代理或容器宿主机的 `app-node-01` 出现了一个诡异故障：整机 CPU 利用率只有 `18%`，内存充裕，`ss -lnt` 监听队列与 `nstat` 溢出计数干干净净，客户端却每分钟出现几十次建连超时。

翻开 `dmesg -T` 才看见一行刷屏的红色告警：`nf_conntrack: table full, dropping packet`。而讽刺的是，前一天值班同事在另一台业务机上敲 `conntrack -C` 得到 `0`，还以为表空着很安全——其实那台机器压根没在跟踪连接。吃透 **conntrack** 状态表、哈希桶定量账本与 NAT 源端口竞争，才能真正管住有状态转发的生死线。

---

## 一、`nf_conntrack` 状态机与“按需激活”真相

你在上一篇写下 `ct state { established, related } accept` 或配置了一条 SNAT/DNAT 规则时，相当于在要求内核：“别把每个数据包当成陌生人，请为每条活跃会话建立一份双方向档案。”这份档案柜就是 **`nf_conntrack`** 子系统。

它在 `PREROUTING` 和 `OUTPUT` 钩子的 **`-200` 优先级** （紧跟 `raw` 之后、早于 `dstnat` 与 `filter`）拦截经过的数据包，在内存哈希表中记录一条 **`struct nf_conn`** 条目，同时保存该连接的 **去程五元组（Original Tuple）** 与 **预期回程五元组（Reply Tuple）** 。

```mermaid
stateDiagram-v2
  accDescr: Netfilter conntrack 连接跟踪状态流转图，展示首包创建 NEW 状态且未确认，收到双向回包后升级为 ESTABLISHED 并打上 ASSURED 保护标志，异常乱序包落入 INVALID，超时或表满时分别触发正常回收与 early_drop 驱逐。
  [*] --> NEW: 首包抵达且不在表内（UNREPLIED）
  NEW --> ESTABLISHED: 收到匹配 Reply Tuple 的双向回包
  ESTABLISHED --> ASSURED: 完整握手或双向确认（受保护不易被 early_drop）
  NEW --> early_drop: 表满且仍未收到回包，被优先驱逐
  ASSURED --> [*]: 连接关闭或空闲超时回收
  [*] --> RELATED: 由已有主连接派生的关联流（如 ICMP 差错）
  [*] --> INVALID: 校验失败、非法 TCP 标志或状态失配
```
*图 08-02-01：`nf_conntrack` 核心状态与保护位流转——仅见单向包的 `UNREPLIED` 条目在表满时最先被 `early_drop` 清理，而已打上 `ASSURED` 标记的双向正常连接会受到优先保护。*

理解这条状态机后，现场排障中两条极易踩中的反直觉事实立刻透明：

1. **没有状态规则时，内核按需休眠** ：现代 Linux 6.x 采用惰性注册。若主机未配 NAT 且无 `ct` 规则， **`conntrack -C` 恒为 `0`** （甚至 `nf_conntrack_max` 不存在），绝不能直接等同于“表空且健康”。
2. **高速无状态流可用 `notrack` 绕开跟踪** ：百万 QPS 级内部 DNS 或 BGP 可在 `raw`（`-300`）打 `notrack` 进入 `untracked` 省槽位。但硬约束是： **凡需做 NAT 的流量绝不能 `notrack`** 。

---

## 二、哈希表容量、`buckets` 配比与内存定量估算

`nf_conntrack` 底层是一张带锁/RCU 保护的内核哈希表。线上扩容最常犯的错误，是只调大表项上限 **`nf_conntrack_max`** ，却忘了同步放大哈希桶数量 **`nf_conntrack_buckets`** 。

### 1. 为什么 Linux 6.8 默认采用 `1 : 1` 桶表配比

每条被跟踪的连接都要把 **去程（Original）与回程（Reply）两个元组** 同时挂进哈希表。因此当表项填满达到 `nf_conntrack_max` 时，每个哈希桶里平均挂着的链表长度是：

$$
\text{满载平均哈希桶链长} = \frac{2 \times \text{nf\_conntrack\_max}}{\text{nf\_conntrack\_buckets}}
$$

早期内核默认采用 `4 : 1` 配比（满载平均链长为 $8$ ）。从 Linux 5.15 到当前 **Linux 6.8** 基线，内核将默认配比收紧为 **`1 : 1`** （`nf_conntrack_max = nf_conntrack_buckets`），把满载平均查找链长压到了极致的 **$2$** 。

若把 `nf_conntrack_max` 从 `65536` 拉高 8 倍到 `524288`，却把 `nf_conntrack_buckets` 留在 `16384`，满载链长会膨胀到 $64$ ——查表退化会直接拉高 `%soft`。调参时应保持 `max / buckets` 在 **`1` 到 `4`** 。

### 2. 常驻内核内存定量核算

每条 `conntrack` 条目分配在 **不可换出（Non-Swappable）的内核 Slab 缓存** 里。在 64 位 Linux 6.8 系统上，单条 `struct nf_conn`（含常见 NAT/超时扩展）约占 **`320 B`** ，每个哈希桶指针占 **`8 B`** 。满载时的物理内存预算可以直接算出来：

$$
\text{conntrack 常驻内核内存} \approx \text{nf\_conntrack\_max} \times 320\text{ B} + \text{nf\_conntrack\_buckets} \times 8\text{ B}
$$

套入参考主机 `app-node-01`（`32 GiB` 内存）估算常见档位：

- **`max = 262144`、`buckets = 262144`** ： $262144 \times 320\text{ B} + 262144 \times 8\text{ B} \approx 82\text{ MiB}$ ，仅占整机内存 `0.25%`。
- **`max = 1048576`（约 100 万）、`buckets = 1048576`** ： $1048576 \times 328\text{ B} \approx 328\text{ MiB}$ ，约占整机 `1%`，完全可控。
- **盲目拍脑袋设 `10000000`（一千万）** ：仅表项就会吃掉超过 **`3.1 GiB`** 不可回收内核内存，极易在突发洪峰下把小内存节点直接逼进 OOM。

### 3. 是谁长期占着表项不撒手：超时参数速查

连接跟踪表的当前水位不仅取决于新建速率（CPS），更取决于 **条目在表里赖着不走的时长** ：

| 内核参数（`net.netfilter.nf_conntrack_*`） | Linux 6.8 常见默认 | 运维含义与调整边界 |
| --- | --- | --- |
| **`tcp_timeout_established`** | **`432000 s`（5 天）** | 已建连 TCP 的空闲保活上限；高并发代理机按需降至 `3600–7200 s`，切忌降到几分钟误杀空闲数据库长连接 |
| **`tcp_timeout_time_wait`** | `120 s` | 跟踪表里 `TIME_WAIT` 残留时长；短连接极多的网关上常堆出海量条目 |
| **`tcp_timeout_syn_sent`** | `120 s` | 单向建连无回应的 `UNREPLIED` 保留时长 |
| **`udp_timeout`** | `30 s` | 单向 UDP 报文（未见回包）的过期时间 |
| **`udp_timeout_stream`** | `120 s` | 双向 UDP 会话（如连续 DNS 或 QUIC 流）的活跃超时 |

---

## 三、DNAT / SNAT 路径与高并发源端口冲突

NAT 并不是靠防火墙逐个数据包去匹配改写的—— **NAT 链（`dstnat` / `srcnat`）只对每条连接的第一个数据包（`NEW`）执行规则判决** 。一旦首包敲定了地址端口映射并写进 `nf_conntrack` 条目的 Reply Tuple，该连接后续成千上万个来回数据包都会由内核按表自动完成正反改写，再也不走 NAT 规则链。

基于这一机制，生产环境有两类典型 NAT 源端口故障必须与第 07 章的单机临时端口耗尽严格区分：

### 1. 网关 SNAT 单 IP 源端口池耗尽

假设后端 20 台容器或内网业务机都经由 `app-node-01`（单一出口公网/业务 IP）做 `masquerade` / SNAT 访问同一个外部目标 `IP:Port`。此时所有后端机器共享 **网关这一个出口 IP 的源端口空间** 。

即使每台后端机器每秒只建 `50` 个短连接，汇总到网关就是 `1000` 新建连接/秒；叠加上 `TIME_WAIT` 滞留，单出口 IP 很快就会耗尽可用源端口，导致新连接在 `POSTROUTING` 阶段分配端口失败而被静默丢弃。治本之道是在网关配置 **多 IP SNAT 地址池** ，并推动业务侧改用连接池复用长连接。

### 2. 多核高并发下的 UDP / SNAT 源端口竞争（`insert_failed`）

即使源端口池远远没满，高并发容器或网关节点仍常出现偶发 **`1 s` / `5 s` DNS 解析卡顿** ，根因正是经典的 **conntrack SNAT 源端口竞态** ：

1. 业务进程在同一毫秒并发发出同一域名的 `A`（IPv4）与 `AAAA`（IPv6）两条 UDP 查询，复用同一个本地 Socket 源端口。
2. 两个数据包落到两颗不同的 CPU 上，几乎同时进入 `POSTROUTING` 做 SNAT；默认确定性哈希算法为它俩算出了 **完全相同的映射源端口** 。
3. 两颗 CPU 同时在最后一步把新条目插入全局 `conntrack` 哈希表时发生元组撞车——先到者成功，后到者插入失败，内核直接把第二个包静默丢弃，并在 `conntrack -S` 中推高 **`insert_failed`** 与 **`drop`** ！

在现代 **`nftables`** 中，缓解这类端口碰撞的标准写法是在 `masquerade` 或 `snat` 规则末尾显式加上 **`fully-random`** 标志，让内核用强伪随机数打散源端口分配，彻底避开确定性哈希撞车：

```nft
# 现代 nftables NAT 链：开启全随机源端口映射，显著降低多核 SNAT/DNS 撞车概率
table ip host_nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        oifname "eth0" masquerade fully-random
    }
}
```

---

## 四、现场实证：`conntrack -S / -L`、`dmesg` 与安全扩容

面对转发节点或代理网关的偶发建连超时，下面四条只读命令能在 30 秒内完成全套连接跟踪诊断。

### 1. 先查是否在跟踪、再看水位与各核统计

```bash
# 1. 确认模块是否加载，并核对当前条目数、硬上限与哈希桶配比
lsmod | grep -E 'nf_conntrack|nf_tables'
sysctl net.netfilter.nf_conntrack_count \
       net.netfilter.nf_conntrack_max \
       net.netfilter.nf_conntrack_buckets

# 2. 读取每颗 CPU 的连接跟踪统计（关注 drop、early_drop、insert_failed 与 invalid 增量）
sudo conntrack -S

# 3. 核查内核日志是否已触发 table full 静默丢包
dmesg -T | grep -i conntrack | tail -10

# 4. 聚合当前表内状态与 Top 目标地址（扩容前先摸清是谁占满了表）
sudo conntrack -L 2>/dev/null | awk '{print $1, $4}' | sort | uniq -c | sort -rn | head -10
```

典型异常现场输出（摘自 `app-node-01` 高峰期）：

```text
# sysctl 输出：表已 100% 触顶，且桶表比高达 4:1
net.netfilter.nf_conntrack_count = 65536
net.netfilter.nf_conntrack_max = 65536
net.netfilter.nf_conntrack_buckets = 16384

# conntrack -S 摘录（展示 CPU 0 与 CPU 1；现代内核已取消热路径 insert 自增以减开销，insert=0 属正常）
cpu=0   found=4120840 invalid=128 insert=0 insert_failed=94 drop=412 early_drop=318 search_restart=18240
cpu=1   found=3985120 invalid=104 insert=0 insert_failed=87 drop=389 early_drop=295 search_restart=16910

# dmesg -T 摘录
[Sat Nov 21 14:12:08 2026] nf_conntrack: nf_conntrack: table full, dropping packet
```

读懂 `conntrack -S` 里的关键列，才能避免把正常噪音当故障、把真凶当噪音：

| `conntrack -S` 字段 | 真实含义 | 排障判据与下一步 |
| --- | --- | --- |
| **`early_drop`** | 表满时被迫提前驱逐的旧条目数 | **表满铁证** ；只要持续增长，立刻检查 `count/max` 与 Top 占表来源 |
| **`drop`** | 被连接跟踪直接丢弃的数据包总数 | **真丢包红灯** ；联动 `early_drop`（表满）与 `insert_failed`（并发冲突）定性 |
| **`insert_failed`** | 新条目插入哈希表撞车失败次数 | 多核并发 SNAT/UDP 竞争信号；检查 NAT 规则是否缺 `fully-random` |
| **`invalid`** | 协议状态非法或乱序包数 | 少量正常；突增需排查非对称路由、单边断流或异常扫描 |
| **`search_restart`** | 无锁 RCU 查找因并发修改而重试次数 | **高并发多核完全正常的内部机制** ，数值上万也无需恐慌 |

### 2. 正确的安全扩容与持久化顺序

确认表满源于真实业务增长（而非端口扫描或应用连接泄漏）后，按以下步骤同步调整上限与哈希桶：

```bash
# 1. 运行态同步调大哈希桶与表上限（Linux 6.x 支持在初始网络命名空间直接写 buckets）
sudo sysctl -w net.netfilter.nf_conntrack_buckets=262144
sudo sysctl -w net.netfilter.nf_conntrack_max=524288

# 2. 持久化到 /etc/sysctl.d/（确保重启后自动生效）
cat <<'EOF' | sudo tee /etc/sysctl.d/99-conntrack.conf
net.netfilter.nf_conntrack_buckets = 262144
net.netfilter.nf_conntrack_max = 524288
EOF
```

> [!tip] 扩容之前先用 `conntrack -L` 抓“占表大户”
> 百万级表项时全量跑 `conntrack -L` 有一定锁开销，应优先加协议过滤（如 `-p udp`）摸清究竟是 `TIME_WAIT` 短连接、单向 `UNREPLIED` 扫描还是正常长连接；若源头是扫描洪峰，单扩上限只会越吃越多内存。

---

> [!warning] 第一反应不要做什么
> - **不要在生产网关或有状态防火墙上执行 `conntrack -F` 清空表项** ：这会瞬间抹除所有存量连接的跟踪与 NAT 映射，导致线上所有活跃 TCP 会话立刻失联并被 `ct state invalid` 丢弃。
> - **不要只调大 `nf_conntrack_max` 却把 `nf_conntrack_buckets` 留在默认值** ：过高的 `max / buckets` 比值会拉长哈希冲突链，把丢包问题演变成全机 `%soft` 飙升。
> - **不要把 `nf_conntrack_tcp_timeout_established` 粗暴砍到几十秒** ：默认 5 天确实偏长，但砍得过短会导致空闲数据库连接池或长连接 RPC 在无心跳时被防火墙静默掐断，引发极难定位的 `Connection reset` 或超时。

---

> [!summary] 本篇骨架结论
> 1. `nf_conntrack` 为有状态过滤与 NAT 维护双方向五元组映射，仅在存在状态规则或 NAT 时按需激活；`conntrack -C` 为 `0` 需先区分“无流量”还是“未跟踪”。
> 2. 扩容必须兼顾 `nf_conntrack_max` 与 `nf_conntrack_buckets`（推荐比值 `1:1` 至 `4:1`），并按单条约 `320 B` 核算不可换出内核 Slab 内存预算。
> 3. 判读 `conntrack -S` 时，`early_drop` 指向表满驱逐，`insert_failed` 指向多核 SNAT/UDP 源端口竞争（可用 `nftables` 的 `fully-random` 缓解），而 `search_restart` 属 RCU 正常现象。

数据包顺利穿过防火墙与 NAT 准备离开主机时，还会经过最后一道调度队列 `tc`；而在请求尚未发出之前，DNS 解析链与沿途 MTU 尺寸早已决定了这趟旅程是否顺畅。下一篇 [流量控制 tc、DNS 解析链与 MTU 黑洞](03_流量控制tc、DNS解析链与MTU黑洞.md) 我们把这三处高频盲区一次扫清。

> [!info]- 参考资料
> - **Linux 6.8 `nf_conntrack` 参数与超时** ：[Netfilter Conntrack Sysctl](https://docs.kernel.org/6.8/networking/nf_conntrack-sysctl.html)
> - **连接跟踪统计与命令行手册** ：[conntrack(8) — Ubuntu 24.04](https://manpages.ubuntu.com/manpages/noble/en/man8/conntrack.8.html)
> - **`nftables` NAT 规范** ：[NAT — nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Performing_Network_Address_Translation_%28NAT%29)
> - **内核 `/proc` 接口说明** ：[proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html)
