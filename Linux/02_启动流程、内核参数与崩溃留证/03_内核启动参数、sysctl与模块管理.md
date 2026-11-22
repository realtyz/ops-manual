---
tags:
  - Linux
  - 内核参数
  - sysctl
  - 内核模块
  - SecureBoot
created: 2026-11-22
updated: 2026-11-22
---

# 内核启动参数、sysctl 与模块管理

日常变更里有三类高频翻车：改了 `/etc/default/grub` 加串口参数重启却毫无反应；把 `vm.swappiness` 写进 `50-tuning.conf` 当场生效，几个月后重启又变回 `60`；新装网卡不通，`lsmod` 查无记录，同事便断定“内核不支持这款硬件”。

三件事背后是同一条边界没划清： **启动参数与运行态参数走两条完全不同的通路，而内核功能既有可见的 `.ko` 模块，也有 `lsmod` 看不见的内置代码。**

---

## 一、`/proc/cmdline` 启动参数 vs `sysctl` 运行态参数

同样叫“调内核参数”，在 Linux 中对应两条生效时机、载体与验收口径截然不同的通路。区分归属只问一句： **这个值是否必须在内核初始化或划定早期资源前就确定？**

| 对比维度 | 启动期静态参数（内核命令行） | 运行期动态参数（`sysctl`） |
| --- | --- | --- |
| **配置来源** | `/etc/default/grub`（或 BLS 条目） | `/etc/sysctl.d/*.conf`、`/usr/lib/sysctl.d/*.conf` |
| **内核载体** | 引导器传入，暴露于只读 `/proc/cmdline` | `/proc/sys/**` 虚拟文件树（可读写） |
| **生效时机** | **仅开机瞬间生效** ，运行期无法热补，须重启 | 写入即刻生效，开机由 `systemd-sysctl` 灌入 |
| **唯一验收口径** | `cat /proc/cmdline` 是否真实包含该项 | `sysctl <键名>` 或 `cat /proc/sys/<路径>` |
| **典型示例** | `root=`、`crashkernel=`、`console=`、`isolcpus=` | `vm.swappiness`、`net.ipv4.ip_forward`、`kernel.pid_max` |

启动参数不能“事后补”，因为内核刚解压完毕、尚未挂载根文件系统前就会立即消费命令行：`crashkernel=` 须在业务瓜分内存前划出连续孤岛，`root=` 决定寻根目标，`console=` 决定早期串口日志输出。

发现启动参数“改了不生效”时，别原地死磕拼写，应按 **输入层 → 产物层 → 验收层** 逐层核对：

```bash
# 1) 输入层：分清 GRUB_CMDLINE_LINUX（全菜单生效）与 _DEFAULT（仅默认项）
grep -E '^GRUB_CMDLINE_LINUX' /etc/default/grub

# 2) 产物层：确认跑过 update-grub 且已落入实际被读取的 grub.cfg
grep -E 'menuentry|linux\s+/boot/vmlinuz' /boot/grub/grub.cfg | head -n 6

# 3) 验收层：重启后以内核真实收到的命令行为唯一标准
cat /proc/cmdline
```

> [!note] RHEL 9 发行版差异：用 `grubby` 直接维护 BLS 条目
> RHEL 9 默认启用 `GRUB_ENABLE_BLSCFG=true`，启动项分散在 `/boot/loader/entries/*.conf`，单改 `/etc/default/grub` 易落空。
> 生产推荐直接用 `grubby --update-kernel=ALL --args="<参数>"`、`--remove-args` 与 `grubby --info=ALL` 完成修改与校验。

---

## 二、`sysctl.d` 优先级与“先模块、后参数”的开机时序

**sysctl** 通过读写 `/proc/sys/` 调节运行期内核策略，而 **sysfs** （挂载于 `/sys`）按设备与驱动模型暴露内核对象与模块状态。这两套虚拟文件系统是运维观测与调整运行态内核的主要入口。

### 1. 字典序覆盖与 `99-sysctl.conf` 陷阱

承接 [第 01 章](../01_Linux系统全景与操作纪律/02_ELF程序启动、动态链接与配置生效优先级.md) 的多目录优先级通则：`/etc/sysctl.d/` > `/run/sysctl.d/` > `/usr/lib/sysctl.d/`（同名文件高目录覆盖低目录），不同名文件 **统一按文件名字典序应用，靠后的覆盖靠前的** 。

Ubuntu 24.04 默认带有软链 `/etc/sysctl.d/99-sysctl.conf -> ../sysctl.conf`。若调优项写在 `50-tuning.conf`，而 `/etc/sysctl.conf` 里仍残留同名旧键，重启后 `99-` 会稳稳把 `50-` 盖掉。

同时切记一条回滚纪律： **删掉 `.conf` 文件不会把当前运行中内核的值还原回去** 。配置文件只管下次开机，当场回滚必须显式执行 `sysctl -w <键>=<原值>` 或重启。

```bash
# 查看全目录合并后的真实生效顺序与覆盖来源（只读推荐）
systemd-analyze cat-config sysctl.d | grep -E '^# /|swappiness|pid_max'

# 重新应用全部配置，并用 --strict 暴露参数不存在导致的隐藏报错
sudo sysctl --system
sudo /usr/lib/systemd/systemd-sysctl --strict
```

### 2. 开机报错 `No such file or directory`，登录后参数却存在？

`/proc/sys/` 并非静态清单，很多键要等 **对应内核模块加载后** 才会被注册（例如 `net.bridge.bridge-nf-call-iptables` 依赖 `br_netfilter`）。

开机早期 `systemd-sysctl.service` 早已跑完，若依赖模块更晚才被业务触发加载，开机写入便会报 `No such file or directory` 并被默认静默忽略，单元照旧显示 `active (exited)`。

根治时序错位的机制就在单元依赖里：`systemd-sysctl.service` 声明了 `After=systemd-modules-load.service`。把缺失模块写入 `/etc/modules-load.d/*.conf`，即可保证开机严格“先加载模块、再写参数”：

```bash
# 验证开机“模块先加载、参数后写入”的依赖链与日志
systemd-analyze critical-chain systemd-sysctl.service
journalctl -b -u systemd-modules-load.service -u systemd-sysctl.service --no-pager

# 持久化声明开机提前加载 br_netfilter
echo "br_netfilter" | sudo tee /etc/modules-load.d/br_netfilter.conf
```

---

## 三、内核模块四道关、黑名单与 `modules.builtin`

### 1. 内置功能 vs 可加载模块：为何 `lsmod` 看不见内置驱动

编译内核时，每项功能要么直接编进 `vmlinuz` 成为 **内置功能（builtin，`=y`）** ，要么编成独立 `.ko` / `.ko.zst` **可加载模块（`=m`）** 放在 `/lib/modules/$(uname -r)/kernel/`。

`lsmod` 只读取 `/proc/modules`， **完全看不见内置功能** 。因此 `lsmod | grep ext4` 或某驱动无输出，绝不意味着内核不支持它——必须先核对 `/lib/modules/$(uname -r)/modules.builtin` 与 `modinfo`。

### 2. 模块加载的四道关

一个 `.ko` 模块从磁盘文件走到硬件就绪，须依次闯过四道关。每关失败的证据位置各不相同：

```mermaid
flowchart LR
  accDescr: 内核模块加载四道关卡：第一关 depmod 依赖与别名解析，第二关 modprobe.d 参数与黑名单策略，第三关内核版本符号与签名校验，第四关 lib/firmware 设备固件加载。
  A["① depmod 依赖与别名 · modules.dep / alias"] --> B["② modprobe.d 策略 · options / blacklist / install"]
  B --> C["③ 内核校验与插入 · vermagic / 符号 / 签名"]
  C --> D["④ 设备固件初始化 · /lib/firmware 载入"]
```
*图 02-03-01：内核模块加载四道关——前两关失败停在用户态，不会进内核日志；后两关失败必在 `journalctl -k` 留痕。*

| 关卡与核心报错 | 根因定性 | 核对入口与处置方向 |
| --- | --- | --- |
| **① `Module xxx not found`** | 缺少 `.ko` 文件或依赖索引陈旧 | 查 `/lib/modules/$(uname -r)/` 并跑 `depmod -a` |
| **② 静默跳过或参数无效** | `/etc/modprobe.d/*.conf` 拦截或拼错 | `modinfo -p <模块>` 查合法参数、`modprobe --showconfig` |
| **③ `Unknown symbol in module`** | 手编或旧驱动与当前内核 ABI 错配 | 配齐当前内核头文件用 DKMS 重编，或回退旧内核 |
| **③ `Key was rejected by service`** | Secure Boot / Lockdown 拒载未签名模块 | 改用发行版预签名包或走 MOK 注册，勿直接关 Secure Boot |
| **④ `Direct firmware load failed`** | 驱动已就位，但缺少网卡/设备固件 | 补装 `linux-firmware` 包并核对 `/lib/firmware` 路径 |

### 3. 现场实证：核对内置模块、依赖树与硬禁用

在参考节点 `app-node-01` 上，用这组只读命令即可看清任意模块的形态、依赖与加载报错：

```bash
# 1) 核对内置模块清单，并用 modinfo 查看可加载模块路径、依赖与签名
grep -E 'ext4|nvme' /lib/modules/$(uname -r)/modules.builtin
modinfo nvme | grep -E '^(filename|version|depends|sig_id|signer):'

# 2) 只读推演模块依赖树与支持的可调参数
modprobe --show-depends overlay
modinfo -p nvme_core | head -n 6

# 3) 精准筛选内核日志里的符号错配、签名拒绝与固件缺失报错
journalctl -b -k | grep -iE 'unknown symbol|verification failed|rejected|firmware'
```

禁用冲突或高危模块时，务必区分 **软禁用** 与 **硬禁用** ：

- **`blacklist <模块>`（软禁用）** ：仅阻止 `udev` 与 `modprobe` 按硬件别名主动加载；一旦被其他模块依赖或被显式 `modprobe`，它照样会被拉起。
- **`install <模块> /bin/false`（硬禁用）** ：用返回失败的伪命令替换加载动作，彻底堵死主动与被动依赖两条路。

```text
# /etc/modprobe.d/disable-usb-storage.conf（标准硬禁用双保险）
blacklist usb_storage
install usb_storage /bin/false
```

若被禁用的模块已打进 `initramfs`（如存储或总线驱动），改完还须执行 `sudo update-initramfs -u`（RHEL 9 为 `sudo dracut -f`），否则开机第 ③ 段仍会抢先加载。

---

## 四、Secure Boot、Kernel Lockdown 与模块签名边界

**UEFI Secure Boot** 不是孤立的主板开关，而是一条从固件延伸到运行中内核的信任链：固件放行微软 CA 签名的 `shimx64.efi` → `shim` 校验发行版签名的 `grubx64.efi` 与 `vmlinuz` → 内核自动激活 **Kernel Lockdown** （默认 `integrity` 模式）。

进入 Lockdown 后，即便拥有 `root` 权限也会受到三道硬约束： **拒绝加载未签名 `.ko` 模块** 、 **限制未签名 `kexec` 镜像** （直接影响 `kdump`），以及 **封禁直接读写 `/dev/mem` 物理内存接口** 。

```bash
# 只读核对本机 Secure Boot 开关与 Kernel Lockdown 当前态
mokutil --sb-state                      # SecureBoot enabled / disabled
cat /sys/kernel/security/lockdown       # 如 none [integrity] confidentiality
```

升级内核后，若第三方或 DKMS 重编驱动被报 `Key was rejected by service`，优先改用发行版预签名包。

确需使用自编驱动时，须自行生成密钥签名并通过 **MOK（Machine Owner Key）** 注册公钥（`mokutil --import <公钥.der>`）。

> [!tip] MOK 注册须现场交互确认，无人值守远端主机切忌盲目重启
> `mokutil --import` 仅把公钥写进待办队列，下次重启时 `shim` 会弹出蓝屏 **MokManager** 要求在物理屏或 IPMI 带外台输入口令确认。
> 没拿到带外控制台就远端执行导入并重启，主机将无限停在确认界面，外部视角与彻底宕机无异。

回顾本篇内核参数与模块管理全链路，日常变更与排障前请牢记四条禁令：

> [!warning] 第一反应不要做什么
> - **不要凭 `lsmod` 无输出断言内核不支持硬件** ：先核对 `modules.builtin`、`modinfo` 与 `journalctl -b -k`。
> - **不要删掉 `/etc/sysctl.d/*.conf` 以为完成了回滚** ：已生效的值留在内核里，须 `sysctl -w` 显式改回或重启。
> - **不要只配 `blacklist` 就以为模块已封杀** ：被依赖时照常加载，硬禁用须配 `install <模块> /bin/false`。
> - **不要遇模块签名被拒就顺手关掉生产机 Secure Boot** ：优先用预签名包或走规范 MOK 审批。

---

> [!summary] 本篇骨架结论
> 1. `/proc/cmdline` 管开机初始化前的静态参数（改输入层、重生成产物、重启验收）；`sysctl` 管运行态策略（避开 `99-sysctl.conf` 覆盖与模块加载时序滞后）。
> 2. `lsmod` 只见动态 `.ko` 模块，内置驱动须查 `modules.builtin`；模块加载闯四道关，硬禁用须叠加 `install /bin/false`。
> 3. Secure Boot 经 Kernel Lockdown 约束未签名模块与 `kexec`，接手主机须将 Secure Boot 状态记入基线。

理清启动链与内核控制后，最后一道难题随之而来：当内核触发 **Kernel Panic** 时，内存瞬间失稳、日志来不及刷盘，怎样在重启前把崩溃现场完整抢救出来？下一篇 [内核崩溃留证、kdump 与 SysRq 边界](04_内核崩溃留证、kdump与SysRq边界.md) 拆透双内核转储与魔术键边界。

> [!info]- 参考资料
> - **内核启动命令行参数权威清单** ：[The kernel's command-line parameters — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/kernel-parameters.html)
> - **运行态 `sysctl` 参数分类文档** ：[Documentation for /proc/sys/ — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/sysctl/index.html)
> - **内核模块签名与 Lockdown 机制** ：[Kernel module signing facility — Linux Kernel 6.8](https://docs.kernel.org/6.8/admin-guide/module-signing.html)
> - **`sysctl.d` 与静态模块加载服务手册** ：[sysctl.d(5)](https://www.freedesktop.org/software/systemd/man/latest/sysctl.d.html)、[systemd-sysctl.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-sysctl.service.html) 与 [modules-load.d(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/modules-load.d.html)
> - **模块管理、依赖与黑名单手册** ：[modprobe(8)](https://man7.org/linux/man-pages/man8/modprobe.8.html)、[modprobe.d(5)](https://man7.org/linux/man-pages/man5/modprobe.d.5.html)、[modinfo(8)](https://man7.org/linux/man-pages/man8/modinfo.8.html) 与 [depmod(8) — Linux manual page](https://man7.org/linux/man-pages/man8/depmod.8.html)
> - **`/proc/cmdline` 与 `lsmod` 手册** ：[proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) 与 [lsmod(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lsmod.8.html)
