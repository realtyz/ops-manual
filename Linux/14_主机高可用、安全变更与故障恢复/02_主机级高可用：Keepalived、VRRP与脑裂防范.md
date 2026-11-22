---
tags:
  - Linux
  - 高可用
  - Keepalived
  - VRRP
  - 脑裂
created: 2026-11-22
updated: 2026-11-22
---

# 主机级高可用：Keepalived、VRRP 与脑裂防范

两台同构服务器配好了 Keepalived 并共享虚拟地址 `10.20.0.100/24` 。一次常规防火墙加固刚推完，客户端便开始一半请求正常、一半半途遭遇 `TCP RST` 。登录两台机器分别执行 `ip -4 -brief addr` ，两张 `eth0` 上竟然 **同时挂着同一个 `10.20.0.100/24`** 。

这是典型的 **双主脑裂（Split-Brain）** 。要把单机服务拉升到真正可靠的主机高可用，必须把故障域、VRRP 协议机制、免费 ARP 刷新与健康检查降权一并吃透。

---

## 一、高可用的真判据与故障域边界

“我们配了 VIP”本身几乎不含信息。 **检验主机高可用的唯一硬判据是：拔掉任意一台机器的电源或网线，业务还剩多少容量、切完要几秒、存量连接和数据会怎样？**

**故障域（Failure Domain）** 指会同时失效的软硬件集合，冗余只有跨故障域才算数：

| 故障域层级 | 会一起失效的对象 | 对应冗余手段 | 高频盲区 |
| --- | --- | --- | --- |
| **进程层** | 同进程内所有线程与连接 | 多进程 / 多实例 | 误以为开了线程池就算高可用 |
| **主机层** | 整机内核、内存与网卡 | 双机 VIP 漂移或负载均衡 | 备机长期未演练，接管即崩 |
| **机架与电源层** | 同机柜或同路市电设备 | 跨机架、跨接入交换机 | 双机插在同一排插或交换机 |
| **共享依赖层** | **所有依赖它的上层主机** | 对数据库、DNS、认证本身做高可用 | **最易漏判** ：单点依赖一挂即 100% 中断 |

主机层三种接入路径并非互相替代，而是把风险转移到了不同位置：

| 接入路径 | 切换粒度 | 核心机制 | 风险转移位置 |
| --- | --- | --- | --- |
| **VRRP + VIP 漂移** | 整机接管 | 协议 112 选举，新主绑 VIP 刷二层表 | 心跳中断诱发脑裂；仅限同二层；存量 TCP 硬断 |
| **四层 / 七层代理** | 按后端实例 | HAProxy / Nginx / LVS 按探活摘节点 | 代理自身需再配 VRRP；长连接需排空等待 |
| **DNS 多值轮询** | 按域名解析 | 返回多条 A 记录 | 递归解析与客户端缓存 **TTL** ，切换回滚均慢 |

---

## 二、VRRP 协议机制、主备选举与免费 ARP 刷新

Linux 主机层实现地址漂移的标准组合是 **VRRP（Virtual Router Redundancy Protocol，虚拟路由器冗余协议，RFC 5798 / RFC 9568）** 与用户态实现 **Keepalived** 。

直觉上，同子网两台物理机（参考拓扑中的 `app-node-01` `10.20.0.10/24` 与 `app-node-02` `10.20.0.11/24` ）对外共同扮演一台逻辑入口，共享 **VIP（Virtual IP，虚拟 IP，`10.20.0.100/24`）** ，任何时刻只应由唯一胜出者挂出该地址。

### 1. 协议号 `112`、选举规则与切换时延公式

- **专属 IP 协议号 `112`** ：VRRP **不是 TCP 也不是 UDP** ，直接封装在 IP 层之上，默认发往 IPv4 组播 **`224.0.0.18`** （TTL=255）。在禁组播的公有云 VPC 中，可通过 `unicast_src_ip` / `unicast_peer` 切换为 **单播 VRRP** 。
- **同组选主** ：同广播域内相同 `virtual_router_id` （`1–255`）组成一组，按 `priority` （`1–255`）高者当选 **MASTER** ，其余为 **BACKUP** ；优先级相等时 IP 较大者胜出。
- **故障判定时延** ：MASTER 每隔 `advert_int` 秒发送通告心跳；若 BACKUP 在 **Master_Down_Interval** 内收不到通告，即判定主节点失效并接管 VIP：

$$
\text{Master\_Down\_Interval} = 3 \times \text{Advert\_Int} + \text{Skew\_Time}, \qquad \text{Skew\_Time} = \frac{256 - \text{Priority}}{256} \times \text{Master\_Adver\_Interval}
$$

（上式为 VRRPv3 通用口径；当 `advert_int = 1 s` 时与 VRRPv2 固定 `1 s` 口径数值完全一致。）当 `advert_int = 1` 秒、备机 `priority = 90` 时，`Skew_Time` 约 `0.65` 秒，主节点掉电后约 **`3.65` 秒** 由备机接管。多台备机共存时，高优先级备机的 `Skew_Time` 更短，能抢先接管避免并发冲突。

### 2. VIP 漂移的关键一跃：免费 ARP（GARP）刷新

备机把 `10.20.0.100/24` 绑上 `eth0` 后，接入交换机的 **MAC 转发表（FDB / CAM）** 与网关的 **ARP 邻居表** 中，该 VIP 仍指向旧主节点的 MAC 地址。

Keepalived 在升主瞬间会立刻广播 **免费 ARP（Gratuitous ARP，GARP）** ——它的源 IP 与目标 IP 均为 VIP `10.20.0.100` ，目标 MAC 填为二层广播地址 `ff:ff:ff:ff:ff:ff` 。

接入交换机收到该帧后立即重写转发表出端口，同网段网关和客户端同步刷新邻居缓存，新流量才真正切到 `app-node-02` 。生产上宜配置 `garp_master_repeat` 与 `garp_master_refresh` 周期补发，抵御单帧丢包或老旧交换机表项延迟。

![双机 Keepalived 与 VRRP 正常切换、免费 ARP 刷新及防火墙拦心跳双主脑裂对比图](images/fig-14-02-01-vrrp-ha-failover.png)
*图 14-02-01：双机 Keepalived / VRRP 正常切换与双主脑裂对比——左侧主节点失效后备机接管 VIP 并发送免费 ARP 刷新交换机 MAC 表；右侧防火墙拦截协议 112 引发双主争抢 VIP，造成 MAC 震荡与客户端 TCP RST。*

> [!note] 别漏掉 `net.ipv4.ip_nonlocal_bind = 1`
> 若本机 HAProxy / Nginx 显式配置了 `listen 10.20.0.100:443` ，未持有 VIP 的备机启动时会直接报 `EADDRNOTAVAIL` 失败。双机均须持久化开启 `net.ipv4.ip_nonlocal_bind = 1` ，允许服务提前绑定尚未落地的虚拟地址。

---

## 三、Keepalived 生产配置：`vrrp_script` 降权与防抖动

只靠主机存活发 VRRP 心跳有个致命盲区： **系统内核还活着，但本机 `haproxy.service` 已经崩溃或死锁** ，此时 VIP 仍死死黏在故障机上。解决它必须叠加 **`vrrp_script` 负权重降级** 与 **`nopreempt` 非抢占防抖动** 。

以 `app-node-01`（`10.20.0.10`，`priority 100`）为例，备机 `app-node-02` 仅需对调单播 IP 并将 `priority` 改为 `90` ：

```text
global_defs {
    router_id app-node-01                         # 节点标识，双机不可重名
    enable_script_security                        # 防止可写脚本被利用提权
    script_user keepalived_script                 # 以低权限账号运行探测脚本
}

vrrp_script chk_haproxy {
    script "/usr/local/libexec/check_haproxy.sh"  # 探测本地真实处理路径，不止看进程存在
    interval 2                                    # 每 2 秒探测一次
    timeout 2                                     # 超时 2 秒即判失败
    fall 3                                        # 连续失败 3 次触发降权（最坏约 6 秒）
    rise 2                                        # 连续成功 2 次恢复权重
    weight -30                                    # 降权后 100 - 30 = 70 < 备机 90，优雅让位
}

vrrp_instance VI_APP_VIP {
    state BACKUP                                  # 双机均设为 BACKUP，nopreempt 才会生效！
    interface eth0
    virtual_router_id 51                          # 同广播域唯一，双机严格一致
    priority 100                                  # 备机配 90，确保 |weight| > 优先级差值
    advert_int 1
    nopreempt                                     # 原主恢复后不强抢 VIP，避免乒乓抖动

    unicast_src_ip 10.20.0.10                     # 受限二层或云 VPC 优先用单播
    unicast_peer {
        10.20.0.11
    }

    virtual_ipaddress {
        10.20.0.100/24 dev eth0 label eth0:vip
    }

    track_script {
        chk_haproxy
    }

    notify_master "/usr/local/libexec/vrrp-notify.sh MASTER"
    notify_backup "/usr/local/libexec/vrrp-notify.sh BACKUP"
    notify_fault  "/usr/local/libexec/vrrp-notify.sh FAULT"
}
```

配置中 `notify_master` / `notify_backup` / `notify_fault` 会在角色跃迁瞬间触发，适合将切换时刻、节点名与当前优先级写入本地日志或上报事件；但切忌在 `notify` 脚本里塞入耗时的网络阻塞请求，以免拖慢状态机收敛。

三处高频配置暗坑务必避开：

1. **`nopreempt` 仅在 `state BACKUP` 下生效** ：若主节点写成 `state MASTER` ，它恢复后仍会强行抢回 VIP，直接斩断备机上的全部存量连接。
2. **负权重绝对值必须大于主备初始优先级差** ：主备差为 `10` ，`weight -30` 降至 `70 < 90` 才能让位；若误配 `weight -5` ，降权后 `95 > 90` 根本切不走。
3. **健康检查是“切得快”与“切得准”的赌注** ：最坏检测时延约 `interval × fall` 。判太松（只查进程号）会漏过僵死服务；判太严（例如探针去查共享数据库，或 `fall 1`）会把瞬时抖动放大成双机同时降权的级联事故。 **探针只验本机，绝不串联共享依赖。**

配套的本机健康检查脚本应轻量化、带硬超时，且只校验本机入口（例如探测本机代理监听或本地 `/healthz` ）：

```bash
#!/usr/bin/env bash
# /usr/local/libexec/check_haproxy.sh（权限 0755，属主 root，禁止普通用户写入）
set -euo pipefail
# 同时核对服务运行态与本地管理探针，超时 1 秒立即判失败，绝不访问外部数据库
systemctl is-active --quiet haproxy.service
curl -fsS --max-time 1 http://127.0.0.1:8404/healthz >/dev/null
```

### 计划内维护与长连接排空边界

若是计划内维护（而非主机突发宕机），直接停掉主节点 Keepalived 会把所有长连接（HTTP Keep-Alive、gRPC、数据库长会话）硬生生斩断。对负载均衡后端或有状态入口，应按固定顺序执行 **连接排空（Connection Draining）** ：

1. **先摘流量并双向验真** ：把目标实例从上游后端摘除或降权， **真摘掉的判据是“从外部探不可达、从本机回环探成功”** 。
2. **等待存量连接自然归零或达上限** ：用 `ss -tn state established sport = :443 | wc -l` 观测存量连接，按预设的最长等待时限排空后再动手变更。
3. **变更、单机验证后放回观察** ：确认本机状态与探活正常后再恢复权重，并在观察窗口内持续盯紧错误率与连接重建趋势。

---

## 四、防火墙拦心跳与双主脑裂：四步定位与防线

双机同时挂出 `10.20.0.100/24` 并抢发 GARP 时，交换机 MAC 表在两个端口间秒级跳变。客户端刚在 `app-node-01` 完成握手，后续报文被送到毫无连接状态的 `app-node-02` ，立刻收到 **`TCP RST`** ；若是写入型有状态服务，更会直接酿成 **双写数据分叉** 。

### 1. 四步只读证据链锁定脑裂

```bash
# 1. 双机核对网卡地址，确认 VIP 是否同时挂出（只读）
ip -4 -brief addr show dev eth0

# 2. 查 Keepalived 状态迁移日志，确认哪侧新升为 MASTER（只读）
journalctl -u keepalived --since "30 min ago" --no-pager | grep -E 'MASTER|BACKUP|FAULT|script'

# 3. 抓 VRRP 协议 112 报文，判定对端通告是否已抵达网卡驱动层（只读）
tcpdump -ni eth0 proto 112 -c 10

# 4. 查 nftables 入站策略是否默认 drop、计数持续增长且漏放行协议 112（只读）
nft -a list ruleset | grep -Ei 'vrrp|112|224\.0\.0\.18|policy drop|counter'
```

同步在网关或第三台主机上跑 `ip neigh show 10.20.0.100` ，观察 `lladdr` 是否在两台主机 MAC 间跳变即可坐实。

回忆 [第 08 章的分层抓包切入点](../08_防火墙、连接跟踪与网络排障/04_分层网络排障与抓包证据链.md) ：收包路径上 `tcpdump` 挂在 `ptype_all` ，早于 `Netfilter INPUT` 链。因此当双机仅是 `nftables input` 链默认 `drop` 漏放协议 `112` 时， **双机 `tcpdump -ni eth0 proto 112` 均双向可见对端 VRRP 通告，但 `keepalived` 仍报接收超时且默认 `drop` 计数不断增长** 。

只有抓包呈“只发不收”时，才指向二层禁组播或对端 `output` 拦截。补上精准放行规则并核对计数递增后，选举即自动收敛：

```nft
# 在 nftables inet filter input 链放行双机 VRRP 协议（协议号 112）并带 counter 供验收
ip saddr { 10.20.0.10, 10.20.0.11 } ip protocol vrrp counter accept
```

### 2. 防脑裂的四道工程护栏

- **规则固化与单播兜底** ：把 `ip protocol vrrp accept` 写入基线防火墙模板；禁组播网络统一使用受控单播 `unicast_peer` 。
- **独立心跳与旁路监控** ：物理机用独立网卡/VLAN 传心跳防业务打满队列；外部监控告警“全组持有该 VIP 节点数 $\neq 1$”。
- **有状态写服务必须叠加仲裁与 Fencing** ：单靠双机 VRRP 扛不住有状态写脑裂，必须引入 **第三方多数派仲裁（Quorum）** 与 **Fencing（带外断电或网络隔离旧主）** 。
- **底线纪律** ：对写入服务， **判定不确定时宁可停写，绝不双主继续写入** 。

### 3. 双机 VIP 异常状态速查表

| 现场观测现象 | 核对证据 | 首要排查方向 |
| --- | --- | --- |
| **两台节点均查不到 VIP** | 双机 `ip -4 addr` 均无 `10.20.0.100` | 检查 `keepalived` 是否均落入 `FAULT` 态（网卡未 UP 或 `vrrp_script` 双双失败） |
| **两台节点同时挂出 VIP** | 双机 `ip -4 addr` 均现 `10.20.0.100` | 典型 **双主脑裂** ：先抓 `tcpdump proto 112` 与查 `nft list ruleset`，核对 `vrid` 一致性 |
| **仅单机持 VIP 但外部不通** | 节点本机可达，网关 `ip neigh` 仍指向旧 MAC | 检查免费 ARP 是否被交换机安全策略拦截，调大 `garp_master_repeat` 并人工 `arping -U` 验证 |

> [!warning] 第一反应不要做什么
> - **不要在未修防火墙时双机同时重启 `keepalived.service`** ：会让 VIP 瞬间彻底消失，把局部复位扩大成全量中断。
> - **不要把 `vrrp_script` 探针挂到外部数据库等共享依赖上** ：共享依赖一抖动就会引发双机集体降权。
> - **不要在 `state MASTER` 下指望 `nopreempt` 防抢占** ：原主恢复仍会强抢 VIP 打断存量连接。
> - **不要拿纯双机 VRRP 裸奔托管单主写入数据库** ：缺 Quorum 与 Fencing 一次心跳丢包即可能数据分叉。

---

> [!summary] 本篇骨架结论
> 1. 高可用只认 **“拔掉一台还剩多少能力、多久切完、连接与数据怎样”** ，且必须排查最易漏掉的 **共享依赖故障域** 。
> 2. VRRP 走专属 **IP 协议号 `112`** ，经 `Master_Down_Interval` 完成接管，并靠 **免费 ARP（GARP）** 刷新交换机 MAC 表与邻居缓存。
> 3. 生产配置须配齐 **`ip_nonlocal_bind = 1`、`vrrp_script` 负权重降级与 `state BACKUP` + `nopreempt`** ；排查脑裂按 `ip addr` → `journalctl` → `tcpdump proto 112` → `nft -a list ruleset` 逐层定性。

双机防线立稳后，若故障来自内核升级或核心包破坏，下一篇 [快照回滚、内核安全升级与演练验证](03_快照回滚、内核安全升级与演练验证.md) 将拆解快照边界、GRUB 旧内核自动回退与恢复演练硬标准。

> [!info]- 参考资料
> - **VRRP v3 协议标准** ：[RFC 5798 — Virtual Router Redundancy Protocol (VRRP) Version 3](https://datatracker.ietf.org/doc/html/rfc5798)
> - **Keepalived 配置与 `vrrp_script`/`nopreempt` 手册** ：[keepalived.conf(5) — Ubuntu 24.04](https://manpages.ubuntu.com/manpages/noble/en/man5/keepalived.conf.5.html)
> - **内核参数 `ip_nonlocal_bind`** ：[Linux Kernel 6.8 — IP Sysctl](https://docs.kernel.org/6.8/networking/ip-sysctl.html)
> - **nftables 包过滤语法** ：[nftables Official Wiki](https://wiki.nftables.org)
