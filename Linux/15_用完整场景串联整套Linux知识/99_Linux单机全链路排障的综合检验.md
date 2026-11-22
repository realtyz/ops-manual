---
tags:
  - Linux
  - 综合检验
  - 全链路排障
  - 跨子系统定性
  - 全书收官
created: 2026-11-22
updated: 2026-11-22
---

# Linux 单机全链路排障的综合检验

真实生产故障从不会在告警短信里写明“请翻阅第 06 章”。往往同时亮起多条跨进程、内存、存储、网络、systemd 与安全的红灯，且一半大盘指标看似风平浪静。

下面两套综合大题 **不提前标注归属子系统** ，仅给出脱敏现场混合只读证据包。请独立写下根因定性、排除依据、处置顺序与 **「第一反应不要做什么」** ，再展开折叠块核对。

---

## 综合检验一：安全加固六天后，`app-node-01` 全量 502 且重启失败，磁盘与内存却均充裕

### 现场背景与混合证据包

`app-node-01`（`10.20.0.10/24`，8 vCPU，32 GiB，Ubuntu 24.04 / Linux 6.8）六天前做过安全加固与定时清理迁移。今日 `10:02` 上游网关对该节点全量报 **`502 Bad Gateway`** 。

`api-server.service` 显示 `failed` ，手动 `systemctl start` 再次秒挂；但 `free -m`、`mpstat` 与 `df -h /var` 余量均很充裕。现场采集 5 份只读证据如下：

**证据 1：CPU、内存与磁盘容量概览**

```text
# free -m（MiB）与 mpstat（实时行）
Mem: total=32104  used=12420  available=19210  |  CPU: %usr 4.2  %iowait 0.2  %idle 94.5

# df -h / /var（数据块余量充裕）
/dev/nvme1n1p1           100G   55G   40G  58% /var

# df -i / /var（inode 统计）
/dev/mapper/vg0-lv_root  3276800   184210  3092590    6% /
/dev/nvme1n1p1           6553600  6553600        0  100% /var
```

**证据 2：监听端口、服务状态与报错日志**

```text
# ss -lnt sport = :8080（输出为空，无监听！）
# 上游网关报错：upstream connect() failed (111: Connection refused) to 10.20.0.10:8080

# systemctl status api-server.service
Active: failed (Result: start-limit-hit) since 2026-11-22 10:02:18 CST
# journalctl -u api-server.service -n 3 --no-pager
10:02:14 api-server[7192]: fatal: cannot create /var/lib/api-server/runtime.lock: No space left on device
10:02:18 systemd[1]: api-server.service: Start request repeated too quickly.
10:02:18 systemd[1]: api-server.service: Failed with result 'start-limit-hit'.
```

**证据 3：目录文件计数、定时任务状态、清理脚本与审计日志**

```text
# /var 目录文件数 Top2：
6398412 /var/lib/order-worker/spool   （样本每文件仅 ~210 字节，自 6 天前起未清理）
  12480 /var/lib/dpkg/info

# order-cleanup.service 日志（连续 6 天状态全绿成功！）
Nov 22 04:00:05 systemd[1]: order-cleanup.service: Deactivated successfully. (status=0/SUCCESS)

# /usr/local/sbin/order-cleanup.sh 关键行：
find /var/lib/order-worker/spool -type f -mtime +1 -delete 2>/dev/null
exit 0

# journalctl -k --grep="apparmor" -n 2 --no-pager
Nov 22 04:00:03 kernel: audit: apparmor="DENIED" operation="unlink" profile="order-cleanup" name="/var/lib/order-worker/spool/retry-20261116-00001.json" comm="find" denied_mask="d"
```

### 请你作答

1. 还原这条跨越安全、变更脚本、定时任务、存储、systemd 与网络表象的完整因果链，指出证据 1 的排除项与转折点。
2. 清理 `640` 万小文件为何严禁直接 `rm -rf /var/lib/order-worker/spool/*` ？修完后为何直接 `systemctl start` 仍可能触发 `start-limit-hit` ？
3. 给出彻底防复发的四维治理动作及第一反应禁令。

> [!example]- 参考推理（点击展开）
> **1. 完整六环因果链与排除法**
> - **排除项** ：`available 19.2 GiB` 排除 OOM，`%idle 94.5%` 排除 CPU/I/O 饱和，`df -h /var` 仅 `58%` 排除数据块耗尽。
> - **传导链（安全 → 脚本 → 存储 → systemd → 网络表象）** ：
>   1. **AppArmor 拦截（Ch 09）** ：加固启用 `order-cleanup` 强制策略却漏放 `unlink`（`denied_mask="d"`），清理被内核 MAC 拦死。
>   2. **退出码 `0` 陷阱（Ch 14）** ：脚本吞掉 `stderr` 并硬写 `exit 0` ，掩盖连续 6 天清理失败。
>   3. **inode 耗尽（Ch 06）** ：`639.8` 万个 `210 B` 小文件吃光 `/var` 全部 `655.36` 万个 inode（`IFree=0`）。
>   4. **服务锁死与 502（Ch 10 / 07）** ：`api-server` 建锁文件报 `ENOSPC` 闪退，撞上 `StartLimitBurst` 锁死；`:8080` 无监听致网关报 `ECONNREFUSED` → `502` 。
>
> **2. 百万级小文件清理红线与解锁**
> - **禁 `rm -rf spool/*`** ：通配符展开超参数上限触发 `E2BIG` 失败，且暴力删除会长时间锁死目录与磁盘。
> - **安全清理** ：留样本后用 `find ... -maxdepth 1 -type f -mtime +1 -delete` 或 `ionice -c 3` 分批限速删除，边删边查 `df -i /var` 。
> - **解除限流锁** ：先执行 **`systemctl reset-failed api-server.service`** 清零失败计数，再 `systemctl start` 并核验 `ss -lnt` 与真实请求。
>
> **3. 防复发治理与第一反应禁令**
> - 修正 AppArmor 策略放行目标目录 `unlink` 并验证审计零拒绝；脚本加 `set -euo pipefail` ，严禁吞 `stderr` 与硬写 `exit 0` 。
> - 监控补齐 `df -i`（`IUse%`）告警与清理任务失败告警。
> - **第一反应不要做什么** ：不要见 502 就盲调网关或关掉全局 AppArmor；不要只看 `df -h` 跳过 `df -i` 。

---

## 综合检验二：VIP 入口响应突增至 1.8 秒且间歇超时，宿主机 CPU 与内存均值均低于 40%

### 现场背景与混合证据包

双机入口 `app-node-01`（`10.20.0.10/24`，8 vCPU，32 GiB，当前持 VIP `10.20.0.100/24`）与健康备机 `app-node-02`（`10.20.0.11/24`）运行核心代理容器 `gateway-proxy`（`:443`）。

大促峰值开启后，客户端同时出现两类异常： **约 `4%` 新建连接直接超时，已连上的请求 `P99` 从 `28 ms` 飙至 `1,820 ms`** 。但 `app-node-01` 大盘显示 CPU 平均仅 `36%` ，可用内存 `15.6 GiB` 。以下是 4 份混合只读证据：

**证据 1：双机 VIP、宿主机概览、磁盘与监听队列**

```text
# app-node-01 持 VIP 10.20.0.100/24；app-node-02 仅持 10.20.0.11/24（正常 BACKUP）
# 宿主机：MemAvailable=15980 MiB | CPU %idle=64.2% | nvme0n1 w_await=0.72ms aqu-sz=0.9

# ss -lnt sport = :443 与 nstat（60 秒增量）
LISTEN  Recv-Q=0  Send-Q=4096  0.0.0.0:443
TcpExtListenOverflows=0  |  TcpExtListenDrops=0  |  TcpExtIPReversePathFilter=0  |  IpExtInNoRoutes=0
```

**证据 2：内核日志、连接跟踪与抓包对照**

```text
# journalctl -k --since "10 min ago"：反复出现 nf_conntrack: table full, dropping packet
# sysctl / conntrack：nf_conntrack_count=65536 / max=65536 | hashsize=16384
# conntrack -S（60 秒净增）：insert_failed=+2840  drop=+2840  early_drop=+1120
# tcpdump -ni eth0 port 443：客户端 SYN 明确到达网卡，约 4% 无任何 SYN-ACK 回复
```

**证据 3：`gateway-proxy` 宿主机 cgroup v2 账本、压力与 `wchan`**

```text
# 容器内按宿主机 8 核启动了 8 个 worker 进程
cpu.max:          200000 100000          # 限额 2 核（100 ms 周期配额 200 ms）
cpu.stat（60 秒）: nr_periods=+600  nr_throttled=+390  throttled_usec=+44200000
cpu.pressure:     some avg10=51.40   full avg10=42.80

memory.max: 2 GiB | memory.high: 1.75 GiB | memory.current: 1.92 GiB（已越过 high！）
memory.stat:      anon=1.80 GiB  file=82 MiB  slab=28 MiB
memory.events（60 秒）: high=+842  max=0  oom_kill=0
memory.pressure:  some avg10=34.20   full avg10=16.80

# worker 进程 wchan 抽样：4813 D gateway-proxy mem_cgroup_handle_over_high
```

### 请你作答

1. 精准定性同时并发的两套独立瓶颈，并用证据排除磁盘、监听队列溢出与 VRRP 脑裂。
2. 为何已丢弃 `2840` 个入站 SYN，而 `ss -lnt` 的 `Recv-Q` 与 `TcpExtListenOverflows` 却全是 `0` ？
3. 给出止损先后顺序、双机同步策略，以及扩容 `nf_conntrack_max` 时绝不可漏的配套参数。

> [!example]- 参考推理（点击展开）
> **1. 双瓶颈精准定性与四项排除依据**
> - **瓶颈一（4% 新建连超时，Ch 08）** ：`nf_conntrack` 表满（`65536/65536`），Netfilter 入口直接丢包（`drop=+2840`），导致部分 SYN 有去无回。
> - **瓶颈二（已连请求 `1.82 s` 尾延迟，Ch 04 / 05 / 12）** ：`gateway-proxy` 在宿主机宽裕假象下同时撞两道 cgroup v2 墙：
>   - **CPU 周期冻结** ：`8` worker 撞 `2` 核配额，65% 周期硬节流，组级 `cpu.pressure full 42.8%` ；
>   - **内存软限停顿** ：`anon` 达 `1.80 GiB` 使总用量越过 `memory.high`（`1.75 GiB`），60 秒触发 `842` 次同步回收限速（`memory.pressure some 34.2%`）。
> - **排除依据** ：`nvme0n1 w_await 0.72 ms` 排除磁盘；仅 `app-node-01` 持 VIP 排除脑裂；`TcpExtIPReversePathFilter=0` 与 `IpExtInNoRoutes=0` 排除路由与 `rp_filter` 丢包；`ListenOverflows=0` 排除全连接溢出。
>
> **2. 为何丢包 2840 个而监听队列计数全是 `0`**
> - 协议栈收包先过网卡驱动（故 `tcpdump` 见 SYN），再过 **Netfilter `PREROUTING` 与 `conntrack` 建表** ，之后才进 TCP 监听队列。
> - `conntrack` 表满在入队之前就把 SYN 扔了，连接未触达 `:443` 队列，故 `Recv-Q` 与 `ListenOverflows` 均为 `0` 。
>
> **3. 分步止损、配套参数与第一反应禁令**
> - **第 1 步（先止连接丢失，Ch 08 / 14）** ：先核对 `app-node-02` 配额；若备机宽裕可降权切 VIP 托底，若双机同配则单变量扩 `nf_conntrack_max`（如 `262144`）。
> - **必配参数** ：扩 `nf_conntrack_max` 须按约 `1:4` 同步调大哈希桶 `/sys/module/nf_conntrack/parameters/hashsize`（如 `65536`）并持久化，防链表过长推高软中断；验收 `drop` 增速归零。
> - **第 2 步（解容器节流，Ch 04 / 05）** ：将 worker 数对齐 `cpu.max` 核数并扩容至 `4` 核，按峰值将 `memory.high`/`max` 扩至 `3 GiB`/`4 GiB` ，验收 `nr_throttled < 2%`、`P99 < 40 ms` 。
> - **第 3 步（双机同口径同步）** ：稳定后把参数与配额同步落地至 `app-node-02` ，防下次切主瞬间复现。
> - **第一反应不要做什么** ：不要凭宿主机大盘宣布健康；不要未核备机配额就盲切 VIP；不要只扩 `nf_conntrack_max` 漏调 `hashsize` 。

---

## 全书收官：Linux 单机四阶段知识全景

从系统分层、引导留证、进程隔离，到内存、存储、网络、安全、systemd、观测、深度追踪与主机高可用，全书 15 章至此完整合拢：

```mermaid
flowchart TD
  accDescr: Linux 全书 15 章四阶段知识收官全景图：第一阶段筑牢系统分层、引导留证、进程调度与隔离地基；第二阶段打通内存、存储与网络三大数据面；第三阶段以安全边界、systemd 服务托管与日志时钟 PSI 观测托稳生产；第四阶段以 USE 方法论、深度追踪、主机高可用安全变更及跨子系统事故串联构成持续反哺体系。

  subgraph P1["第一阶段：主机全景、启动与隔离地基（Ch 01–04）"]
    A1["系统分层 · ELF · 操作纪律 · 启动链与 kdump"]
    A2["任务模型 · 信号 · EEVDF · Namespace 与 cgroup v2"]
  end

  subgraph P2["第二阶段：内存、存储与网络三大数据面（Ch 05–08）"]
    B1["虚拟内存 · 页表 · Page Cache · 回收与 OOM"]
    B2["blk-mq 块层 · VFS/inode · 脏页刷盘与容量对账"]
    B3["协议栈与 TCP 队列 · 策略路由 · nftables 与 conntrack"]
  end

  subgraph P3["第三阶段：安全边界、服务托管与单机观测（Ch 09–11）"]
    C1["DAC/Capabilities/AppArmor/SELinux 与 auditd"]
    C2["systemd Unit/Drop-in · 依赖就绪 · 沙箱与 Timer"]
    C3["journald · logrotate · chrony · sar 与 PSI"]
  end

  subgraph P4["第四阶段：性能定位、高可用与全链路串联（Ch 12–15）"]
    D1["USE · 假空闲穿透 · perf/wchan/ftrace/eBPF"]
    D2["变更可逆性 · VRRP 防脑裂 · GRUB 与快照回滚"]
    D3["跨子系统级联推演 · 无标签证据包定性（本章）"]
  end

  P1 --> P2 --> P3 --> P4
  D3 -.->|沉淀限额、护栏与基线反哺系统地基| P1
```
*图 15-99-01：Linux 全书 15 章知识收官全景图——底层机制决定故障如何传导，观测追踪决定如何抓实证据，高可用与安全变更决定如何体面收场。*

> [!summary] 全书终章寄语
> 成熟的 Linux 基础设施工程师，不会迷信单一监控面板，也不会在证据未齐时盲目重启—— **看报错先追上游因果，看容器先映射宿主机 cgroup，看容量兼顾数据块、inode 与连接表，动手变更前永远焊死只读快照与回退退路。** 带着这套全局心智模型，无论守卫单机 Linux 还是进阶 [Kubernetes](../../Kubernetes/00_简介.md) 与 [AI-Infra](../../AI-Infra/00_学习大纲.md) ，你都已立于坚实底座之上。

全书 15 章至此全部收官；随时可回访 [Linux 学习大纲](../00_学习大纲.md) 与 [00_全书基线与术语速查.md](../00_全书基线与术语速查.md) 速查主定义与排障口径。

> [!info]- 参考资料
> - **Linux 6.8 内核管理文档总览** ：[The Linux Kernel 6.8 Administration Guide](https://docs.kernel.org/6.8/admin-guide/index.html)
> - **cgroup v2 与 PSI 压力规范** ：[Linux Kernel 6.8 Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)、[Pressure Stall Information](https://docs.kernel.org/6.8/accounting/psi.html)
> - **`conntrack` 与 `nftables` 参考** ：[Linux Kernel 6.8 Netfilter Conntrack Sysctl](https://docs.kernel.org/6.8/networking/nf_conntrack-sysctl.html)、[nftables Wiki](https://wiki.nftables.org/)
> - **AppArmor 与 systemd 手册** ：[AppArmor Documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation)、[systemd Manual Pages Index](https://www.freedesktop.org/software/systemd/man/latest/index.html)
> - **Linux 核心系统调用手册** ：[Linux man-pages project — man7.org](https://man7.org/linux/man-pages/index.html)
