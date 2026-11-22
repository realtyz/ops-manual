---
tags:
  - Linux
  - 启动流程
  - UEFI
  - GRUB2
  - initramfs
created: 2026-11-22
updated: 2026-11-22
---

# 启动链的五段交接与 initramfs

一次常见的生产惊魂往往这样开场：虚拟机跨平台迁移后开机，带外控制台黑底白字停在 `(initramfs)` 提示符；或者机房调整盘位后重启，屏幕吐出一行 `grub rescue>` 。

不少值班工程师第一反应是“去查 `journalctl`”，甚至提议重装系统。之所以越查越迷茫，是因为在启动链前半段， **系统日志服务根本还没出生** 。把五段控制权交接立稳，看一眼屏幕提示符就能精准定段。

---

## 一、启动链为什么必须分成五段

假设把开机简化成“一段式”，让焊在主板闪存里的固件直接读系统盘并启动内核，立刻会撞上四道硬墙：

- **固件读不懂现代根存储栈** ：生产环境的根常叠在 LVM、LUKS 加密、软 RAID 或 NVMe 之上，固件不可能内嵌整套卷管理与文件系统代码。
- **固件没有进程调度器** ：固件阶段只能忙等轮询，无法优雅处理磁盘自检、网络拉取或人工输入加密口令这类秒级等待。
- **固件不懂运维策略** ：主机常并存多套内核与救援入口，选哪套镜像、带什么启动参数，须由可外部改写的配置清单决定。
- **启动来源多样** ：同一主板要兼容本地 NVMe、PXE 与救援 U 盘，必须把“枚举设备”与“挂载真根”彻底解耦。

Linux 因此将职责拆分给 **五段单向交接** ：懂硬件与 FAT 分区的固件、懂菜单策略的引导器、携带临时驱动的内核与 `initramfs` 、切换真实根的 `switch_root` ，以及接管服务的 PID 1。

![Linux 启动五段控制权交接与排障落点图，从 UEFI 固件经 GRUB2、内核与 initramfs、switch_root 切根到 PID 1 systemd 目标树，标注每段卡住现象与观测入口](images/fig-02-01-01-linux-boot-chain.png)
*图 02-01-01：Linux 启动五段控制权交接——控制权全程单向传递，上游阶段故障不会落盘系统日志，须按屏幕现象切入对应观测入口。*

| 启动阶段 | 当前执行主体 | 交接凭据 | 卡住时的典型现象 | 首选观测入口 |
| --- | --- | --- | --- | --- |
| **① 固件层** | UEFI 固件（或 BIOS） | NVRAM 启动项与 ESP 路径 | 黑屏、`No bootable device` | 物理屏、BMC / IPMI 带外台 |
| **② 引导加载器** | `shimx64.efi` → `grubx64.efi` | `grub.cfg` 或 BLS 条目 | `grub>`、`grub rescue>` | GRUB 交互终端（`ls`、`set`） |
| **③ 内核与临时根** | `vmlinuz` 与 `initramfs` `/init`（按 `root=UUID` 挂真根） | `root=` 与卷/加密参数 | `Initramfs unpacking failed`、`(initramfs)` | `initramfs` Shell、串口屏 |
| **④ 切根交接** | `switch_root` 切根并移交 PID 1 | 真实根上的 `/sbin/init` | `switch_root` 失败、`No working init found` | 串口 / 控制台早期输出 |
| **⑤ 服务管理器** | `systemd`（PID 1） | `/etc/fstab` 与 `default.target` | `emergency.target`、90s 等待 | `journalctl`、`systemd-analyze` |

注意第 ③ 段与第 ④ 段的职责边界：按 `root=UUID` 寻盘并挂载真实根由第 ③ 段 `initramfs` 内的 `/init` 完成，找不到根盘时会落入 `(initramfs)` 提示符。

仅在缺失或未加载 `initramfs` 时，内核尝试直接挂载根分区失败才会报 `Kernel panic - not syncing: VFS: Unable to mount root fs` ；第 ④ 段 `switch_root` 则负责原子切根、释放临时根内存并拉起真实根上的 `/sbin/init` 。

整条链最关键的工程约束是 **单向不可回退** ：运行态执行的 `efibootmgr`、`grub-install` 或 `update-initramfs` 只改写下次启动要读的文件，对当前内核毫无影响。

因此 **引导类变更无法在运行态完成验收** ，结果必经重启验证。动刀前保留至少两套可用内核（`ls -1 /boot/vmlinuz-*`）并确认带外控制台可达，是启动维护底线。

---

## 二、UEFI ESP、GRUB2 与 `vmlinuz` 的实体交接

### 1. UEFI 的“指针 + 实体”双层结构

现代主机主流采用 **UEFI（统一可扩展固件接口）** 。区别于 legacy BIOS 读取 MBR 首扇区引导代码，UEFI 原生识别 GPT 分区表与 FAT32 格式的 **ESP（EFI System Partition，挂载于 `/boot/efi`）** 。

UEFI 排障的关键是分清 **“指针 + 实体”** ：主板 NVRAM 启动项是指针，ESP 内的 `.efi` 文件是实体。

- 正常引导时，固件按 NVRAM `BootOrder` 加载 ESP 内 `\EFI\ubuntu\shimx64.efi`，再校验并移交 `grubx64.efi`。
- 若换盘导致 NVRAM 指针丢失，UEFI 会尝试回退路径 `\EFI\BOOT\BOOTX64.EFI`；若指针在而 ESP 被误格式化，现象同样是 `No bootable device`。

遗留 legacy BIOS 模式则依赖 MBR 的 `boot.img` 与后续 `core.img`；若在 GPT 磁盘跑 legacy BIOS，须预留 1 MiB 的 `0xEF02`（BIOS boot）分区存放 `core.img`。

### 2. GRUB2 的输入层、产物层与两种提示符

**GRUB2** 只内置常见文件系统模块，因此生产常把 `/boot` 划成独立普通分区，让引导器避开复杂的加密或 RAID 布局。维护配置须严分两层：

- **输入层** ：`/etc/default/grub` 与 `/etc/grub.d/*` 脚本。
- **产物层** ：Ubuntu 上由 `update-grub`（封装 `grub-mkconfig`）生成的 `/boot/grub/grub.cfg`。直接手改产物文件会在下次更新内核时被冲掉。

第 ② 段卡住时，两种提示符指向不同根因： **`grub rescue>`** 表示连 `normal` 模块都找不到，八成是增删盘或换盘位导致分区号偏移，敲 `ls` 即可探明； **`grub>`** 则表示模块已在但 `grub.cfg` 缺失或损坏，可手工引导进系统再重建配置。

> [!note] RHEL 9 发行版差异：BLS 条目与 `grubby`
> RHEL 9 默认启用 **BLS（Boot Loader Specification）** ，各内核菜单独立落在 `/boot/loader/entries/*.conf`。
> 维护参数与默认项优先用 `grubby --info=ALL`、`grubby --set-default` 与 `--update-kernel=ALL`，UEFI 跳转入口在 `/boot/efi/EFI/redhat/grub.cfg`。

### 3. `vmlinuz` 与 `vmlinux`

GRUB2 载入内存的可引导内核镜像名为 **`vmlinuz`** （x86 源码编译目标为 `arch/x86/boot/bzImage`）。引导器只校验偏移 `0x202` 处的 `HdrS` 魔数后直接跳入入口， **解压由内核自带代码完成** ，压缩算法对 GRUB 透明。

与之相对的 **`vmlinux`** 是未压缩且含完整符号表的 ELF 文件， **不参与引导** ，专门配合 `crash` 工具解析崩溃转储。

---

## 三、`initramfs` 存在的理由与真实根切换

启动链唯一的结构性死锁在第 ③ 段： **挂载真实根需要存储、LVM、LUKS 或文件系统驱动，但这些 `.ko` 模块和激活工具就躺在尚未挂载的真实根里。**

为打破死锁，Linux 引入 **initramfs（初始内存文件系统）** ——一份随 `vmlinuz` 载入内存的压缩 `cpio` 归档。

| 对比维度 | 早期 `initrd` | 现代 `initramfs` |
| --- | --- | --- |
| **底层形态** | 压缩 **块设备镜像** ，须模拟内存盘挂载 | 压缩 **`cpio` 归档** ，内核原生解包进 `tmpfs` |
| **命名习惯** | Debian/Ubuntu 沿用 `initrd.img-*` | RHEL 命名 `initramfs-*.img`， **两系内容均为 initramfs** |

内核自解压并探测基础总线后，将 `initramfs` 解包进内存 `tmpfs` 作为 **临时根（`/`）** 并运行 `/init`。现代镜像多由 **多段 `cpio` 拼接** ——前段放 CPU 微码，后段才是驱动与脚本。

临时根内的 `/init` 按 `root=UUID=...` 加载驱动、唤醒 LVM/LUKS，将真实根先只读挂到 `/root` 或 `/sysroot`。随后执行 **`switch_root`** ：原子切换 `/` 为真实根、彻底释放临时根内存，并拉起真实根上的 `/sbin/init`。

由此得出一条清晰的变更判据：

- **必须重建 `initramfs`** ：更换存储控制器（如 SATA 切 NVMe）、跨虚拟化平台迁移、根迁入 LVM/LUKS/软 RAID、修改 `/etc/initramfs-tools/` 配置。
- **不必重建 `initramfs`** ：仅修改 `quiet`、`console=`、`crashkernel=` 等启动参数，或更新普通业务包。

---

## 四、现场实证：核验引导链与定位卡在 `initramfs`

### 1. 运行态核查引导基线与 `initramfs` 驱动清单

以下只读命令适用于参考节点 `app-node-01`（Ubuntu 24.04 / Linux 6.8），可用于巡检或变更前留底：

```bash
# 1) 判定固件模式并核对 UEFI NVRAM 指针与挂载（efibootmgr 需 root）
ls -d /sys/firmware/efi                 # 存在 = UEFI；不存在 = legacy BIOS
sudo efibootmgr -v | head -n 6          # 核对 BootOrder 与 \EFI\ubuntu\shimx64.efi
findmnt /boot/efi /boot /               # 核对 ESP、/boot 与真根的设备归属

# 2) 核对现存内核套数（变更前确保至少保留 2 套可回退内核）
ls -lh /boot/vmlinuz-* /boot/initrd.img-*

# 3) 检查当前 initramfs 是否打进了关键存储与卷管理驱动
lsinitramfs /boot/initrd.img-$(uname -r) | grep -E 'nvme\.ko|virtio_blk|dm-mod'
```

典型关键输出对照：

```text
BootCurrent: 0002
BootOrder: 0002,0001,0003
Boot0002* ubuntu  HD(1,GPT,8f3a...)/File(\EFI\ubuntu\shimx64.efi)  # * 表示启用

usr/lib/modules/6.8.0-49-generic/kernel/drivers/nvme/host/nvme.ko.zst
usr/lib/modules/6.8.0-49-generic/kernel/drivers/block/virtio_blk.ko.zst
usr/lib/modules/6.8.0-49-generic/kernel/drivers/md/dm-mod.ko.zst
```

> [!note] RHEL 9 发行版差异：`dracut`、`lsinitrd` 与 `hostonly` 陷阱
> RHEL 9 用 `lsinitrd /boot/initramfs-$(uname -r).img` 查看归档、用 `dracut -f` 重建。
> 其默认 `hostonly` 模式只打包本机当前驱动，跨平台迁移前须跑 `dracut -f --no-hostonly` 生成通用镜像（Ubuntu 对应检查 `initramfs.conf` 的 `MODULES=most` 而非 `dep`）。

### 2. 换盘或迁移缺驱动卡在 `(initramfs)` 的三步定界

节点在第 ③ 段重启报 `Gave up waiting for root file system device` 并落入 `(initramfs)` 时，立即运行三条只读探针定界：

```bash
# 在 (initramfs) 提示符下对照“内核在找谁”与“此刻看得见谁”
cat /proc/cmdline                       # 看 root=UUID=... 期望挂载哪个标识
ls -l /dev/disk/by-uuid/                # 看内核已识别到的文件系统 UUID 清单
blkid                                   # 核对所有已枚举块设备及其类型与 UUID
```

根据输出做精准分流：

1. **连底层磁盘都看不到（`blkid` 为空或缺少目标盘）** ： **存储控制器驱动缺失** 。切回旧内核或挂载救援盘 `chroot` 后，在 `/etc/initramfs-tools/modules` 补入驱动并执行 `update-initramfs -u -k <版本>`。
2. **看得到目标分区，但 UUID 与 `root=` 不符** ： **启动参数陈旧** 。在 GRUB 菜单按 `e` 临时改写 `root=UUID=<新值>` 进系统，修正后重新生成 `grub.cfg`。
3. **目标 UUID 清晰存在却挂载失败** ： **文件系统模块缺失或元数据损坏** 。先核对归档模块，再只读评估文件系统完整性。

> [!warning] 第一反应不要做什么
> - **不要停在 `grub rescue>` 就重装系统** ：先用 `ls` 探明分区编号是否偏移，八成只需重新定位 `/boot`。
> - **不要手改 `/boot/grub/grub.cfg` 再跑 `update-grub`** ：产物文件会被 `/etc/default/grub` 覆盖冲掉。
> - **不要在 `(initramfs)` 直接改 `/etc/fstab`** ：当前 `/` 是内存临时根，重启即丢；须先挂载真根再 `chroot` 修改。

---

> [!summary] 本篇骨架结论
> 1. Linux 启动按“UEFI 固件 → GRUB2 → `vmlinuz` + `initramfs` → `switch_root` → PID 1”五段单向交接，先看提示符定段，再切入该段首选观测入口。
> 2. `initramfs` 解包为内存临时根打破挂根驱动死锁；改变挂根存储栈须重建 `initramfs` 并经重启验收。

当 `switch_root` 拉起 `/sbin/init` 后，控制权正式移交用户态。PID 1 为何连 root 的 `kill -9` 都免疫？开机慢怎样拆解耗时？一条写坏的 `fstab` 又如何把整机拖入紧急模式？下一篇 [从内核初始化到 PID 1 与目标状态](02_从内核初始化到PID%201与目标状态.md) 继续拆解启动后半程。

> [!info]- 参考资料
> - **Linux/x86 引导协议（`vmlinuz` 与 `HdrS` 约定）** ：[The Linux/x86 Boot Protocol — Linux Kernel 6.8](https://docs.kernel.org/6.8/arch/x86/boot.html)
> - **`initramfs` 与 `rootfs` 内部机制** ：[Ramfs, rootfs and initramfs — Linux Kernel 6.8](https://docs.kernel.org/6.8/filesystems/ramfs-rootfs-initramfs.html)
> - **系统启动全流程权威概述** ：[bootup(7) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)
> - **真实根切换系统工具手册** ：[switch_root(8) — Linux manual page](https://man7.org/linux/man-pages/man8/switch_root.8.html)
> - **GRUB2 配置与救援终端手册** ：[GNU GRUB Manual](https://www.gnu.org/software/grub/manual/grub/grub.html)
> - **UEFI 与 BLS 规范** ：[UEFI Specifications](https://uefi.org/specifications) 与 [Boot Loader Specification — UAPI Group](https://uapi-group.org/specifications/specs/boot_loader_specification/)
> - **RHEL 9 `grubby` 与 `dracut` 官方指南** ：[Managing, monitoring, and updating the kernel — Red Hat Enterprise Linux 9](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/index)
