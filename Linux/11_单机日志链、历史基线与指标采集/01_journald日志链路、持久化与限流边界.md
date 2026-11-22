---
tags:
  - Linux
  - 日志
  - journald
  - journalctl
  - rsyslog
created: 2026-11-22
updated: 2026-11-22
---

# journald 日志链路、持久化与限流边界

线上故障最让人无力的瞬间，往往不是错误太复杂，而是重启节点后敲下 `journalctl -b -1` ，屏幕却冷冰冰地吐出一句“找不到上一次启动的日志”；又或者高峰期翻看报错，关键的几秒堆栈凭空蒸发，只留下一行不起眼的 `Suppressed 18420 messages` 。

这些“看不见的日志”极少是应用没打印，而是单机日志采集链在 **汇聚入口、持久化落点、容量裁切或限流护栏** 某一环静默截断了证据。这一篇先把单台 Linux 主机的本地可观测性全景立住，再沿 `journald` 主干逐段拆清边界。

---

## 一、单机可观测性全景与日志汇聚通道

在进入具体配置前，先看清一台 Linux 主机内部的全部本地观测链路。主机上的观测数据严格分成两条主线—— **左侧日志链回答“发生了什么”** ， **右侧指标与历史链回答“多严重、何时开始”** ，而底部的 **`chrony` 时间基线** 决定两边的时间戳能不能对齐。

![单台 Linux 主机本地可观测性全景图，左侧展示应用与内核日志经 journald、rsyslog 与 logrotate 的落盘与轮转路径，右侧展示内核 /proc、sysfs、PSI 汇入 sysstat/sar 与 node_exporter 暴露边界，底部以 chrony 统一时间基线](images/fig-11-01-01-host-observability-pipeline.png)
*图 11-01-01：单台 Linux 主机本地可观测性全景——所有排查均先定性证据落在哪条链、是否持久化，再核对时间基线与采样口径。*

回到左侧的 **日志链路** ，一条日志在应用决定“往哪写”的那一刻，就决定了它能被谁收到、自动带上哪些元数据，以及写满后归谁管：

| 写入落点 | 承接组件 | 自动附带的元数据 | 运维必须兜底的责任 |
| --- | --- | --- | --- |
| **stdout / stderr** | systemd 捕获并送入 **journald** | 自动注入单元名、PID/UID、启动 ID 与双时间戳 | 确认持久化目录、容量上限与限流额度 |
| **syslog 套接字** | `journald` 接管 `/dev/log`，按需转 `rsyslog` | 协议自带 `facility`、`severity` 与来源标签 | 核对 `ForwardToSyslog=` 与转发协议可靠性 |
| **应用自有文件** | 应用直写磁盘文件，由 `logrotate` 轮转 | 无结构化内核字段，依赖应用自身格式 | 自行配置轮转、通知重开句柄与独立分盘 |

**`systemd-journald`（简称 `journald`）** 是现代 Linux 系统的结构化日志守护进程。它通过四条入口把零散消息汇聚进统一索引库，并用内核可信字段 `_TRANSPORT` 标明每条日志的真实来路：

- **`stdout`** ：由 systemd 托管服务的标准输出与标准错误流重定向而来，携带 `_SYSTEMD_UNIT` 字段。
- **`syslog`** ：来自 `/run/systemd/journal/dev-log` 套接字（`/dev/log` 指向此处），包含经典 `logger` 与调用 `syslog(3)` 的守护进程。
- **`kernel`** ：直接读取内核环形缓冲 `/dev/kmsg`，捕获驱动、文件系统与 OOM Killer 事件。
- **`audit`** ：通过 Netlink 接管内核审计子系统事件，即便未启用独立 `auditd` 也能保留基础审计留痕。

相比纯文本日志， **`journald` 最大的优势在于内核代填的不可伪造元数据** ：每条记录均携带 `_TRANSPORT`、`_SYSTEMD_UNIT` 与 `_BOOT_ID`（唯一启动标识）。

同时它还附带 `PRIORITY`（`0–7`， **数字越小越严重** ，`0` 为 `emerg`、`3` 为 `err`、`7` 为 `debug`），以及并排的墙钟 `__REALTIME_TIMESTAMP` 与单调钟 `__MONOTONIC_TIMESTAMP` 。

---

## 二、`Storage=` 四值语义与生效配置核对

线上高频的“重启丢日志”，九成源自对 `journald` 持久化默认行为的误解。决定日志写内存还是写磁盘的核心开关是 `journald.conf(5)` 中的 **`Storage=`** ，它有且仅有四个取值：

| `Storage=` 取值 | 实际落盘路径 | 主机重启后的表现 | 典型风险与适用场景 |
| --- | --- | --- | --- |
| **`auto`（默认）** | `/var/log/journal` 存在则落盘； **否则退化至 `/run/log/journal`** | **取决于目录是否存在** | 精简镜像或初始化漏建目录时 **静默退化为内存存储** ，重启即失且零报错 |
| **`persistent`** | 强制落盘 `/var/log/journal`（缺失则自动创建） | 完整保留历史启动记录 | 生产服务器推荐显式设此值，消除目录缺失隐患 |
| **`volatile`** | 仅写入 `tmpfs` 内存路径 `/run/log/journal` | 重启全部清空 | 仅适合无盘节点或严禁本地写盘的受限环境 |
| **`none`** | 不保存任何本地 journal 文件 | 彻底丢弃本地留痕 | 仅保留向前转发（如转往 `rsyslog`）的极端场景 |

核对 `Storage=` 或 `ForwardToSyslog=` 时，一线排障最容易踩进两处配置观测陷阱：

1. **陷阱一：用 `systemctl show systemd-journald -p Storage` 查配置** 。空输出且退出码 `0` 绝不等于“无限制”；`Storage=` 与 `RateLimit*` 是 `journald.conf` 键，并非 Unit 属性。
2. **陷阱二：只翻 `/etc/systemd/journald.conf` 注释行** 。主文件中的 `#ForwardToSyslog=no` 只是上游默认值，发行版常在 `/usr/lib/systemd/journald.conf.d/` 用 drop-in 覆盖它。

> [!tip] 核对 `journald` 生效配置的唯一权威入口
> 永远执行 `systemd-analyze cat-config systemd/journald.conf` 查看全部目录按优先级合并后的最终配置，再用 `ls -ld /var/log/journal` 与 `journalctl --disk-usage` 交叉印证当前实际落点。

修改 `/etc/systemd/journald.conf.d/10-persist.conf` 后，需执行 `systemctl restart systemd-journald`（或在新建 `/var/log/journal` 目录后执行 `journalctl --flush` 将 `/run/log/journal` 中的运行期日志冲刷落盘）。

---

## 三、容量水位、`ACTIVE`/`ARCHIVED` 与限流丢日志

开启持久化只是第一步。如果放任日志无限增长会撑爆根分区，如果配得过紧或撞上限流又会丢掉故障现场。这两道护栏分别由 **容量策略** 与 **限流策略** 兜底。

### 1. 容量水位与 `ACTIVE` / `ARCHIVED` 状态边界

`journald` 对磁盘（`System*`）与内存（`Runtime*`）分别维护独立上限，切勿把磁盘默认值套用到 `volatile` 场景：

| 配置项 | 缺省策略（留空时） | 工程含义与排障要点 |
| --- | --- | --- |
| **`SystemMaxUse=`** | 所在文件系统容量的 **`10%` 且封顶 `4 GiB`** | 小容量根盘上 `10%` 可能过大，大日志盘上 `4 GiB` 又可能仅够存几小时 |
| **`SystemKeepFree=`** | 至少保留所在文件系统 **`15%`** 空闲（封顶 `4 GiB`） | 与 `SystemMaxUse=` 取更严者，防止日志把磁盘拖死 |
| **`RuntimeMaxUse=`** | `/run`（`tmpfs`）容量的 **`10%`** | 仅当日志留在 `/run/log/journal` 时生效 |
| **`MaxRetentionSec=`** | 默认 `0`（不按时间淘汰，纯按容量循环覆盖） | 合规要求“至少留存 30 天”或“严禁超期留存”时须显式配置 |
| **`MaxFileSec=`** | 默认 `1month` | 单个活跃 journal 文件的切分周期，决定封存粒度 |

估算一台业务主机需要为 `journald` 留多少空间，可以直接按峰值写入速率与留存时长做定量估算：

$$
\text{建议 } \texttt{SystemMaxUse} \ge R_{\text{avg}} \times T_{\text{retain}} \times k_{\text{burst}}
$$

假设日均速率 $R_{\text{avg}} = 120\text{ MiB/天}$ 、留存 $T_{\text{retain}} = 14\text{ 天}$ 、突发系数 $k_{\text{burst}} = 2$ ，则需约 $3.3\text{ GiB}$ ，且须保证所在分区越过 `SystemKeepFree=` 门槛。

journal 文件分 **`ACTIVE`（写入中）** 与 **`ARCHIVED`（已封存）** 两态。`--vacuum-size` 与 `--vacuum-time` **只删 `ARCHIVED` 文件** ；若需裁当前大文件须先 `--rotate` 。

切记 **`--vacuum-*` 会永久销毁历史日志** ，绝非无害的只读清理命令。

### 2. 限流护栏：`RateLimit*` 丢日志判据

为了防止某个陷入死循环的进程每秒刷出数万行报错把磁盘和 CPU 打死，`journald` 内置了按服务（cgroup）独立计数的限流器：

- **全局默认值** ：`RateLimitIntervalSec=30s`、`RateLimitBurst=10000` ，且 `journald` 会按所在分区剩余空间自动微调突发倍率。
- **丢弃留痕判据** ：超限消息静默丢弃，窗口结束时由 `systemd-journald` 写入：`Suppressed N messages from <unit>` 。
- **精细化调优** ： **切勿将全局限流设为 `0`** 撤掉防风暴护栏；确需放宽单服务额度时，在其 Unit drop-in 中独立配 **`LogRateLimitIntervalSec=`** 与 **`LogRateLimitBurst=`** 。

---

## 四、`journalctl` 精准检索与 `rsyslog` 转发边界

日志保住了，排障时还要能快速锁定起点，而不是对着几百万行盲目 `grep` 或用 `tail -f` 漏掉第一条根因报错。

### 1. `journalctl` 高频排障组合

日常只读取证建议记住五个黄金过滤器：

- **按启动次序跨重启取证** ：先用 `journalctl --list-boots` 列出已落盘启动记录，再用 `-b -1` 直达上次启动；它走 `_BOOT_ID` ， **不受时钟漂移干扰** 。
- **按服务与级别收窄** ：`-u api-server.service -p err` 只看 `err`（3）及以上（`0–3`）；内核事件用 `-k`（带墙钟且支持跨重启）。
- **时间窗与标准格式** ：`--since`/`--until` 按本机时区过滤；跨机对齐加 `-o short-iso-precise` ，查 `_TRANSPORT` 或单调钟用 `-o json-pretty` 。

### 2. `rsyslog` 转发边界：单机出站该守住什么

很多主机同时运行 `journald` 与 `rsyslog` ，两者并非互斥而是分工协作： **`journald` 擅长本机结构化索引与快速检索，`rsyslog` 擅长落盘经典 `/var/log/*.log` 文本文件与向远端日志中心转发** 。

在单机边界内，需要掌握两条核心事实：

1. **推转发与主动拉取（`ForwardToSyslog` vs `imjournal`）** ：开启 `ForwardToSyslog=yes` 后由 `rsyslog` 的 `imuxsock` 接管推送（低开销）；改用 `imjournal` 直读库文件字段更全，但高并发 CPU 开销更高。
2. **出站报文与传输可靠性** ：遵循 **RFC 5424** 的 syslog 报文自带时区偏移时间戳、结构化数据（如 `timeQuality`）与优先级 **`<PRI>`** ：

$$
\text{PRI} = \text{facility} \times 8 + \text{severity}
$$

例如 `facility=1`（`user`）、`severity=3`（`err`）编码为 `<11>` 。在 `rsyslog.conf(5)` 中单 `@` 为 **UDP** ，双 `@@` 为 **TCP** 。

**UDP 丢包在发送端零报错感知** （对端无人监听仍返回成功）；关键日志出站应走 **TCP + TLS** 或 **RELP** 并配本机磁盘队列。远端平台索引留存属中心治理，本章不展开。

> [!note] Ubuntu 24.04 与 RHEL 9 的默认链路差异
> - **Ubuntu 24.04 LTS** ：默认结合 `imuxsock` 与 `journald` 转发（以 `systemd-analyze cat-config` 为准），文本日志落在 `/var/log/syslog` 与 `/var/log/auth.log`。
> - **RHEL 9 / Rocky 9** ：默认由 `rsyslog` 的 `imjournal` 直接拉取 journal，写入 `/var/log/messages` 与 `/var/log/secure`。排障前永远先核对本机生效配置。

---

## 五、现场实证：`app-node-01` 单机日志链只读核验

在参考主机 `app-node-01` 上排查“重启丢日志”或“日志截断”，按以下五条只读命令即可在 30 秒内完成全链路定性：

```bash
# 1. 查看合并后的 journald 生效配置（绝不用 systemctl show 替代）
systemd-analyze cat-config systemd/journald.conf | grep -E '^# /|^(Storage|SystemMaxUse|SystemKeepFree|MaxRetentionSec|RateLimit|ForwardToSyslog)'

# 2. 核对持久化目录是否存在、当前落盘体积与已保留的启动次数
ls -ld /var/log/journal /run/log/journal 2>&1
journalctl --disk-usage
journalctl --list-boots --no-pager

# 3. 检查最近 24 小时是否发生过 journald 限流丢日志
journalctl _COMM=systemd-journal --since "24 hours ago" | grep -i "Suppressed"

# 4. 精准提取 api-server 上一次启动的错误日志（带时区偏移与微秒）
journalctl -u api-server.service -b -1 -p err -o short-iso-precise --no-pager

# 5. 查看单条日志完整结构化字段（核对 _TRANSPORT 与双时间戳）
journalctl -u api-server.service -n 1 -o json-pretty --no-pager
```

典型排障输出与判据解读：

```text
# systemd-analyze cat-config 关键输出：后加载的 drop-in 覆盖主文件注释默认值
# /etc/systemd/journald.conf
# /etc/systemd/journald.conf.d/10-persist.conf
Storage=persistent
SystemMaxUse=4G
MaxRetentionSec=14day
RateLimitIntervalSec=30s
RateLimitBurst=10000

# journalctl --disk-usage 与 --list-boots：确认日志确实落在磁盘且跨重启保留
Archived and active journals take up 1.8G in the file system.
-2 8f1a2b... Thu 2026-11-12 04:10:02 CST—Mon 2026-11-16 09:42:11 CST
-1 3c9d4e... Mon 2026-11-16 09:42:45 CST—Sat 2026-11-21 22:15:08 CST
 0 9a7b1c... Sat 2026-11-21 22:15:40 CST—Sun 2026-11-22 09:20:01 CST

# 限流告警铁证：出现此行说明该服务在 30 秒内打爆额度，中间日志已被永久丢弃
2026-11-22T03:11:30+0800 app-node-01 systemd-journald[412]: Suppressed 18420 messages from order-worker.service
```

> [!warning] 第一反应不要做什么
> - **不要用 `systemctl show systemd-journald -p Storage` 返回空就判定没有配置限制** ：该命令只读 Unit 属性，不读 `journald.conf` 键。
> - **不要在尚未留证时执行 `journalctl --vacuum-size` 或 `--vacuum-time`** ：它会永久销毁 `ARCHIVED` 历史日志，让后续复盘彻底失去上下文。
> - **不要见到 `Suppressed N messages` 就把全局 `RateLimitBurst` 设为 `0`** ：撤掉全局护栏会导致异常进程打满磁盘，应先治刷屏根因或仅对单个 Unit 配 `LogRateLimit*`。
> - **不要在排查历史问题时只开 `tail -f`** ：实时尾部看不到故障爆发瞬间的第一条报错，应优先用 `-b`、`-u` 与 `--since`/`--until` 定位起点。

---

> [!summary] 本篇骨架结论
> 1. `journald` 经 `_TRANSPORT` 汇聚 `stdout`、`syslog`、`kernel`、`audit` 四路日志并注入不可伪造元数据；生效配置必须通过 `systemd-analyze cat-config systemd/journald.conf` 读取。
> 2. `Storage=auto` 在 `/var/log/journal` 缺失时会静默退化至内存目录 `/run/log/journal` 导致重启即丢；生产主机应显式落地 `Storage=persistent`、`SystemMaxUse=` 与 `MaxRetentionSec=`，并警惕 `Suppressed N messages` 限流截断。

结构化日志放进 `journald` 后已有自身水位兜底，但 `/var/log/*.log` 与业务自有文本日志并不归它管。为什么切完文件后新日志却始终为空、磁盘纹丝不动？下一篇 [文本日志轮转 logrotate 与空间防失控](02_文本日志轮转logrotate与空间防失控.md) 继续拆解轮转链。

> [!info]- 参考资料
> - **`journald` 持久化、容量与限流权威说明** ：[journald.conf(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
> - **`journalctl` 检索、跨启动与裁剪手册** ：[journalctl(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
> - **结构化日志可信字段规范（`_TRANSPORT`、双时间戳）** ：[systemd.journal-fields(7) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.journal-fields.html)
> - **合并生效配置核验工具** ：[systemd-analyze(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
> - **Unit 级日志输出与独立限流配置** ：[systemd.exec(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
> - **Syslog 协议标准（PRI、时间戳与 `timeQuality`）** ：[RFC 5424 — The Syslog Protocol](https://datatracker.ietf.org/doc/html/rfc5424)
> - **`rsyslog` 输入模块与转发配置文档** ：[rsyslog Documentation — Configuration & Modules](https://www.rsyslog.com/doc/)
