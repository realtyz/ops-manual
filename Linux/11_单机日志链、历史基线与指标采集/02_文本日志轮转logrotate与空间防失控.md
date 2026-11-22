---
tags:
  - Linux
  - 日志
  - logrotate
  - 磁盘空间
  - lsof
created: 2026-11-22
updated: 2026-11-22
---

# 文本日志轮转 logrotate 与空间防失控

凌晨告警群跳出 `/var` 磁盘使用率 `98%` 。值班同学登录节点一看，业务配置的日志轮转分明已经跑过，目录下躺着 `api.log` 与 `api.log.1` ——可诡异的是，新的 `api.log` 始终是 `0` 字节，旧归档 `api.log.1` 却每秒都在涨；等他心急火燎地 `rm -f` 删掉旧归档，回头再敲 `df -h` ，可用空间依然一动不动。

这类“切了文件不写新、删了文件不释放”的经典悬案，根源都出在 **VFS 文件描述符与 inode 解耦** ，以及轮转触发链路被当成了黑盒。这一篇把 `logrotate` 的执行机制、两种切分策略与轮转失效后的空间对账彻底讲透。

---

## 一、`logrotate` 不是常驻进程：触发链路与四层排障

很多人以为 `logrotate` 是个常驻后台实时盯住日志大小的守护进程，这是第一个认知错位。 **`logrotate` 是一个按周期短时拉起的批处理工具** ：触发那一刻读完配置、切完符合条件的文件、更新状态账本就立刻退出。

在 Ubuntu 24.04 LTS 与 systemd 255 体系下，它由 `logrotate.timer` 每日定时拉起 `logrotate.service`（传统的 `/etc/cron.daily/logrotate` 脚本开头会检测到 systemd 环境并主动退让，避免重复执行）：

```mermaid
flowchart TD
  accDescr: logrotate 从 systemd 定时触发到读取全局与子目录配置、按周期或体积条件切分归档、刷新状态文件并执行 postrotate 通知进程重开句柄的完整执行链。
  A["logrotate.timer 每日触发"] --> B["拉起 logrotate.service"]
  B --> C["读取 /etc/logrotate.conf 与 /etc/logrotate.d/*"]
  C --> D{"是否满足周期或体积条件？"}
  D -- "否" --> E["跳过并记录检查日期"]
  D -- "是" --> F["重命名归档 · 淘汰旧份 · 压缩"]
  F --> G["执行 postrotate 通知写入进程重开 fd"]
  G --> H["更新 /var/lib/logrotate/status"]
```
*图 11-02-01：`logrotate` 周期执行链路——只有同时通过定时触发、服务执行、条件判定与 `postrotate` 重开句柄四道关卡，一次文本日志轮转才算真正闭环。*

遇到“日志涨了好几天却没轮转”时，切忌跳过层次直接猜原因。顺着下面 **四层判据链** 自顶向下排查，一分钟就能精准定界：

| 排查层级 | 只读核查入口 | 真正说明的问题 | 高频误判陷阱 |
| --- | --- | --- | --- |
| **1. 计时器层** | `systemctl list-timers logrotate.timer` | 定时器是否处于启用与排队状态 | **`LAST` 有值不等于本轮成功跑过** ，它可能来自跨重启持久化的旧 stamp |
| **2. 服务层** | `systemctl show logrotate.service -p ExecMainStartTimestamp -p ExecMainStatus` | 本次开机内服务是否真的被拉起执行及退出码 | 漏查 `journalctl -u logrotate.service` 里的权限或语法报错 |
| **3. 条件层** | `ConditionTimestampMonotonic` 与 `systemd-analyze condition` | `ConditionACPower=true` 等前置条件是否挡住启动 | **`ConditionResult=no` 须同看 `ConditionTimestampMonotonic`** ：为 `0` 表示从未求值，不是失败 |
| **4. 产物层** | `/var/lib/logrotate/status` 与归档文件 mtime | 各路径上次成功轮转的日期与实际产物 | 新机器首次轮转前 status 文件尚不存在属正常，不可据此反推配置报错 |

把这四层拆开后，很多误判立刻解开：新启主机若尚未到次日 `00:00` 触发点，`ConditionTimestampMonotonic=0` 且 `ConditionResult=no` 只是“从未运行过的默认值”，而非被电源条件拦截。

---

## 二、`create` + `postrotate` vs `copytruncate` 的底层取舍

当 `logrotate` 判定某份日志该切分时，面临一个绕不过去的底层问题： **业务进程此刻正握着这个文件的文件描述符（fd）持续写入。**

回顾第 06 章的 VFS 机制：进程打开文件后，内核维护的 fd 指向的是底层 **inode** ，而不是目录里的文件名。只要把文件 `rename` 改名或新建同名文件，目录里的名字映射换了新 inode， **持有旧 fd 的进程浑然不觉，依然死盯着旧 inode 写入** 。

围绕这个解耦事实，`logrotate` 提供了两条截然不同的轮转路线：

| 对比维度 | `create` + `postrotate`（标准首选） | `copytruncate`（降级兜底） |
| --- | --- | --- |
| **切分动作** | 原文件改名为 `.1`，按指定权限新建同名空文件（ **新 inode** ） | 先整份复制原文件到 `.1`，再把原文件截断清零（ **inode 不变** ） |
| **写入方感知** | 必须由 `postrotate` 发信号（如 `SIGHUP`/`SIGUSR1`）通知重开 fd | 写入方完全无感知，无需发信号 |
| **数据完整性** | **零丢行** （重开瞬间前落旧档、后落新档，无缝衔接） | **存在丢行窗口** ：复制完成到执行 `truncate` 之间新写入的行会永久丢失 |
| **磁盘与 I/O 代价** | `rename` 为元数据原子操作， **毫秒级、几乎零额外 I/O** | 复制 GB 级大日志产生 **双倍磁盘写入与瞬时双倍空间占用** |
| **典型失效形态** | 缺 `postrotate` 或信号无效 → **新日志永远 0 字节，旧归档持续膨胀** | 瞬时高写入丢关键错误行；或在磁盘余量不足单份日志体积时复制失败 |

由此得出检验轮转配置的 **铁律** ：只要应用支持热重开（如 `rsyslog` 响应 `SIGHUP`、`nginx` 响应 `SIGUSR1`）， **一律首选 `create` + `postrotate`** ；仅当程序彻底不支持重开时才退回 `copytruncate` ，并接受其丢行窗口与双倍空间代价。

### 必配的四枚护航指令

- **`sharedscripts`** ：通配符匹配多份日志时，整组切完 **只发一次重载信号** ，避免反复打扰服务进程。
- **`delaycompress`** ：配合 `compress` 将 `.1` 延后一轮压缩，给异步重开句柄留安全窗。
- **`missingok` 与 `notifempty`** ：文件暂不存在时不报错，空文件不白白消耗保留份数。
- **`maxsize` 与 `su <user> <group>`** ：`daily` 叠加 `maxsize 500M` 可在单日刷屏时提前切分；目录归非 root 属主时须配 `su` ，否则 `logrotate(8)` 因安全策略拒绝轮转。

---

## 三、用 `logrotate -d` 安全演练，拒绝 `-f` 破坏保留账本

排查或新增轮转规则时，一线最容易犯的操作失误是随手敲 `logrotate -f /etc/logrotate.d/app` 反复验证。强制执行 `-f` 有两个常被低估的破坏性副作用：

1. **消耗 `rotate N` 保留额度** ：每强跑一次 `-f` 都会顺移归档并提前删掉最老一份日志；配 `rotate 3` 时连测三次就会清空过去三天的历史。
2. **篡改 `/var/lib/logrotate/status` 时间戳** ：把账本刷新为“刚刚轮过”，导致后续定时任务跳过本该执行的轮转。

> [!tip] 演练与排障一律优先用 `-d`（干跑模式）
> `logrotate -d /etc/logrotate.d/api-server` 完整推演规则与脚本却 **绝不改任何文件与状态** 。注意 `-d` 输出走 **stderr** ，过滤或翻页务必带 `2>&1` 。

---

## 四、空间防失控：轮转失效后的 `lsof +L1` 对账与三层防线

如果一份活跃日志的 `create` 规则忘了配 `postrotate` ，或者有人急着腾空间手工 `rm -f` 删掉了进程正在写的旧归档，后果马上出现：随着时间推移，旧归档达到 `rotate N` 上限被 `logrotate` 删除，文件名消失了，但业务进程依然紧握着那个已删文件的 fd 继续狂写！

此时目录树彻底看不见这个隐身大文件，出现典型的 **`df` 暴涨、`du` 找不着** 现象。其底层四类空间差值成因与完整对账方法已在第 06 章 [挂载命名空间、容量边界与空间对账](../06_块设备、存储栈与文件系统/03_挂载命名空间、容量边界与空间对账.md) 中系统展开，回到日志轮转现场，排障闭环只需抓牢三条动作：

1. **三账同查定性** ：先看 `df -hT /var/log`（块容量）与 `df -i /var/log`（防海量小归档耗尽 inode），再比对 `du -xh --max-depth=1 /var/log` ；若 `df` 与 `du` 差值巨大，立刻锁定“已删未释放句柄”。
2. **精准锁定持有进程** ：运行 `sudo lsof +L1 /var/log`（遵循 `lsof(8)` 语义，列出硬链接数小于 `1` 的已打开文件）或扫描 `/proc/*/fd` 中带 `(deleted)` 标记的软链，一眼看清 PID、文件大小与原文件名。
3. **优雅释放而非暴力强杀** ：向持有者发送约定的重开日志信号（如 `systemctl reload` 或 `kill -HUP`）令其关闭旧 fd、打开新 inode；只有进程不支持重开时才按变更流程平滑重启。 **切勿直接 `kill -9`** ，也不要继续胡乱 `rm` 其他可见日志。

要从根源杜绝日志打垮整台主机，单靠 `logrotate` 远远不够，必须守住 **三层保留防线 + 独立分盘** ：

| 防线层次 | 控制核心变量 | 核心抓手 | 缺失后果 |
| --- | --- | --- | --- |
| **第一层：应用产出层** | 日志产生速率（MB/s） | 生产严禁常开 `debug`；高频成功日志降级或抽样 | 异常刷屏几小时写爆数百 GiB，后两层怎么裁都追不上 |
| **第二层：结构化收集层** | `journald` 总量与留存 | `SystemMaxUse=`、`SystemKeepFree=`、`MaxRetentionSec=` | 沿用默认比例在小盘或大盘上均可能偏离预期 |
| **第三层：文本归档层** | 自有/rsyslog 文本份数 | `logrotate` 的 `rotate`/`maxsize`/`compress` + **独立 `/var/log` 分区** | 日志写满根分区 `/` 直接导致 SSH 登录、systemd 与审计连环瘫痪 |

---

## 五、现场实证：规范配置与 `app-node-01` 轮转排障

下面先给出一份 `app-node-01` 上经得起生产检验的 `/etc/logrotate.d/api-server` 模板：

```text
# /etc/logrotate.d/api-server
/var/log/api-server/*.log {
    daily                           # 按天轮转
    maxsize 500M                    # 单日若超 500M 提前切分（需配合定时频率）
    rotate 14                       # 保留最近 14 份归档
    dateext                         # 用日期后缀代替纯数字，便于按天检索
    missingok                       # 目录暂时无日志时不报错
    notifempty                      # 0 字节空文件不浪费保留额度
    compress                        # 使用 gzip 压缩旧归档
    delaycompress                   # 延后一轮压缩，给进程重开 fd 留安全窗
    create 0640 apiuser apigroup    # 切分后按最小权限建新文件（新 inode）
    su apiuser apigroup             # 匹配非 root 属主目录，避免安全拒执行
    sharedscripts                   # 整组 *.log 切完只发一次重载信号
    postrotate
        # 优雅通知服务重开日志句柄；比直接 restart 零中断、比 copytruncate 零丢行
        /usr/bin/systemctl kill -s HUP api-server.service >/dev/null 2>&1 || true
    endscript
}
```

当现场怀疑轮转异常或磁盘未释放时，按以下只读命令序列即可一举证伪：

```bash
# 1. 干跑推演配置（绝不改文件与状态；注意调试信息走 stderr，需 2>&1）
sudo logrotate -d /etc/logrotate.d/api-server 2>&1 | grep -E 'considering|rotating|error|postrotate'

# 2. 四层链路核验：定时器、服务执行时间与条件求值时间戳
systemctl list-timers logrotate.timer --no-pager
systemctl show logrotate.service -p ExecMainStartTimestamp -p ExecMainStatus -p ConditionResult -p ConditionTimestampMonotonic
systemd-analyze condition 'ConditionACPower=true'

# 3. 核对新旧日志 inode 是否已切换，以及主进程 fd 究竟指着哪个 inode
stat -c '%n | inode=%i | size=%s' /var/log/api-server/app.log /var/log/api-server/app.log-* 2>/dev/null | head -n 3
ls -l /proc/$(systemctl show -p MainPID --value api-server.service)/fd | grep api-server

# 4. 空间对账：容量、inode 与已删未释放句柄同屏核对
df -hT /var/log; df -i /var/log
sudo lsof +L1 /var/log
```

典型异常现场输出对照（一眼看出 `postrotate` 缺失引发的漏释）：

```text
# stat 输出：新日志已换新 inode 但始终 0 字节
/var/log/api-server/app.log          | inode=2621504 | size=0
/var/log/api-server/app.log-20261122 | inode=2621488 | size=481920140

# lsof +L1 输出：归档被淘汰删除后，进程仍死握旧 fd 占据 18.4 GiB
COMMAND     PID    USER   FD   TYPE DEVICE    SIZE/OFF NLINK    NODE NAME
api-server 2418 apiuser    7w   REG  259,3 19756849562     0 2621412 /var/log/api-server/app.log-20261108 (deleted)
```

> [!warning] 第一反应不要做什么
> - **不要在磁盘告急时直接 `rm -rf /var/log/*`** ：既释放不了活跃进程持有的空间，又会亲手毁掉故障取证与目录权限结构。
> - **不要用 `logrotate -f` 反复测试生产规则** ：每次强制执行都会顶掉一份最老归档并篡改 status 时间戳，演练请一律用 `-d`。
> - **不要把 `ConditionResult=no` 当成条件拦截失败** ：先看 `ConditionTimestampMonotonic` 是否为 `0`（从未求值）。
> - **不要因为嫌写 `postrotate` 麻烦而全盘采用 `copytruncate`** ：高写入日志会持续在截断窗口丢行并制造双倍 I/O 尖刺。

---

> [!summary] 本篇骨架结论
> 1. `logrotate` 是定时拉起的批处理任务而非常驻进程；排查“未轮转”按计时器 → 服务执行时间戳 → 条件求值时间戳 → 状态产物四层定界，干跑一律用 `logrotate -d`（stderr）。
> 2. `create` + `postrotate`（发 `SIGHUP`/`SIGUSR1` 重开 fd）兼顾零丢行与低 I/O，是生产首选，配齐 `sharedscripts`、`delaycompress` 与 `su`；若因漏重开或手工 `rm` 导致空间不降，用 `lsof +L1` 找 `(deleted)` 持有者并优雅重开句柄。

把 `journald` 与文本日志轮转都兜稳后，单机事件日志已经做到“不丢、不爆盘”。但排障时很快会撞上另外两座大山：两台主机日志时间对不上谁先谁后，以及“昨晚三点卡顿”现在看 `top` 毫无痕迹。下一篇 [时钟基线 chrony 与历史回溯 sysstat](03_时钟基线chrony与历史回溯sysstat.md) 我们来立住统一时间轴与本地历史回溯能力。

> [!info]- 参考资料
> - **`logrotate` 命令行参数（`-d`、`-f`、状态文件）** ：[logrotate(8) — Linux manual page](https://man7.org/linux/man-pages/man8/logrotate.8.html)
> - **轮转指令权威语义（`create`、`copytruncate`、`sharedscripts`、`delaycompress`、`su`）** ：[logrotate.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/logrotate.conf.5.html)
> - **定位已删未释放打开文件句柄（`+L1`）** ：[lsof(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lsof.8.html)
> - **进程文件描述符目录语义（`/proc/<pid>/fd`）** ：[proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html)
> - **systemd 定时器与条件求值校验** ：[systemd.timer(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
> - **`systemd-analyze condition` 条件验证工具** ：[systemd-analyze(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
