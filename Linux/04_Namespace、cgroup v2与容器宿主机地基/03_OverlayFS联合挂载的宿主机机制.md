---
tags:
  - Linux
  - OverlayFS
  - 联合挂载
  - copy-up
  - whiteout
  - 容器存储
created: 2026-11-22
updated: 2026-11-22
---

# OverlayFS 联合挂载的宿主机机制

生产宿主机上经常出现一桩怪事：某个容器里跑了一段清理与初始化脚本，明明只是给镜像里预置的一个 `4 GiB` 离线词库文件改了权限（`chmod`），再顺手 `rm` 删掉了几个 `2 GiB` 的旧包；结果宿主机 `/var` 分区可用空间非但没涨，反而瞬间 **多吃掉了整整 `4 GiB`** ，连磁盘写 I/O 也跟着飙出一个长尖刺。

想看透这桩反直觉的磁盘悬案，不必急着去翻容器镜像规范，回到宿主机内核文件系统层就能一针见血——它的底层机制正是 **OverlayFS（联合挂载文件系统）** 。

---

## 一、为什么需要联合挂载：共享只读，最小化独占

如果一台宿主机同时跑 `30` 个基于同一套 `2 GiB` 基础环境构建的容器，每次启动都把完整根目录硬拷贝一份，不仅扩容瞬间会被 `60 GiB` 磁盘写入拖死，更会白白吞掉海量磁盘与 Page Cache 内存。

Linux 内核原生提供的 **OverlayFS** 用极简思路破局： **把多个只读目录层叠加在底，所有容器共享同一份底盘文件（连 Page Cache 物理页都能跨容器共享）；只在最顶上为每个容器单独盖一层薄薄的可写目录，再向进程合成呈现出一棵完整的单一目录树。**

### 四大核心目录的宿主机语义

挂起一个 OverlayFS 实例，宿主机只需要四处普通目录，各自职责壁垒分明：

| 目录参数 | 读写属性 | 宿主机职责与关键硬约束 |
| --- | --- | --- |
| **`lowerdir`** | **只读** | 一层或多层只读目录，多层用冒号 `:` 分隔（如 `L2:L1`）， **越靠左优先级越高** ；永不被写入 |
| **`upperdir`** | **可写** | 容器独占的可写层；所有新建文件、修改后的副本、删除标记全部落盘于此 |
| **`workdir`** | **内部中转** | OverlayFS 用于原子准备文件的空目录； **必须与 `upperdir` 位于同一宿主机文件系统** ，且不能是 `upperdir` 的子目录 |
| **`merged`** | **对外视图** | 最终挂载呈现的统一目录树（即容器看到的根目录 `/` ），由内核按优先级动态合成 |

![OverlayFS 联合挂载结构图，展示多层只读 lowerdir、可写 upperdir 与 workdir 合成 merged 视图，以及修改旧文件的 copy-up 路径与删除文件的 whiteout 标记](images/fig-04-03-01-overlayfs-layers.png)
*图 04-03-01：OverlayFS 联合挂载结构与两条核心路径——读取时自上而下穿透查找；修改下层文件经 `workdir` 触发整份 `copy-up` 至 `upperdir` ；删除下层文件则在 `upperdir` 写下 `whiteout` 遮蔽。*

理解 **优先级与目录合并规则** 只需两句话：
- **同名普通文件互相覆盖** ：查找按 `upperdir → lowerdir（从左到右）` 顺序命中第一个即止，上层文件完全遮住下层同名文件。
- **同名目录自动合并** ：若 `upperdir` 与多层 `lowerdir` 都存在 `/etc` 目录，`merged/etc` 会把各层里的文件条目合并展示（去重后取最上层版本）。

---

## 二、读、写（copy-up）与删（whiteout）：三条路径拆解

容器进程对 `merged` 根目录发起的每一次文件操作，都会被内核 VFS 路由到 OverlayFS，并严格按“读、改、删”走上三条代价天差地别的路径：

| 容器内操作 | OverlayFS 宿主机真实动作 | 磁盘空间与性能代价 |
| --- | --- | --- |
| **读只读层文件** | 直接穿透打开 `lowerdir` 对应文件 | **零复制开销** ，多容器可复用同一份 Page Cache 物理页 |
| **新建并写入文件** | 直接在 `upperdir` 创建与写入 | 正常单倍写入，消耗 `upperdir` 所在分区空间 |
| **修改下层旧文件** | **触发 `copy-up`** ：先整份拷进 `workdir` 再原子移入 `upperdir` ，最后落盘修改 | **严重写放大 + 首次写入延迟尖峰 + 磁盘瞬间双份占用** |
| **仅改下层文件元数据** | 默认（未开 `metacopy=on` ） **同样触发整份 `copy-up`** | `chmod`/`chown` 扫一个大目录瞬间制造海量复制与磁盘暴涨 |
| **删除下层旧文件** | 不动 `lowerdir` ，在 `upperdir` 同路径创建 **`whiteout` 遮蔽标记** | **下层空间零释放** ，反而额外消耗 1 个上层 inode |
| **删除并重建下层目录** | 在 `upperdir` 新建目录并打上 **`opaque` 不透明扩展属性** | 彻底遮断下层该目录所有旧条目，同样不释放下层空间 |

### 1. 写时拷贝（copy-up）：为什么改 1 字节会让磁盘瞬间翻倍

`lowerdir` 是跨容器共享的只读层，内核绝不允许原地修改其中任何一个字节。当容器进程以写模式（`O_WRONLY` / `O_RDWR` / `O_APPEND`）打开仅存在于 `lowerdir` 的文件，或默认配置下执行 `chmod`/`chown`/`touch` 时，OverlayFS 必须执行 **文件级写时拷贝（copy-up）** ：

1. 内核在 **`workdir`** 中分配临时文件，把 `lowerdir` 原文件的 **全部数据块与属性完整拷贝** 一份；
2. 利用 `workdir` 与 `upperdir` 同处一个底层文件系统的特性，通过一次 **原子 `rename`** 把临时文件挪进 `upperdir` 对应路径（这就是为什么 `workdir` 绝不能和 `upperdir` 跨盘，否则断电可能留下半截脏文件）；
3. 随后才在 `upperdir` 的新副本上执行本次 `write()` 或属性修改。

如果镜像层里放着一个大小为 $S$ 的只读大文件（例如 `4 GiB` 数据库模板、模型权重或大日志），即使容器里只向末尾追加 `100 B` 或改了一次属主，触发 copy-up 产生的额外写入量与总盘占用立刻变成：

$$
W_{\text{amp}} = \frac{S + \Delta w}{\Delta w} \approx \frac{4\text{ GiB}}{100\text{ B}} \approx 4.3 \times 10^7, \qquad V_{\text{total}} = S_{\text{lower}} + S_{\text{upper}} = 2S
$$

原 `lowerdir` 文件纹丝不动，`upperdir` 里又多出一份完整的 `4 GiB` 副本—— **这就是容器内动了一下镜像大文件，宿主机磁盘瞬间翻倍、I/O 骤然卡顿的全部物理真相。**

### 2. 删除遮蔽（whiteout）与不透明目录（opaque dir）

既然 `lowerdir` 只读不可改，容器执行 `rm /opt/old.tar` 时 OverlayFS 怎么让它“看起来消失了”？答案是在 `upperdir` 放一块逻辑挡板：

- **文件删除 → Whiteout（白障）** ：内核在 `upperdir` 同路径创建 **主次设备号为 `0, 0` 的特殊字符设备** （`c--------- 0, 0` ），在 `merged` 中屏蔽所有下层同名文件；非特权挂载下也可表现为带 `overlay.whiteout` 扩展属性的零字节文件。
- **目录删除重建 → Opaque（不透明目录）** ：容器先 `rm -rf` 再新建同名目录时，内核在 `upperdir` 目录上打标 **`trusted.overlay.opaque="y"`** （非特权为 `user.` 前缀），阻断下层旧条目穿透合并。

> [!note] copy-up 引发的四条隐性行为差异（高频踩坑点）
> 1. **inode 与设备号跳变** ：默认挂载下，文件在 copy-up 前后落盘位置从下层换到了上层，`stat` 看到的 `st_dev` / `st_ino` 会发生变化（开启 `xino=on` 且层同盘时可保持 inode 一致性）；依赖 inode 判重的缓存或增量备份会将其当成新文件。
> 2. **硬链接断裂** ：若 `lowerdir` 中两个路径指向同一硬链接，修改其中一个触发 copy-up 后，两者的硬链接关系会断开（除非开启 `index=on`）。
> 3. **合并目录跨层 `rename` 返回 `EXDEV`** ：对横跨只读层与上层的合并目录执行重命名，在未开启 `redirect_dir=on` 时可能直接报 `EXDEV`（Invalid cross-device link），要求上层应用降级为拷贝再删除。
> 4. **仅改元数据优化（`metacopy=on`）** ：Linux 4.19+ 支持在挂载选项启用 `metacopy=on` ，让 `chown`/`chmod` 只在 `upperdir` 复制 inode 元数据而不搬运数据块，大幅缓解批量改权限时的写放大（开启须搭配 `redirect_dir=on` 且注意与旧工具链兼容性）。

---

## 三、宿主机空间账本：`df` 看到了什么，空间为何释放不了

理解 OverlayFS 的容量归属，能秒解容器存储的三大迷思（与 [第 06 章空间对账](../06_块设备、存储栈与文件系统/03_挂载命名空间、容量边界与空间对账.md) 紧密呼应）：

1. **容器内 `df -h /` 看到的不是容器配额** ：它直接读取承载 `upperdir` 的 **宿主机底层文件系统超级块** （例如宿主机 `/var` 所在的 `ext4` / `XFS` 分区），除非宿主机额外配置了 XFS `prjquota`（项目配额）给单个 `upperdir` 设顶。
2. **在容器里 `rm` 镜像固有文件释放不了 1 字节空间** ：只有删除 **容器运行期间在 `upperdir` 里新建或 copy-up 出来的文件** ，宿主机可用空间才会真正回来（且前提是已无进程持有该文件句柄，否则仍受 `lsof +L1` 约束）。
3. **写盘热区一定要绕开 OverlayFS** ：数据库数据目录、大体积临时日志、高频原地改写文件，一律应通过 **独立挂载点（bind mount / 数据卷）** 穿透直落宿主机普通文件系统，彻底避开 copy-up 写放大与 `upperdir` 膨胀。

关于镜像如何按内容寻址切层、快照器（snapshotter）如何把压缩 blob 解压组装为 `lowerdir` ，详见 [Kubernetes 容器技术：从层到根文件系统](../../Kubernetes/01_容器技术/00_导读与知识地图.md) 。

---

## 四、现场实证：宿主机手工挂载 OverlayFS 并透视真实容器层

不需要任何容器引擎，在参考主机 `app-node-01` 上花一分钟就能亲眼验证 `copy-up` 的 inode 变化与 `whiteout` 的 `0/0` 字符设备形态：

```bash
# 1. 准备四类目录并在只读 lower 层放入两个测试文件（实验验证）
mkdir -p /tmp/ovl/{lower,upper,work,merged}
echo "origin-content" > /tmp/ovl/lower/keep.txt
echo "old-config"     > /tmp/ovl/lower/drop.txt

# 2. 挂载 OverlayFS（注意 workdir 必须为空且与 upperdir 同在 /tmp 分区）
sudo mount -t overlay overlay \
  -o lowerdir=/tmp/ovl/lower,upperdir=/tmp/ovl/upper,workdir=/tmp/ovl/work \
  /tmp/ovl/merged

# 3. 触发一次修改（copy-up）与一次删除（whiteout），并核对底层目录变化
stat -c '%n inode=%i' /tmp/ovl/lower/keep.txt /tmp/ovl/merged/keep.txt
echo "patch" >> /tmp/ovl/merged/keep.txt       # 触发 copy-up
rm /tmp/ovl/merged/drop.txt                    # 触发 whiteout

# 4. 透视宿主机 upperdir 与 lowerdir 的真实落盘（只读）
ls -la /tmp/ovl/upper /tmp/ovl/lower
stat -c '%n inode=%i' /tmp/ovl/lower/keep.txt /tmp/ovl/upper/keep.txt

# 5. 清理实验挂载点与临时目录
sudo umount /tmp/ovl/merged && rm -rf /tmp/ovl
```

典型宿主机透视输出与关键判据：

```text
# ls -la /tmp/ovl/upper（可写上层出现 copy-up 副本与 0/0 字符设备白障）
c--------- 1 root root 0, 0 Nov 22 09:10 drop.txt   # 主次设备号 0,0 = whiteout 逻辑删除标记！
-rw-r--r-- 1 root root   21 Nov 22 09:10 keep.txt   # 整份复制后的新副本（新 inode）

# ls -la /tmp/ovl/lower（只读下层纹丝未动，drop.txt 原件仍占磁盘！）
-rw-r--r-- 1 root root   11 Nov 22 09:09 drop.txt
-rw-r--r-- 1 root root   15 Nov 22 09:09 keep.txt
```

在真实生产宿主机上，如果发现磁盘告警上涨，可以用两条只读命令直接揪出是哪个容器的 `upperdir` 发生了暴涨：

```bash
# 第一步：列出宿主机全部活跃 OverlayFS 挂载及其 upperdir 真实宿主机路径（只读）
findmnt -t overlay -o TARGET,OPTIONS

# 第二步：按 upperdir 汇总各容器可写层实际磁盘占用，定位暴涨大户（只读）
sudo du -xh --max-depth=1 /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots | sort -rh | head -n 10
```

找到暴涨的 `upperdir` 后，再进入其内部按文件大小排序，若发现里面躺着和镜像只读层同名的大体积数据文件，就能 100% 坐实是 **对下层大文件触发了 copy-up** 。

> [!warning] 第一反应不要做什么
> - **不要在容器内对镜像自带的大数据目录随手执行 `chown -R` 或 `chmod -R`** ：默认未启用 `metacopy` 时，递归改权限会把整棵只读目录树全部 copy-up 到 `upperdir` ，瞬间打爆宿主机磁盘与 I/O。
> - **不要把在容器内 `rm` 镜像预置大文件当作释放宿主机磁盘的止损手段** ：删除下层文件只会留下 `0/0` whiteout，丝毫不释放块空间；真正能腾空间的是清理 `upperdir` 写入或宿主机日志与卷。
> - **不要把数据库文件或高频原地写日志直接放在 OverlayFS 根文件系统内** ：务必挂载独立数据卷绕开联合挂载层。

---

> [!summary] 本篇骨架结论
> 1. OverlayFS 通过 `lowerdir`（多层只读共享）、`upperdir`（单容器可写）、`workdir`（同盘原子中转）合成 `merged` 根目录视图，实现零拷贝启动与 Page Cache 跨容器复用。
> 2. 修改下层文件（默认含元数据变更）会触发整份文件级 **copy-up** ，制造写放大、延迟尖刺与磁盘双份占用；删除下层文件仅在 `upperdir` 写入 **`0/0` 字符设备 whiteout** 遮蔽，不释放任何下层磁盘空间。

至此，Namespace（视图）、cgroup v2（配额）与 OverlayFS（目录层）三块宿主机地基全部就位。下一篇 [宿主机视角排障容器进程](04_宿主机视角排障容器进程.md) 将把三者合为一体，展示如何在极简无工具容器出故障时，从宿主机“上帝视角”精准切入抓包与捉拿吵闹邻居。

> [!info]- 参考资料
> - **Linux 内核 OverlayFS 官方规范（copy-up、whiteout、opaque、`metacopy`、`xino`）** ：[Linux Kernel 6.8 Overlay Filesystem](https://docs.kernel.org/6.8/filesystems/overlayfs.html)
> - **文件系统挂载与 OverlayFS 挂载参数手册** ：[mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) · [findmnt(8) — Linux manual page](https://man7.org/linux/man-pages/man8/findmnt.8.html)
> - **扩展属性（`trusted.*` / `user.*`）命名空间语义** ：[xattr(7) — Linux manual page](https://man7.org/linux/man-pages/man7/xattr.7.html)
> - **宿主机挂载命名空间与空间对账参考** ：[mount_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html)
