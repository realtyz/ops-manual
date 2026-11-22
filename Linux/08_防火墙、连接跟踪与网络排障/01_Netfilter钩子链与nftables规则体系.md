---
tags:
  - Linux
  - 防火墙
  - Netfilter
  - nftables
  - XDP
  - 排障
created: 2026-11-21
updated: 2026-11-21
---

# Netfilter 钩子链与 nftables 规则体系

上线新服务时常撞见一个令人困惑的现场：业务进程稳稳监听在 `0.0.0.0:8080`，`ping` 丢包率为零，值班同事敲下 `iptables -L -n` 看到三条默认链全是 `ACCEPT`，便断定“本机防火墙全开着，肯定是机房网络或安全组拦了”。

直到有人换了一条命令敲出 `nft list ruleset`，真相才浮出水面：内核里静静躺着一张原生 `table inet` 规则表，正把打向 `:8080` 的报文悄无声息地 `drop` 掉。不吃透 Netfilter 五大钩子与现代 **nftables** 规则体系，排查防火墙丢包就像蒙着眼拆盲盒。

---

## 一、Netfilter 五大钩子与本机 / 转发双路径

Linux 防火墙并不是跑在用户态的守护进程，而是直接焊在内核协议栈关键十字路口上的五处拦截关卡—— **Netfilter 钩子（Hooks）** 。任何进出主机或经由本机转发的 IP 数据包，都必须按既定路线依次接受检查。

![Netfilter 五大钩子与本机转发双路径全景图](images/fig-08-01-01-netfilter-hooks.png)
*图 08-01-01：Netfilter 五大钩子与本机 / 转发双路径全景——所有入站包经 PREROUTING 与路由判决一分为二，本机流量走 INPUT/OUTPUT，转发流量走 FORWARD，最终在 POSTROUTING 汇合出站。*

顺着图中的数据流，主机内核把数据包清晰地分成了 **三条互不串线的旅程** ：

1. **发往本机进程的入站路径** ：`网卡入包 → PREROUTING → 路由判决 1（目的 IP 属本机）→ INPUT → 本机协议栈与 Socket`。只要目的地址命中本机 `local` 路由表，数据包就绝对不会经过 `FORWARD`。
2. **本机进程发出的出站路径** ：`本机 Socket → 路由初判 → OUTPUT → 重路由（若 OUTPUT 改写了标记或目标）→ POSTROUTING → 网卡出包`。
3. **经本机中转的转发路径** ：`网卡入包 → PREROUTING → 路由判决 1（目的 IP 非本机）→ FORWARD → POSTROUTING → 网卡出包`。网关、NAT 机与容器宿主机转发 Pod 流量都走这条线。

这里埋着一条新手最容易混淆的边界： **开启 `net.ipv4.ip_forward = 1` 仅打开了三层路由转发的“通行资格”，并不等于防火墙放行** 。只要 `FORWARD` 链的策略是 `drop` 且缺少放行规则，跨网段或容器转发流量照样会被无情吞掉。

### 早于 Netfilter 的两道前置入口：XDP 与 `ingress`

在现代 Linux 6.x 高吞吐场景下，如果等数据包构造完庞大的 `sk_buff` 结构体、走到三层 `PREROUTING` 再丢弃恶意洪峰，CPU 往往早已被软中断打满。为此内核在更靠前的位置留了两扇早筛门：

- **XDP（eXpress Data Path）** ：挂在网卡驱动收包入口的 eBPF 点，在分配 `sk_buff` **之前** 即可 `XDP_DROP` 或重定向，常用于线速抗 DDoS。运维牢记： **被 `XDP_DROP` 丢弃的包从未进协议栈，`tcpdump` 抓不到** （详见第 13 章）。
- **Netfilter `ingress` 钩子** ：归属 `nftables` 的 `netdev`（或 Linux 5.10+ 的 `inet`）地址族，挂在具体网卡上，位于 `sk_buff` 刚创建之后、三层 `PREROUTING` 与连接跟踪 **之前** ，适合对特定网口实施低成本的早期限速或无状态封禁。

---

## 二、现代 `nftables` 架构：表、链、优先级与集合

在 Linux 6.8+ 主线上，传统的 `iptables` 内核后端（`x_tables`）已进入维护退场期，取而代之的是统一内核虚拟机引擎 **nftables（`nf_tables`）** 。二者共享同一套 Netfilter 钩子与连接跟踪底层，但用户态建模与内核执行效率发生了代际跃迁。

| 对比维度 | 传统 `iptables`（`x_tables`） | 现代 `nftables`（`nf_tables`） |
| --- | --- | --- |
| **协议族覆盖** | `iptables`、`ip6tables`、`arptables`、`ebtables` 四套工具割裂维护 | 单一 `nft` 工具统一管理，支持 **`inet` 双栈表** 一份规则同时管 IPv4 / IPv6 |
| **内置表与链** | 强制预建 `raw`/`mangle`/`nat`/`filter` 表与固定链，空链也有遍历开销 | **零预设空表空链** ，仅为你显式挂载的基础链（Base Chain）注册钩子 |
| **匹配复杂度** | 大量规则线性逐条扫描（$O(N)$），需额外配合 `ipset` 才能加速 | 内置原生 **集合（Set）与字典映射（Map / vmap）** ，哈希/区间查找接近 $O(1)$ |
| **规则更新方式** | 逐条修改易出现竞态；大规则集重载常全表锁定替换 | 原生 **事务级原子替换** （`nft -f`），要么整套生效、要么完整回滚，无中间态窗口 |
| **多动作支持** | 单条规则只能有一个目标动作（需拆成 `LOG` + `DROP` 两条规则） | 单条规则可串连多个语句（如 `log prefix "..." counter drop` 一次完成） |

### 1. 表、基础链与钩子优先级（Priority）

`nftables` 的核心层级非常直观： **表（Table）** 决定协议族（如 `inet`、`ip`、`ip6`、`netdev`）， **基础链（Base Chain）** 负责把规则挂到某个 Netfilter 钩子上，而 **优先级（Priority）** 决定了同一钩子上多条链的执行先后—— **数值越小，执行越早** 。

| 标准优先级别名 | 对应数值 | 典型挂载钩子 | 在数据包路径中的核心职责 |
| --- | --- | --- | --- |
| **`raw`** | `-300` | `prerouting`、`output` | 早于连接跟踪，常用于 `notrack` 跳过高吞吐无状态流的跟踪 |
| **`conntrack`** | `-200` | `prerouting`、`output` | 内核 `nf_conntrack` 子系统建立与匹配连接状态的隐式锚点 |
| **`mangle`** | `-150` | 全部五大钩子 | 修改报文标记（`meta mark`）、DSCP/TOS 或路由策略联动 |
| **`dstnat`** | `-100` | `prerouting`、`output` | 目的地址转换（DNAT / 端口重定向），早于路由判决 1 |
| **`filter`** | `0` | `input`、`forward`、`output` | 主力包过滤放行与拦截（日常安全策略主战场） |
| **`security`** | `50` | `input`、`forward`、`output` | SELinux 等强制访问控制标签（SECMARK）挂载点 |
| **`srcnat`** | `100` | `postrouting`、`input` | 源地址转换（SNAT / Masquerade），在出接口选定后改写源地址 |

你也可以在别名上做加减偏移（例如 `priority filter - 10` 对应 `-10`），让紧急防护链稳稳排在常规业务过滤之前。

### 2. 多表共存的“短板判决”陷阱

从 `iptables` 迁到 `nftables` 后，最容易让老手翻车的一条语义变化是 **多张表挂在同一个钩子上的联合裁决逻辑** ：

- **链内 `accept` 仅放行当前基础链** ：如果 `table inet firewalld` 和 `table inet custom_guard` 同时把基础链挂在 `hook input` 上，前者判 `accept` 后，数据包仍会继续交给优先级数值更大的后者检查！
- **任意一处 `drop` 立即终结数据包** ：只要同钩子上任意一条基础链判了 `drop`，数据包当场销毁，后续所有链都不会再看见它。

换句话说，同一钩子上多张独立基础链的关系是 **“全部放行才算过，一票否决直接丢”** 。排障时若只盯着自己写的那张表却漏看了同钩子的其他表，往往会百思不得其解。

---

## 三、厘清 `iptables-nft` 兼容层与发行版前端

现代发行版之所以常让人产生“到底谁在管防火墙”的错觉，是因为用户态命令、高级前端管理工具与内核引擎之间存在一层清晰的映射栈。

```mermaid
flowchart TD
  accDescr: 展示现代 Linux 防火墙用户态前端与内核后端的映射关系，nft、RHEL 9 的 firewalld、Ubuntu 24.04 的 ufw 经 iptables-nft 均汇入内核 nf_tables 子系统，而历史 iptables-legacy 独立直连旧版 x_tables 引擎。
  A1["原生 nft 命令"] --> K1["内核 nf_tables 引擎"]
  A2["RHEL 9: firewalld"] -->|"原生 nftables 后端"| K1
  A3["Ubuntu 24.04: ufw / Docker"] --> B1["iptables-nft 兼容翻译层"]
  B1 --> K1
  A4["历史 iptables-legacy"] --> K2["旧版内核 x_tables 引擎"]
  K1 --> NF["Netfilter 五大钩子与 conntrack"]
  K2 --> NF
```
*图 08-01-02：现代 Linux 防火墙前后端架构对照——除历史 `iptables-legacy` 直连旧 `x_tables` 外，主流原生 `nft`、`firewalld` 与 `iptables-nft` 规则均统一收敛于内核 `nf_tables`。*

这张图直接解释了运维现场的三个高频谜题：

1. **先用 `iptables -V` 查后端** ：带 **`(nf_tables)`** 表示正走 `iptables-nft` 翻译层写入 `nf_tables`；带 **`(legacy)`** 则写入独立旧版 `x_tables`，两套规则同在钩子上生效且互相不可见！
2. **为何 `iptables -L` 看不全真相** ：`iptables-nft` 仅能反显兼容层生成的经典表，对原生 `nft` 创建的 **`inet` 双栈表与命名集合完全失明** 。唯有 **`nft list ruleset`** 才是全局唯一真相源。
3. **老规则平滑迁移** ：官方提供 `iptables-translate` 与 `iptables-restore-translate` 直接将传统规则翻译为 `nftables` 语法，无需手工重写。

> [!note] Ubuntu 24.04（`ufw`）与 RHEL 9（`firewalld`）底层落地差异
> - **Ubuntu 24.04 LTS** ：默认前端 `ufw` 仍经由 **`iptables-nft`** 兼容层把规则写入 `nf_tables` 中的 `ip filter` / `ip6 filter` 表，可用 `ufw status verbose` 看抽象策略，用 `nft list ruleset` 看最终生效字节码。
> - **RHEL 9 / Rocky 9** ：默认前端 **`firewalld`** 采用原生 `FirewallBackend=nftables`，将所有区域策略隔离存放在独立的 **`table inet firewalld`** 中，既不冲刷用户自建表，也支持 `firewall-cmd --list-all` 与 `nft list ruleset` 双视角核验。

---

## 四、现场实证：读懂 `nft list ruleset` 与安全变更

下面以参考节点 `app-node-01`（`10.20.0.10/24`，网卡 `eth0`，运行 `api-server.service` 监听 `:8080`）为例，演示一份结构干净的生产级原生 `nftables` 规则集及配套只读排障命令。

### 1. 一份可读、可计数的原生 `inet` 规则集

```nft
# /etc/nftables.conf —— 原子加载时先清空再重建，避免残留旧表
flush ruleset

table inet host_filter {
    # 命名集合：O(1) 哈希匹配受信任运维来源，支持动态增删元素
    set trusted_ops {
        type ipv4_addr
        flags interval
        elements = { 10.20.0.0/24, 10.50.0.8 }
    }

    chain input {
        type filter hook input priority filter; policy drop;

        # 1. 放行本机回环，并第一时间拦截状态畸形包
        iifname "lo" accept
        ct state invalid counter drop

        # 2. 已建立与关联会话直接快速放行（覆盖绝大多数回包）
        ct state { established, related } accept

        # 3. 必须放行必要 ICMP/ICMPv6 差错报文，避免人为制造 MTU 黑洞
        icmp type { echo-request, destination-unreachable, time-exceeded } accept
        icmpv6 type { echo-request, packet-too-big, nd-neighbor-solicit, nd-neighbor-advert } accept

        # 4. 按来源集合与端口集合精细放行 SSH 与业务端口
        ip saddr @trusted_ops tcp dport 22 counter accept
        tcp dport { 8080, 9100 } counter accept

        # 5. 兜底限速记录日志并计数，让排障有迹可循
        limit rate 5/second log prefix "nft-input-drop: " flags all
        counter comment "input-default-drop"
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

### 2. 四条高频只读取证与无损校验命令

```bash
# 1. 核对当前生效的完整内核规则集、命中包数/字节数及规则句柄号（-a 显示 handle）
sudo nft -a list ruleset

# 2. 确认系统中 iptables 实际指向 nf_tables 还是 legacy，排查两套引擎混用
iptables -V
sudo iptables-legacy-save | grep -v '^#' | head -20

# 3. 变更前只做语法与加载预演，绝不触碰线上运行态（-c 为 dry-run）
sudo nft -c -f /etc/nftables.conf

# 4. 动态微调命名集合（无需重载整套规则，零断流）
sudo nft add element inet host_filter trusted_ops { 10.20.0.11 }
```

现场排障时， **`nft -a list ruleset`** 输出中的 `counter packets 142 bytes 8520` 是最直接的证据。隔 10 秒采两次比对增量：若某条 `drop` 规则计数与超时同步增长，即可定案；若计数全静，立刻转查路由、`conntrack` 或链路层。

> [!tip] 找不到匹配哪条规则时，用 `nftrace` 做秒级单流追踪
> 面对复杂网关规则集，可针对测试源 IP 临时加 `meta nftrace set 1`，再在另一终端跑 `sudo nft monitor trace` 实时查看逐表逐链判决，查完立刻按句柄 `handle` 删除即可。

看清规则与计数后，远程调整主机防火墙前务必先守住三条操作底线，避免一回车断掉运维连接：

> [!warning] 第一反应不要做什么
> - **不要在远程会话执行 `nft flush ruleset` 或 `iptables -F`** ：前者会连同 Docker/K8s NAT 一并清空；后者撞上默认 `policy drop` 会当场锁死 SSH。
> - **不要仅凭 `iptables -L -n` 为空就排除防火墙拦截** ：原生 `nftables` 表（含 `inet` 表与 `firewalld` 表）在 `iptables` 视图下不可见，一律以 `nft list ruleset` 为准。
> - **不要在无回滚保护前改远程规则** ：变更前先备份规则至 `/var/tmp/nft.bak`，必要时用 `systemd-run --on-active=120` 设定时自动回退，确认 SSH 不断连再取消。

---

> [!summary] 本篇骨架结论
> 1. 流量按固定路径穿过 Netfilter 五大钩子：`PREROUTING`、`INPUT`、`FORWARD`、`OUTPUT`、`POSTROUTING`；`ip_forward = 1` 仅开路由，放行仍看 `FORWARD` 链。
> 2. 现代 Linux 6.x 以 **nftables** 为主线，具备 `inet` 双栈、$O(1)$ 集合与原子更新优势；同钩子多表按优先级从小到大执行，任意一处 `drop` 即终结报文。
> 3. 排障先用 `iptables -V` 查清是否混用 `legacy`，并以 **`nft -a list ruleset`** 及其 `counter` 增量作为本机过滤层的权威证据。

当规则引入了 `ct state` 或 NAT，数据包便会被登记进内核全局连接跟踪表。下一篇 [连接跟踪 conntrack、NAT 与端口耗尽](02_连接跟踪conntrack、NAT与端口耗尽.md) 专门拆解这张表如何撑满、竞争与定量扩容。

> [!info]- 参考资料
> - **Netfilter 钩子路径与优先级规范** ：[Netfilter hooks — nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Netfilter_hooks)
> - **`iptables` 迁移至 `nftables` 指南** ：[Moving from iptables to nftables](https://wiki.nftables.org/wiki-nftables/index.php/Moving_from_iptables_to_nftables)
> - **`nftables` 完整语法手册** ：[nft(8) — Ubuntu 24.04 Manpages](https://manpages.ubuntu.com/manpages/noble/en/man8/nft.8.html)
> - **Linux 6.8 Netfilter 内核文档** ：[Netfilter Sysctl — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/netfilter-sysctl.html)
> - **Linux 6.8 XDP 概念文档** ：[AF_XDP — Linux Kernel 6.8](https://docs.kernel.org/6.8/networking/af_xdp.html)
> - **发行版防火墙前端官方文档** ：[firewalld Documentation](https://firewalld.org/documentation/) · [ufw(8)](https://manpages.ubuntu.com/manpages/noble/en/man8/ufw.8.html)
