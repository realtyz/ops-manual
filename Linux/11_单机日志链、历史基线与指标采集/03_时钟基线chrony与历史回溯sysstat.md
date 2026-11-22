---
tags:
  - Linux
  - 时间同步
  - chrony
  - PTP
  - sysstat
  - sar
created: 2026-11-22
updated: 2026-11-22
---

# 时钟基线 chrony 与历史回溯 sysstat

上午九点接到业务报障：“昨晚凌晨三点十五分接口卡了半分钟。”你立刻登录主机敲下 `top` 和 `vmstat` ，CPU 空闲 96%，一切风平浪静；好不容易翻出上下游两台主机的日志准备拼时间线，却发现下游报“收到超时请求”的时间竟然比上游发请求早了 4 秒。

这里同时踩中了单机观测最致命的两块短板： **时间轴失真（分不清谁先谁后）** ，以及 **缺乏事前历史采样（拿此刻的实时工具去猜昨晚的故障）** 。这一篇把时钟同步基线（`chrony` 与高精密 PTP 入口）和本机历史回溯（`sysstat`/`sar`）完整拉通。

---

## 一、墙上时钟 vs 单调时钟：时钟跳变为何毁掉排障时间线

一台 Linux 主机内部同时跳动着不止一块表，对排障最重要的是分清 **墙上时钟** 与 **单调时钟** ——它们的根本差别不在精度，而在 **会不会被外界改动或向后回跳** ：

| 时钟类型 | POSIX 接口 | 会不会跳变 | 核心用途 | 典型误用后果 |
| --- | --- | --- | --- | --- |
| **墙上时钟（Realtime）** | `CLOCK_REALTIME` | **会变** ：NTP 步进、闰秒或人工 `date -s` 均可令其前跳或倒退 | 跨主机日志对齐、指标采样时间戳、TLS 证书有效期校验 | 拿它做两次相减算请求耗时，遇时钟回拨直接算出 **负延迟** |
| **单调时钟（Monotonic）** | `CLOCK_MONOTONIC` | **绝不回跳** ：自开机起单调递增（频率仅受微调） | 计算超时/耗时、同次启动内事件因果排序 | 离开本机或跨重启失去绝对日历含义，不能直接跨机比对 |

内核与 systemd 在多处观测接口里把两块表 **并排记录** ，排障时必须认准各自字段：

| 数据来源 | 墙上时钟字段 | 单调时钟字段 | 排障判读技巧 |
| --- | --- | --- | --- |
| **`journald`** | `__REALTIME_TIMESTAMP`（μs） | `__MONOTONIC_TIMESTAMP`（μs） | 同次 boot 内若墙钟倒挂，一律改按单调字段恢复真实先后顺序 |
| **systemd 单元** | `ActiveEnterTimestamp` | `ActiveEnterTimestampMonotonic`（μs） | 用 `/proc/uptime` 减去单调值，才能分辨“开机即起”还是“刚刚重启” |
| **内核全局** | `date` 与 `/proc/stat` 的 `btime` | `/proc/uptime` 第一列（s） | 核对主机实际连续运行时间，不受系统墙钟被修改干扰 |

时钟一旦失去同步或运行期发生粗暴步进（step），会连环污染四类现场： **跨机日志因果颠倒** （把果当成因）、 **TLS 握手报 `certificate is not yet valid` 或提前过期** 、 **定时任务漏跑或同一分钟触发两次** ，以及数据库与分布式锁的租约误判。

---

## 二、`timedatectl` 与 `chrony` 同步诊断，以及 PTP 概念入口

排查时间线之前，先花五秒确认主机时钟是否可信。很多故障复盘绕远路，正是因为把“服务在跑”误当成了“时间已准”。

### 1. 识破 `timedatectl` 最大陷阱：`active` 不等于 `synchronized`

执行 `timedatectl` 时，必须把下面两行分开读：

- **`NTP service: active`** ：只说明时间同步守护进程正在运行，哪怕防火墙把 UDP 123 端口全拦了、一个回包也没收到，它照样显示 `active` 。
- **`System clock synchronized: yes`** ：这才是内核 `adjtimex(2)` 确认时钟已锁定的核心标志。一旦此项为 `no` ， **在修好对时之前，绝不可拿该机的墙上时钟与其他节点拼先后顺序** 。

> [!note] Ubuntu 24.04 与 RHEL 9 的默认对时客户端差异
> - **Ubuntu 24.04 LTS** ：默认预装轻量 SNTP 客户端 **`systemd-timesyncd`** （用 `timedatectl timesync-status` 查 `Packet count`）；生产通常换装 **`chrony`** （`/etc/chrony/chrony.conf`，原生单元 `chrony.service`，兼容别名 `chronyd.service`）。
> - **RHEL 9 / Rocky 9** ：默认启用 **`chrony`** （`/etc/chrony.conf`，单元 `chronyd.service`）。切勿在同一主机同时运行两套对时服务互相争改时钟。

### 2. 读懂 `chronyc tracking` 与 `chronyc sources -v`

**`chrony`** 是现代 Linux 主流网络时钟同步套件（守护进程 `chronyd(8)` + 管理工具 `chronyc(1)`），相比传统 `ntpd` 收敛更快，且能更好地应对虚拟机时钟漂移与间歇性网络抖动。

排查同步质量只需盯紧两条命令的核心字段：

1. **`chronyc tracking`（看本机时钟健康度）** ：
   - **`Reference ID` 与 `Stratum`** ：当前锁定的上游源与层级；`Stratum` 为 `0` 或源为空代表脱锁。
   - **`System time` 与 `Last offset`** ：本机相对上游源的当前偏差及最近一次修正量。
   - **`Frequency`** ：晶振自然频偏（ppm）；持续飙到数百 ppm 常提示宿主机调度抢占或晶振异常。
   - **`Root dispersion` 与 `Leap status`** ：前者为累计最大误差上界；后者正常为 `Normal` ，出现 **`Not synchronised`** 即未同步。
2. **`chronyc sources -v`（看上游源选优与可达性）** ：
   - **状态符号 `S` 列** ：`^*` 为主选源，`^+` 为合格候选，`^-` 为剔除源， **`^?` 为不可达或未同步** 。
   - **`Reach` 列（8 位八进制寄存器）** ： **`377`** （`11111111`）代表最近 8 次轮询全通； **`0`** 代表彻底失联（优先查 UDP `123` 防火墙）。

### 3. 步进（Step）与调频微调（Slew）

修正时间偏差有两种方式： **步进（step）** 直接拨表瞬间对齐，但会制造时间回跳或断层； **调频微调（slew）** 则微调走速平滑追齐，不产生跳变。

标准配置 `makestep 1.0 3` 正是两者的折中：仅在 `chronyd` 启动后前 3 次更新且偏差超 `1.0` 秒时允许 step，运行期一律平滑 **slew** ，守住“时间永不倒流”的底线。

### 4. 高精密基础设施入口：PTP（IEEE 1588）

常规软件 NTP 受网卡队列、内核协议栈抖动与上下行链路不对称制约，跨机同步精度通常落在 **几百微秒到数毫秒** ，足以覆盖绝大多数互联网业务排障。

在金融低延迟撮合、强一致分布式数据库与高精度单向时延遥测中，毫秒级误差远远不够。此时基础设施会启用 **PTP（Precision Time Protocol，IEEE 1588）** 。

支持硬件时间戳的网卡在物理层打点，向内核暴露 **PHC（PTP Hardware Clock，`/dev/ptp0`）** 。通过 `linuxptp`（`ptp4l` + `phc2sys`）或把 `refclock PHC /dev/ptp0` 接入 `chronyd` ，可将跨机精度压进 **亚微秒乃至百纳秒级** 。

---

## 三、`sysstat` / `sadc` / `sar` 本地历史回溯体系

时间轴对齐之后，第二个问题是“怎么看见昨晚三点发生了什么”。核心原则只有一句： **实时观测工具（`top`、`vmstat(8)`、`iostat`）永远看不到过去；历史复盘只能依赖事前采集。**

顺带留意一个高频口径坑：`vmstat 1 2` 与 `iostat 1 2` 的 **首行均为开机以来均值** ，从第二行起才是瞬时采样（详尽联查见 [CPU 与内存子系统的经典观测联查](../12_性能分析方法论与经典子系统观测/03_CPU与内存子系统的经典观测联查.md) ）。

Linux 单机最轻量的本地历史记录仪是 **`sysstat`** 工具集。它在底层串起“定时采集 → 二进制落盘 → 按窗回放”三条环节：

```mermaid
flowchart LR
  accDescr: sysstat 本地历史采样与回溯链路，systemd 定时器每 10 分钟拉起 sa1/sadc 读取内核计数写入 saDD，每日由 sa2 归档摘要，排障时通过 sar 按时间窗查询或 sadf 导出。
  A["sysstat-collect.timer · 默认每 10 分钟 *:00/10"] --> B["sa1 / sadc 采样 · 读取 /proc 内核计数器"]
  B --> C["二进制落盘 · /var/log/sysstat/saDD"]
  C --> D["sar 按窗口历史回溯 · -u / -r / -b / -n DEV / -q"]
  C --> E["sadf -d 导出 CSV （注意恒定 UTC）"]
```
*图 11-03-01：`sysstat` 本地历史采集与回放主线——装了软件包仍须确认采集定时已启用且落盘在保留期内，排障前务必先核验 `saDD` 文件与 `HISTORY=`。*

部署和排障 `sysstat` 须核实三项落地项（RHEL 9 配置位于 `/etc/sysconfig/sysstat` 、数据在 `/var/log/sa/`）：

1. **采集开关与定时器** ：核查 `/etc/default/sysstat` 中 `ENABLED="true"` 与 `systemctl is-active sysstat-collect.timer` ；默认每 10 分钟采样（`*:00/10`），可经 drop-in 调密周期。
2. **保留天数 `HISTORY=`** ：位于 `/etc/sysstat/sysstat` 。Ubuntu 默认 `HISTORY=7` ，文件名为 `sa<DD>`（当月日期 `01–31`；超 28 天按 `YYYYMM` 归档），生产建议设为 `28` 或 `30` 。
3. **验证目录真在增长** ：`ls -lh /var/log/sysstat/` 确认当天 `sa<DD>` 的 mtime 随每 10 分钟刷新——历史采集失效常静默无报错，必须事前巡检。

### 高频 `sar` 历史复盘视图与必看字段

复盘昨晚故障时段时，配合 `-f /var/log/sysstat/sa<DD>` 指定日期、`-s HH:MM:SS -e HH:MM:SS` 框定窗口，顺着五大子命令逐层扫描即可快速锁定异常维度：

| 子命令 | 观测资源 | 核心必看字段与异常判据 |
| --- | --- | --- |
| **`sar -u`** | CPU 占比 | `%user`（业务算力）、`%system`（内核开销）、 **`%iowait`** （等盘空闲）、 **`%steal`** （宿主机抢占） |
| **`sar -r`** | 内存与缓存 | `kbmemfree`、`kbavail`（可用内存趋势）、`kbbuffers`、`kbcached`、`kbdirty`（脏页突增常先于卡顿） |
| **`sar -b` / `-d`** | 块 I/O 吞吐与设备 | `-b` 看 `tps`/`bread/s`/`bwrtn/s` 全局读写突发；`-d -p` 看具体设备 `await` 与 `%util` |
| **`sar -n DEV`** | 网卡吞吐与错包 | `IFACE`、`rxpck/s`、`txpck/s`、`rxkB/s`、`txkB/s`；联动 `-n EDEV` 查 `rxdrop/s`、`txdrop/s` |
| **`sar -q`** | 运行队列与负载 | `runq-sz`（可运行等待队列长度）、`plist-sz`、`ldavg-1/5/15`、`blocked`（`D` 态阻塞任务数） |

> [!warning] 极易踩坑的时区口径差异：`sar` vs `sadf -d`
> **`sar -s/-e` 按本机当前时区解释查询窗口** ，而 **`sadf -d` 导出的时间戳恒定为 UTC** （不跟随 `TZ`）。
> 在 `Asia/Shanghai`（`+08:00`）主机上，`sar -s 03:00:00` 查的是凌晨三点，同一采样在 `sadf -d` 里却印着前一天 `19:00:00 UTC` ；跨工具拼图前务必先统一时区。

---

## 四、现场实证：`app-node-01` 时钟核验与凌晨故障回溯

假设 `app-node-01` 在 2026-11-22 凌晨 03:10 出现过短暂卡顿，上午九点登录现场，按以下只读命令同时验清时钟基线与历史资源轨迹：

```bash
# 1. 验证时间基线：先看 synchronized，再查 chronyc 偏差与上游源可达性
timedatectl | grep -E 'Local time|Time zone|synchronized|NTP service'
chronyc tracking
chronyc sources -v | tail -n +3

# 2. 确认 sysstat 历史采集正常且有当天数据文件，核对保留期 HISTORY
systemctl is-active sysstat-collect.timer
grep -E '^HISTORY=' /etc/sysstat/sysstat
ls -lh /var/log/sysstat/sa22

# 3. 锁定 03:00–03:30 窗口，联合扫描 CPU、队列阻塞、内存脏页与块 I/O
LC_ALL=C sar -u -q -f /var/log/sysstat/sa22 -s 03:00:00 -e 03:30:00
LC_ALL=C sar -r -b -f /var/log/sysstat/sa22 -s 03:00:00 -e 03:30:00
LC_ALL=C sar -n DEV -f /var/log/sysstat/sa22 -s 03:00:00 -e 03:30:00 | grep -E 'IFACE|eth0'
```

典型健康时钟与异常历史回溯快照对照：

```text
# chronyc tracking 健康基线：已锁定 Stratum 2 源，偏差亚毫秒级，Leap status Normal
Reference ID    : 0A140002 (ntp-core-01.internal)
Stratum         : 2
System time     : 0.000284102 seconds slow of NTP time
Last offset     : -0.000041205 seconds
Frequency       : 11.420 ppm fast
Root dispersion : 0.000812410 seconds
Leap status     : Normal

# chronyc sources 关键行：^* 代表主选源，Reach=377 表示连续 8 次轮询全部成功
^* ntp-core-01.internal   1   6   377    42   -120us[ -161us] +/-  480us
^+ ntp-core-02.internal   1   6   377    39   +180us[ +180us] +/-  620us

# sar -u 与 -q 回溯（03:10 出现明显 %iowait 与 blocked 尖峰）
03:00:01        CPU     %user     %nice   %system   %iowait    %steal     %idle
03:10:01        all     14.20      0.00      6.15     42.80      0.00     36.85   # I/O 等待飙高
03:20:01        all      9.40      0.00      3.10      1.20      0.00     86.30   # 随后恢复正常

03:00:01      runq-sz  plist-sz   ldavg-1   ldavg-5  ldavg-15   blocked
03:10:01            3       418      6.42      2.85      1.20         7   # 7 个任务处于 D 态阻塞
```

> [!warning] 第一反应不要做什么
> - **不要在 `System clock synchronized: no` 时下跨机因果结论** ：先检查 `chronyc sources` 的 `Reach` 与防火墙，本机内先用 `journald` 单调时间戳排序。
> - **不要对运行中的生产数据库主机直接执行 `chronyc makestep` 或 `date -s` 猛调时钟** ：时间回跳会击穿事务顺序、缓存过期与连接租约，运行期偏差应交由 `chronyd` 平滑 slew 追齐。
> - **不要在事故过去几小时后拿当前 `top` 证明“昨晚没出问题”** ：实时工具没有记忆，也不要把 `vmstat 1 2` 的第一行开机均值当成当前瞬时负载。
> - **不要把 `sadf -d` 的 UTC 时间戳直接和本地时区日志拼接** ：先对齐时区再画时间线。

---

> [!summary] 本篇骨架结论
> 1. 跨机对账用墙钟（`CLOCK_REALTIME`），耗时与本机因果排序用单调钟（`CLOCK_MONOTONIC`）；确认时钟可信要看 `System clock synchronized: yes` 与 `chronyc tracking`/`sources`（`^*`、`Reach=377`），亚微秒级基础设施可接入 PTP `/dev/ptp0`。
> 2. 历史复盘全靠事前采集：`sysstat` 由 `sysstat-collect.timer` 驱动 `sadc` 写入 `saDD`，保留期由 `HISTORY=` 控制；复盘时用 `sar -u/-r/-b/-n DEV/-q` 联合定位，并严防 `sadf -d` 恒定 UTC 的时区错位。

`sar` 的 10 分钟采样能帮我们迅速抓出“凌晨 03:10 发生过明显 I/O 等待与 `D` 态堆积”，但它也有盲区：如果两次 10 分钟采样之间只卡了 5 秒，或者利用率看着只有 35% 业务却在疯狂超时，怎么抓出短脉冲资源争抢？单机指标又该如何安全暴露给外部监控？下一篇 [PSI 压力停顿与单机指标暴露边界](04_PSI压力停顿与单机指标暴露边界.md) 我们来补齐最后一块拼图。

> [!info]- 参考资料
> - **`chrony` 配置与 `makestep`/`refclock PHC` 手册** ：[chrony.conf(5) — chrony project](https://chrony-project.org/doc/latest/chrony.conf.html)
> - **`chronyc` 同步状态与源查验手册** ：[chronyc(1) — chrony project](https://chrony-project.org/doc/latest/chronyc.html)
> - **系统时间与同步状态查询命令** ：[timedatectl(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)
> - **POSIX 墙钟与单调时钟规范** ：[clock_gettime(2) — Linux manual page](https://man7.org/linux/man-pages/man2/clock_gettime.2.html)
> - **Linux 内核硬件时间戳与 PTP 基础设施文档** ：[Linux Kernel 6.8 Timestamping & PTP](https://docs.kernel.org/6.8/networking/timestamping.html)
> - **`sar` 历史查询与 `sadf` 导出手册** ：[sar(1)](https://man7.org/linux/man-pages/man1/sar.1.html) · [sadf(1)](https://man7.org/linux/man-pages/man1/sadf.1.html)
> - **`sadc` 采集器与 `sysstat` 保留配置** ：[sadc(8)](https://man7.org/linux/man-pages/man8/sadc.8.html) · [sysstat(5)](https://man7.org/linux/man-pages/man5/sysstat.5.html)
> - **实时虚拟内存统计首行开机均值规范** ：[vmstat(8) — Linux manual page](https://man7.org/linux/man-pages/man8/vmstat.8.html)
