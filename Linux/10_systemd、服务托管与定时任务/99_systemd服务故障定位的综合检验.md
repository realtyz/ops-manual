---
tags:
  - Linux
  - systemd
  - 故障排查
  - 综合检验
created: 2026-11-21
updated: 2026-11-21
---

# systemd 服务故障定位的综合检验

本篇无需实机环境。下面给出 **3 套完整的脱敏生产现场证据包** ，覆盖 Unit 装载链与句柄生效、依赖假就绪与重启节流、以及 `cron` 与 `systemd.timer` 异常排查全章核心判据。

建议先逐条阅读证据包，写下你的根因定位、修复动作与 **「第一反应不要做什么」** ，再展开折叠块对照参考推理。

---

## 演练一：改了 `/etc/security/limits.conf` 与 drop-in，句柄上限却纹丝不动

### 现场背景与证据包

参考节点 `app-node-01`（Ubuntu 24.04 LTS / systemd 255）上，`api-server.service` 在早高峰持续报 `accept4: too many open files`。

值班同事先改了 `/etc/security/limits.conf` 并确认 SSH `ulimit -n` 变为 `65535`，随后又写 drop-in 执行了 `daemon-reload`，线上仍持续报错。另一位同事提议：“跑一次 `systemctl daemon-reexec` 就能免重启把新上限刷进进程。”

**证据 1：两处配置文件内容**

```text
# /etc/security/limits.conf 末尾新增
* soft nofile 65535
* hard nofile 65535

# /etc/systemd/system/api-server.service.d/10-limits.conf
[Service]
LimitNOFILE=65536
StartLimitBurst=3
StartLimitIntervalSec=60s
```

**证据 2：`systemd-analyze verify` 与 `systemctl show` 输出**

```text
# systemd-analyze verify api-server.service ; echo "exit=$?"
/etc/systemd/system/api-server.service.d/10-limits.conf:3: Unknown key name 'StartLimitBurst' in section 'Service', ignoring.
/etc/systemd/system/api-server.service.d/10-limits.conf:4: Unknown key name 'StartLimitIntervalSec' in section 'Service', ignoring.
exit=0

# systemctl show api-server.service -p FragmentPath -p DropInPaths -p NeedDaemonReload -p LimitNOFILE -p LimitNOFILESoft -p MainPID -p ActiveEnterTimestamp
FragmentPath=/usr/lib/systemd/system/api-server.service
DropInPaths=/etc/systemd/system/api-server.service.d/10-limits.conf
NeedDaemonReload=no
LimitNOFILE=65536
LimitNOFILESoft=65536
MainPID=2418
ActiveEnterTimestamp=Fri 2026-11-20 08:15:10 CST   # 早于本次变更时刻（Nov 21 09:20）
```

**证据 3：当前业务进程真实句柄限制**

```text
# grep 'Max open files' /proc/2418/limits
Max open files            1024                 524288               files
```

### 请你作答

1. 为什么在 `/etc/security/limits.conf` 修改后，SSH 里的 `ulimit -n` 变了，但 `api-server.service` 毫无变化？
2. 根据证据 2 和证据 3，drop-in 里的 `LimitNOFILE=65536` 到底卡在了三层生效链中的哪一层？那位同事提议“跑 `systemctl daemon-reexec` 免重启刷进进程”的说法对不对？`daemon-reexec` 真实会做什么？
3. 为什么 `systemd-analyze verify` 退出码是 `0`，但 `StartLimitBurst=3` 实际上根本没生效？请给出完整的正确修改与验收步骤。

> [!example]- 参考推理
> **1. `limits.conf` 只作用于 PAM 登录会话，对 systemd 服务永远无效**
> - `/etc/security/limits.conf` 由 `pam_limits.so` 读取，SSH 登录经过 `sshd` 的 PAM 会话链，所以终端里 `ulimit -n` 立即生效；但 `api-server.service` 由 PID 1 直接拉起，不经过 PAM 登录会话，因此 `limits.conf` 与它的句柄上限毫无关系。
>
> **2. `LimitNOFILE=65536` 卡在“PID 1 内存层 → 进程运行层”；`daemon-reexec` 不能免重启更新业务进程**
> - 证据 2 显示 `DropInPaths` 已加载、`NeedDaemonReload=no` 且 `LimitNOFILE`/`LimitNOFILESoft` 均已更新为 `65536`，说明前两层（磁盘合成层与 PID 1 内存层）都已完成。
> - 证据 3 显示 `/proc/2418/limits` 仍是默认值（软 `1024`、硬 `524288`），因 **`daemon-reload` 只刷新 PID 1 内存认知，不重启已有进程** 。
> - `daemon-reexec` 也无法免重启改旧进程：据 `man 1 systemctl`，它会序列化状态、重执行 PID 1、反序列化并重新加载全部 Unit（重型 `daemon-reload`），同样不重启运行中的业务进程。
>
> **3. `verify` 退出码 `0` 掩盖了小节写错导致的静默丢弃**
> - `StartLimitBurst=` 与 `StartLimitIntervalSec=` 属 **`[Unit]`** 小节，误写进 `[Service]` 会被静默忽略，而 `verify` 仅打警告仍返回 `0`。
> - **修复动作** ：把两个节流键移回 `[Unit]`，运行 `systemd-analyze verify api-server.service` 确认无任何输出，依次执行 `daemon-reload` 与 `restart`。
> - **验收标准** ：核对新 `MainPID` 的 `/proc/<NewPID>/limits` 软硬均为 `65536`，并用 `systemctl show -p StartLimitBurst` 确认限流生效。
> - **第一反应不要做什么** ：不要改 `limits.conf` 调服务句柄；不要迷信 `daemon-reexec` 能热更新旧进程 rlimit；不要只看 `verify` 退出码。

---

## 演练二：`After=` 与 `Requires=` 配齐，仍因上游假就绪引发级联失败

### 现场背景与证据包

`app-node-01` 补丁重启后，`order-worker.service` 停在 `failed`，上游 `cache-proxy.service` 却是 `active (running)`。

开发发现依赖与顺序已配齐，提出两项“快速修复”：(A) 给 `order-worker` 加 `ExecStartPre=/bin/sleep 5`；(B) 把 `cache-proxy` 改为 `Type=notify`，但保留 `ExecStart=/bin/sh -c "/usr/local/bin/cache-proxy --port 6380 --supervised"`。

**证据 1：两个服务的 Unit 关键片段**

```ini
# /etc/systemd/system/cache-proxy.service
[Unit]
Description=Local Cache Proxy

[Service]
Type=simple
ExecStart=/bin/sh -c "/usr/local/bin/cache-proxy --port 6380"

# /etc/systemd/system/order-worker.service
[Unit]
Description=Order Async Worker
Requires=cache-proxy.service
After=cache-proxy.service

[Service]
Type=exec
ExecStart=/usr/local/bin/order-worker --cache 127.0.0.1:6380
Restart=on-failure
```

**证据 2：合并微秒时间线日志（`journalctl -u cache-proxy.service -u order-worker.service -b -o short-precise`）**

```text
Nov 21 04:00:01.102410 app-node-01 systemd[1]: Started cache-proxy.service - Local Cache Proxy.
Nov 21 04:00:01.105882 app-node-01 systemd[1]: Starting order-worker.service - Order Async Worker...
Nov 21 04:00:01.132019 app-node-01 order-worker[1842]: fatal: dial 127.0.0.1:6380: connection refused
Nov 21 04:00:01.248905 app-node-01 systemd[1]: order-worker.service: Scheduled restart job, restart counter is at 1.
...（后续在 0.6 秒内连续失败 4 次）...
Nov 21 04:00:01.791330 app-node-01 systemd[1]: order-worker.service: Start request repeated too quickly.
Nov 21 04:00:01.791612 app-node-01 systemd[1]: order-worker.service: Failed with result 'start-limit-hit'.
Nov 21 04:00:03.480115 app-node-01 cache-proxy[1816]: cache warm-up done, listening on 127.0.0.1:6380
```

**证据 3：`order-worker.service` 关键属性**

```text
# systemctl show order-worker.service -p ActiveState -p Result -p NRestarts -p RestartUSec -p StartLimitBurst -p StartLimitIntervalUSec
ActiveState=failed
Result=start-limit-hit
NRestarts=5
RestartUSec=100ms
StartLimitBurst=5
StartLimitIntervalUSec=10s
```

### 请你作答

1. 既然 `order-worker.service` 同时声明了 `Requires=` 与 `After=`，为什么开机时依然连不上 `cache-proxy.service`，且最终彻底停止了重试？
2. 逐项评审开发提出的快速修复 (A) 和 (B)：为什么方案 (A) 治标不治本，而方案 (B) 上线后必然触发 `cache-proxy.service` 启动 90 秒超时失败？
3. 给出彻底的根因改造方案，以及线上恢复 `order-worker.service` 的正确命令顺序。

> [!example]- 参考推理
> **1. `Type=simple` 制造假就绪 + 默认 `100ms` 重启间隔撞穿 `StartLimitBurst=5`**
> - `cache-proxy` 是 `Type=simple`，PID 1 在 `04:00:01.102` `fork()` 返回即判 `Started` 并放行 `After=`；而它直到 `04:00:03.480` 才完成预热并监听 `6380`。
> - 下游 `order-worker` 沿用默认 `RestartSec=100ms`，`0.69 s` 内连崩 5 次，立刻撞穿 `[Unit]` 默认节流线（`10s` / `5` 次），以 `start-limit-hit` 停摆。
>
> **2. 评审方案 (A) 与方案 (B) 的致命缺陷**
> - **方案 (A) `sleep 5` 不可靠** ：高负载预热超 5 秒照样翻车，正常启动又白白空等且无探活证据。
> - **方案 (B) 保留 `/bin/sh -c` 必致 `Type=notify` 超时** ：`NotifyAccess=` 默认提升为 `main`（只认 `MainPID`）。
> - 在 `/bin/sh -c` 下 `MainPID` 是 shell，发 `READY=1` 的是子进程 `cache-proxy`，PID 1 会按内核凭证拒收并等满 `90s` 报 `Result=timeout`。
>
> **3. 正确改造与恢复顺序**
> - **上游真就绪** ：去掉 `/bin/sh -c`（或加 `exec`），改为 `Type=notify` 直启 `cache-proxy --port 6380 --supervised`，端口就绪后发 `READY=1`。
> - **下游弹性与退避** ：可按需把 `Requires=` 降为 `Wants=` 配应用重试；`[Service]` 加 `RestartSec=2s`、`RestartSteps=5`、`RestartMaxDelaySec=30s`，`[Unit]` 配 `StartLimitIntervalSec=120s`。
> - **恢复顺序** ：确认上游监听后，依次执行 `systemctl reset-failed order-worker.service` 与 `systemctl start order-worker.service` 并验收日志。
> - **第一反应不要做什么** ：不要盲目放大 `StartLimitBurst=`；不要用 `sleep` 硬等依赖；不要在 `Type=notify` 外套未加 `exec` 的 shell 包装器。

---

## 演练三：`cron` 备份脚本手工可跑却半夜失败，叠加 `systemd.timer` 漏跑排查

### 现场背景与证据包

周日晚 `21:00` 巡检在 `app-node-01` 上同时发现两起定时任务异常：
- 异常一：每日 `02:30` 运行的订单备份任务 `/etc/cron.d/order-backup` 连续三天没有生成归档文件，但运维用 `ops` 账号登录 SSH 手工复制命令行执行，完全成功。
- 异常二：迁移到 systemd 的报表同步任务 `report-sync.timer` 约定每日 `03:00` 执行。周日 `02:50–03:15` 主机曾因机柜维护计划关机，开机后直到晚间巡检该任务始终没有补跑；运维查 `journalctl -u report-sync.timer` 也没看到任何业务报错，并且发现平时它总是在 `03:00:42` 左右才触发，而非准点 `03:00:00`。

**证据 1：`/etc/cron.d/order-backup` 与 `backup-orders.sh` 片段**

```text
# /etc/cron.d/order-backup
30 2 * * * ops /usr/local/bin/backup-orders.sh /data/backups/orders-$(date +%F).tar.zst

# /usr/local/bin/backup-orders.sh 关键行
#!/usr/bin/env bash
OUT="$1"
[[ -n "$OUT" ]] || exit 2
tar -cf - /var/lib/order-worker | zstd -T2 -o "$OUT"    # zstd 位于 /usr/local/bin/zstd
```

**证据 2：`cron` 调度日志与 `report-sync.timer` 配置**

```text
# journalctl -u cron --since "2026-11-21 02:25:00" --until "2026-11-21 02:35:00" --no-pager
Nov 21 02:30:01 app-node-01 CRON[4102]: (ops) CMD (/usr/local/bin/backup-orders.sh /data/backups/orders-$(date +)

# systemctl cat report-sync.timer
# /etc/systemd/system/report-sync.timer
[Unit]
Description=Daily Report Sync Timer

[Timer]
OnCalendar=*-*-* 03:00:00

[Install]
WantedBy=timers.target

# systemctl list-timers report-sync.timer --no-pager
NEXT                         LEFT      LAST                         PASSED         UNIT              ACTIVATES
Mon 2026-11-23 03:00:42 CST  6h left   Sat 2026-11-21 03:00:42 CST  1 day 18h ago  report-sync.timer report-sync.service
```

### 请你作答

1. 指出导致 `/etc/cron.d/order-backup` 手工可跑、定时必败的 **两处叠加根因** （从调度日志的截断线索与运行环境两方面分析）。
2. 针对 `report-sync.timer` 回答三个问题：(a) 为什么周日维护关机错过的 `03:00` 任务开机后没有补跑？(b) 为什么平时触发时刻落在 `03:00:42` 而不是 `03:00:00`？(c) 排查该任务执行失败的 stdout/stderr 日志应该执行什么命令？
3. 如果将 `order-backup` 一并迁移为带补跑能力的 `systemd.timer`，上线与未来下线该定时器时分别有哪些关键动作不能漏？

> [!example]- 参考推理
> **1. `/etc/cron.d/order-backup` 踩中 `%` 截断与极简 `PATH` 两道暗坑**
> - **根因一（`%` 未转义截断命令）** ：证据 2 日志中 `CMD (... orders-$(date +)` 在 `%` 处被截断。`crontab(5)` 把未转义 `%` 当换行符，须写 `\%F` 或把日期生成移入脚本。
> - **根因二（极简 `PATH` 找不到 `zstd`）** ：`cron` 默认 `PATH` 不含 `/usr/local/bin`，`/usr/local/bin/zstd` 在定时执行时会报 `command not found`，且缺少重定向与 `flock` 锁。
>
> **2. `report-sync.timer` 三个现象的机制解释**
> - **(a) 维护后未补跑** ：未配 `Persistent=true`（默认 `false`），关机期间错过的 `03:00` 触发直接跳过。
> - **(b) 稳定偏到 `03:00:42`** ：`AccuracySec=` 默认 `1min`，systemd 在 `[03:00:00, 03:01:00]` 内合并唤醒以省电；准点需求须收紧如 `AccuracySec=1s`。
> - **(c) 日志查错命令** ：执行输出记在 `ACTIVATES` 对应的服务里，应跑 `journalctl -u report-sync.service --since "2 days ago"`。
>
> **3. 迁移上线与未来下线纪律**
> - **迁移上线** ：拆成 `order-backup.service`（`Type=oneshot`、绝对路径命令、配 `MemoryMax=` 与沙箱）与 `order-backup.timer`（`OnCalendar=`、`Persistent=true`）。
> - **启用验证** ：用 `systemd-analyze calendar` 校验后再 `systemctl enable --now order-backup.timer`（`.service` 保持 `static`）。
> - **未来下线动作** ：停用禁用后必跑 `systemctl clean --what=state order-backup.timer` 删掉 `stamp` 文件，防止日后复用同名 timer 意外补跑。
> - **第一反应不要做什么** ：不要见没产物就重启 `cron.service`；不要在 crontab 裸写 `date +%F`；不要查 `.timer` 代替 `.service` 日志。

完成这三套推演后，你已将第 10 章的配置生效链、依赖就绪判定、资源约束沙箱与定时任务排障方法全部落地。下一章可衔接 [单机日志链、历史基线与指标采集](../11_单机日志链、历史基线与指标采集/00_内容大纲.md) ，继续打通单机日志持久化、轮转、时钟基线与历史回溯。

> [!info]- 参考资料
> - **Unit 搜索路径、Drop-in 与 `StartLimit*` 规范** ：[systemd.unit(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
> - **`Type=`、`NotifyAccess=` 与 `Restart*` 权威说明** ：[systemd.service(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
> - **执行环境与 `Limit*=` 资源约束手册** ：[systemd.exec(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
> - **`daemon-reload`、`daemon-reexec` 与 `clean` 语义** ：[systemctl(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
> - **Unit 静态校验工具（`verify`）** ：[systemd-analyze(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
> - **定时器与传统 `crontab` 规范** ：[systemd.timer(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) · [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html)
