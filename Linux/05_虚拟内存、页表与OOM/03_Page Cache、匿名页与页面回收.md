---
tags:
  - Linux
  - 内存管理
  - PageCache
  - 页面回收
  - MGLRU
created: 2026-11-21
updated: 2026-11-21
---

# Page Cache、匿名页与页面回收

线上巡检经常出现两种截然相反的恐慌：一种是 `free -h` 里的 `free` 列只剩 `120 MiB`，值班同学立刻喊着扩容，其实机器跑得极其顺滑；另一种是把 `ps` 里所有进程的 `RSS` 加起来只有 `18 GiB`，整机 `used` 却高达 `40 GiB`，大家怀疑统计坏了，却找不到消失的 `22 GiB`。

看懂这两件事的钥匙只有一把： **分清物理内存的四类归属，再看懂内核按什么节奏回收它们。**

---

## 一、物理内存的四类归属：为什么进程 `RSS` 加总对不上整机

一台运行中的 Linux 主机，物理内存并非全部分给了业务进程的堆和栈。所有已占用页框按来源与回收性质可分为四大类：

| 物理归属 | `/proc/meminfo` 核心字段 | 内容说明 | 压力下能否直接回收 |
| --- | --- | --- | --- |
| **匿名页（Anon）** | `AnonPages` | 进程的堆、栈、私有匿名映射，没有对应磁盘文件 | 不能丢弃；无 swap 时不可回收，有 swap 时需换出 |
| **页缓存（Page Cache）** | `Cached`（需扣除 `Shmem`）、`Buffers` | 缓存的磁盘文件数据与块设备元数据 | 干净页可直接丢弃；脏页（`Dirty`）需先回写磁盘再回收 |
| **共享内存与 tmpfs** | `Shmem` | `/dev/shm`、POSIX/SysV 共享内存与 tmpfs 文件 | **计入 `Cached`，但本质无后端磁盘文件** ，无 swap 时不可回收 |
| **内核自身对象** | `Slab`（`SReclaimable` + `SUnreclaim`）、`PageTables`、`KernelStack` | 内核目录项/inode 缓存、驱动结构、页表与内核栈 | `SReclaimable` 可回收；`SUnreclaim` 与 `PageTables` 不可回收 |

看清这张表，就能立刻回答“为什么所有进程 `RSS` 相加永远对不上整机已用”：

1. **共享页重复计数** ：多个进程共用同一份动态库或共享内存时，直接累加 `RSS` 会偏大（跨进程累加应看 `smaps_rollup` 的 `Pss`）。
2. **`Shmem` 与 tmpfs 隐身** ：往 `/dev/shm` 或 tmpfs 写入的大文件会吃掉大量物理内存，却未必完整挂在某个进程的 `RSS` 上，且藏在 `Cached` 总数里。
3. **内核对象不归属单进程** ：大量小文件撑大的 dentry/inode 缓存、驱动泄漏导致的 `SUnreclaim`、`PageTables` 与 `KernelStack` 只记在内核账下。
4. **未映射的 Page Cache** ：文件被读过并关闭后，数据页仍留在 Page Cache 中加速下次读取，不再关联任何进程。

### `free` 很小不可怕，真正要看 `MemAvailable`

Linux 的设计哲学是“闲着也是闲着”——只要还有空闲页框，内核就会尽可能用它来缓存磁盘文件。因此 `MemFree` 接近 0 是健康高负载机器的常态，真正衡量“在不触发严重换页的前提下还能分配多少内存”的是 `MemAvailable`。

内核对 `MemAvailable` 的核心估算逻辑可以概括为：

$$
\text{MemAvailable} \approx \text{MemFree} - \text{TotalReserve} + \text{ReclaimableFileCache} + \text{ReclaimableSlab}
$$

其中 `TotalReserve` 是系统为紧急分配保留的低水位余量。

> [!warning] `Cached` 包含 `Shmem`：没有 swap 时，`buff/cache` 会骗人
> - **`buff/cache` 暗藏不可回收项** ：`free` 的 `buff/cache` 汇总了 `Buffers`、`Cached` 与 `SReclaimable`，而 `/proc/meminfo` 的 `Cached` 本身 **包含了 `Shmem`** 。
> - **无 swap 时 `Shmem` 无法落盘** ：若关闭 swap 的主机上 `/dev/shm` 或 `tmpfs` 占了 `16 GiB`，`buff/cache` 账面看似宽裕，这 `16 GiB` 却根本无法回收。核对余量务必联动查看 `MemAvailable`、`Shmem` 与 `SUnreclaim`。

---

## 二、水位线、页面回收与 Linux 6.1+ MGLRU

当物理内存持续消耗、空闲页框不断减少时，内核不会等到彻底归零才动手，而是为每个内存管理区（Zone）划出三条 **水位线（Watermark）** ：`high`、`low` 与 `min`，基准由内核参数 `vm.min_free_kbytes` 推导。

```mermaid
flowchart TD
  accDescr: 空闲内存跌破 high、low、min 三道水位线后，内核依次触发 kswapd 异步后台回收、分配线程同步直接回收（Direct Reclaim），直至回收失败进入 OOM 路径。
  A["空闲页框充足 (>= high)"] --> B{"跌破 low 水位?"}
  B -- "是" --> C["唤醒 kswapd 后台异步回收至 high"]
  C --> D{"分配速度过快, 继续跌破 min 水位?"}
  D -- "否" --> A
  D -- "是" --> E["触发 Direct Reclaim (同步阻塞分配线程)"]
  E --> F{"回收出足够页框?"}
  F -- "是" --> C
  F -- "否" --> G["触发 OOM Killer"]
```
*图 05-03-01：内存三道水位线与回收升级路径——`kswapd` 负责温和的后台回收，一旦跌破 `min` 进入 Direct Reclaim，业务线程本身就会被迫停下来干回收的活，直接表现为延迟毛刺。*

### 1. `vm.swappiness` 是权重，不是开关

回收扫描时，内核面临一道选择题：优先腾出文件页（Page Cache），还是把冷匿名页换出到 swap？参数 `vm.swappiness`（Linux 5.8 起取值范围为 `0` 到 `200`，默认 `60`）表达的正是这两者之间的 **相对倾向权重** ，数值越低越倾向先回收文件页，数值越高越倾向平衡回收匿名页。

**即使把 `vm.swappiness` 设为 `0`，也绝不等于禁用 swap** ：当文件页已经几乎无可回收、内存逼近枯竭时，内核依然会换出匿名页以保命。要彻底关闭换页，只能执行 `swapoff` 或在 cgroup 层把 `memory.swap.max` 设为 `0`——代价是把“变慢”直接换成了“触发 OOM 被杀”。

### 2. 现代回收框架：Linux 6.1+ MGLRU 概念与入口

传统 Linux 长期采用双链表（Active / Inactive LRU）分别管理匿名页与文件页。在百 GiB 级大内存主机上，双链表容易因为一次顺序扫盘污染缓存，或因扫描冷热页不够精细而消耗过多 CPU。

从 Linux 6.1 起，内核合入了 **多代 LRU（MGLRU，Multi-Gen LRU）** 框架。它把内存页按访问新旧划分为多代（默认最多 4 代），借助页表硬件访问位高效筛选真正最冷的页，显著减少直接回收停顿与误逐热页的概率。在 Ubuntu 24.04（Linux 6.8+）上，可以通过 sysfs 查看启用状态：

```bash
# 查看 MGLRU 特性掩码（非 0 表示内核已启用 MGLRU，只读）
cat /sys/kernel/mm/lru_gen/enabled
# 常见输出如 0x0007（表示默认开启核心多代回收特性）
```

> [!note] RHEL 9 / Rocky 9 差异提示
> Ubuntu 24.04（Linux 6.8）默认编译并启用 MGLRU；RHEL 9 主线基于 5.14 内核，默认仍以传统 Active/Inactive LRU 为主。排障时可通过 `/sys/kernel/mm/lru_gen/` 目录是否存在直接确认当前主机是否处于 MGLRU 路径下。

---

## 三、脏页回写与“写入变慢”的真相

应用向普通文件写入数据时，数据默认先落在 Page Cache 中并被标为 **脏页（Dirty Page）** ，`write()` 随即返回；真正刷盘由内核回写线程在后台完成。回写节奏由两组参数控制：

- **后台起跑线** ：`vm.dirty_background_ratio`（默认多为 `10`，或绝对字节数 `vm.dirty_background_bytes`），脏页占比超过该值后唤醒内核回写线程异步刷盘，写进程不阻塞；
- **强制限速线** ：`vm.dirty_ratio`（默认多为 `20`，或 `vm.dirty_bytes`），脏页冲到该线后， **写入进程本身会被内核强制节流阻塞** ，直到脏页落回阈值以下。

在 32 GiB 可用可回写内存的主机上，若使用默认百分比（`10%` / `20%`），两道阈值分别约为：

$$
\text{后台回写线} \approx 32\text{ GiB} \times 10\% = 3.2\text{ GiB}, \qquad \text{同步限速线} \approx 32\text{ GiB} \times 20\% = 6.4\text{ GiB}
$$

因此遇到“写入延迟飙高”时，先别急着把 `dirty_ratio` 调小，而要先分清两种截然不同的瓶颈：

- **设备队列排队** ：`/proc/meminfo` 的 `Dirty` 远低于限速阈值，但 `iostat -x` 里 `w_await` 与 `aqu-sz` 很高。说明磁盘本身吞吐跟不上或存在同步 `fsync`，调低 `dirty_ratio` 无法提升磁盘极限速度。
- **回写限速触发** ：`Dirty` 长期死死贴着 `dirty_ratio` 对应的字节线，`vmstat` 的 `wa` 高，同时批量写入周期性卡死。此时大内存机器可改用 `dirty_background_bytes` 与 `dirty_bytes`（例如 `256 MiB` / `1 GiB`），把突发性大刷盘抹平为细水长流的持续落盘。

---

## 四、现场实证：一分钟完成整机对账与压力定性

### 1. 核对整机内存构成与脏页水位

```bash
# 第一步：看整机可用内存与缓存总量（只读）
free -m

# 第二步：拆开缓存、共享内存、内核 Slab 与脏页（只读）
grep -E '^(MemTotal|MemFree|MemAvailable|Buffers|Cached|Shmem|Slab|SReclaimable|SUnreclaim|PageTables|Dirty|Writeback):' /proc/meminfo
```

典型输出示例（以 `app-node-01` 32 GiB 主机为例）：

```text
MemTotal:       32864256 kB   # 31.3 GiB 总物理内存
MemFree:          412800 kB   # 仅 403 MiB 完全空闲（正常，不慌）
MemAvailable:   16842752 kB   # 16.1 GiB 实际可用（健康）
Buffers:          512000 kB   # 500 MiB 块设备元数据缓冲
Cached:         15925248 kB   # 15.2 GiB（注意：已含下方 Shmem）
Shmem:            245760 kB   # 240 MiB 共享内存/tmpfs（占比小，安全）
Slab:            1433600 kB   # 1.37 GiB 内核对象缓存
SReclaimable:    1126400 kB   # 1.07 GiB 可回收（dentry/inode）
SUnreclaim:       307200 kB   # 300 MiB 不可回收内核内存
PageTables:        65536 kB   # 64 MiB 全机页表总开销
Dirty:             12288 kB   # 12 MiB 脏页（远低于回写阈值）
Writeback:             0 kB   # 0 KiB 正在刷盘
```

### 2. 用 `vmstat`、PSI 与 `pgmajfault` 判断是否在抖动（Thrashing）

```bash
# 持续采样 5 秒：务必忽略第 1 行（自开机以来的平均值），从第 2 行起读
vmstat 1 5
```

```text
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff    cache   si   so    bi    bo   in   cs us sy id wa st
 2  0 102400 412800 512000 17051648    0    0    12    48  320  640  8  2 89  1  0  # 第1行：开机均值，忽略
 1  0 102400 410240 512000 17052500    0    0     0    64  812 1420  6  2 92  0  0  # 第2行起：si/so 均为 0
 3  0 102400 409600 512000 17052800    0    0     0    32  790 1380  7  2 91  0  0
 1  0 102400 408960 512000 17053100    0    0     0    48  805 1405  6  2 92  0  0
 2  0 102400 409120 512000 17053020    0    0     0    16  784 1360  7  2 91  0  0
```

（注：现代 `procps-ng` 中 `vmstat` 的 `cache` 列同时包含 `Cached` 与 `SReclaimable`，因此上述数值对应上方 `/proc/meminfo` 的 `15925248 + 1126400 = 17051648 kB`。）

只要满足下面三条，就说明即便 `swpd` 非 0、历史上换出过冷页，当前系统依然 **没有内存压力** ：

1. `vmstat` 第 2 行起的 `si`（换入）与 `so`（换出）为 `0`（真正危险的是 `si` 与 `so` **同时持续非 0** ，即内存颠簸 thrashing）；
2. `/proc/pressure/memory` 的 `some` 与 `full` 的 `avg10`/`avg60` 接近 `0.00`；
3. `/proc/vmstat` 中 `allocstall_*`（直接回收次数）与 `pgmajfault` 差值平稳不飙升。

```bash
# 核对内存压力停顿（PSI）与直接回收累计计数（只读，连续读两次看差值）
cat /proc/pressure/memory
grep -E '^(pgmajfault|allocstall_)' /proc/vmstat
```

### 3. 区分“内存泄漏”“无上限缓存”与“正常增长”

当某个服务内存连续几天缓慢上涨时，不要凭感觉争论，按两步拿曲线定性：

- **先拆构成** ：按固定间隔记录 `/proc/<pid>/status` 的 `RssAnon`、`RssFile` 与 `RssShmem`。若涨在 `RssFile` 且整机无回收压力，多为正常读文件缓存；若涨在 `RssAnon`，则指向应用堆或内部缓存。
- **再看曲线形状** ：随业务流量起伏并进入平台期属于正常缓存预热；业务量平稳却呈 **阶梯式单调上涨** 且重启后按同样斜率重演，才是内存泄漏或应用内无上限缓存（优先核对应用本地缓存的最大条目数配置）。

> [!warning] 第一反应不要做什么
> - **绝对不要在生产机执行 `echo 3 > /proc/sys/vm/drop_caches` 来“释放内存”** ：它只丢弃干净缓存、不丢脏页，白白把热数据踢回磁盘，瞬间引发全机磁盘读风暴和业务超时。该接口唯一合法用途是压测前配合 `sync` 获取冷启动基准读数。
> - **不要一看到 `swpd` 非 0 或偶发 `so` 就执行 `swapoff`** ：关闭 swap 不会凭空多出内存，只会把偶发换出冷页的缓冲机制变成直接 OOM 杀进程。
> - **不要看 `vmstat` 第一行下结论** ：第一行永远是自开机以来的历史均值，必须看第二行起的实时差分。

---

> [!summary] 本篇骨架结论
> 1. 物理内存由匿名页、Page Cache、`Shmem` 与内核 Slab/页表四部分构成；判断余量看 `MemAvailable` 而非 `MemFree`，同时务必核对 `Cached` 里隐藏的 `Shmem` 与不可回收的 `SUnreclaim`。
> 2. 内存压力的真实信号不是“空闲少”，而是跌破水位线后的 `allocstall_*`（直接回收）、`vmstat` 第 2 行起 `si`/`so` 双向持续非 0，以及 `/proc/pressure/memory` 抬头。
> 3. `vm.swappiness` 是回收倾向权重而非开关；写入卡顿需对照 `Dirty` 与阈值区分“设备排队”还是“回写限速”。

上述讨论默认建立在 `4 KiB` 标准页和均匀物理内存之上。当单机迈入百 GiB 级大内存与双路服务器时代，页粒度过小和内存跨插槽分布会带来全新的性能与容量边界——下一篇 [大页机制与 NUMA 内存亲和](04_大页机制与NUMA内存亲和.md) 就拆开这两道进阶门槛。

> [!info]- 参考资料
> - **`/proc/meminfo` 与内存统计口径** ：[Linux Kernel 6.8 proc filesystem](https://docs.kernel.org/6.8/filesystems/proc.html) · [proc_meminfo(5)](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html)
> - **水位线、脏页回写、`swappiness` 与 `drop_caches`** ：[Linux Kernel 6.8 sysctl/vm](https://docs.kernel.org/6.8/admin-guide/sysctl/vm.html)
> - **Linux 6.1+ 多代 LRU（MGLRU）机制** ：[Linux Kernel 6.8 Multi-Gen LRU](https://docs.kernel.org/6.8/admin-guide/mm/multigen_lru.html)
> - **内存压力停顿信息（PSI）** ：[Linux Kernel 6.8 PSI](https://docs.kernel.org/6.8/accounting/psi.html)
> - **常用内存与刷盘命令手册** ：[free(1)](https://man7.org/linux/man-pages/man1/free.1.html) · [vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html) · [sync(1)](https://man7.org/linux/man-pages/man1/sync.1.html)
