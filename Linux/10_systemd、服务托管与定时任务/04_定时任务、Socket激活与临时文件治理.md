---
tags:
  - Linux
  - systemd
  - timer
  - cron
  - socket激活
  - tmpfiles
created: 2026-11-21
updated: 2026-11-21
---

# 定时任务、Socket 激活与临时文件治理

除了常驻后台的业务守护进程，一台生产主机里还有三类“平时看不见、出事最磨人”的对象：凌晨按点触发的定时任务、靠第一个网络请求按需唤醒的 Socket 服务，以及每天悄悄扫地清盘的临时文件规则。

值班时常会连撞三道墙：备份脚本在 SSH 里手工跑百分之百成功，塞进 `/etc/cron.d/` 却每晚无声失败；`ss -lntp` 明明显示端口在监听，`systemctl status` 却是 `inactive (dead)`；`/tmp` 里四十天前改过的文件纹丝不动，服务自己放进去的临时锁文件反倒被清掉了。把这三套机制的原理与边界一次理清，就能彻底告别这类悬案。

---

## 一、`systemd.timer` vs 传统 `cron`：为何手工能跑、定时就翻车

### 1. 传统 `cron` 最常绊倒运维的两道暗坑

“我在终端里刚跑通，怎么放到 crontab 就报错？”——九成以上源于 `cron` 的极简运行环境与特殊语法，而不是调度器本身坏了：

1. **极简环境与默认 `/bin/sh`** ：`cron` 不读 `/etc/profile` 或 `~/.bashrc`，仅保留极窄 `PATH`（常不含 `/usr/local/bin`）、`HOME`、`LOGNAME`、`LANG`、`PWD`（账号家目录）与 `SHELL=/bin/sh`（Ubuntu 上为 `dash`，不认 `[[` 等 Bash 语法）。
2. **命令行中的 `%` 会被截断为换行** ：`crontab(5)` 规定未转义的 `%` 会被替换成换行，后续内容变成标准输入。因此 `date +%F` 会直接截断报错，必须写 `date +\%F` 或把逻辑收进独立脚本。

此外，`cron` 只记录触发行 `CMD (...)`，不收集 stdout/stderr，也不提供 cgroup 限额、关机补跑与防重入（须手写 `flock -n` 加锁）。

### 2. 用 `systemd.timer` 取代脆弱的 `cron` 作业

| 对比维度 | 传统 `cron` | `systemd.timer` + `.service` |
| --- | --- | --- |
| **载体与日志** | 单行命令，仅记触发行，需自行重定向日志 | 触发器与 `Type=oneshot` 解耦，输出原生归入 `journalctl -u <name>.service` |
| **环境与隔离** | 极简 6 项环境，无资源限额与沙箱 | 支持 `Environment=`、`WorkingDirectory=`、`MemoryMax=` 与沙箱 |
| **语法校验** | 写错时间或 `%` 常到半夜才暴露 | 支持 `systemd-analyze calendar` 离线推演触发时刻 |
| **漏跑补偿** | 原生不补跑（须另装 `anacron`） | 对 `OnCalendar=` 配 `Persistent=true` 开机自动补跑一次 |
| **防集群惊群** | 整点并发冲击下游 | 支持 `RandomizedDelaySec=` 均匀打散触发 |
| **重入防护** | 耗时长时易并发重入 | 同一个 `.service` 运行期间天然不会重叠拉起 |

### 3. `systemd.timer` 四个核心指令与易错边界

- **配对与查日志纪律** ：`.timer` 只管触发，真正干活的是配套 `.service`（常保持 `static`）；开机只需 `enable --now <name>.timer`， **查任务报错必须看 `journalctl -u <name>.service`。**
- **`OnCalendar=` 与单调定时器** ：`OnCalendar=` 按本地墙钟日历表达；`OnBootSec=` 与 `OnUnitActiveSec=` 按单调时钟计数，触发时刻随开机时间漂移。
- **`Persistent=true` 的残留陷阱** ：仅对 `OnCalendar=` 生效，时间戳落在 `/var/lib/systemd/timers/stamp-<name>.timer`。下线前须执行 `systemctl clean --what=state <name>.timer`，防止日后复用同名定时器触发意外补跑。
- **`RandomizedDelaySec=` 与 `AccuracySec=`** ：前者在计划时刻后叠加随机延迟防集群惊群；后者默认 `1min` 用于合并唤醒省电，对秒级准点敏感的任务须显式收紧（如 `AccuracySec=1s`）。

```ini
# /etc/systemd/system/order-reconcile.service（仅由 timer 触发，无需 [Install]）
[Unit]
Description=Nightly Order Reconciliation Job

[Service]
Type=oneshot
User=ops
WorkingDirectory=/opt/order-reconcile
ExecStart=/usr/local/bin/order-reconcile --mode daily
MemoryMax=512M
ProtectSystem=strict
StateDirectory=order-reconcile
```

```ini
# /etc/systemd/system/order-reconcile.timer
[Unit]
Description=Run Order Reconciliation Daily at 02:30

[Timer]
OnCalendar=*-*-* 02:30:00
RandomizedDelaySec=10m
AccuracySec=5s
Persistent=true

[Install]
WantedBy=timers.target
```

> [!note] Ubuntu 24.04 LTS 与 RHEL 9 的 `cron` 服务名差异
> Ubuntu 24.04 LTS 默认使用 Vixie cron，对应服务名为 **`cron.service`** （查日志用 `journalctl -u cron`）；RHEL 9 默认使用 `cronie`，服务名为 **`crond.service`** （查日志用 `journalctl -u crond`），并通常配套安装 `cronie-anacron` 承担每日系统例行任务。

---

## 二、Socket 激活：为何端口在听，服务却是 `inactive (dead)`

运维巡检时偶尔会撞见一件怪事：`ss -lntp` 显示某端口正处于 `LISTEN` 状态，但 `systemctl status` 查看对应服务却是 `inactive (dead)`。先别急着当成入侵或幽灵进程——这往往是 systemd 的 **Socket 激活（Socket Activation）** 在工作。

其本质是把“持口监听”和“运行服务”拆成两个 Unit：开机时 PID 1 依 `<name>.socket` 提前绑定端口，此时 `<name>.service` 保持 `inactive` 不占内存。

首个客户端连接到达后，内核在监听队列缓冲连接，PID 1 瞬间拉起 `<name>.service` 并经 `sd_listen_fds(3)` 移交监听描述符，客户端无感知完成建连。

```mermaid
sequenceDiagram
  accDescr: 展示 systemd Socket 激活的按需拉起过程，从开机由 PID 1 绑定监听套接字、服务保持 inactive，到首个客户端连接触发服务启动并接管文件描述符。
  participant C as 客户端
  participant M as PID 1 (systemd)
  participant S as target.service
  Note over M,S: 开机阶段：target.socket 启动，target.service 保持 inactive
  M->>M: bind() 并 listen() 监听端口
  C->>M: 发起首个 TCP 连接（内核缓冲建连队列）
  M->>S: 按需拉起 target.service 并移交监听 FD
  S->>C: 直接 accept() 处理首个及后续请求
```
*图 10-04-01：Socket 激活机制——`.socket` 负责全天候持口监听，`.service` 按需启动，兼顾开机并行解耦、按需省资源与无丢包平滑重启。*

使用和排查 Socket 激活必须掌握两条工程边界：

1. **区分 `Accept=no` 与 `Accept=yes`** ：默认 `Accept=no` 表示拉起一个常驻服务进程接管整个监听套接字并持续处理后续连接；`Accept=yes` 则采用经典 `inetd` 模式，每来一条新连接都动态派生一个模板实例 `<name>@<conn>.service`，只适合极低频管理通道，绝不可用于高并发业务端口。
2. **停用或 `mask` 服务时必须一并处理触发器** ：如果只执行 `systemctl stop` 或 `mask` 对应的 `.service` 而忘了关掉 `.socket`，systemd 会主动警告该服务仍可被 `.socket` 激活——端口继续对外监听，每来一条连接都会撞上一次启动失败。

---

## 三、`tmpfiles.d` 临时文件治理：清理判据与目录归属

很多团队以为 `/tmp` 的文件“只要超过 30 天没改就会被删”，或者“服务器一重启 `/tmp` 必然清空”，结果排查现场屡屡碰壁。这两条认知在现代 Linux 上都必须现场核对，不能凭经验拍板。

### 1. 声明式规则与 `d` / `D` 差异

`systemd-tmpfiles` 按 `/etc/tmpfiles.d/` > `/run/tmpfiles.d/` > `/usr/lib/tmpfiles.d/` 的优先级加载声明式规则，开机由 `systemd-tmpfiles-setup.service` 初始化目录。

周期清理由 `systemd-tmpfiles-clean.timer` 驱动，默认开机 15 分钟后首次执行，此后每 24 小时执行一次。

日常最需分清规则首字母 **`d`** 与 **`D`** ：

- **`d /var/tmp 1777 root root 30d`** ：目录不存在则创建，周期 `--clean` 时按 `Age` 清理过期内容，开机 **不会** 清空。
- **`D /tmp 1777 root root 10d`** ：除周期按 `Age` 清理外，开机 `--remove` 时会 **无条件清空目录内全部旧文件** 。

`/tmp` 重启后是否天然挥发，须用 `findmnt -T /tmp -o TARGET,SOURCE,FSTYPE` 确认其挂载类型（Ubuntu 24.04 LTS 默认落在根文件系统而非 `tmpfs`）。

### 2. 为什么 40 天前修改的文件没被清：`Age` 多时间戳判据

假设规则是 `d /tmp/cache 1777 root root 30d`，用 `touch -d "40 days ago" /tmp/cache/old.dat` 造出老文件后跑清理，文件依然纹丝不动。

根因在 `tmpfiles.d(5)` 的默认老化判据： **未指定前缀时，清理器同时核查 `atime`、`mtime` 与 `ctime`（目录默认忽略 `ctime`），只要任一时间戳比阈值新就放过！**

`touch -d` 把 `mtime` 改到 40 天前，却顺手把 `ctime` 刷新成了此刻。若只需按修改时间清理，应在 `Age` 前加 `age-by` 前缀（如 `m:30d` 只看 `mtime`，亦支持 `a:`、`c:`、`b:`）。

> [!tip] 服务自己的文件不要寄居在 `/tmp`
> 不要为了保住业务临时文件去删改整机 `/tmp` 的 `tmpfiles.d` 规则——那会连带破坏整台主机的临时目录回收。正确归属是：需要跨重启保存的状态用 `StateDirectory=`（`/var/lib/<name>`），仅限运行期有效的套接字与锁文件用 `RuntimeDirectory=`（`/run/<name>`）。

---

## 四、现场实证：三类机制的一键只读核验

在 `app-node-01` 上排查定时任务、Socket 激活与 `/tmp` 清理问题，下面这套只读命令可直接闭环：

```bash
# 1. 离线验证 OnCalendar 语法并推演未来 3 次触发时间（注意本机时区）
systemd-analyze calendar "*-*-* 02:30:00" --iterations=3

# 2. 列出全部定时器状态：盯住 NEXT、LAST、UNIT 与 ACTIVATES（查日志看 ACTIVATES！）
systemctl list-timers --all --no-pager

# 3. 核对 Socket 激活监听归属，排查“端口在听但服务 inactive”
systemctl list-sockets --no-pager

# 4. 只读查看生效的 tmpfiles 规则来源与文件三时间戳，再核对 /tmp 文件系统类型
systemd-tmpfiles --cat-config | grep -E '^[dDqRe].*/tmp'
stat -c "%n | mtime=%y | ctime=%z | atime=%x" /tmp/cache/old.dat
findmnt -T /tmp -o TARGET,SOURCE,FSTYPE
```

典型排障输出对照：

```text
# systemd-analyze calendar 输出：核对归一化表达与时区偏移
  Original form: *-*-* 02:30:00
Normalized form: *-*-* 02:30:00
    Next elapse: Sun 2026-11-22 02:30:00 CST
       (in UTC): Sat 2026-11-21 18:30:00 UTC
       From now: 5h 35min left

# systemctl list-timers 关键行
NEXT                        LEFT     LAST                        PASSED    UNIT                  ACTIVATES
Sun 2026-11-22 02:34:18 CST 5h left  Sat 2026-11-21 02:36:05 CST 18h ago   order-reconcile.timer order-reconcile.service

# stat 三时间戳：mtime 是 40 天前，但 ctime 是今天 -> 默认 age 判据放过该文件
/tmp/cache/old.dat | mtime=2026-10-12 09:00:00 | ctime=2026-11-21 20:10:02 | atime=2026-10-12 09:00:00
```

注意 `list-timers` 里 `NEXT` 为 `02:34:18` 而非 `02:30:00`，这是 `RandomizedDelaySec=10m` 与 `AccuracySec=` 叠加后的正常偏移。若 `NEXT` 与 `LEFT` 为空，则说明定时器未激活或已耗尽。

> [!warning] 第一反应不要做什么
> - **不要定时任务没产物就断定 `cron` 坏了** ：按“触发日志 → 极简环境与 `%` 转义 → 脚本退出码”三层排障。
> - **不要查 `journalctl -u <name>.timer` 找脚本报错** ：实际输出记在 `ACTIVATES` 列的 `.service` 里。
> - **不要卸载 `Persistent=true` 定时器却漏跑 `systemctl clean --what=state`** ：残留印记会在日后触发意外补跑。
> - **不要见端口在听、服务 `inactive` 就手工杀进程** ：先用 `list-sockets` 与 `TriggeredBy:` 核对 Socket 激活。
> - **不要删系统 `/tmp` 清理规则迁就业务文件** ：应迁回 `StateDirectory=` 或 `RuntimeDirectory=`。

---

> [!summary] 本篇骨架结论
> 1. 传统 `cron` 易踩极简环境与 `%` 截断坑；新任务优先用 `systemd.timer` + `oneshot` 服务，借 `Persistent=true`、`RandomizedDelaySec=` 与 `systemd-analyze calendar` 治理。
> 2. Socket 激活由 `.socket` 持口监听、按需拉起 `.service`，排障看 `list-sockets` 与 `TriggeredBy:`，禁用须连同触发器一并处理。
> 3. `tmpfiles.d` 默认要求 `atime`/`mtime`/`ctime` 均老于阈值才清理（精确控制用 `m:30d`）；业务状态与运行期文件不应放在 `/tmp`。

至此，本章从 Unit 装载与热重载、依赖就绪判定、资源约束与安全沙箱，到定时任务、Socket 激活与临时文件治理的四块核心机制全部打通。接下来进入 [systemd 服务故障定位的综合检验](99_systemd服务故障定位的综合检验.md) ，凭 3 套完整脱敏现场证据包脱离实机检验你的综合判断力。

> [!info]- 参考资料
> - **定时器 Unit 规范（`OnCalendar=`、`Persistent=`、`RandomizedDelaySec=`、`AccuracySec=`）** ：[systemd.timer(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
> - **日历事件与时间跨度表达式规范** ：[systemd.time(7) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html)
> - **Socket 激活与文件描述符传递规范** ：[systemd.socket(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html)
> - **临时文件规则语法与 `age-by` 时间戳判据** ：[tmpfiles.d(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/tmpfiles.d.html)
> - **`systemd-tmpfiles` 命令与只读配置检查** ：[systemd-tmpfiles(8) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-tmpfiles.html)
> - **传统 `crontab` 环境与 `%` 转义规则** ：[crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html)
