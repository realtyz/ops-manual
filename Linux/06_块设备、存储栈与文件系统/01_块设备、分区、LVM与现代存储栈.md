---
tags:
  - Linux
  - 存储与文件系统
  - 块设备
  - LVM
  - blk-mq
  - NVMe
created: 2026-11-21
updated: 2026-11-21
---

# 块设备、分区、LVM 与现代存储栈

值班时常会遇到三件让人摸不着头脑的事：主机重启后 `/dev/sdb` 突然变成了另一块盘；云控制台把数据盘从 `500 GiB` 扩到 `1 TiB`，系统里的 `df -h` 却纹丝不动；监控告警某块 NVMe 的 `iostat %util` 飙到 `99%`，业务延迟却稳如泰山。

这三个现场指向同一套底层逻辑： **Linux 内核眼里没有抽象的“一块硬盘”，只有一条自上而下逐层映射的存储栈。** 每一层只回答自己那一层的问题，看错层级就会得出完全相反的结论。

---

## 一、存储栈分层：从应用路径到物理块设备

应用程序读写文件时用的是目录路径，而磁盘硬件只认固定大小的块号（扇区或逻辑块）。Linux 把中间的翻译、切分、冗余与调度拆成一条清晰的分层链路，每一层向下调用、向上暴露统一的块或文件接口。

![Linux 存储栈与写入全链路分层图，包含 VFS、Page Cache 脏页、O_DIRECT 旁路、文件系统、blk-mq 与设备介质](images/fig-06-01-01-linux-storage-stack.png)
*图 06-01-01：Linux 存储栈与写入全链路——默认写入经 VFS 与 Page Cache 异步回写，`O_DIRECT` 旁路页缓存直达文件系统与 `blk-mq` 多队列。*

理解这条分层结构，先记住三道最容易混淆的边界：

| 存储层级 | 典型实体与名称 | 核心职责 | 常见误区 |
| --- | --- | --- | --- |
| **物理块设备** | `/dev/nvme0n1`、`/dev/sda` | 以固定大小扇区提供随机块读写 | 把设备总容量当成文件系统可用空间 |
| **分区 / 阵列 / 加密 / 卷** | `nvme1n1p1`、`/dev/md0`、`/dev/mapper/vg_data-lv_data` | 区间切分、硬件冗余、静态加密与容量池化 | 误以为分区完成后就已经自带文件系统 |
| **文件系统** | `ext4`、`XFS`、`Btrfs` | 管理 inode、目录项、空闲块与崩溃日志 | 忽略元数据与保留块对可用空间的扣减 |
| **挂载点** | `/`、`/data`、`/var/log` | 将文件系统根节点接入统一目录树 | 凭目录名猜测它一定挂在独立磁盘上 |

这里有两条日常高频规则值得记牢。第一， **分区不是文件系统** ：`parted` 或 `fdisk` 切出来的只是一段地址区间，必须执行 `mkfs` 写入超级块与元数据后才能承载文件。第二， **整盘直接建文件系统完全合法** ，云主机数据盘常省去分区表直接格式化整盘。

### 为什么持久化配置里绝不能写 `/dev/sdb`

内核对 SCSI/SATA 磁盘的命名按 **开机扫描顺序** 分配字母（`sda`、`sdb`），而 NVMe 的 `/dev/nvme0n1` 中 `0` 是控制器枚举序号、`n1` 是命名空间编号（分区写作 `nvme0n1p1`）。加盘、换槽位或云盘重挂都会改写扫描顺序，导致重启后同名设备悄悄指向另一块盘。

生产配置必须把“临时枚举名”与“持久身份”彻底拆开：

| 身份标识 | 存储位置 | 稳定性与适用场景 |
| --- | --- | --- |
| **磁盘序列号 / `/dev/disk/by-id/`** | 硬盘固件（udev 自动建软链） | 跟着物理盘走；适合资产台账、换盘核对与底层备份脚本 |
| **文件系统 `UUID`** | 文件系统超级块内部 | 跟着文件系统走（重新 `mkfs` 才变）；`/etc/fstab` 首选 |
| **分区 `PARTUUID` / `LABEL`** | GPT 分区表头或文件系统超级块 | `PARTUUID` 稳定于分区本身；`LABEL` 可读但人工易重名 |
| **`/dev/sdX` / `/dev/nvmeXnY`** | 内核枚举动态生成 | **不保证跨重启一致** ；仅限现场核对后的一次性交互操作 |

---

## 二、分区、LVM、软 RAID 与 LUKS 的职责边界

在物理盘与文件系统之间，现代 Linux 常会叠加分区表、软 RAID、LUKS 加密与 LVM 卷管理。它们都是通过内核块层或 **Device Mapper（设备映射器）** 向上虚拟出新块设备，但各自解决的问题互不替代。

### 1. GPT 分区表与 1 MiB 对齐

旧式 **MBR** 分区表只存在盘头前 512 字节且无备份，受 32 位地址限制单盘上限仅 `2 TiB`。现代 Linux（尤其 UEFI 启动与大容量磁盘）一律采用 **GPT（GUID Partition Table）** ：它在盘头与盘尾各存一份带 CRC 校验的分区表，支持 64 位寻址与默认 128 个分区。

现代分区工具默认把首个分区起点放在 **`1 MiB`（2048 扇区）** 处。这 `1 MiB` 既避开了 GPT 头部元数据，又让分区起始地址天然对齐底层 `4 KiB` 物理扇区与 SSD 擦除块，避免跨扇区写入诱发额外读改写。

### 2. LVM、软 RAID 与 LUKS 各管什么

| 技术层 | 核心解决的问题 | 关键机制与代价 | 绝对不能混淆的边界 |
| --- | --- | --- | --- |
| **LVM（PV / VG / LV）** | 容量弹性：跨盘拼池、在线扩容、维护窗口临时快照 | 通过 Device Mapper 将物理卷（PV）汇聚成卷组（VG），再切出逻辑卷（LV） | **快照不是备份** ：写时复制快照随原卷写入膨胀，写满即失效且与源盘共生死 |
| **软 RAID（`mdadm`）** | 硬件冗余：容忍单块或双块物理盘失效不停服 | 在多盘间做镜像（RAID1/10）或校验（RAID5/6），状态见 `/proc/mdstat` | **RAID 不防误删与勒索** ：逻辑错误会实时同步到所有成员盘 |
| **LUKS（`dm-crypt`）** | 静态加密：防磁盘物理失窃或退役回收时数据泄漏 | 在块设备层透明加解密，挂载前需解锁映射为 `/dev/mapper/<name>` | 解密挂载运行期间不防操作系统内的越权访问 |

生产环境中，多层叠加的经典顺序自下而上是 **物理盘 → 软 RAID → LUKS（按需）→ LVM → 文件系统** 。若把 LVM 放在 RAID 之下，单盘故障会沿着逻辑卷池扩散到整个阵列，极难维护。

若使用 LVM **精简置备（Thin Pool）** 超配容量，风险会高度集中：一旦池的数据水位或元数据水位打满（`lvs -o +data_percent,metadata_percent`），池内 **所有逻辑卷会同时报错或转为只读** ，因此两项水位必须同步告警。

### 3. 两个必算的工程数量级：容量四台阶与 RAID5 重建风险

第一笔账是“标称 `1 TB` 的新盘，为什么 `df -h` 里少了近百 G”。从厂商标称到普通用户可写，容量要经过四次正常扣减：

$$
1\text{ TB} = 10^{12}\text{ B} = \frac{10^{12}}{1024^{3}}\text{ GiB} \approx 931.32\text{ GiB}
$$

换算成二进制 `GiB` 先少约 `6.9%`；接着扣掉 GPT 分区表与 `1 MiB` 起始对齐、文件系统元数据（inode 表、日志、位图），以及 ext4 默认为 root 预留的 `5%` 保留块后，普通用户最终看到的可用空间大约只剩 `870–885 GiB`。这四步全是机制使然，并非丢盘。

第二笔账解释 **为什么大容量机械盘生产环境逐步淘汰 RAID5** 。RAID5 坏掉一块盘后处于零冗余状态，重建期间必须完整读取其余所有成员盘。若单盘容量为 `10 TB`（约 $8 \times 10^{13}\text{ bit}$），面对厂商标称的不可恢复读错误率（URE），重建期遭遇至少一次读错的概率可近似估算为：

$$
P_{\text{fail}} \approx 1 - e^{-\frac{N_{\text{bits}}}{\text{URE}}}
$$

代入消费级磁盘常见标称 $\text{URE} = 10^{14}\text{ bit}$ 时，$P_{\text{fail}} \approx 1 - e^{-0.8} \approx 55\%$；即便换用企业级磁盘（$\text{URE} = 10^{15}\text{ bit}$），单次重建失败风险仍接近 $8\%$。因此大容量阵列应优先选用双校验 RAID6 或镜像条带 RAID10。

---

## 三、通用块层 `blk-mq` 多队列与 NVMe `%util` 失真

早期机械硬盘单盘每秒只能处理百余次随机 I/O，Linux 传统单队列块层用一把全局请求锁就能应付。到了百万级 IOPS 的 NVMe 时代，几十个 CPU 核心争抢同一把单队列锁会把内核彻底锁死。

### 1. Linux 6.x 的 `blk-mq` 两级队列模型

Linux 6.8+ 内核全面运行在 **多队列块层（`blk-mq`，Multi-Queue Block IO Queueing Mechanism）** 之上。它把传统单一队列拆为两级：

```mermaid
flowchart LR
  accDescr: Linux blk-mq 多队列块层架构示意图，展示多个 CPU 核心各自拥有独立的无锁软件暂存队列，再按硬件队列数量映射并派发到 NVMe 控制器的多个硬件提交队列，消除全局锁竞争。
  subgraph SW["软件暂存队列 (每 CPU 独立)"]
    S0["CPU 0 软件队列"]
    S1["CPU 1 软件队列"]
    S2["CPU 2 软件队列"]
    S3["CPU 3 软件队列"]
  end
  subgraph HW["硬件派发队列 (NVMe 多队列)"]
    H0["硬件队列 0 (提交/完成环)"]
    H1["硬件队列 1 (提交/完成环)"]
  end
  S0 --> H0
  S1 --> H0
  S2 --> H1
  S3 --> H1
  H0 --> NVME["NVMe 控制器与多通道闪存"]
  H1 --> NVME
```
*图 06-01-02：`blk-mq` 两级队列拓扑——每 CPU 独立入队消除跨核锁争抢，再映射至 NVMe 多条硬件队列并行处理。*

- **软件暂存队列（SWQ）** ：每个逻辑 CPU 核心独享一条本地队列，请求合并与入队几乎无锁竞争，且天然具备 NUMA 局部性。
- **硬件派发队列（HWQ）** ：直接对接设备驱动与硬件提交队列。NVMe 协议原生支持高达数万对提交/完成队列，内核通常为每个 CPU 核配对一条硬件队列，中断也绑定回原核处理。
- **现代 I/O 调度器** ：NVMe 设备本身具备极高并行度，Ubuntu 24.04 默认常将其调度器设为 **`none`** （直接直通减少调度开销）；针对 SATA/SAS 盘或混合负载，则可选 `mq-deadline`（防请求饿死）、`kyber`（按读写延迟目标自控队列）或 `bfq`（桌面/交互公平性）。

> [!note] RHEL 9 / Rocky 9 差异提示
> - **块层一致、默认文件系统不同** ：Ubuntu 24.04（Linux 6.8）与 RHEL 9（Linux 5.14）均全面运行 `blk-mq` ；差异在于 RHEL 9 默认在 LVM 上创建 XFS，而 Ubuntu 24.04 常规默认使用 ext4。
> - **调度器以现场为准** ：不同云镜像的 udev 规则可能把 NVMe 调度器设为 `none` 或 `mq-deadline`，排障时一律读取 `/sys/block/<dev>/queue/scheduler`。

### 2. 为什么 NVMe 下 `iostat %util` 到 100% 仍可能有余量

这是传统运维切到 NVMe 后最常踩的告警误区。内核在 `/proc/diskstats` 中统计“设备忙时间（io_ticks）”的口径非常简单： **只要任意时刻设备上至少有 1 个在途 I/O 请求未完成，计时器就持续走字；`%util` 就是采样周期内该忙时间的占比。**

对一次只能驱动单个磁头的传统机械盘来说，“几乎每时每刻都有请求在跑”基本等同于磁盘饱和。

但对拥有多条硬件队列、内部数十个并发闪存通道的 NVMe 来说，哪怕业务每隔 `0.15 ms` 单线程发一个耗时 `0.2 ms` 的小读请求，设备也会全时段有 `1` 个请求在途——此时 `%util` 立刻飙到 `100%` ，而真实并发度（`aqu-sz ≈ 1`）可能还不到满载能力的 `5%` 。

> [!tip] 衡量 NVMe 真实压力的正确抓手
> 在多队列 NVMe 或高端云盘上，把 `%util` 当作“设备是否一直有活干”的活性指示即可，切勿当作饱和告警阈值。判断 NVMe 是否真正吃紧，必须联看 **`r_await` / `w_await` 是否脱离基线飙升** 、 **`aqu-sz` 队列深度是否堆积** ，以及当前 IOPS 与吞吐是否逼近硬件规格上限（详见第 05 篇）。

---

## 四、现场实证：用 `lsblk`、`blkid` 与 `sysfs` 核验存储栈

在 `app-node-01` 上接管一块盘或排查存储拓扑时，只需四条只读命令就能把设备身份、分区、LVM 映射与 `blk-mq` 队列配置全部对齐。

```bash
# 1. 一眼看清盘型号、序列号、介质类型(ROTA=0为SSD/NVMe)、分区与挂载映射（只读）
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINT,ROTA,MODEL,SERIAL

# 2. 核对底层设备与逻辑卷的文件系统签名及稳定 UUID（只读）
sudo blkid /dev/nvme1n1p1 /dev/mapper/vg_data-lv_data

# 3. 接管新盘/回收盘前务必只读扫描残留签名（-n 绝不写盘）
sudo wipefs -n /dev/nvme1n1

# 4. 检查 NVMe 的 blk-mq 硬件队列数、调度器与最大队列深度（只读）
ls -d /sys/block/nvme1n1/mq/* | wc -l
cat /sys/block/nvme1n1/queue/scheduler /sys/block/nvme1n1/queue/nr_requests
```

典型输出与关键字段解读：

```text
NAME                SIZE TYPE FSTYPE      UUID                                 MOUNTPOINT ROTA MODEL             SERIAL
nvme0n1             100G disk                                                                0 NVMe_Sys_100G     SN-SYS-001A
├─nvme0n1p1         512M part vfat        4A1B-9C2D                            /boot/efi     0
└─nvme0n1p2        99.5G part ext4        8f3c1e2a-4b11-4c9a-9e01-72a91c0d2201 /             0
nvme1n1             500G disk                                                                0 NVMe_Data_500G    SN-DAT-002B
└─nvme1n1p1         500G part LVM2_member 9c22a1-f8e2-40d1-8a11-112233445566                 0
  └─vg_data-lv_data 400G lvm  xfs         d4e5f6a7-1234-4abc-89de-001122334455 /data         0

# /sys/block/nvme1n1/mq/* 计数输出：8（与 app-node-01 的 8 vCPU 一一对应）
# /sys/block/nvme1n1/queue/scheduler 输出：[none] mq-deadline kyber bfq
# /sys/block/nvme1n1/queue/nr_requests 输出：1023
```

从这份快照能立刻确认两层拓扑：`nvme1n1` 是纯固态 NVMe（`ROTA=0`），序列号 `SN-DAT-002B` 锁死了物理身份，且底层已开启 `8` 条 `blk-mq` 硬件队列并直通 `none` 调度器。

上层 `nvme1n1p1` 标记为 `LVM2_member`，逻辑卷 `vg_data-lv_data` 目前划出 `400 GiB` 挂在 `/data` ，卷组内还留有 `100 GiB` 空闲额度供后续在线扩容。

> [!warning] 第一反应不要做什么
> - **不要凭 `/dev/sdb` 或 `/dev/nvme1n1` 盲敲格式化或分区命令** ：动盘前必须核对 `SERIAL`、`SIZE`、`MOUNTPOINT` 与 `wipefs -n` 签名，防止认错盘当场抹掉业务数据。
> - **不要把 `lsblk` 的裸盘容量当作可用空间** ：进制换算、元数据与保留块会正常扣减数个百分点。
> - **不要把 RAID 或 LVM 快照当成备份** ：误删与勒索会穿透阵列，快照写满即失效且与源盘共命运。
> - **不要用单列 `%util > 95%` 给 NVMe 配强告警** ：先核对 `await` 与 `aqu-sz` 避免误报噪音。

核验完块设备拓扑与物理身份后，下一个关键问题自然浮现：块设备向上交出的只是一排冷冰冰的扇区编号，Linux 是如何把它变成目录树、文件名、权限与软硬链接的？

---

> [!summary] 本篇骨架结论
> 1. Linux 存储栈自下而上按物理块设备、分区/阵列/加密/LVM、文件系统与挂载点分层；持久配置一律绑定 `UUID` 或 `/dev/disk/by-id/`，绝不依赖枚举设备名。
> 2. GPT 提供头尾双表与 `1 MiB` 对齐；LVM 解决弹性扩容，RAID 解决物理冗余，LUKS 解决静态加密，三者职责正交且均不能替代离线备份。
> 3. Linux 6.x 通用块层采用 `blk-mq` 每 CPU 软件队列对接多硬件队列；NVMe 下 `%util` 仅反映“至少 1 个请求在途的时间比”，接近 `100%` 并不代表磁盘饱和。

块设备层把磁盘抽象成了按块读写的容器，真正赋予文件名字、权限、元数据与崩溃一致性的，是架在它之上的虚拟文件系统与具体文件系统实现。下一篇 [VFS、inode 与主流文件系统结构](02_VFS、inode与主流文件系统结构.md) 我们拆开这一层。

> [!info]- 参考资料
> - **Linux 6.8 `blk-mq` 多队列块层文档** ：[Multi-Queue Block IO Queueing Mechanism](https://docs.kernel.org/6.8/block/blk-mq.html)
> - **块设备统计口径（`/sys/block/<dev>/stat` 与忙时间）** ：[Block Layer Statistics](https://docs.kernel.org/6.8/block/stat.html)
> - **Device Mapper（LVM / dm-crypt / Thin Pool）内核文档** ：[Device Mapper Administration](https://docs.kernel.org/6.8/admin-guide/device-mapper/index.html)
> - **Linux 软 RAID（MD）管理指南** ：[RAID Arrays Guide](https://docs.kernel.org/6.8/admin-guide/md.html)
> - **块设备观测工具手册** ：[lsblk(8)](https://man7.org/linux/man-pages/man8/lsblk.8.html) · [blkid(8)](https://man7.org/linux/man-pages/man8/blkid.8.html)
