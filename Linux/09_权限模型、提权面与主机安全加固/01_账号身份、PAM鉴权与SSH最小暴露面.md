---
tags:
  - Linux
  - 账号身份
  - PAM
  - SSH加固
  - 安全边界
created: 2026-11-22
updated: 2026-11-22
---

# 账号身份、PAM鉴权与SSH最小暴露面

生产环境里常出现两起让人后背发凉的事故：外包离职后运维跑了 `passwd -l dev01`，看到状态 `L` 就关单，两周后他仍用 SSH 公钥登进跳板机；另一边，运维把 `PermitRootLogin no` 追加到 `sshd_config` 末尾并重载，扫描器次日依然报警 `root` 可登录。

两起事故的共同病根，在于把 **“用户名文本”** 与 **“配置文件里写了一行”** 当成了生效真相。守住主机第一道大门，须依次吃透三件事：内核按数值认人、PAM 四类栈引用链，以及 OpenSSH 生效配置裁决与防锁死纪律。

---

## 一、内核按数值认人：进程四组 UID 与 NSS 账号源

用户敲下的是账号名，但 Linux 内核在每次系统调用里只认 **32 位整数 UID/GID** 。名字仅用于用户态展示，文件 inode 里存的同样是数值而非字符串。

由此推出账号巡检第一铁律： **只要某个账号的 UID 是 `0`，无论叫 `root`、`admin` 还是 `ops`，在内核眼里它就是完整超级用户。**

### 1. 进程携带的四组身份与补充组

内核在任务凭据中维护四组数值，并在 `/proc/<pid>/status` 中按固定顺序暴露：

| 凭据字段 | 顺序 | 内核语义 | 排障关注点 |
| --- | --- | --- | --- |
| **`ruid` / `rgid`** | 第 1 列（Real） | 真实身份，记录“谁发起的进程” | `sudo` 或 SUID 提权后仍保留原发起者 |
| **`euid` / `egid`** | 第 2 列（Effective） | **有效身份** ，权限与能力校验看它 | `ruid != euid` 说明进程正处于提权态 |
| **`suid` / `sgid`** | 第 3 列（Saved） | 保存的设置身份，支持特权来回切换 | 特权程序临时降权后可凭它安全切回 |
| **`fsuid` / `fsgid`** | 第 4 列（Filesystem） | 文件系统专用身份，默认跟随 `euid` | 为用户态文件服务隔离信号与文件判定 |
| **补充组（`Groups:`）** | 独立行 | 进程额外归属的全部 GID 集合 | 文件判定时 **主组与全部补充组一起参与** |

修改用户组有个高频破坏坑： **`usermod -G ops-group dev01` 会覆盖清空原有全部补充组** ，直接把人踢出 `sudo` 组；追加补充组必须用 **`usermod -aG`** 。

### 2. NSS 名字服务与本地三份账号文件

账号怎么查？由 **NSS（Name Service Switch，名字服务开关）** `/etc/nsswitch.conf` 决定（如 `passwd: files systemd sss`）。企业环境账号可能在 LDAP/SSSD，判断账号存不存在必须用走 NSS 的 **`getent passwd <user>`** ，别只用 `grep /etc/passwd`。

本地三份账号文件按访问频次严格分家：

| 文件路径 | 内容与格式 | 默认权限 | 分家原因 |
| --- | --- | --- | --- |
| `/etc/passwd` | 7 字段：账号、占位符 `x`、UID、主 GID、注释、家目录、Shell | `0644` | `ls`/`ps` 等需频繁将 UID 译为名字，绝不能放哈希 |
| `/etc/group` | 4 字段：组名、占位符 `x`、GID、 **仅列补充成员** | `0644` | 主组记在 `/etc/passwd` 第 4 字段，此处不重复 |
| `/etc/shadow` | 9 字段：账号、密码哈希（及 `!`/`*` 锁标）、第 3–8 有效期 | `0640` / `0000` | 仅 `root`/`shadow` 可读，把离线爆破门槛抬到先拿 root |

---

## 二、有效期双时钟与完整离职停用动作

`/etc/shadow` 的第 3 至第 8 字段是以 `1970-01-01` 起算的天数，分属 **两套独立时钟** ：

- **密码时钟（第 4–7 字段）** ：最小改密间隔、最大有效期（`PASS_MAX_DAYS`）、到期提醒与过期宽限。密码到期后用户仍能认证，只是被要求立刻改密。
- **账号时钟（第 8 字段，Account Expiration Date）** ：到期后账号在 PAM `account` 阶段直接失效， **连 SSH 公钥等无密码通道也会一并拦截** 。

改 `/etc/login.defs` 只影响此后新建的账号， **不会回写存量账号的 `shadow` 字段** ，收紧存量须逐条 `chage` 或 `usermod`。同时，`useradd -D` 综合了 `login.defs` 与编译默认（如 `INACTIVE`），排查默认值来源要两边对照。

回到开篇离职事故： **`passwd -l` 只是在密码哈希前加一个 `!`** ，仅使“密码比对”失效；只要第 8 字段未过期且留着公钥，私钥持有者照样畅通无阻。

> [!tip] 规范离职停用是“五步组合动作”，不是一条 `passwd -l`
> 1. 设账号过期并锁密码：`usermod -e 1 -L <user>`（或 `chage -E 0 <user>`），封死 PAM `account` 栈；
> 2. 清理或归档 `~<user>/.ssh/authorized_keys` 与受管密钥；
> 3. 撤销 `/etc/sudoers.d/` 授权与高危附加组；
> 4. 终止已有活跃会话（`who` / `loginctl terminate-user <user>`）；
> 5. **暂不立即 `userdel`** ：先归置该 UID 遗留文件属主再删账号，防无主文件与日后 UID 复用越权。

---

## 三、PAM 模块链与 `pam_faillock` 防爆破

控制台、`sshd`、`su`、`sudo` 鉴权需求各异，Linux 用 **PAM（Pluggable Authentication Modules，可插拔认证模块）** 把认证拆成四类按序编排的模块栈。

```mermaid
flowchart LR
  accDescr: PAM 四类鉴权栈执行顺序图，展示请求依次穿过 auth 验凭据与防爆破、account 判账号有效期与来源、session 建会话环境，以及独立触发的 password 改密策略栈。
  REQ["认证请求 (sshd / login / sudo)"] --> AUTH["1. auth 栈 · 验凭据 + pam_faillock"]
  AUTH --> ACCT["2. account 栈 · 账号过期 / 时段 / 来源"]
  ACCT --> SESS["3. session 栈 · pam_limits / pam_umask / systemd"]
  PWD["改密请求 (passwd)"] --> PSTACK["password 栈 · pam_pwquality / pam_unix"]
```
*图 09-01-01：PAM 四类栈分工——密码错拦在 `auth` 栈，账号过期拦在 `account` 栈；systemd 直拉的服务不经 PAM `session` 栈。*

规则格式为 `type control module-path arguments`， **模块先后顺序本身即是策略** 。三类核心控制标志的区别：

- **`requisite`** ：失败立刻终止本栈并返回——适合防爆破前置门禁。
- **`required`** ：失败仍 **跑完同栈后续模块** 再返回失败——防止攻击者凭响应快慢探测哪一步出错。
- **`sufficient`** ：此前无 `required` 失败则成功即放行本栈——常用于“本地通过即放行，否则查远端目录”。

### `pam_faillock` 与“文件存在 ≠ 策略生效”陷阱

现代 Linux 用 `pam_faillock` 取代 `pam_tally2` 执行防爆破：在 `auth` 栈的 `pam_unix` 前后各插 `preauth` 与 `authfail`，并在 `account` 栈校验锁定，阈值写在 `/etc/security/faillock.conf`（如 `deny = 5`、`unlock_time = 600`）。

加固最常见假完成是： **只写了 `faillock.conf` 或 `pwquality.conf`，但 `/etc/pam.d/` 栈里没引用对应 `.so` 模块，策略零生效！** 验收必须先跑 `grep -rl pam_faillock /etc/pam.d/` 核查引用链，再触发失败并用 `faillock --user <user>` 确认计数递增，测完用 `--reset` 复位。

> [!note] Ubuntu 24.04 与 RHEL 9 的 PAM 管理工具差异
> - **Ubuntu 24.04 LTS** ：服务通过 `@include common-auth`/`common-account` 复用公共栈，宜用 `pam-auth-update` 管理，避免升级覆写。
> - **RHEL 9 / Rocky 9** ：由 `authselect` 托管（如 `authselect select sssd with-faillock`）， **切勿手改 `/etc/pam.d/system-auth`** ，否则下次 `authselect apply-changes` 会静默覆盖。

---

## 四、`sshd_config` 最小暴露面与防锁死验证纪律

SSH 最小暴露面加固口诀只有八个字： **关密码、禁 root、限名单、锁密钥。**

| 关键指令 | 生产推荐生效值 | 安全意图与边界 |
| --- | --- | --- |
| `PermitRootLogin` | `no`（自动化仅 `prohibit-password`） | 阻断远程直登 root，迫使个人账号登录溯源 |
| `PasswordAuthentication` | `no` | 关闭口令认证，改用密钥（须先确认密钥可登） |
| `KbdInteractiveAuthentication` | `no` | 同步关闭键盘交互认证，防 PAM 密码回退绕过 |
| `PubkeyAuthentication` | `yes` | 启用公钥认证，配合 `authorized_keys` 按钥匙限权 |
| `MaxAuthTries` | `3` | 单连接最多尝试 3 次（留意客户端密钥代理过多触发） |
| `AllowGroups` | `ssh-ops` | 仅白名单组成员可 SSH 登录，未入组一律拒登 |

自动化备份账号的 `~/.ssh/authorized_keys` 还可按单把私钥限权：

```text
restrict,from="10.20.0.50/32",command="/usr/local/bin/pull-backup" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... backup@bastion
```

其中 `restrict` 禁用转发与伪终端，`from=` 锁死来源网段，`command=` 强制仅执行指定备份脚本。

### 为何追加到 `sshd_config` 末尾的加固项会“失灵”？

OpenSSH 解析配置遵循 **“先读到者生效（First Match Wins）”** 。Ubuntu 24.04 与 RHEL 9 的默认 `/etc/ssh/sshd_config` **顶部** 即写有 `Include /etc/ssh/sshd_config.d/*.conf`。

云镜像常在 `50-cloud-init.conf` 中写入 `PasswordAuthentication yes`，直接压过主文件末尾的同名配置。因此加固应写入字典序靠前的 drop-in（如 `00-hardening.conf`）；`Match` 块同样首次命中生效，验收必须用 `sshd -T -C` 模拟目标连接。

---

## 五、现场实证：账号、PAM 引用链与 SSH 防锁死核验

在参考主机 `app-node-01` 上执行以下核验；变更 SSH 前务必 **保持当前已登录终端不关** 作为逃生会话。

```bash
# 1. 核查全机 UID 0 账号（正常仅 root）及 ops 双时钟状态
getent passwd | awk -F: '$3 == 0 {print $1, $3, $7}'
passwd -S ops && chage -l ops | grep -E 'Password expires|Account expires'

# 2. 验证 pam_faillock 是否接入鉴权栈并查失败计数
grep -rl 'pam_faillock' /etc/pam.d/
faillock --user ops

# 3. 写入高优先级 SSH drop-in，先语法校验再看生效态，最后重载并用新终端复测
cat <<'EOF' | sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
AllowGroups ssh-ops
EOF
sudo sshd -t                           # 非 0 绝不 reload！
sudo sshd -T -C user=ops,addr=10.20.0.50,host=bastion \
  | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|maxauthtries|allowgroups) '
sudo systemctl reload ssh              # Ubuntu 为 ssh，RHEL 9 为 sshd；新开终端登通再关原窗口
```

典型输出与关键判据：

```text
# UID 0 与账号双时钟：仅 root 为 0，ops 密码有效
root 0 /bin/bash
ops P 2026-10-01 0 90 7 -1
Password expires                                        : Dec 30, 2026
Account expires                                         : never

# PAM 引用链命中，策略已接通
/etc/pam.d/common-auth
/etc/pam.d/common-account

# sshd -T -C 合并全部 Include 后的真实生效态
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
maxauthtries 3
allowgroups ssh-ops
```

> [!warning] 第一反应不要做什么
> - **不要把 `passwd -l` 当成完整离职停用** ：它不拦 SSH 公钥与已有会话，须同步设账号过期并清密钥与 `sudoers`。
> - **不要跳过 `sshd -t` / `sshd -T` 就重载，也不要重载后立刻关唯一会话** ：配置有误或 `AllowGroups` 漏人会当场锁死主机。
> - **不要用 `usermod -G` 追加组** ：漏掉 `-a` 会清空原有全部补充组。
> - **不要在 RHEL 9 上手改 `/etc/pam.d/system-auth`** ：会被 `authselect` 覆盖，且错序将瘫痪全机登录。

确认账号、PAM 引用链与 SSH 均以生效态验收闭环后，本篇核心收束如下。

> [!summary] 本篇骨架结论
> 1. Linux 内核按 32 位数值身份（`ruid`/`euid`/`suid`/`fsuid` 与补充组）判权，任何 UID `0` 账号都是完整 root；核查账号须用走 NSS 的 `getent`。
> 2. 密码过期与账号过期分属双时钟，离职停用须齐封账号过期、公钥、`sudoers` 与活跃会话；PAM 生效取决于 `/etc/pam.d/` 引用链，而非参数文件存在。
> 3. OpenSSH 同名指令先读到者生效，加固应写高优先级 drop-in，严守“留活会话 → `sshd -t` → `sshd -T -C` → `reload` → 新开终端复测”纪律。

入口把关完成后，进程进入系统读写与执行文件。下一篇 [文件访问判定全链路：为什么权限位不决定一切](02_文件访问判定全链路：为什么权限位不决定一切.md) 我们顺着一次 `open()` / `execve()` 的内核路径，拆透文件权限位之外的其余四道拦截闸门。

> [!info]- 参考资料
> - **进程凭据（`ruid`/`euid`/`suid`/`fsuid` 与补充组）** ：[credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html)
> - **本地账号与密码影子文件格式** ：[passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html) · [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html)
> - **PAM 四类栈与控制标志语义** ：[pam.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/pam.conf.5.html)
> - **登录失败防爆破模块** ：[pam_faillock(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_faillock.8.html)
> - **OpenSSH 守护进程配置、First-Match 与 `-t`/`-T` 参数** ：[sshd_config(5)](https://man.openbsd.org/sshd_config.5) · [sshd(8) — OpenBSD manual pages](https://man.openbsd.org/sshd.8)
