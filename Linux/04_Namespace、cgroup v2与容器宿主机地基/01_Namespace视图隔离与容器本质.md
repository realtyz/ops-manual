---
tags:
  - Linux
  - Namespace
  - 容器本质
  - lsns
  - unshare
  - 进程隔离
created: 2026-11-22
updated: 2026-11-22
---

# Namespace 视图隔离与容器本质

新接手容器集群时，很多人心里装的都是“微型虚拟机”画面：以为每个容器有独立的操作系统、独立的 CPU 与内存池。直到某天，一台宿主机上某个容器触发了内核软锁或把系统时钟改偏，同机几十个容器一起跟着抖动，这个心智模型才彻底碎裂。

拆穿迷雾只需要一句话： **Linux 内核里根本没有“容器”这个对象。** 在宿主机眼里，容器进程就是一棵普通进程树，只不过内核用 **Namespace（命名空间）** 替它切出了局部视图，再用 **cgroup v2** 框定资源上限，最后靠 **OverlayFS** 叠出根文件系统。

---

## 一、共享同一宿主机内核：容器到底由哪几块拼成

一台主机同时运行多个业务时，必须同时化解四类冲突—— **命名冲突、视图冲突、数量冲突与权限冲突** 。内核没有造一把万能大锁，而是交给四套互不替代的机制分别兜底：

- **Namespace（命名空间）** ：只解决 **“看得见什么、编号是什么”** （隔离 PID、网卡、挂载树、主机名、IPC 队列、UID 映射与 cgroup 根路径）， **不限制资源用量** 。
- **cgroup v2（控制组）** ：只解决 **“最多能用多少”** （按进程组框定 CPU 配额、内存上限、I/O 带宽与任务数）， **不隐藏别的进程** 。
- **OverlayFS（联合挂载）** ：只解决 **“根文件系统从哪来、改动写去哪”** （跨容器共享只读目录层 + 独占可写层）。
- **权限与安全边界** ：Capabilities、seccomp 与 AppArmor/SELinux 负责约束 **“在已见视图里能干什么”** （详见第 09 章）。

![容器在宿主机上的真实解剖图，展示同一宿主机 Linux 内核之上普通进程与被 Namespace、cgroup v2 和 OverlayFS 包裹的容器进程](images/fig-04-01-01-container-host-anatomy.png)
*图 04-01-01：容器在宿主机上的真实解剖图——容器进程与宿主机普通进程跑在同一份 Linux 内核之上，直接发起相同的系统调用，不存在第二套内核。*

把这张图刻进脑海，许多反直觉的线上现象瞬间就通了：

1. **内核版本与缺陷全域共享** ：容器里跑的是 Ubuntu 镜像还是 Alpine 镜像，换的只是用户态动态库与命令行工具；底层调度器（如 Linux 6.8+ 的 EEVDF）、TCP 协议栈与内核漏洞，全部取决于 **宿主机内核** 。
2. **单向可见性** ：宿主机（初始根命名空间）能看见所有容器的真实进程号、网络协议栈、打开句柄和资源账本，也能直接发送 `SIGKILL` 终结容器进程；反过来，容器看不到宿主机与兄弟容器。
3. **没有独立硬件与全局内核状态** ：平均负载（`/proc/loadavg`）、物理内存与页缓存池、墙上时钟（`CLOCK_REALTIME`）、大多数 `kernel.*` 与 `net.core.*` 内核参数，以及设备驱动队列，均为整机共享。

---

## 二、七类核心 Namespace：各自隔离什么，又绝不隔离什么

每条 `task_struct` 内部都挂着指向各命名空间实例的指针。创建容器时，运行时把七类核心 Namespace 按需组合，每一类只切分一项全局资源视图：

| Namespace 类型 | 系统调用标志 | 隔离的对象（看得见/能改什么） | 绝不隔离的东西（高频误区） |
| --- | --- | --- | --- |
| **PID** | `CLONE_NEWPID` | 进程号编号空间（新空间首个进程为容器内 PID 1） | **不隐藏宿主机视角** ；不改变 task 归属与 `kernel.pid_max` 全局池 |
| **NET** | `CLONE_NEWNET` | 网卡（含独立 `lo`）、IP、端口、路由表、ARP、Netfilter 规则、`/proc/net` | **不隔离 `net.core.*` 全局参数** 与底层物理网卡硬件队列 |
| **MNT** | `CLONE_NEWNS` | 文件系统挂载点集合与整棵挂载树（`/proc/<pid>/mountinfo`） | **不自动隔断挂载传播** ；`shared` 传播下容器挂载会穿透回宿主机 |
| **UTS** | `CLONE_NEWUTS` | 主机名（`hostname`）与 NIS 域名（`domainname`） | 只改这两个字符串， **不改 DNS、IP 或任何权限身份** |
| **IPC** | `CLONE_NEWIPC` | System V IPC（消息队列、信号量、共享内存）与 POSIX 消息队列 | **与网络 Socket 及 Unix 域套接字无关** （Unix Socket 走路径/NET） |
| **USER** | `CLONE_NEWUSER` | UID/GID 映射表（`uid_map`/`gid_map`）与 Capabilities 作用域 | **不能借局部 root 越权操作宿主机资源** ；映射未覆盖的 ID 显示 `65534` |
| **CGROUP** | `CLONE_NEWCGROUP` | `/proc/<pid>/cgroup` 中看到的 cgroup 相对根路径 | **只改路径视图，不改真实配额归属** ；宿主机仍见完整层级路径 |

这七类切分互相正交，可以任意拼装。例如单机做路由实验时只建一个 NET Namespace 即可；而把七类组合再切根文件系统，才拼出日常所见的容器隔离面。

### 四个生产排障必须吃透的机制细节

1. **PID 嵌套与信号穿透** ：PID 空间最多嵌套 32 层（超限报 `ENOSPC` ）。容器内 PID 1 同空间免疫默认致命信号，但 **宿主机（祖先空间）发出的 `SIGKILL` 会穿透强制送达** （详见 [第 03 章](../03_进程、信号与调度/03_信号递送、优雅停机与PID%201特例.md) ）。
2. **MNT 挂载传播属性** ：挂载表复制后，后续挂载是否跨空间同步取决于传播标记（`shared`/`slave`/`private`）。systemd 宿主根默认 `shared` ，容器运行时须先改为 `private` 或 `rslave` 防止挂载穿透污染宿主机。
3. **USER 的“局部 root”与映射约束** ：它是唯一无需特权即可创建的命名空间（rootless 容器基础）。进程在内部拥有满集 Capabilities，但仅限本空间资源；`uid_map` **只能写一次** ，未映射 ID 显示 `overflowuid`（默认 `65534` ）。
4. **NET 的 `net.ipv4.*` 与 `net.core.*` 边界** ：绝大多数 `net.ipv4.*` 参数（端口范围、TCP 重传策略）按 NET Namespace 隔离；而 `net.core.*` 全局队列参数与物理网卡 Ring Buffer 仍属整机共享。

> [!note] 第八类 Time Namespace 与 Ubuntu 24.04 非特权 UserNS 限制
> - **Time Namespace（`CLONE_NEWTIME`，Linux 5.6+）** ：可独立偏移单调时钟与启动时长，但 **不虚拟化墙上时间 `CLOCK_REALTIME`** ；需经 `unshare(2)` 持 **`CAP_SYS_ADMIN`** 创建，仅在写入 `/proc/<pid>/timens_offsets` 调整时钟偏移时才需要 `CAP_SYS_TIME` 。
> - **Ubuntu 24.04 默认收紧非特权 UserNS** ：为降低局部 `CAP_SYS_ADMIN` 带来的内核攻击面，Ubuntu 24.04 默认开启 `kernel.apparmor_restrict_unprivileged_userns=1` ，拦截未授权非特权 UserNS（返回 `EPERM` ）。

---

## 三、创建、加入与存活：为什么容器退了命名空间还在

内核围绕 Namespace 暴露了三组简洁的系统调用，分别对应“新建”“切换自己”和“钻进已有空间”：

| 系统调用 | 命令行前端 | 核心动作与易踩边界 |
| --- | --- | --- |
| `clone(2)` + `CLONE_NEW*` | 容器运行时内部调用 | 创建子进程时一步到位将其放进一个或多个新建命名空间 |
| `unshare(2)` + `CLONE_NEW*` | `unshare(1)` | 把当前进程脱离原空间； **特例：PID 与 Time 空间对自身不生效，须 `fork` 后子进程才进入** |
| `setns(2)` | `nsenter(1)` | 打开目标 `/proc/<pid>/ns/<类型>` 文件描述符，将当前进程切入已有命名空间 |

命名空间没有名字，也没有“显式删除”命令，它严格服从 **引用计数生命周期** ：只要还有哪怕以下三种引用之一存在，该命名空间就不会销毁：

1. 命名空间里还有存活的进程（或未回收僵尸的引用尚未解除）；
2. 宿主机上有进程正打开着某个 `/proc/<pid>/ns/*` 文件描述符（例如运维终端开着 `nsenter` 会话）；
3. 某个 `/proc/<pid>/ns/*` 被 `mount --bind` 持久化绑定挂载到了宿主机路径（例如 `ip netns add` 挂在 `/run/netns/` 下）。

这解释了一类经典的宿主机残留现象：业务容器进程早已退出，但它的虚拟网卡或挂载点迟迟不释放——先查宿主机是谁还捏着它的 `ns` 句柄或 bind mount，而不是怀疑内核泄漏。

---

## 四、现场实证：用 `/proc/<pid>/ns`、`lsns` 与 `unshare` 看穿隔离

下面在参考主机 `app-node-01`（Ubuntu 24.04，Linux 6.8+）上，通过三步操作实证宿主机与容器的命名空间边界。

### 1. 用 `/proc/<pid>/ns` 与 `NSpid` 核验进程归属

判断宿主机上两个进程是否属于同一个隔离视图，唯一铁证是比较 `/proc/<pid>/ns/<类型>` 符号链接指向的 **nsfs inode 编号** ：

```bash
# 查看宿主机 PID 1 与某容器主进程（宿主机 PID 5820）的命名空间 inode（只读）
sudo ls -l /proc/1/ns /proc/5820/ns

# 查看宿主机 PID 5820 在各级嵌套 PID Namespace 中的编号映射（只读）
grep -E '^(Name|Pid|PPid|NSpid|Uid):' /proc/5820/status
```

典型输出与关键字段解读：

```text
# /proc/5820/ns 节选（方括号内即为 nsfs inode，与 PID 1 不同即表示已隔离）
cgroup -> 'cgroup:[4026532688]'   # 与宿主机 init 不同：独立 cgroup 路径视图
ipc    -> 'ipc:[4026532612]'      # 独立 IPC
mnt    -> 'mnt:[4026532610]'      # 独立挂载树
net    -> 'net:[4026532615]'      # 独立网络协议栈
pid    -> 'pid:[4026532613]'      # 独立 PID 空间
user   -> 'user:[4026531837]'     # 与 PID 1 相同（4026531837）：未启用独立 UserNS！
uts    -> 'uts:[4026532611]'      # 独立主机名

# /proc/5820/status 节选
Name:   api-server
Pid:    5820
NSpid:  5820    1                 # 左列宿主机 PID=5820，右列容器内 PID=1
```

读懂这三行就能直接做出两项关键判断：
- 若两个进程的 `net:[...]` inode 相同而 `mnt:[...]` 不同，说明它们 **共享同一网络栈但各有独立文件系统** （典型如多容器共享网络栈场景）；
- 若 `user:[...]` 与宿主机 PID 1 完全一致，说明该容器 **未开启 USER Namespace 重映射** ，容器内 UID `0` 在内核眼中等同宿主机 UID `0`（须靠 Capabilities 与 seccomp 收敛权限）。

### 2. 用 `lsns` 一眼全景盘点全机命名空间

```bash
# 列出宿主机所有活跃命名空间，按类型、inode、进程数与首个进程展示（只读）
sudo lsns -o NS,TYPE,NPROCS,PID,USER,COMMAND

# 仅过滤网络命名空间，快速定位全部独立协议栈及其入口 PID（只读）
sudo lsns -t net
```

### 3. 用 `unshare` 亲手造一个“微型隔离环境”

不用任何容器引擎，仅靠 Linux 原生 `unshare` 就能验证 PID、UTS、NET 与 MNT 如何切出独立视图（注意 `--fork --mount-proc` 的必要性）：

```bash
# 同时创建独立 UTS、PID、NET、MNT 空间，并重新挂载私有 /proc（实验验证）
sudo unshare --uts --pid --net --mount --fork --mount-proc /bin/bash

# --- 以下在新建的隔离 shell 内执行 ---
hostname demo-box && hostname     # 输出 demo-box（宿主机主机名丝毫未变）
echo $$                           # 输出 1（自己已成新 PID 空间里的 PID 1）
ps -ef                            # 仅见 PID 1 的 bash 与 ps 自身，看不到宿主机进程
ip link show                      # 仅见一个 DOWN 状态的独立 lo 网卡，无宿主机 eth0
exit                              # 退出后无剩余引用，四类命名空间立刻自动销毁
```

如果上面命令漏掉了 `--mount-proc` ，虽然 `echo $$` 已经是 `1` ，但 `ps -ef` 仍会打印出宿主机全部进程——因为 `ps` 读的是 `/proc` 目录，若不在新 MNT Namespace 里重挂一份绑定当前 PID 空间的 `procfs` ，挂载树里残留的仍是宿主机的旧 `/proc` ！

> [!warning] 第一反应不要做什么
> - **不要把“Namespace 隔开了视图”等同于“资源受限或绝对安全”** ：Namespace 不限 CPU/内存/PID 数量（那是 cgroup v2 的职责），也不阻挡共享内核的漏洞穿透或未收敛的 Capabilities。
> - **不要在容器里看到 `hostname` 或 `ip a` 独立就以为 `/proc/meminfo` 和 `sysctl` 也全独立** ：内存总量、页缓存、墙上时间与 `net.core.*` 均未被 Namespace 切分。
> - **不要直接用 `unshare --pid` 忘了加 `--fork` 与 `--mount-proc`** ：不 `--fork` 当前 shell 仍在旧 PID 空间，不 `--mount-proc` 则 `/proc` 视图仍是宿主机旧表。

---

> [!summary] 本篇骨架结论
> 1. 容器不是虚拟机，本质是运行在 **同一宿主机 Linux 内核** 上的普通进程树，由 Namespace（视图）、cgroup v2（配额）、OverlayFS（文件层）与权限机制共同拼成。
> 2. PID、NET、MNT、UTS、IPC、USER、CGROUP 七类核心 Namespace 各自只切分对应全局视图，绝不限制资源总量；核验隔离归属看 `/proc/<pid>/ns/*` inode、`NSpid` 与 `lsns` ，回收严格依赖引用计数归零。

切分了“看得见什么”之后，还缺最关键的一道护栏： **如何防止单个失控容器把整台宿主机的 CPU、I/O 与进程表吃干抹净？** 下一篇 [cgroup v2 统一层级与 CPU、I/O、PIDs 控制](02_cgroup%20v2统一层级与CPU_IO_PIDs控制.md) 将深入宿主机资源边界控制体系。

> [!info]- 参考资料
> - **Linux Namespace 总览与全部类型表** ：[namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
> - **PID、网络、挂载与 cgroup 命名空间语义** ：[pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) · [network_namespaces(7)](https://man7.org/linux/man-pages/man7/network_namespaces.7.html) · [mount_namespaces(7)](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html) · [cgroup_namespaces(7)](https://man7.org/linux/man-pages/man7/cgroup_namespaces.7.html)
> - **User Namespace 与 UID/GID 映射规范** ：[user_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
> - **创建与切换命名空间系统调用** ：[clone(2)](https://man7.org/linux/man-pages/man2/clone.2.html) · [unshare(2)](https://man7.org/linux/man-pages/man2/unshare.2.html) · [setns(2)](https://man7.org/linux/man-pages/man2/setns.2.html)
> - **命令行取证与实验工具** ：[lsns(8)](https://man7.org/linux/man-pages/man8/lsns.8.html) · [unshare(1)](https://man7.org/linux/man-pages/man1/unshare.1.html) · [proc_pid_ns(5)](https://man7.org/linux/man-pages/man5/proc_pid_ns.5.html)
