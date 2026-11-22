---
tags:
  - Linux
  - AppArmor
  - SELinux
  - seccomp
  - Landlock
  - auditd
created: 2026-11-22
updated: 2026-11-22
---

# 强制访问控制 MAC、沙箱与审计留痕

前面三篇把“身份入口、文件五道闸门、提权面收敛”全部扎紧了，但还有一道致命裂缝没堵住：假如 Nginx 已经以非 root 的 `www-data` 身份运行且零 Capabilities，可应用代码出现路径遍历漏洞，攻击者照样能用 `www-data` 合法读遍所有全局可读配置，或往 `www-data` 属主目录写入后门。

因为 DAC 遵循“属主意愿”，只要权限位允许，内核就放行。要表达 **“哪怕权限位允许甚至进程是 root，这个程序也只准读网站目录、绝不准碰其他路径”** ，就必须叠加 **MAC（Mandatory Access Control，强制访问控制）** 、现代进程级沙箱（`seccomp` 与 `Landlock`），并用 **`auditd`** 守住事后取证底线。

---

## 一、AppArmor（Ubuntu 24.04）vs SELinux（RHEL 9）

Linux 内核通过 **LSM（Linux Security Modules）** 框架挂载强制安全模块。生产界两大主流实现分别主导了两大发行版阵营，排障前必须先摸清它们完全不同的仲裁哲学：

| 对比维度 | AppArmor（Ubuntu 24.04 LTS 默认） | SELinux（RHEL 9 / Rocky 9 默认） |
| --- | --- | --- |
| **仲裁依据** | **可执行文件路径** 绑定的 Profile 文本规则 | 主体（进程）与客体（文件/端口）的 **安全上下文标签** |
| **元数据落点** | 不给客体打标签，路径即策略匹配键 | `user:role:type:level`（核心看 `type`），存于 inode `security.selinux` |
| **移动文件影响** | 换路径即命中新路径规则，直观易读 | **标签随 inode 走不随路径走** ：`mv` 保留旧标签易致拒绝，`cp` 重生新标签 |
| **运行模式** | `enforce`（拦截并记录）、`complain`（放行隐式拒绝并记录）、未受限 | `enforcing`（拦截并记录）、`permissive`（仅审计不拦截）、`disabled` |
| **核心观测命令** | `aa-status`、`/sys/kernel/security/apparmor/profiles` | `getenforce`、`sestatus`、`ls -Z`、`ps -eZ` |
| **典型最小修复** | 改 `/etc/apparmor.d/local/<profile>` 后 `apparmor_parser -r` | `semanage fcontext` + `restorecon -Rv`、`semanage port`、`setsebool -P` |

### 1. 避开两套 MAC 排障里最隐蔽的三个坑

- **坑一：拒绝日志落点随 `auditd` 切换** 。`auditd` 运行时，SELinux（`avc: denied`）与 AppArmor（`apparmor="DENIED"`）统一写入 `/var/log/audit/audit.log`（`type=AVC`），不再进 `dmesg`；切勿把开机头几秒的 `type=1400` 引导装载记录误判为故障。
- **坑二：AppArmor `complain` 也会拦显式 `deny`** 。`complain` 只放行未写明的隐式拒绝；Profile 中明确写的 `deny` 在两种模式下均硬拦截。Ubuntu 24.04 默认 `kernel.apparmor_restrict_unprivileged_userns=1` 限制非特权 userns 会直接报 `EPERM`。
- **坑三：`setenforce 0` 与长期 `complain` 不是修复** 。SELinux 须按标签（`semanage fcontext`/`restorecon`）→ 端口（`semanage port`）→ 布尔值（`setsebool -P`）→ 人工复核的 `audit2allow` 最小修复，完成后切回强制模式复验。

> [!note] 核对主机到底挂了哪几个 LSM：先读 `/sys/kernel/security/lsm`
> 在 Ubuntu 上安装 `selinux-utils` 并不等于启用了 SELinux——内核必须在引导期加载它。动笔排障前，先执行 `cat /sys/kernel/security/lsm` 与 `ls -d /sys/fs/selinux 2>/dev/null`，一秒确认生效的究竟是 `apparmor`、`selinux` 还是叠加了 `landlock`。

---

## 二、现代进程级沙箱：`seccomp` 与 Linux 5.13+ `Landlock`

MAC 策略由管理员全局维护，覆盖系统核心守护进程很顺手，却很难要求运维为成百上千个自研业务微调 Profile。现代 Linux 6.x 在 MAC 之外提供了两套互补的 **进程级内核沙箱** ，共同构成三层纵深防护：

```mermaid
flowchart LR
  accDescr: 现代 Linux 进程级三层纵深沙箱协同图，展示系统调用先过 seccomp-bpf 过滤接口面，再经管理员全局 MAC 策略（AppArmor 或 SELinux）与进程无特权自限制 Landlock LSM 共同裁决内核对象访问。
  PROC["用户态进程发起系统调用"] --> SEC["1. seccomp-bpf · 过滤允许的 Syscall 编号与标量参数"]
  SEC --> MAC["2. 全局 MAC (AppArmor / SELinux) · 管理员强制策略裁决"]
  MAC --> LAND["3. Landlock (Linux 5.13+) · 进程无特权自限制文件与端口边界"]
  LAND --> OBJ["放行访问内核对象"]
```
*图 09-04-01：三层内核安全沙箱分工——`seccomp` 缩减系统调用攻击面，MAC 落实主机管理员统一策略，`Landlock` 让普通进程自己给自己上锁。*

### 1. `seccomp`：在系统调用入口削减内核攻击面

**`seccomp`（Secure Computing Mode）** 生产主流形态为 **`seccomp-bpf`** ：进程装载一段 BPF 过滤规则后，每当它或子进程发起系统调用，内核先检查系统调用号与寄存器标量参数，不合规直接返回 `EPERM` 或 `SIGSYS` 杀掉进程。

它是容器默认安全配置与 systemd `SystemCallFilter=` 的底层引擎，能把几百个高危冷门系统调用（如 `kexec_load`、`bpf`、`mount`）一刀切掉，大幅压缩内核提权漏洞利用面。但 **`seccomp` 无法安全解引用用户态文件路径指针** （存在多线程并发修改指针的 TOCTOU 竞争），因此它管“能调哪些接口”，不管“能读哪个文件”。

一线运维无需手写 BPF 字节码，只需会看 `/proc/<pid>/status` 验收过滤是否生效： **`Seccomp: 0`** 表示未开启， **`1`** 为极简严格模式， **`2`** 为生产标准的 `seccomp-bpf` 过滤模式，紧随其后的 **`Seccomp_filters:`** 显示叠加的过滤器层数。

### 2. `Landlock`（Linux 5.13+）：无特权进程自限制沙箱

**`Landlock`** 是 Linux 5.13 合入的可堆叠 LSM，专门补齐 `seccomp` 看不懂文件路径、MAC 又离不开 root 配置的空白。它的核心理念极其优雅： **任何普通非 root 进程在完成初始化后，都可以主动调用内核接口把自己和后代进程锁进只读或受限目录沙箱里。**

进程依次调用 `landlock_create_ruleset()`、`landlock_add_rule()` 与 `landlock_restrict_self()`（须先置位 `no_new_privs`）即可生效。

规则集 **单调只紧不松** ，进程永远无法自我解锁；自 Linux 6.7（ABI v4）起，它还将边界从文件系统扩展到 TCP `bind`/`connect` 端口。

在 Ubuntu 24.04（Linux 6.8）中，`landlock` 已默认出现在 `/sys/kernel/security/lsm`，现代 OpenSSH 与 systemd 正逐步采用它。遇到支持 Landlock 的服务报 `EACCES`，即使 DAC 与 AppArmor 均放行，也须留意进程自加沙箱。

---

## 三、内核安全参数权衡与 `auditd` 审计留痕

### 1. 内核安全参数：安全与可观测性的显式交易

一组 `sysctl` 全局开关直接影响主机暴露面，但 **收紧它们往往以牺牲排障观测能力为代价** ：

| `sysctl` 参数 | 收紧后关闭的攻击入口 | 对运维排障的直接副作用 |
| --- | --- | --- |
| `kernel.yama.ptrace_scope` | 设为 `1` 时禁止普通进程 `ptrace` 非子进程内存 | 非 root 无法用 `gdb`/`strace -p` 附着同用户其他进程 |
| `kernel.kptr_restrict` | 设为 `1`/`2` 时隐藏 `/proc/kallsyms` 内核指针地址 | 非 root 无法符号化内核调用栈 |
| `kernel.dmesg_restrict` | 设为 `1` 时禁止普通用户读取内核环形日志缓冲 | 非 root 执行 `dmesg` 报 `Operation not permitted` |
| `kernel.perf_event_paranoid` | 调高（如 `2`/`4`）限制非特权 `perf` 采样 | 需 root 才能采集完整火焰图与硬件事件（详见第 13 章） |
| `kernel.unprivileged_bpf_disabled` | 设为 `1`/`2` 禁止非特权加载 eBPF 程序 | 非 root 无法运行 eBPF 诊断工具，生产强烈建议关闭非特权 BPF |

排查 `sysctl` 参数来源按三步走：先 `sysctl -n <key>` 取现值，再查 `/etc/sysctl.d/`、`/run/sysctl.d/` 与 `/usr/lib/sysctl.d/`（同名以 `/etc` 优先，字典序后覆盖前）。

若所有文件均未命中，说明取自 **内核编译默认值** ，属正常现象；临时 `sysctl -w` 重启失效，持久化必须落盘 `/etc/sysctl.d/`。

### 2. `auditd` 审计框架与取证硬纪律

当主机出现越权修改或疑似入侵，shell `history` 可被 `unset HISTFILE` 轻易抹除， **绝不能当作审计证据** 。可靠的事后铁证来自内核审计子系统 **`auditd`** ：

- **持久化规则落点** ：临时 `auditctl` 重启即失，须落盘 `/etc/audit/rules.d/*.rules` 并用 `augenrules --load` 生效。常用两类规则：文件监控（`-w /etc/sudoers -p wa -k sudoers`）与系统调用监控（`-a always,exit -F arch=b64 -S execve -F euid=0`）。
- **防审计反杀磁盘** ：必须在 `/etc/audit/auditd.conf` 中核对 `max_log_file`、`num_logs`、`space_left_action` 与 `disk_full_action`，防止高频审计规则把 `/var/log/audit` 撑爆甚至触发停机动作。
- **取证检索两处暗坑** ：第一，`ausearch` 在脚本或管道中未断开标准输入易挂起，须加 **`</dev/null`** 或 `-if`；第二，返回 `<no matches>` 可能因未装 `auditd`（日志落内核）、`log_format=NOLOG` 或归档所致，须核查 `journalctl -k` 或 `grep` 原日志。

配合软件完整性校验（Ubuntu 用 `dpkg -V`，RHEL 9 用 `rpm -Va`，注意非 root 执行会因无权读敏感文件输出 `?????????`，须用 root 复核）与内存侧易失现场（`ps --forest auxf`、`ss -antup`、`/proc/<pid>/exe`），即可拼出完整可信的时间线。

---

## 四、现场实证：LSM 核对、双发行版 MAC 修复与 `auditd` 追查

下面展示四段一线高频只读观测与标准修复片段：

```bash
# 1. 核对本机启用的 LSM 清单与目标进程（PID 3104）的 seccomp 状态
cat /sys/kernel/security/lsm
grep -E '^(NoNewPrivs|Seccomp|Seccomp_filters):' /proc/3104/status

# 2. Ubuntu 24.04 AppArmor 核对与审计日志交叉检索
sudo aa-status | head -n 8
# Ubuntu 24.04 默认未装 auditd 时改查 journalctl -k | grep apparmor
sudo grep 'apparmor="DENIED"' /var/log/audit/audit.log | tail -n 3

# 3. RHEL 9 SELinux 为自定义网站目录与端口做最小持久化修复（不关 Enforcing！）
ls -Zd /data/webroot
sudo semanage fcontext -a -t httpd_sys_content_t '/data/webroot(/.*)?'
sudo restorecon -Rv /data/webroot
sudo semanage port -a -t http_port_t -p tcp 8088

# 4. auditd 持久化监控规则与按 key 溯源检索（断开 stdin 防阻塞）
cat <<'EOF' | sudo tee /etc/audit/rules.d/50-identity.rules >/dev/null
-w /etc/passwd -p wa -k identity_watch
-w /etc/sudoers -p wa -k sudoers_watch
-w /etc/sudoers.d/ -p wa -k sudoers_watch
EOF
sudo augenrules --load
sudo ausearch -k sudoers_watch -i </dev/null | tail -n 6
```

典型输出片段与关键判据：

```text
# /sys/kernel/security/lsm（Ubuntu 24.04 LTS 默认已叠加 landlock、yama 与 apparmor）
lockdown,capability,landlock,yama,apparmor

# /proc/3104/status：已启用 seccomp-bpf 过滤模式，叠加 1 层过滤器
NoNewPrivs:	1
Seccomp:	2
Seccomp_filters:	1

# ausearch -k sudoers_watch -i 还原出的真实变更人（auid=ops 指向最初登录人，即使切了 root！）
type=SYSCALL msg=audit(2026-11-22 08:41:12.104:882) : arch=x86_64 syscall=openat success=yes
  auid=ops uid=root gid=root euid=root comm=visudo exe=/usr/sbin/visudo key=sudoers_watch
```

留意输出里最宝贵的字段 **`auid=ops`（Audit UID，登录审计 ID）** ：即便账号通过 `sudo -i` 或 `su` 切换成了 `uid=root`，只要最初是以 `ops` 登录会话，内核就会把 `auid` 牢牢钉在整棵子进程树上，让特权变更无处遁形。

> [!warning] 第一反应不要做什么
> - **不要把 `setenforce 0` 或长期 `aa-complain` 当作故障修复** ：它只是关掉拦截，问题未修且极易忘记切回强制模式。
> - **不要只看 `journalctl -k` 或 `ausearch` 返回空就断定不是 MAC 拦截** ：先确认 `auditd` 是否运行，并直接 `grep` `/var/log/audit/audit.log` 交叉验证。
> - **不要在疑似入侵时立刻重启主机或只查 `history`** ：重启会瞬间清空进程内存、网络连接与 `/proc/<pid>/exe` 证据，`history` 也完全不可信。
> - **不要把所有安全 `sysctl` 无脑拉到最严** ：提前核对并演练排障工具在收紧参数后的降级可用性。

---

> [!summary] 本篇骨架结论
> 1. AppArmor（Ubuntu 24.04 默认，路径模式）与 SELinux（RHEL 9 默认，上下文标签随 inode 走）均为独立于属主意愿的 MAC；拒绝日志随 `auditd` 启停在 `/var/log/audit/audit.log` 与 `dmesg` 之间切换，修复须落在标签/端口/布尔值/局部规则并切回强制模式。
> 2. `seccomp-bpf` 在系统调用入口缩减接口面（看 `/proc/<pid>/status` 的 `Seccomp: 2`），Linux 5.13+ `Landlock` 允许无特权进程单调自限制文件与端口边界，二者与 MAC 互补叠加。
> 3. 关键文件与特权变更审计应落盘 `/etc/audit/rules.d/` 并管控日志容量，取证重点盯 `auid` 真实溯源身份、`ausearch </dev/null` 与原始日志交叉核对。

四篇机制全部打通后，是时候脱离实机，用真实脱敏生产证据包检验你的排障直觉了。下一篇 [权限拒绝与提权风险定位的综合检验](99_权限拒绝与提权风险定位的综合检验.md) 准备了三场贴近一线的综合演练。

> [!info]- 参考资料
> - **Linux 安全模块（LSM）总览与堆叠机制** ：[Linux Kernel 6.8 LSM Usage](https://docs.kernel.org/6.8/admin-guide/LSM/index.html)
> - **Ubuntu Server 官方 AppArmor 文档** ：[Ubuntu Server — AppArmor](https://ubuntu.com/server/docs/security-apparmor)
> - **RHEL 9 官方 SELinux 使用与排障指南** ：[Red Hat Enterprise Linux 9 — Using SELinux](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/index)
> - **Seccomp BPF 系统调用过滤文档与手册** ：[Linux Kernel 6.8 Seccomp BPF](https://docs.kernel.org/6.8/userspace-api/seccomp_filter.html) · [seccomp(2)](https://man7.org/linux/man-pages/man2/seccomp.2.html)
> - **Landlock 无特权沙箱文档与手册** ：[Linux Kernel 6.8 Landlock](https://docs.kernel.org/6.8/userspace-api/landlock.html) · [landlock(7)](https://man7.org/linux/man-pages/man7/landlock.7.html)
> - **Linux 审计规则配置与日志检索手册** ：[auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html) · [ausearch(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ausearch.8.html)
