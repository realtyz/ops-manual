---
tags:
  - Linux
  - systemd
  - Unit
  - Drop-in
  - daemon-reload
created: 2026-11-21
updated: 2026-11-21
---

# Unit 装载链、优先级与热重载边界

改完 drop-in 里的环境变量、敲完 `systemctl restart api-server.service`，业务行为却纹丝不动；把启动限流参数写进 `[Service]` 小节、`systemd-analyze verify` 退出码返回 `0`，上线后崩溃循环却完全没被拦住——这两类令人抓狂的“改了却没生效”，其实都栽在同一套状态分层上。

这类“明明改了文件却像没改”的困惑，根源几乎都出在同一处： **编辑的磁盘文件、PID 1 内存里的配置视图、以及运行中进程的真实属性，是三份彼此独立的状态。** 把这条装载与刷新链路看透，才能不再靠反复重启碰运气。

---

## 一、从磁盘到进程：配置生效的三层模型

在 systemd 体系里，服务、套接字、定时器、挂载点与资源切片都被抽象为 **Unit（配置单元）** ，由内核启动的第一个用户态进程 PID 1（后文简称 **manager** ）统一解析和托管。

一条配置从写进磁盘到真正作用于业务进程，必须跨过三道边界，且每一层都有独立的只读观测入口：

1. **磁盘合成层（`systemctl cat`）** ：按搜索路径挑出优先级最高的主 Unit 文件，再按字典序叠入同名的 **Drop-in（配置覆盖片段）** ，拼出一份完整文本。
2. **PID 1 内存层（`systemctl show`）** ：manager 解析合成文本，将其转化为内存属性表与依赖图；此后所有拉起、排序、重启与配额决策都以这一层为准。
3. **进程运行层（`/proc/<MainPID>`）** ：manager 在 `fork`/`execve` 拉起进程时，把环境变量、资源上限、身份凭证与沙箱挂载一次性注入新进程。

![systemd Unit 装载优先级、配置生效链路与启动就绪判定对照图](images/fig-10-01-01-systemd-unit-lifecycle.png)
*图 10-01-01：Unit 装载与生效主线——同名文件按目录优先级取最高一份，drop-in 按字典序叠加，经 `daemon-reload` 进入 PID 1 内存，再由 `restart` 拉起新进程（按 `Type=simple` 或 `Type=notify` 判定就绪），而 `reload` 不换 PID、仅触发 `ExecReload=`。*

抓住这三层分工，很多反直觉现象会瞬间清晰： **只改文件不刷新，PID 1 仍是旧认知；只做 `daemon-reload` 不重启，PID 1 变了但旧进程的 `/proc/<MainPID>/environ` 与句柄上限依然停留在启动那一刻；至于 `reload` 则只调用 `ExecReload=` 做应用内热加载，并不会重新注入启动期属性。**

---

## 二、搜索路径优先级与 Drop-in 覆盖、重置语法

### 1. 同名 Unit：只取最高优先级一份，绝不合并

执行 `systemd-analyze unit-paths` 可以看到主机上完整的系统级 Unit 搜索序列。日常排障只需牢记最核心的三级目录，优先级从高到低依次为：

| 优先级 | 目录路径 | 定位与生命周期 | 运维操作准则 |
| --- | --- | --- | --- |
| **最高** | `/etc/systemd/system/` | 管理员本地配置与自启软链，持久保存 | 本地新增、覆盖、drop-in 与 `mask` 均落在此处 |
| **次之** | `/run/systemd/system/` | 运行期临时配置与 generator 产物，重启清空 | 适合临时测试（`edit --runtime`）， **无法覆盖 `/etc`** |
| **最低** | `/usr/lib/systemd/system/` | 发行版软件包的原始 Unit | **严禁直接编辑** ，升级会无声覆盖改动 |

这里有一条最容易违背直觉的规则： **同名主 Unit 文件之间只做整份覆盖，绝不做内容合并。** 只要 `/etc/systemd/system/` 下存在同名文件，`/usr/lib/systemd/system/` 里的原文件就会整份失效。

`systemctl mask <unit>` 正是利用了这条规则：它在 `/etc/systemd/system/` 下创建一条指向 `/dev/null` 的同名软链，把底层发行版 Unit 彻底挡住，使其既无法手动 `start`，也不能被依赖或触发器拉起。相对地，`disable` 只是删除 `[Install]` 生成的自启软链，服务仍可被手动或依赖启动。

### 2. Drop-in 叠加规则与多值键重置语法

想修改发行版服务又不想在软件升级后脱节，标准做法是编写 **Drop-in** 片段。执行 `systemctl edit api-server.service` 会自动在 `/etc/systemd/system/api-server.service.d/` 下创建 `override.conf` 并在保存退出后自动触发 `daemon-reload`。

管理多个片段时，必须掌握三条合成规则：

- **跨目录同名覆盖，异名按字典序叠加** ：`/usr/lib`、`/run`、`/etc` 下的 `<unit>.d/*.conf` 会一起按文件名字典序合并，后加载者覆盖前者；因此建议用数字前缀命名（如 `10-limits.conf`、`20-env.conf`）。若 `/etc` 下存在与 `/usr/lib` 同名的 drop-in 文件，前者会整份屏蔽后者。
- **单值键直接覆盖，多值键默认追加** ：像 `Restart=`、`User=`、`MemoryMax=` 这类单值键，后写的值直接覆盖前值；但 `ExecStart=`、`Wants=`、`Environment=`、`ReadWritePaths=` 属于列表键，在 drop-in 里直接再写一行会 **追加** 而非替换。
- **空赋值清空列表（重置语法）** ：要在 drop-in 里替换 `ExecStart=` 或清空旧的 `Wants=`，必须先写一行等号右侧为空的重置行，再写新值。

```ini
# /etc/systemd/system/api-server.service.d/10-override.conf
[Unit]
# 先清空原 Unit 的 Wants= 列表，再指定新的弱依赖
Wants=
Wants=redis.service

[Service]
# Type=simple/exec/notify 仅允许一条 ExecStart=，替换前必须先置空
ExecStart=
ExecStart=/usr/local/bin/api-server --config /etc/api-server/prod.yaml --workers 4
Environment=APP_ENV=prod
```

如果不先写那一行空的 `ExecStart=`，对于非 `oneshot` 类型的服务，manager 会看到两条 `ExecStart=`，直接把该 Unit 判为语法错误拒绝加载。

---

## 三、配置刷新的四个动作：`daemon-reload`、`daemon-reexec`、`reload` 与 `restart`

修改配置后究竟该跑哪条命令，是运维交接里最容易混用的环节。四条命令各自触达的层级完全不同：

| 动作命令 | 重读磁盘 Unit？ | 重启 PID 1？ | 影响运行中服务进程？ | 典型适用场景 |
| --- | --- | --- | --- | --- |
| `systemctl daemon-reload` | **是** （重跑 generator、重读全部 Unit 与 drop-in、重建依赖图） | 否 | **否** （仅更新 manager 认知，`MainPID` 不变） | 日常新增或修改任意 Unit / drop-in 后的标准动作 |
| `systemctl daemon-reexec` | **是** （序列化状态 → 重执行 PID 1 → 反序列化并 **重新加载全部 Unit 文件** ） | **是** （PID 1 原地 `exec` 新二进制） | **否** （不重启已托管服务，托管中的监听套接字持续保持可达） | 升级 `systemd` 软件包本身让 PID 1 切到新版本，或深度排障时作重型 `daemon-reload` |
| `systemctl reload <unit>` | 否 | 否 | **不换 PID** ，仅执行该 Unit 的 `ExecReload=` 命令 | 应用自身支持热加载业务配置（如 `nginx -s reload`） |
| `systemctl restart <unit>` | 否（只按当前 PID 1 认知重启） | 否 | **是** （停旧进程、拉新进程，`MainPID` 变更，重置 `Result` 与 `NRestarts`） | 修改启动参数、环境变量、`User=`、rlimit 或沙箱项后使之落到进程 |

### 1. 厘清 `daemon-reexec` 的真实行为边界

严格依据 `man 1 systemctl` 官方手册， **`daemon-reexec` 会先序列化 manager 当前运行态，原地重新执行 PID 1 二进制，再反序列化恢复状态并重新加载全部 Unit 文件。**

它相当于一次 **更重型的 `daemon-reload`** ，主要用于升级 `systemd` 自身软件包后让 PID 1 切换到新二进制，或极少数调试场景；执行期间 systemd 托管的监听套接字保持可达。

日常修改 Unit 后只需执行 `daemon-reload` 即可。两者有一个共同边界：都只更新 PID 1 内存态，不会重启已经在运行的业务进程。

### 2. `reload` 不是“无痛版 `restart`”

执行 `systemctl reload <unit>` 前必须确认两件事：

- **没有 `ExecReload=` 会直接失败** ：Unit 未定义 `ExecReload=` 时返回 `Job type reload is not applicable`，绝不静默退化为 `restart`；需要自动回退时用 `reload-or-restart`。
- **应用未捕获 `SIGHUP` 会被直接打死** ：若 `ExecReload=` 发送 `SIGHUP` 而程序未安装信号处理器，默认动作就是终止进程。

判断该用 `reload` 还是 `restart` 只看一条： **配置由进程启动时注入一次，还是运行期由应用自己重读？** `ExecStart=`、`Environment=`、`User=`、`LimitNOFILE=` 与沙箱项均须 `daemon-reload` 后 `restart`。

> [!note] Ubuntu 24.04 LTS 与 RHEL 9 发行版差异提示
> - **Unit 目录** ：两者均已完成 usr-merge，`/lib/systemd/system` 指向 `/usr/lib/systemd/system`，脚本统一写后者即可。
> - **默认自启（Preset）** ：Ubuntu 装包常默认启用守护进程；RHEL 9 策略偏保守，装完服务常需显式执行 `systemctl enable --now`。

---

## 四、静默丢弃陷阱：`systemd-analyze verify` 与 `%` 转义

Unit 文件错误分为两档，排查代价天差地别：

1. **结构性硬错误** ：如 `Type=simple` 写两条未重置的 `ExecStart=`，或路径非绝对路径；`systemd-analyze verify` 报错并返回非零退出码。
2. **未知键或写错小节（静默忽略）** ：如把 `[Unit]` 的 `StartLimitBurst=5` 误写进 `[Service]`，`verify` 只打一行 `Unknown key name ... ignoring.`， **退出码仍为 `0`** ，该保护被悄悄丢弃。

另一类静默坑来自 **说明符（Specifier）** 与变量展开。Unit 里 `%` 是占位符前缀（如模板 `order-worker@.service` 的 `%i` 为实例名，`%n` 为单元名，`%t` 为 `/run`，`%T` 为 `/tmp`），`$` 是变量前缀。

因此 `ExecStart=` 里直接写 `date +%T` 会把 `%T` 静默展开为 `/tmp`。字面 `%` 必须双写为 `%%`，字面 `$` 必须双写为 `$$`。

> [!tip] `verify` 的唯一正确用法：看输出，不看 `$?`
> 对目标 Unit 执行 `systemd-analyze verify <unit>` 会一并加载并校验其全部 `.d/*.conf` drop-in，规范配置应当 **完全沉默** ；只要打印了任何 `ignoring` 警告，就说明有配置被丢弃，切勿把退出码 `0` 当合格。

---

## 五、现场实证：四步核清配置落到了哪一层

假设在 `app-node-01` 上为 `api-server.service`（`MainPID=2418`）添加了 drop-in 修改 `APP_ENV=prod`，但业务毫无变化。按下面四步只读命令可迅速锁定断点：

```bash
# 1. 磁盘合成层：确认源文件路径与最终合并文本（只读）
systemctl cat api-server.service

# 2. 静态体检：传 Unit 名一并校验全部 .d/*.conf，盯紧 stderr（只读）
systemd-analyze verify api-server.service

# 3. PID 1 内存层：核对路径、是否待重载与当前生效属性（只读）
systemctl show api-server.service \
  -p FragmentPath -p DropInPaths -p NeedDaemonReload -p Environment -p MainPID

# 4. 进程运行层：读取当前 MainPID 真实持有的环境变量（只读）
tr '\0' '\n' < /proc/2418/environ | grep -E '^(APP_ENV|LOG_LEVEL)='
```

典型排障输出对照：

```text
# systemctl show 关键行
FragmentPath=/usr/lib/systemd/system/api-server.service
DropInPaths=/etc/systemd/system/api-server.service.d/10-override.conf
NeedDaemonReload=no          # 为 yes 说明改了磁盘但尚未 daemon-reload
Environment=APP_ENV=prod     # PID 1 内存已读入新值
MainPID=2418                 # PID 未变

# /proc/2418/environ 过滤输出
APP_ENV=staging              # 进程仍为旧值 -> 只做了 daemon-reload 未 restart
```

对照三层输出，断点立现：`DropInPaths` 与 `NeedDaemonReload=no` 说明前两层已同步，唯独 `/proc/2418/environ` 停留在旧值。

只需在变更窗口执行 `systemctl restart api-server.service`，再核对新 `MainPID` 的 `/proc/<PID>/environ` 即可确认变更落地。

> [!warning] 第一反应不要做什么
> - **不要直接编辑 `/usr/lib/systemd/system/` 原文件** ：升级会覆盖改动，本地修改一律走 drop-in。
> - **不要改完文件不跑 `daemon-reload` 就 `restart`** ：`NeedDaemonReload=yes` 时重启拉起的仍是旧配置。
> - **不要把 `daemon-reexec` 当成免重启更新进程的手段** ：它虽会重新加载所有 Unit，但同样不重启运行中的业务进程。
> - **不要只看 `verify` 退出码 `0` 就放行** ：必须检查是否存在 `Unknown key name ... ignoring`。
> - **不要把 `disable` 当彻底停用** ：它只删自启软链；彻底封禁需 `mask` 并一并处理 `.socket`/`.timer` 触发器。

---

> [!summary] 本篇骨架结论
> 1. 配置生效分三层：磁盘合成（`systemctl cat`）、PID 1 内存属性（`systemctl show`）与进程实态（`/proc/<MainPID>`）；同名主 Unit 按 `/etc` > `/run` > `/usr/lib` 取最高一份不合并，drop-in 按字典序叠加，替换列表键须先空值重置。
> 2. `daemon-reload` 刷新 PID 1 认知但不重启进程；`daemon-reexec` 会序列化状态、重执行 PID 1 并重新加载全部 Unit（相当于重型 `daemon-reload`，多用于 systemd 升级）；启动期注入的属性必须经 `restart` 才进入进程。

理顺了配置如何安全、无误地装进 PID 1 并落到进程，下一个棘手问题接踵而至：当 `api-server.service` 依赖数据库与缓存时，明明同时写了 `Requires=` 和 `After=`，为什么开机或联动重启时依然偶发连接被拒？下一篇 [依赖关系、启动顺序与就绪判定](02_依赖关系、启动顺序与就绪判定.md) 我们拆开 systemd 的编队逻辑与就绪协议。

> [!info]- 参考资料
> - **Unit 搜索路径、Drop-in 合并与说明符规范** ：[systemd.unit(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
> - **`daemon-reload`、`daemon-reexec`、`edit` 与 `mask` 权威语义** ：[systemctl(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
> - **Unit 静态校验与路径观测工具** ：[systemd-analyze(1) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
> - **PID 1 全局默认配置（`system.conf`）** ：[systemd-system.conf(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-system.conf.html)
