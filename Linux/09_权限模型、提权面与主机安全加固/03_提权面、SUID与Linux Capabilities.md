---
tags:
  - Linux
  - SUID
  - sudoers
  - Capabilities
  - 最小特权
created: 2026-11-22
updated: 2026-11-22
---

# 提权面、SUID与Linux Capabilities

如果一台 Linux 主机只有“普通用户毫无特权”和“`root` 拥有一切”两档开关，运维很快就会陷入两难：一个 Web 网关只想绑 `443` 端口，或者巡检工具只想发 ICMP 探针，难道就必须把整个服务跑成 `root`？

更隐蔽的风险藏在巡检里：运维跑了 `find / -xdev -type f -perm -4000 | wc -l`，数量仍是 `13`，便签字放行——却浑然不知系统少了一个自带工具，同时 `/usr/local/bin` 多出一个未知的 `4755` 二进制。

要把“全量 root 运行”的旧习改掉并堵住提权暗道，必须看清整张 **提权面（Privilege Escalation Surface）** ，摸透 SUID、`sudoers` 与 **Linux Capabilities** 。

---

## 一、什么是“提权面”：SUID 只是冰山一角

**提权面** 是主机上所有能把普通身份转换为更高特权（尤其是 UID `0`）的路径集合。它们平时完全静默，只在被滥用或与历史基线做 `diff` 时暴露：

| 提权通道类别 | 典型风险形态 | 核心只读核查入口 |
| --- | --- | --- |
| **SUID / SGID 二进制** | 磁盘常驻 `4755`/`2755` 程序，漏洞即提权 | `find / -xdev -type f -perm /6000` |
| **文件 Capabilities** | 存于 `security.capability` xattr，`ls -l` 无痕迹 | `getcap -r /` |
| **`sudo` / `su` 授权** | 过宽 `ALL` 或 `NOPASSWD` 配合可逃逸命令 | `sudo -l -U <user>`、`visudo -c` |
| **root 可写执行链** | `cron`、Unit `ExecStart` 或 `PATH` 目录被非 root 可写 | `find /etc/cron* /usr/local/bin -perm -0002` |
| **凭据与动态链接** | 未受限 `authorized_keys`、`/etc/ld.so.preload` 劫持 | 巡检密钥并确认 `ld.so.preload` 不存在 |
| **内核与容器特权** | `--privileged` 容器、宿主机目录直挂、非特权 BPF | 容器参数与 `sysctl` 安全基线 |

---

## 二、SUID/SGID 生效条件与“多一个比有多少个重要”

传统九位 `rwx` 之外有三位特殊权限位（八进制首位 `4`/`2`/`1`）：

| 特殊位 | 八进制与符号 | 作用于文件 | 作用于目录 |
| --- | --- | --- | --- |
| **SUID** | `4`（属主位 `s`/`S`） | `execve()` 时将 `euid` 切换为文件属主 | Linux 忽略目录上的 SUID |
| **SGID** | `2`（属组位 `s`/`S`） | `execve()` 时将 `egid` 切换为文件属组 | **并非提权** ：新建对象继承目录属组 |
| **Sticky** | `1`（other 位 `t`/`T`） | 普通文件上忽略 | 仅文件属主、目录属主或 `root` 可删改 |

大写 `S`/`T` 表示底层 `x` 位未打开；目录上的 SGID 仅用于团队协作继承属组，排查提权面应盯紧 **普通文件（`-type f`）** 。

### 1. 设了 `4755` 却不生效？`execve(2)` 的四条硬门槛

SUID/SGID（及文件 Capabilities）在 **`execve(2)`** 时生效，必须同时满足四条—— **任一不满足即静默忽略且不报错** ：

1. **必须是 ELF 可执行文件** ：Linux 明确忽略 `#!` 脚本上的 SUID/SGID 与文件能力（实际执行的是解释器），永远是 **“设得上、不生效”** 。
2. **挂载点不含 `nosuid`** ：带 `nosuid` 的文件系统上，SUID/SGID 与文件能力一并失效。
3. **进程未置位 `no_new_privs`** ：容器与 systemd `NoNewPrivileges=yes` 会永久封死子进程树提权。
4. **未被非特权进程 `ptrace` 跟踪** ：防调试器借跟踪 SUID 进程篡改内存提权。

另有两个高频细节： **`chown` 会清掉 SUID/SGID 位** ，顺序须先 `chown` 再 `chmod`；当 `euid != ruid` 时内核会禁止 core dump（受 `fs.suid_dumpable` 控制），防止泄露特权内存。

### 2. 基线差分巡检：“多一个”比“有多少个”重要

巡检 SUID 有两大误区：一是把 **`-perm -4000`** 错写成精确匹配 **`-perm 4000`** （会漏掉几乎所有 `4755`）；二是只比总数不比清单——数量不变可能藏着“一增一减”。

规范做法是固化 **`find / -xdev -type f -perm /6000`** 与 **`getcap -r /`** 两份排序清单并逐行 `diff`。发现新增项立刻反查包归属：Ubuntu 用 `dpkg -S <basename>`（适配 `/usr` 合并），RHEL 9 用 `rpm -qf <path>`。 **查不到归属且无变更单，直接按安全事件处置。**

---

## 三、`sudoers` 最小授权与 `visudo` 语法锁

人工临时提权应走 `sudo` 而非共享 root 口令。编辑规则 **严禁直接 `vim /etc/sudoers`** ——语法错误会令全机 `sudo` 瘫痪；务必用 **`visudo -f /etc/sudoers.d/<rule>`** 加锁校验后原子写入（保持 `0440`），再用 `visudo -c` 与 **`sudo -l -U <user>`** 验收最终生效授权。

`sudoers` 的核心风险不在命令数量，而在于 **命令能否逃出它自己** ：

- 编辑器/分页器（`vim`、`less`）：内置 `:!sh` 直接弹出 root shell；
- 解释器/打包检索（`python3`、`find -exec`、`tar`）：单条参数即可执行任意命令；
- 无参数宿主机编排（`docker`、`systemctl`）：`docker run --privileged -v /:/host` 直接接管宿主机。

最小授权须用 `Cmnd_Alias` 写死 **绝对路径与精确参数** （如 `/usr/bin/systemctl restart api-server.service`），并启用 **`Defaults use_pty`** 防终端注入。

审计核查切记： **`sudo` 不是 systemd 服务** ，`journalctl -u sudo` 为空属常态。日志默认经 syslog `authpriv` 落盘 `/var/log/auth.log`（Ubuntu）或 `/var/log/secure`（RHEL 9），具体路径可用 `sudo -V` 核实。

---

## 四、Linux Capabilities：拆解 root 特权的五组掩码

Linux 把 UID `0` 的全量特权拆成四十余项能力位（`0` 到 `kernel.cap_last_cap`，Linux 6.8 为 `40`，共 **41 项** ）。如 `CAP_NET_BIND_SERVICE` 仅允许绑低端口，`CAP_NET_RAW` 仅允许原始套接字（现代 `ping` 正是用它替代了 SUID）。

内核为每个线程维护 **五组能力掩码** ，暴露于 `/proc/<pid>/status`：

| 掩码字段 | 集合名 | 内核语义与边界 |
| --- | --- | --- |
| **`CapPrm`** | **Permitted（允许集）** | 进程允许持有的能力上限；主动丢弃后无法凭空捡回 |
| **`CapEff`** | **Effective（生效集）** | 内核执行系统调用时 **当前实际校验的集合** （`CapPrm` 子集） |
| **`CapInh`** | **Inheritable（可继承集）** | 跨 `execve()` 时与文件可继承位配合传递的能力 |
| **`CapBnd`** | **Bounding（边界集）** | 本进程与 **所有后代进程的不可逆硬上限** ；剔除后永难重获 |
| **`CapAmb`** | **Ambient（环境集）** | 非 root 执行普通二进制时 **跨 `execve()` 自动保留** （须同在 `Prm`/`Inh`/`Bnd`） |

```mermaid
flowchart LR
  accDescr: Linux Capabilities 五组能力集合跨 execve 的合成与边界约束流图，展示 Bounding 硬上限、文件能力 security.capability 与非特权进程 Ambient 集如何计算新进程的 Permitted 与 Effective 集合。
  BND["CapBnd (硬上限) · 剔除即不可逆"] --> INTER["execve() 能力合成"]
  FILE["文件能力 (setcap) · security.capability"] --> INTER
  AMB["CapAmb (非 root 保留) · 须同在 Prm & Inh"] --> INTER
  INTER --> PRM["新 CapPrm (允许上限)"]
  PRM --> EFF["新 CapEff (实际校验生效)"]
```
*图 09-03-01：Capabilities 跨 `execve()` 合成主线——`CapBnd` 封死后代上限，`CapAmb` 让非 root 托管服务携带单项能力运行。*

通过 `setcap cap_net_bind_service=+ep <elf>` 可将能力写入 `security.capability` 扩展属性（`p`=Permitted、`e`=Effective）。

它与 SUID 受完全相同的拦截（脚本无效、`nosuid`/`no_new_privs` 失效）。带能力的二进制必须属 `root` 且不可写，备份时须带 `--xattrs` / `-X` 防丢失。

> [!tip] 警惕“假最小特权”：`CAP_SYS_ADMIN` 几乎等于完整 root
> `CAP_SYS_ADMIN` 涵盖挂载、命名空间与大量内核接口，拿到它几乎等同完整 root；`CAP_DAC_OVERRIDE`、`CAP_SYS_PTRACE` 与 `CAP_SYS_MODULE` 同样可直接提权。最小特权只有收敛到具体窄能力（如 `CAP_NET_BIND_SERVICE`）才有效。

---

## 五、消除全量 root 运行与现场实证

非 root 服务需要监听 `80`/`443` 端口时，按以下优先级选型：

| 优先级 | 方案 | 优势与边界 |
| --- | --- | --- |
| **1（首选）** | 反向代理或 **systemd Socket 激活** | 业务进程全程零特权、零能力（详见第 10 章第 04 篇） |
| **2（推荐）** | systemd `User=` + `CapabilityBoundingSet=` + `AmbientCapabilities=` + `NoNewPrivileges=yes` | 能力随 Unit 声明、升级不丢属性（见 [服务资源约束与安全沙箱](../10_systemd、服务托管与定时任务/03_服务资源约束与安全沙箱.md) ） |
| **3（次选）** | `setcap cap_net_bind_service=+ep <elf>` | 适合非 systemd 独立 ELF，须锁死 `root:root 0755` |
| **4（禁止）** | 全量 `root` 或改 `net.ipv4.ip_unprivileged_port_start=0` | 前者放大沦陷半径，后者为单服务放宽整机门槛 |

在 `app-node-01` 上执行只读提权面核验、`sudoers` 校验与进程 Capabilities 解码：

```bash
# 1. 采集 SUID/SGID 与文件能力清单并做基线 diff 与包反查
find / -xdev -type f -perm /6000 2>/dev/null | sort > /tmp/suid-now.txt
getcap -r / 2>/dev/null | sort > /tmp/caps-now.txt
diff -u /var/backups/baseline/suid-base.txt /tmp/suid-now.txt
dpkg -S /usr/bin/ping                  # Ubuntu 按 basename 查，RHEL 9 用 rpm -qf

# 2. 核验 sudoers 语法与 ops 最终生效授权
sudo visudo -c && sudo -l -U ops

# 3. 观测 api-server（PID 3104）的五组 Capabilities 掩码并解码
grep -E '^(Uid|NoNewPrivs|Cap)' /proc/3104/status
capsh --decode=0000000000000400        # 也可用 getpcaps 3104 直接解码
```

典型输出与字段解读：

```text
# 现代发行版 ping 已改用细粒度文件能力
/usr/bin/ping cap_net_raw=ep

# sudoers 验收：仅放行精确服务重启，无通配与可逃逸命令
/etc/sudoers: parsed OK
User ops may run the following commands on app-node-01:
    (root) /usr/bin/systemctl restart api-server.service

# PID 3104 能力验收：非 root（1001）、已锁 NoNewPrivs、掩码精准收敛为单比特 0x400
Uid:	1001	1001	1001	1001
NoNewPrivs:	1
CapInh:	0000000000000400
CapPrm:	0000000000000400
CapEff:	0000000000000400
CapBnd:	0000000000000400
CapAmb:	0000000000000400
0x0000000000000400=cap_net_bind_service
```

> [!warning] 第一反应不要做什么
> - **不要发现未知 SUID 就直接 `chmod 755` 或删除** ：应先保全 `stat`、SHA256 与包反查证据再隔离。
> - **不要只比 `find -perm -4000 | wc -l` 计数** ：必须全清单 diff，并同步核查 `getcap -r /`。
> - **不要给 `#!` 脚本设 SUID/`setcap`，也不要先 `chmod 4755` 后 `chown`** ：前者无效，后者清零 SUID。
> - **不要批 `NOPASSWD: ALL` 或 `vim`/`docker` 免密** ：等同无门槛交出完整 root。

梳理完提权面与 Capabilities 模型后，本篇核心收束如下。

> [!summary] 本篇骨架结论
> 1. 提权面涵盖 SUID/SGID、文件能力、`sudoers`、root 可写执行链与密钥入口；巡检核心是 **清单 diff + 包反查** ，“多一个”远比“有多少个”重要。
> 2. SUID 与文件能力仅对 ELF 生效，遇脚本、`nosuid`、`no_new_privs` 或 `ptrace` 静默忽略；`sudoers` 须经 `visudo` 校验并锁死精确参数。
> 3. Capabilities 用 `CapPrm`/`CapEff`/`CapInh`/`CapBnd`/`CapAmb` 五组掩码拆解 root 特权；非 root 服务应首选反向代理/Socket 激活或 systemd 能力属性，彻底告别全量 root。

即便进程已降权且零能力，应用漏洞仍可借合法身份横跳敏感文件。如何叠加强制护栏与可追溯审计？下一篇 [强制访问控制MAC、沙箱与审计留痕](04_强制访问控制MAC、沙箱与审计留痕.md) 我们补齐主机安全的最后一块拼图。

> [!info]- 参考资料
> - **Linux Capabilities 五组集合与能力清单** ：[capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
> - **`execve()` 对 SUID/SGID、`#!` 脚本与 `no_new_privs` 的语义** ：[execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html)
> - **文件能力查询与设置手册** ：[getcap(8)](https://man7.org/linux/man-pages/man8/getcap.8.html) · [setcap(8) — Linux manual page](https://man7.org/linux/man-pages/man8/setcap.8.html)
> - **进程状态文件 `Uid`/`Cap*`/`NoNewPrivs` 字段定义** ：[proc_pid_status(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html)
> - **`sudoers` 语法规则与 `visudo` 锁机制** ：[sudoers(5)](https://www.sudo.ws/docs/man/sudoers.man.html) · [visudo(8) — Sudo Official Manual](https://www.sudo.ws/docs/man/visudo.man.html)
