---
tags:
  - Linux
  - 存储与文件系统
  - VFS
  - inode
  - ext4
  - XFS
  - Btrfs
created: 2026-11-21
updated: 2026-11-21
---

# VFS、inode 与主流文件系统结构

线上排障经常碰到两个让人摸不着头脑的现象：明明用 `rm` 删掉了文件，硬链接另一头的名字照样能读出完整内容；一块 `200 GiB` 的 ext4 数据盘才用了四成容量，新建一个空文件却直接报 `No space left on device`。

要让这些反直觉现象瞬间变得理所当然，只需看清两件事： **VFS 如何把文件名、元数据与数据块拆开存放** ，以及 **ext4、XFS 与 Btrfs 底层到底怎么分配空间与写日志** 。

---

## 一、VFS 抽象层：四类核心内核对象

一台 Linux 服务器上可能同时挂着 ext4 根分区、XFS 数据盘、tmpfs 内存盘、`/proc` 伪文件系统与远程 NFS 共享目录。应用程序无需关心底层差异，一律调用 `open()`、`read()`、`write()` 与 `stat()` 就能正常工作。

撑起这份统一体验的中间层叫 **VFS（Virtual File System，虚拟文件系统）** 。它就像内核里的总机交换台，把千差万别的文件系统统一抽象为四类核心对象：

```mermaid
flowchart LR
  accDescr: Linux VFS 四类核心对象协作关系图，进程通过文件描述符表指向打开文件对象 file，路径解析通过目录项 dentry 映射到索引节点 inode，最终由 inode 定位超级块与磁盘数据块。
  P["进程 fd 表"] --> F["file (打开文件对象 / 读写偏移)"]
  F --> D["dentry (路径名 -> inode 缓存)"]
  D --> I["inode (元数据与数据块指针)"]
  I --> SB["superblock (文件系统全局账本)"]
  I --> BLK["物理数据块 (Data Blocks)"]
```
*图 06-02-01：VFS 四类内核对象协作链路——文件名落在 `dentry`，属性与块指针落在 `inode`，进程打开状态落在 `file`，整盘汇总账本落在 `superblock`。*

每类对象各司其职，出问题时的表现也截然不同：

| VFS 对象 | 存放的核心内容 | 内存缓存与排障关联 |
| --- | --- | --- |
| **superblock（超级块）** | 文件系统总块数、空闲块、inode 总数、块大小、挂载状态与特性标记 | `df` 直接读此账本；损坏会导致无法挂载，需靠备份超级块恢复 |
| **inode（索引节点）** | 权限、属主属组、时间戳、链接计数（`nlink`）、文件大小与数据块指针 | **不存文件名** ；单文件系统内 inode 号唯一，耗尽直接报 `ENOSPC` |
| **dentry（目录项）** | 文件名到 inode 号的映射关系与父子目录树结构 | 缓存在内核 Slab（`dentry_cache`），海量小文件会推高 `SReclaimable` |
| **file（打开文件对象）** | 进程调用 `open()` 后创建的会话状态，记录当前读写偏移与打开标志 | 即使目录项已删，只要 `file` 引用计数未归零，数据块就不会释放 |

这里藏着 Linux 文件系统最核心的一条结构铁律： **文件名不在 inode 里，而在所在目录的目录项（dentry）里。** 目录本身也是一种特殊文件，它的内容就是一张“文件名 → inode 号”的映射表。

> [!tip] 为什么海量小文件扫描会推高内存里的 `SReclaimable`？
> 为了避免每次访问路径都重新读盘遍历目录，内核把近期用过的 `dentry` 与 `inode` 缓存在 Slab 对象池中（第 05 章已介绍其归入 `/proc/meminfo` 的 `SReclaimable`）。当备份程序扫描数百万小文件时，这部分内核缓存可能迅速膨胀至数 GiB，但它在内存压力下可被安全回收，不必盲目紧张。

---

## 二、硬链接、软链接与文件删除的真实条件

一旦把“文件名在 dentry、数据指针在 inode”这条铁律立住，硬链接、软链接、`mv` 和 `rm` 的全部行为都可以直接推演出来。

| 对比维度 | 硬链接（Hard Link，`ln`） | 软链接 / 符号链接（Symbolic Link，`ln -s`） |
| --- | --- | --- |
| **底层本质** | 给同一个 inode 新增一条目录项（名字不同，inode 号完全相同） | 创建一个独立的新 inode，数据内容仅仅是目标文件的路径字符串 |
| **链接计数变化** | 目标 inode 的 `Links`（`nlink`）加 1 | 目标 inode 的 `nlink` 不变 |
| **能否跨文件系统或链接目录** | 不能跨文件系统（不同分区 inode 独立编号）；禁止普通用户硬链目录防成环 | 可以跨文件系统，也可以指向目录或尚不存在的路径 |
| **原文件名删除后** | 只要 `nlink > 0`，数据完好无损，通过剩余硬链接仍可正常读写 | 原路径消失后立即变成悬空链接（dangling link），打开报 `ENOENT` |

同样道理，在 **同一文件系统内执行 `mv`** 之所以无论文件多大都能瞬间完成，是因为它只改写了目录项里的名字映射，没有挪动一个字节的数据块，文件的 inode 号也保持不变；而跨文件系统 `mv` 必须退化为“复制全部数据 + 删除源文件”。

### `rm` 删除文件后，磁盘空间何时真正归还？

调用 `unlink(2)`（即 `rm`）删除文件时，内核并不会立刻把磁盘扇区清空，而是严格执行两步判定：

1. **移除目录项并递减 `nlink`** ：从当前目录表中抹掉该文件名，对应 inode 的硬链接计数减 `1`。
2. **双零回收判定** ：只有当 **硬链接计数 `nlink == 0` 且所有进程的打开文件引用计数（`fd`）也归零** 时，内核才会回收该 inode 并把对应数据块标为空闲。

这也埋下了生产环境最经典的悬案：如果某日志采集进程一直握着 `app.log` 的写入句柄，值班人员直接 `rm app.log` 后，目录项确实没了（`du` 查不到），但因为 `file` 引用计数仍大于 `0`，超级块记账一分未减（`df` 纹丝不动）——关于如何对账与安全释放，下一篇会彻底拆解。

---

## 三、ext4、XFS 与 Btrfs 的结构取舍

同样遵循 VFS 接口，Linux 生产环境最主流的三套本地文件系统—— **ext4** 、 **XFS** 与 **Btrfs** ——在底层数据结构上走了三条不同路线，直接决定了它们的扩容、缩容、并发与容错边界。

| 对比维度 | ext4 | XFS | Btrfs |
| --- | --- | --- | --- |
| **核心物理布局** | 划分为多个 **块组（Block Group）** ，采用 Extent 连续区间索引 | 划分为多个 **分配组（AG，Allocation Group）** ，各 AG 独立 B+ 树并行分配 | 全程 **写时复制（CoW）** B-tree，数据与元数据均支持端到端校验和 |
| **inode 分配策略** | `mkfs` 时 **静态预分配** 固定数量，小文件过多会先于容量耗尽 | **动态按需分配** （受 `imaxpct` 比例约束），常规场景极少耗尽 | 动态分配，无静态 inode 耗尽上限 |
| **在线扩容 / 离线缩容** | 支持在线扩容（`resize2fs`）， **支持卸载后离线缩容** | 支持在线扩容（`xfs_growfs`）， **完全不支持缩容** | 支持在线扩缩容、子卷（Subvolume）与瞬时快照 |
| **核心优势场景** | 通用根分区、需要灵活缩容或工具链兼容性极佳的场景 | 数十 TiB 大容量、海量小文件、高并发多线程读写与数据库数据盘 | 需要原生快照回滚、透明压缩或静默比特翻转（bit rot）校验的场景 |
| **工程注意点** | 默认保留 5% 空间给 root；超大目录与高并发分配略逊于 XFS | 不能缩容；早期崩溃未挂时不要轻易加 `-L` 清空日志 | 高随机写数据库在 CoW 下易碎片化与写放大；生产慎用原生 RAID5/6 |

### 为什么 ext4 会提前“inode 耗尽”？

ext4 在格式化时按预设的 **每 inode 字节数（bytes-per-inode，默认 `-i 16384` 即 `16 KiB`）** 一次性算出整盘 inode 总数：

$$
N_{\text{inode}} \approx \frac{\text{文件系统总字节数}}{\text{bytes-per-inode}}
$$

拿一块 `100 GiB` 的默认 ext4 分区代入估算：

$$
N_{\text{inode}} \approx \frac{100 \times 1024^{3}\text{ B}}{16384\text{ B}} = 6{,}553{,}600 \approx 655\text{ 万个}
$$

假如某缓存目录疯狂生成平均 `2 KiB` 的会话小文件（按 `4 KiB` 块对齐实际各占 `4 KiB`），当文件总数冲到 `655` 万个时，数据块只消耗了约 `25 GiB`（容量使用率仅 `25%`），但 inode 已被吃干抹净，后续所有创建操作立即触发 `ENOSPC`。

同样值得提前牢记： **块大小、ext4 的 `-i` inode 密度、XFS 的分配组数量（`agcount`）都在 `mkfs` 瞬间锁死，事后无法在线修改** ，想改只能备份、重新格式化并恢复数据。

> [!note] RHEL 9 / Rocky 9 差异提示
> Ubuntu 24.04 LTS 默认根文件系统为 **ext4** ，同时内核完整支持 ext4、XFS 与 Btrfs；而 RHEL 9 / Rocky 9 默认全线采用 **XFS** ，且红帽官方内核已移除 Btrfs 支持。跨发行版制定存储标准时，若追求最大通用性与免去 inode 静态上限烦恼，“LVM + XFS”往往是最省心的组合（前提是不需要缩容）。

---

## 四、元数据日志（Journal）与崩溃一致性的边界

向磁盘写入一个新文件，内核至少要同步更新四处元数据：分配空闲 inode、修改块位图、往父目录写入目录项、刷新超级块统计。如果写到一半服务器突然掉电，磁盘上就会留下一套自相矛盾的残破结构。

ext4（经 JBD2 模块）与 XFS 的解法是 **元数据日志（Journaling / Write-Ahead Logging）** ：先把“打算改哪些元数据”按顺序写进磁盘上一块连续日志区并打上提交标记，再慢慢把改动落到正式位置。掉电重启再次挂载时，内核只需顺序 **重放（replay）** 已提交日志、丢弃半截事务，几秒内即可恢复结构一致。

理解日志必须守住两条底线：

- **ext4 三种日志模式的取舍** ：默认是 **`data=ordered`** （先保证数据块落盘，再提交元数据日志，兼顾性能且避免崩溃后读到旧脏块）；`data=journal` 连数据也写两遍，最稳但写放大翻倍；`data=writeback` 不保顺序，崩溃后新文件里可能混入其他文件的残留垃圾数据，生产极少开启。
- **日志只保“结构一致”，不保“未落盘数据”，更不是备份** ：元数据日志模式（含 XFS 延迟日志）不会替尚未 `fsync` 的应用内容兜底，也救不回人工 `rm`。Btrfs 则依靠 CoW 写入新块再原子切换树根实现崩溃一致，同样无法替代离线备份。

---

## 五、现场实证：透视 inode、硬链接与文件系统参数

下面在 `app-node-01` 上演示如何用只读命令查验单文件元数据、验证硬软链接差异，以及读取 ext4 与 XFS 的核心结构参数。

```bash
# 1. 同屏核对文件的 inode 号、硬链接数(Links)、表观大小(Size)与实际 512B 块数(Blocks)
stat /var/log/app/current.log

# 2. 查看 ext4 的总块数、保留块数、总 inode 数、出错策略与日志特性（只读）
sudo tune2fs -l /dev/nvme0n1p2 | grep -E 'Block count|Reserved block count|Block size|Inode count|Free inodes|Errors behavior|Filesystem state'

# 3. 查看 XFS 的块大小、分配组(agcount)、动态 inode 上限(imaxpct)与 reflink 特性（只读）
xfs_info /data

# 4. 永远将容量使用率与 inode 使用率放在同一屏核对（只读）
df -hT / /data; df -i / /data
```

典型输出与关键字段解读：

```text
# tune2fs -l /dev/nvme0n1p2 关键输出（ext4 根分区）
Filesystem state:         clean         # clean 代表正常卸载或日志一致；含 errors 说明曾检测出损坏
Errors behavior:          Continue      # 注意：默认是 Continue（带伤继续写），生产建议显式设为 remount-ro
Inode count:              6553600       # mkfs 时锁死的静态上限（约 655 万个）
Block count:              26083328      # 总 4 KiB 块数（约 99.5 GiB）
Reserved block count:     1304166       # 为 root 预留约 5%（约 4.97 GiB）
Free inodes:              6124810       # 剩余可用 inode
Block size:               4096          # 标准 4 KiB 块，与内存页对齐

# xfs_info /data 关键输出（XFS 数据盘）
meta-data=/dev/mapper/vg_data-lv_data isize=512    agcount=4, agsize=26214400 blks
data     =                       bsize=4096   blocks=104857600, imaxpct=25
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=51200, version=2
realtime =none                   extsz=4096   blocks=0, rtextents=0
# 注：agcount=4 表示 4 个并行分配组；imaxpct=25 允许最多 25% 空间动态分配给 inode；ftype=1 为 OverlayFS 容器所必需
```

注意 XFS 输出里的 **`ftype=1`** 字段：它表示目录项内嵌文件类型信息，是现代 Linux 宿主机承载容器 OverlayFS 的硬前提（Ubuntu 24.04 与 RHEL 9 格式化 XFS 默认均已开启）。

> [!warning] 第一反应不要做什么
> - **绝不要在已挂载为可读写的分区上运行 `e2fsck` 或 `xfs_repair`** ：修复工具直接改写底层磁盘扇区，会与内核内存里的元数据缓存互相踩踏，把轻伤修成彻底报废。
> - **不要把 `e2fsck -y` 或 `xfs_repair -L` 当成常规起手式** ：`-y` 在元数据矛盾时可能直接删除包含数据的孤儿链，`-L` 会强制清空 XFS 日志造成未落盘元数据永久丢失；动手前必须先卸载、先跑只读干跑检查（`-n`）并备份元数据镜像（`e2image` / `xfs_metadump`）。
> - **不要等到容量和 inode 写满才想起查选型参数** ：块大小、ext4 inode 密度与 XFS `agcount` 无法在线更改，上线前务必在基线台账里留档。

看清了单块文件系统内部如何管理名字、inode 与数据块，下一层变数来自文件系统如何拼入整机目录树——不同挂载点相互遮挡、容器命名空间视图分离，往往就是 `df` 与 `du` 对不上账的源头。

---

> [!summary] 本篇骨架结论
> 1. VFS 通过 `superblock`、`inode`、`dentry` 与 `file` 四类对象统一屏蔽底层差异；文件名存于目录项而非 inode，只有 `nlink` 与打开 `fd` 引用双双归零时磁盘块才会真正回收。
> 2. 选型抓三条铁律：需要停机缩容选 **ext4** ；面向海量小文件、数十 TiB 与高并发写入选 **XFS** （支持动态 inode 但不能缩容）；需要端到端校验与 CoW 快照且熟悉写放大边界时评估 **Btrfs** 。
> 3. 元数据日志只保证崩溃后结构一致，不保证未刷盘数据完整，也不替代备份；一切离线修复工具必须在卸载后先只读预检再备份执行。

接下来，我们进入日常排障出现频率最高的一关：当多个文件系统挂载到同一棵目录树里，究竟该怎么用一套确定流程把 `df`、`du`、保留块、稀疏文件与 inode 耗尽的糊涂账算清？下一篇 [挂载命名空间、容量边界与空间对账](03_挂载命名空间、容量边界与空间对账.md) 逐一拆解。

> [!info]- 参考资料
> - **Linux 6.8 虚拟文件系统（VFS）架构总览** ：[Overview of the Linux Virtual File System](https://docs.kernel.org/6.8/filesystems/vfs.html)
> - **ext4 磁盘数据结构与管理文档** ：[ext4 Data Structures and Algorithms](https://docs.kernel.org/6.8/filesystems/ext4/index.html) · [ext4 Administration Guide](https://docs.kernel.org/6.8/admin-guide/ext4.html)
> - **XFS 文件系统管理文档** ：[XFS Administration Guide](https://docs.kernel.org/6.8/admin-guide/xfs.html)
> - **Btrfs 官方文档（CoW、校验与子卷）** ：[Btrfs Documentation](https://btrfs.readthedocs.io/en/latest/)
> - **链接、删除与元数据工具手册** ：[unlink(2)](https://man7.org/linux/man-pages/man2/unlink.2.html) · [stat(2)](https://man7.org/linux/man-pages/man2/stat.2.html) · [tune2fs(8)](https://man7.org/linux/man-pages/man8/tune2fs.8.html)
