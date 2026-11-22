---
tags:
  - Linux
  - 内核崩溃
  - kdump
  - vmcore
  - SysRq
created: 2026-11-22
updated: 2026-11-22
---

# 内核崩溃留证、kdump 与 SysRq 边界

凌晨 02:14，一台核心业务节点毫无征兆地重启，两分钟后恢复。早上复盘会上翻遍系统日志，`/var/log/syslog` 断在 02:13 戛然而止，`/var/crash/` 里也空空如也。

为什么故障越严重，事后越像“什么都没发生过”？因为内核失控瞬间，文件系统与日志服务已经停摆，全部现场都悬浮在断电即清零的物理内存里。提前布好跨重启留证防线，复盘才不会沦为猜谜。

---

## 一、为什么内核 panic 的现场留不到重启之后

### 1. 内存易失性与三级内核异常分界

**Kernel Panic** 发生时最关键的线索——调用栈、CPU 寄存器、进程表以及 `dmesg` 背后的 **内核环形缓冲** ——全部驻留在物理内存（RAM）中。

一旦主机常规复位或断电重启，固件重新初始化内存，现场瞬间归零。即便开启了磁盘持久化 `journald` ，由于 panic 时调度器已经停止、`journald` 无法把最后几百毫秒的日志刷盘，最核心的崩溃堆栈依然会丢失。

定性“意外重启”前，须先把三级内核异常与 **OOM Killer** 严格分开：

| 异常级别 | 内核判定与动作 | 默认触发 `kdump` 吗 | 典型证据落点 |
| --- | --- | --- | --- |
| **驱动警告 / 错误** | 打印报错，内核继续稳定运行 | 否 | `journalctl -k -b`、`dmesg` |
| **Oops** | 内核路径空指针或非法访问，杀掉当前任务并尝试续命 | **默认否** （`panic_on_oops=1` 除外） | 内核日志中带 `BUG:` 与调用栈的 Oops 段 |
| **Panic** | 内核判定无法安全继续，停止调度并停机或转储重启 | **是** （须 `kdump` 就绪） | 串口/带外屏、`vmcore`、`vmcore-dmesg.txt` |
| **OOM Killer** | 正常内存保底机制，按评分 `SIGKILL` 单进程（非缺陷） | **默认否** | `journalctl -k` 中的 `Killed process` |

内核遇错后“停在现场”还是“自动重启”，受三个 `sysctl` 参数控制， **务必在本机现场读取，勿凭印象推断** ：

- **`kernel.panic`** ：单位为秒。`0` 表示 panic 后停在现场不重启；非零值表示等待对应秒数后自动重启。
- **`kernel.panic_on_oops`** ：默认 `0`；设为 `1` 会把任何 Oops 立即升级为 Panic，牺牲可用性以防缺陷静默扩散。
- **`vm.panic_on_oom`** ：严禁笼统当成“非零即崩溃”。`0` 常规杀进程； **`1` 仅整机内存耗尽时 Panic** （容器撞穿 cgroup 上限仍只杀进程）；`2` 为任何 OOM 均触发整机 Panic，生产极少开启。

### 2. 让崩溃证据跨过重启的四类载体

| 留证载体 | 核心原理 | 能留住哪一段现场 | 硬限制与盲区 |
| --- | --- | --- | --- |
| **串口 / 带外日志** | 借 `console=ttyS0` 实时把内核文本外送采集 | 引导全过程与 panic 瞬间打印 | 拿不到完整内存数据结构；未配即无 |
| **持久化 `journald`** | 日志写入 `/var/log/journal` 磁盘归档 | 崩溃前已刷盘的系统与内核日志 | 尾部毫秒级必丢；受容量与限流制约 |
| **`kdump`（`vmcore`）** | 切入捕获内核，将故障 RAM 转存为镜像 | 完整内存态、调用栈与崩溃前 `dmesg` | 须常驻预留内存、依赖 `kexec` 且须演练 |
| **`pstore` / `ramoops`** | 写入重启不清空的硬件 NVRAM 或保留内存区 | 崩溃尾巴上几十 KiB 精简 `dmesg` | 容量极小；依赖主板与内核后端支持 |

---

## 二、`kdump` 双内核机制与 `crashkernel=` 预留估算

常规重启会冲掉内存， **`kdump`** 却能原样抢救崩溃现场，原理是 **“开机预留孤岛 + 崩溃热切换双内核”** ——它直接绕过了会清空内存的固件与 GRUB2。

![kdump 双内核预留空间与 vmcore 留证流程图，展示物理内存划分为主内核区与 crashkernel 预留区，主内核 panic 后经 kexec 热跳转至捕获内核，经 /proc/vmcore 与 makedumpfile 落盘到 /var/crash 后自动重启](images/fig-02-04-01-kdump-capture-flow.png)
*图 02-04-01：`kdump` 双内核内存预留与 `vmcore` 留证流程——捕获内核独立运行于开机固化的 `crashkernel=` 预留区，以只读方式抢救主内核故障内存（图中 `vmcore` / `vmcore-dmesg.txt` 为通用与 RHEL 默认命名，Ubuntu `kdump-tools` 对应落盘为 `dump.<时间戳>` / `dmesg.<时间戳>`）。*

前置准备在正常开机阶段即已固化：启动参数 `crashkernel=` 从物理内存永久划出主内核不触碰的孤岛，`kdump-tools` 借 `kexec` 将精简 **捕获内核** 与专用捕获 `initramfs` 预装进保留区。崩溃发生后，系统按图 02-04-01 中的六步依次留证：

1. **① Kernel Panic 崩溃** ：主内核判定无法安全继续运行，停止常规调度并触发崩溃处理路径。
2. **② `kexec` 直接热跳转** ：绕过会清零内存的 UEFI 与 GRUB2，经 `kexec` 热跳转至保留区入口，原物理内存原样冻结保留。
3. **③ 捕获内核启动与只读映射** ：捕获内核仅使用预留内存启动，将原主内核故障内存只读映射为 `/proc/vmcore` 。
4. **④ 过滤与压缩镜像** ：用 `makedumpfile`（常见 `-c -d 31`）滤除零页、空闲页与文件缓存后压缩，降低落盘体积。
5. **⑤ 持久化落盘** ：将转储镜像与纯文本崩溃前日志写入 `/var/crash/<时间戳>/` 或远端 NFS/SSH——通用/RHEL 默认命名为 **`vmcore`** 与 **`vmcore-dmesg.txt`** ，Ubuntu `kdump-tools` 默认命名为 **`dump.<时间戳>`** 与 **`dmesg.<时间戳>`** 。
6. **⑥ 自动重启恢复** ：落盘完毕后捕获内核自动发起重启，主系统重新上线。

### `crashkernel=` 预留内存与转储磁盘空间估算

捕获内核运行须容纳自身镜像、驱动队列及映射大内存主机的页表元数据—— **预留太小会导致捕获内核自身 OOM 而抓空，太大则常年浪费业务内存。**

Ubuntu 24.04 的 `linux-crashdump` 默认在 `/etc/default/grub.d/kdump-tools.cfg` 中按物理内存分档写入自适应参数：

```text
crashkernel=2G-4G:320M,4G-32G:512M,32G-64G:1024M,64G-128G:2048M,128G-:4096M
```

除了内存孤岛，生产高频踩坑点是 **本地 `/var/crash` 磁盘余量不足** 。即便 `makedumpfile -d 31` 剔除了零页与页缓存，仍须按高峰活跃匿名页估算所需磁盘空间：

$$
S_{\text{crash\_disk}} \ge R_{\text{RAM}} \times \alpha_{\text{active}} \times \beta_{\text{compress}} + 2\text{ GiB}
$$

式中 $R_{\text{RAM}}$ 为物理总内存，$\alpha_{\text{active}}$ 为高峰内核态加活跃匿名页占比（内存库节点可达 $0.6\text{–}0.8$），$\beta_{\text{compress}}$ 为压缩率（约 $0.3\text{–}0.5$），末尾留 `2 GiB` 冗余。

代入 `db-node-01`（`256 GiB`、$\alpha=0.7$、保守 $\beta=0.5$），单次 `vmcore` 约需 `92 GiB` 空间。大内存主机务必配置独立大容量转储盘或远端 NFS/SSH 目标。

> [!note] RHEL 9 发行版差异：`crashkernel=auto` 废弃与 `kdumpctl`
> RHEL 9 已废弃早期 `crashkernel=auto` 写法（沿用可能退化为 `0` 预留）。
> 推荐用 `kdumpctl reset-crashkernel` 自动写入 BLS 条目，并用 `kdumpctl showmem` 与 `kdumpctl status` 验收，转储配置在 `/etc/kdump.conf`。

---

## 三、`vmcore` 验活四件套与无符号快速分析

**“没演练过的 kdump 等于没配”** ——预留为 `0`、捕获内核未装载、云环境或 Lockdown 禁用 `kexec`、`/var/crash` 写不下，这四项失效平时全都不报警，只在崩溃瞬间暴露。

### 1. 日常只读验活四件套

```bash
# 1) 核对启动命令行是否真正带入 crashkernel=
tr ' ' '\n' < /proc/cmdline | grep crashkernel

# 2) 核对实际预留字节数（0=未预留）与捕获内核就绪态（必须为 1）
cat /sys/kernel/kexec_crash_size        # 例如 536870912（512 MiB）
cat /sys/kernel/kexec_crash_loaded      # 为 0 说明未装载或被 Lockdown 拦截

# 3) 核对服务就绪状态、转储路径磁盘余量与历史目录
sudo kdump-config show                  # 核对 current state: ready to kdump
df -h /var/crash && ls -lt /var/crash/
```

只读核查只说明“当前已武装”，新机型或大版本升级上线前，必须在 **已拍快照的同构实验机** 主动演练一次，确认 `vmcore` 真正落盘且能被打开。

### 2. 拿到转储后先看什么

1. **第一手免符号证据** ：优先读同目录纯文本 `vmcore-dmesg.txt`（Ubuntu 为 `dmesg.<时间戳>`），无需 `debuginfo` 即可直击崩溃前的驱动报错与 `Kernel panic` 摘要。
2. **深度内存分析** ：安装与 `uname -r` **完全匹配** 的未压缩带符号内核 `vmlinux`，用 `crash` 按固定四步定位子系统：

```bash
sudo crash /usr/lib/debug/boot/vmlinux-6.8.0-49-generic /var/crash/202611220214/dump.202611220214
# crash> bt     # 第一步：打印触发 panic 的内核调用栈，锁定子系统或驱动
# crash> log    # 第二步：核对完整内核环形缓冲尾部
# crash> ps     # 第三步：检查崩溃瞬间运行与 D 态阻塞进程
# crash> vm     # 第四步：区分代码路径缺陷与内存耗尽
```

同时切忌混为一谈： **`/proc/sys/kernel/core_pattern` 管用户态进程 core dump** ，与内核 `vmcore` 无关； **`kdump` 是留证手段而非高可用** ，崩溃照样造成业务中断。

---

## 四、`SysRq` 位掩码与安全紧急动作边界

主机彻底假死且 SSH 失联时， **Magic SysRq（魔术键）** 提供了一条直通内核的紧急指令口，支持物理键盘（`Alt + SysRq + <键>`）、串口 Break 与 `/proc/sysrq-trigger`。

控制键盘与串口通道的 **`kernel.sysrq`** 不是布尔开关，而是按位累加的 **位掩码（bitmask）** ：

| 位值 | 十六进制 | 放开的内核紧急能力 | 高频动作键 |
| --- | --- | --- | --- |
| **`0` / `1`** | — | `0` = 全禁键盘 SysRq；`1` = 全开所有能力（慎用） | — |
| **`2`** | `0x02` | 控制控制台内核日志级别 | `0`–`9` |
| **`8`** | `0x08` | 打印任务栈、锁与内存调试转储 | `t`、`m`、`w` |
| **`16`** | `0x10` | 将所有已挂载文件系统脏页刷盘（`sync`） | **`s`** |
| **`32`** | `0x20` | 将所有已挂载文件系统重挂为只读（`ro`） | **`u`** |
| **`64`** | `0x40` | 向进程发信号（`SIGTERM` / `SIGKILL` / 主动 OOM） | `e`、`i`、`f` |
| **`128`** | `0x80` | 立即硬重启或关机 | **`b`** 、`o` |
| **`256`** | `0x100` | 降低所有实时（RT）任务调度优先级 | `n` |

Ubuntu 24.04 在 `/etc/sysctl.d/10-magic-sysrq.conf` 中默认设为 **`176`** ，恰好对应安全紧急重启组合：

$$
176 = 128\ (\text{重启/关机}) + 32\ (\text{重挂只读}) + 16\ (\text{脏页刷盘})
$$

主机假死时，可通过带外串口按 **`s`（刷盘） → `u`（重挂只读保护盘） → `b`（重启）** 安全救回，同时屏蔽了键盘侧的 `8` 调试转储与 `64` 杀进程风险。

> [!warning] 关键核实边界：`/proc/sysrq-trigger` 绕过 `kernel.sysrq` 掩码！
> 按 Linux 6.8 内核官方文档，`kernel.sysrq` 掩码 **仅约束键盘与串口触发** ；特权用户写入 `/proc/sysrq-trigger` **始终直通内核、不受掩码拦截** 。
> 哪怕 `kernel.sysrq` 为 `0` 或 `176`，误敲 `echo c > /proc/sysrq-trigger` 依然会当场引爆 Panic！
> - **绝不在生产机执行 `echo c > /proc/sysrq-trigger`** ：仅限可快照隔离实验机演练 `kdump`。
> - **不凭服务 active 认定 `kdump` 可用** ：须核对 `kexec_crash_loaded=1`、磁盘余量并演练。
> - **日志断流无 `vmcore` 时别急着定性 Panic** ：掉电、电源故障与看门狗在系统侧表现一致，必查 BMC/IPMI 事件日志（SEL）。

---

> [!summary] 本篇骨架结论
> 1. Panic 现场存于易失 RAM，重启即失；须分清警告、Oops、Panic 与 OOM，现场读取 `kernel.panic`、`panic_on_oops` 与 `vm.panic_on_oom`（区分 `1` 仅整机 vs `2` 全量）。
> 2. `kdump` 借 `crashkernel=` 预留孤岛，崩溃时经 `kexec` 跳转捕获内核转储 `vmcore` 与免符号 `vmcore-dmesg.txt`；验活靠四件套加实验机演练。
> 3. `kernel.sysrq` 位掩码（Ubuntu 默认 `176`）仅限键盘与串口，特权写入 `/proc/sysrq-trigger` 永远放行。

读懂启动链与崩溃转储只是起点，真正出事时往往只有带外串口的几行报错和一份断流的日志。进入 [启动故障与内核参数定位的综合检验](99_启动故障与内核参数定位的综合检验.md) ，借三套脱敏现场快照把定段、救砖与重启定性过一遍手。

> [!info]- 参考资料
> - **`kdump` 架构、内存预留与转储文档** ：[Documentation for Kdump — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/kdump/kdump.html)
> - **Magic SysRq 位掩码与 `/proc/sysrq-trigger` 边界** ：[Linux Magic System Request Key Hacks — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/sysrq.html)
> - **`kernel.panic` 与 `vm.panic_on_oom` 定义** ：[/proc/sys/kernel/](https://docs.kernel.org/6.8/admin-guide/sysctl/kernel.html) 与 [/proc/sys/vm/ — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/sysctl/vm.html)
> - **`pstore` / `ramoops` 崩溃日志后端** ：[Ramoops oops/panic logger — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/ramoops.html)
> - **`kexec` 工具与 Ubuntu / RHEL 9 官方指南** ：[kexec(8)](https://man7.org/linux/man-pages/man8/kexec.8.html)、[Ubuntu Kernel Crash Dump](https://ubuntu.com/server/docs/kernel-crash-dump) 与 [RHEL 9 Kernel Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/index)
> - **`journald` 持久化与跨启动查询手册** ：[journalctl(1)](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) 与 [journald.conf(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html)
