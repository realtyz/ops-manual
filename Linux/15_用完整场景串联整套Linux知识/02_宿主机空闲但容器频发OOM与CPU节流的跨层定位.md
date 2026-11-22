---
tags:
  - Linux
  - 容器排障
  - cgroup-v2
  - OOM
  - CPU节流
  - PSI
created: 2026-11-22
updated: 2026-11-22
---

# 宿主机空闲但容器频发 OOM 与 CPU 节流的跨层定位

晚高峰 `19:30` ，`app-node-01`（8 vCPU，32 GiB，cgroup v2 纯统一层级）上两个容器同时告警：网关容器 `api-gw` 的 `P99` 从 `24 ms` 周期性毛刺到 `390 ms` ；报表导出容器 `report-exporter` 则隔二十分钟就带着退出码 `137` 重启。

值班同学登机查看宿主机：`mpstat` 显示整机 CPU 空闲 `68%` ，`free -h` 显示 `MemAvailable` 还有 `14.6 GiB` ；钻进容器执行 `free -h` 与 `nproc` 数字同样宽裕，排查瞬间跑偏去怀疑“应用死锁”。

这就是容器排障经典的 **双重视角错位** ：Namespace 只切分视图却未虚拟化 `/proc` 资源总量，真正掐死进程的是宿主机里的 **cgroup v2** 。本篇串联 Ch 03、04、05、11、12，从宿主机与容器两头对齐证据链。

---

## 一、视角错位：容器里看到的“宽裕”为什么全是假象

在 [Namespace视图隔离](../04_Namespace、cgroup%20v2与容器宿主机地基/01_Namespace视图隔离与容器本质.md) 中，容器共享宿主机内核。除非额外挂载 `lxcfs` ，否则容器读 `/proc/meminfo` 与 `/proc/cpuinfo` 看到的仍是 **整机硬件总量** ：

| 观测维度 | 容器内直觉视图（易误导） | 宿主机 cgroup v2 真相 | 引发的工程误判 |
| --- | --- | --- | --- |
| **可用核数** | `nproc` 见 `8` 核，建满多线程池 | `cpu.max` 仅 `200000 100000`（等效 `2` 核） | 突发并发瞬间烧穿配额周期 |
| **CPU 负载** | 宿主机 `mpstat` 空闲 `68%` | 组内 `nr_throttled` 占比高达 `62%` | 误判 CPU 很闲，错查下游网络 |
| **可用内存** | `free -h` 见剩余 `14.6 GiB` | 组内 `memory.max` 仅 `2 GiB` 且已吃满 | 误判内存宽裕，怀疑 `137` 是误杀 |
| **页缓存账** | 误以为文件缓存全归公共池 | 容器读写的 `Page Cache` 严格计入 **本组** | 见 `memory.current` 贴顶未拆分 `anon`/`file` |
| **PID 映射** | 容器内 `PID 1` 与宿主机不一致 | 须凭宿主机 `/proc/<pid>/cgroup` 定位 | 错看根 cgroup 或找错统计路径 |

把跨层映射固化成一张路线图，30 秒就能把容器症状钉死在对应的宿主机 cgroup 目录上：

```mermaid
flowchart TD
  accDescr: 容器内视图失真与宿主机 cgroup v2 真实证据链对照图：容器内应用直读 procfs 看到宿主机 8 核与 32 GiB 假象；排障须从宿主机定位真实 PID 与 /proc/pid/cgroup 路径，分两条并行证据链取证——左侧核对 cpu.max、cpu.stat 节流计数与组级 cpu.pressure，右侧核对 memory.max、memory.stat 的 anon 与 file 构成、memory.events、组级 memory.pressure 及内核日志与 systemd-oomd 记录。

  subgraph CONT["容器内部视图（宽裕假象）"]
    P["容器业务进程（容器内 PID 1 / 线程池）"]
    FAKE["直读 /proc 误见宿主机 8 核与 32 GiB"]
  end

  subgraph HOST["宿主机内核真相（cgroup v2 统一层级）"]
    MAP["锚定宿主机 PID → 读 /proc/PID/cgroup 定位唯一控制组"]
    CPU["CPU 节流链：cpu.max · cpu.stat 节流计数 · 组级 cpu.pressure"]
    MEM["内存隔离链：memory.max · memory.stat 拆 anon/file · memory.events"]
    LOG["OOM 双源定性：journalctl -k CONSTRAINT_MEMCG + systemd-oomd"]
  end

  P -.->|无 lxcfs 时直透宿主机总量| FAKE
  P -->|宿主机映射| MAP
  MAP --> CPU
  MAP --> MEM
  MEM --> LOG
```
*图 15-02-01：宿主机与容器双视角取证路线图——跳出容器内 `free`/`nproc` 假象，直接到宿主机 `/sys/fs/cgroup/<path>` 分路核验 CPU 节流与内存账本。*

---

## 二、现场一：宿主机 68% 空闲，`api-gw` 为何周期毛刺 390 ms

按 [宿主机视角排障容器进程](../04_Namespace、cgroup%20v2与容器宿主机地基/04_宿主机视角排障容器进程.md) ，第一步从宿主机定位目标 PID 与唯一 cgroup v2 目录，全程零侵入只读：

```bash
# 1. 定位 api-gw 宿主机 PID 与 cgroup v2 路径（只读）
HOST_PID=$(pgrep -n -f 'api-gw-bin')
CG_DIR="/sys/fs/cgroup$(awk -F: '$1=="0"{print $3}' /proc/${HOST_PID}/cgroup)"

# 2. 核对线程数、CPU 配额、60 秒节流增量与组级 CPU PSI
ls /proc/"${HOST_PID}"/task | wc -l
cat "${CG_DIR}/cpu.max" "${CG_DIR}/cpu.stat" "${CG_DIR}/cpu.pressure"
```

```text
# 线程数与配额
Threads:  16                        # 运行时按 nproc=8 启动了 16 个工作线程
cpu.max:  200000 100000             # 每 100 ms 周期最多消费 200 ms CPU（等效 2 核）

# cpu.stat（60 秒净增量，共 600 个周期）
nr_periods_delta:       600
nr_throttled_delta:     372         # 62% 的调度周期触发硬节流！
throttled_usec_delta:   39600000    # 60 秒内累计被冻结 39.6 秒（多核累加）

# 组级 cpu.pressure（非整机 /proc/pressure/cpu）
some avg10=44.60  avg60=38.20   |   full avg10=39.10  avg60=31.80
```

结合 [cgroup v2 CPU 控制](../04_Namespace、cgroup%20v2与容器宿主机地基/02_cgroup%20v2统一层级与CPU_IO_PIDs控制.md) 与 [EEVDF 调度边界](../03_进程、信号与调度/04_CPU调度、EEVDF直觉与进程资源边界.md) 做一道算术就全明白了。

`api-gw` 配额周期 $P = 100\text{ ms}$ 、配额 $Q = 200\text{ ms}$ 。高峰突发时，容器内按 `8` 核开出的线程池同时有 $N_{\text{run}} = 8$ 个线程并发执行，烧光 `200 ms` 仅需：

$$
t_{\text{burn}} = \frac{Q}{N_{\text{run}}} = \frac{200\text{ ms}}{8} = 25\text{ ms}, \qquad t_{\text{freeze}} = P - t_{\text{burn}} = 100 - 25 = 75\text{ ms}
$$

这意味着每个 `100 ms` 窗口里，8 个线程前 `25 ms` 狂奔，随后 **整整 `75 ms` 全组被内核强行冻结** ，哪怕宿主机其余 `6` 个核完全闲置。一次请求若横跨 `4–5` 个周期，就会叠出 **`300–390 ms` 锯齿尾刺** ，而宿主机 `mpstat` 均值依然只剩 `32%` 。

> [!tip] 整机 PSI 与容器组 PSI 的关键差异
> 查单机瓶颈读 `/proc/pressure/cpu` ，查容器限流必须读 **该容器目录下的 `cpu.pressure`** 。物理核不缺时整机 PSI 接近 `0%` ，只有组级 `cpu.pressure full` 与 `nr_throttled` 会忠实记录“全组被 `cpu.max` 冻住”的停顿。

---

## 三、现场二：宿主机空余 14.6 GiB，`report-exporter` 为何频发 `137`

再看同机第二个现场：`report-exporter` 每 20 分钟导表一次，频繁卡顿并带着退出码 `137` 重启。按 [主机OOM与cgroup v2治理](../05_虚拟内存、页表与OOM/05_主机OOM与cgroup%20v2内存治理.md) 的三源取证纪律，并排核对内核日志、`systemd-oomd` 与容器内存账本：

```bash
# 1. 双源日志定性 OOM（只读）
journalctl -k --since "1 hour ago" | grep -E 'oom-kill|Out of memory|Killed process'
journalctl -u systemd-oomd --since "1 hour ago" --no-pager

# 2. 导出中途抓取 cgroup v2 内存账本、事件与组级 PSI（只读）
EXP_CG="/sys/fs/cgroup/system.slice/containerd.service/report-exporter.scope"
cat "${EXP_CG}/memory.max" "${EXP_CG}/memory.current" "${EXP_CG}/memory.peak"
grep -E '^(anon|file|file_dirty|slab) ' "${EXP_CG}/memory.stat"
cat "${EXP_CG}/memory.events" "${EXP_CG}/memory.pressure"
```

```text
# journalctl -k 铁证（19:22:14，当时宿主机 MemAvailable 仍有 14.6 GiB）
kernel: oom-kill:constraint=CONSTRAINT_MEMCG,...,oom_memcg=/system.slice/containerd.service/report-exporter.scope,task=exporter,pid=6412
kernel: Memory cgroup out of memory: Killed process 6412 (exporter) anon-rss:1642240kB, file-rss:348160kB, shmem-rss:0kB

# 19:40 导出中途 cgroup 实况（上限 memory.max = 2 GiB，memory.high = max）
memory.current: 2139095040          # 1.99 GiB，死贴 2 GiB 硬上限！
anon            1621098496          # 匿名页 1.51 GiB（全量结果集装进内存切片）
file             482344960          # 页缓存 460 MiB（写临时 CSV 计入本组）
file_dirty       199229440          # 其中 190 MiB 为未落盘脏页，短期无法直接丢弃
memory.events:  low 0 / high 0 / max 1482 / oom 0 / oom_kill 0
memory.pressure: some avg10=58.40 / full avg10=31.20
```

这组证据一次理清了生产上最容易混淆的两个核心机理：

### 1. Page Cache 计费：可回收缓存为什么也会推高延迟并助推 OOM

在 cgroup v2 中，容器读写文件产生的 **Page Cache（`file`）严格计入本组 `memory.current`** ：

- **干净文件页确实优先回收** ：`memory.current` 贴顶时，内核先同步回收干净 `file` 页——此时 `memory.events` 的 `max` 飙到 `1482` ，组级 `memory.pressure full` 达 `31.2%` ，服务没死却早已卡成慢动作。
- **脏页叠加匿名页突发才会撞穿 OOM** ：`anon`（`1.51 GiB`）叠加上来不及刷盘的 `file_dirty`（`190 MiB`）与内核对象；最后一批查询再申 `200 MiB` 匿名页时，组内回收赶不上刷盘，瞬间触发 `CONSTRAINT_MEMCG` 击杀。

### 2. `OOMPolicy` 与 cgroup 目录蒸发：为何事后查计数经常归零

回顾 [PSI压力停顿与单机指标边界](../11_单机日志链、历史基线与指标采集/04_PSI压力停顿与单机指标暴露边界.md) 与 [cgroup v2 内存治理](../05_虚拟内存、页表与OOM/05_主机OOM与cgroup%20v2内存治理.md) ：

- systemd 默认 `OOMPolicy=stop` 会在 OOM 后停掉单元并销毁整个 cgroup 目录，容器重启也会新建空白目录。
- 事后看新目录里的 `oom_kill 0` 极易误判。须提前把 `memory.events`、`memory.peak` 与 PSI 接入指标采集，或配 `OOMPolicy=continue` ； **记住：`journalctl -k` 的 `oom_memcg=` 才是跨重启不丢的铁证。**

---

## 四、单变量治本与验收对照

查清两堵 cgroup v2 墙后，严格按 **单变量调整 → 组级计数验收 → 业务指标验收** 推进（避免像 [多维指标交叉定性](../12_性能分析方法论与经典子系统观测/02_为什么“看起来很空闲”却慢：单核、锁与假空闲.md) 警示的那样同时乱调多层参数）：

| 故障对象 | 根因定性 | 单变量落地动作 | 验收红线（须全部达标） |
| --- | --- | --- | --- |
| **`api-gw` 毛刺** | 16 线程按 8 核并发，撞碎 `2` 核配额桶 | 先把运行时并发/GOMAXPROCS 对齐至 `2` ；若吞吐不足，再单独把 `cpu.max` 扩至 `400000 100000` | `nr_throttled` 占比 `< 2%` 、组级 `cpu.pressure full < 1%` 、`P99 < 30 ms` |
| **`report-exporter` `137`** | `anon` `1.51 GiB` + `file_dirty` 冲穿 `2 GiB` 上限 | 短期按峰值 `1.5×` 将 `memory.max` 扩至 `3.5 GiB` 并配 `memory.high = 2.8 GiB` ；中期改流式分批写出 | `oom_kill` 增量 `0` 、`max` 触发归零、组级 `memory.pressure full < 1%` |
| **证据防蒸发** | 重启与 `OOMPolicy=stop` 销毁计数目录 | 关键单元配 `OOMPolicy=continue` ，单机采集持续拉取组级 `cpu.stat`/`memory.stat`/PSI | 异常重启后可完整回溯事发前 5 分钟的节流与内存拆分曲线 |

> [!warning] 第一反应不要做什么
> - **不要凭宿主机 `MemAvailable` 还有 `14.6 GiB` 就否定容器 OOM** ：先看 `journalctl -k` 里的 `CONSTRAINT_MEMCG` 与 `oom_memcg` 。
> - **不要为了压低容器 `file` 缓存去整机跑 `drop_caches`** ：那会同步击毁同机健康网关的热页缓存，引发磁盘读风暴；控缓存应靠合理配 `memory.high` 与流式写入。
> - **不要给延迟敏感容器配极小 `cpu.max` 却放任它按宿主机核数开满线程池** ：线程数越高于配额核数，周期内“狂奔 + 长冻结”毛刺越剧烈。

---

> [!summary] 本篇骨架结论
> 1. 宿主机空闲与容器窒息可以同时发生：跨层定位必须跳出容器内 `free`/`nproc` 假象，直接到宿主机 cgroup v2 目录核对 `cpu.stat`、`memory.stat`、`memory.events` 与组级 PSI。
> 2. 容器毛刺盯紧 `nr_throttled` 与“并发线程数 vs `cpu.max`”失配；容器 `137` 盯紧 `CONSTRAINT_MEMCG` 与 `anon`/`file`/`file_dirty` 三账，并用持续采集与 `OOMPolicy=continue` 守住现场证据。

搞定资源墙后，下一场危机来自最凶险的“主动变更”——当内核升级卡死引导与防火墙策略路由黑洞撞在同一晚，怎么用 VRRP 保住业务并安全退场？请看 [一次内核升级与防火墙变更引发的启动及网络黑洞](03_一次内核升级与防火墙变更引发的启动及网络黑洞.md) 。

> [!info]- 参考资料
> - **cgroup v2 CPU 与 Memory 控制器规范** ：[Linux Kernel 6.8 Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)
> - **cgroup 级 PSI 压力指标规范** ：[Linux Kernel 6.8 Pressure Stall Information (PSI)](https://docs.kernel.org/6.8/accounting/psi.html)
> - **systemd 资源限制与 `OOMPolicy=`** ：[systemd.resource-control(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)
> - **用户态 `systemd-oomd` 机制** ：[systemd-oomd.service(8) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html)
> - **cgroup 路径与进程映射手册** ：[cgroups(7) — Linux manual page](https://man7.org/linux/man-pages/man7/cgroups.7.html)
