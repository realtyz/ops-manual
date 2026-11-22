---
tags:
  - Linux
  - perf
  - PMU
  - IPC
  - 火焰图
  - on-CPU
  - 性能分析
created: 2026-11-22
updated: 2026-11-22
---

# 用 perf 与 on-CPU 火焰图锁定热点函数

通过第 12 章的经典观测，你在 `app-node-01` 上已经把问题压缩得非常精准：`mpstat -P ALL` 显示 `CPU 2` `%usr` 贴在 `99.4%` ，`pidstat -u -t` 锁定是 `api-server.service` 里的工作线程 `2421` 一直在猛吃算力。

但追到这里，一线排障常卡在最后一步：“我知道是这个线程忙，可它到底是在算正则表达式、做 JSON 序列化，还是表面 100% 忙其实一直在等内存缓存？”或者抓了一张火焰图出来，却对着最高那根瘦长高塔排查了半天毫无收获。

这一篇把 Linux 原生性能剖析主力 **`perf`** 与 **on-CPU 火焰图（Flame Graph）** 彻底讲透——先用 `perf stat` 看清 CPU 到底在算还是在空等内存，再用安全的 `99 Hz` 采样和正确的读图法把热点函数一刀钉死。

---

## 一、`perf stat` 与 PMU：拆穿“100% 忙却没干活”的假象

**`perf`** 是随 Linux 内核源码树一并维护的官方性能分析套件，底层通过 `perf_event_open(2)` 接口驱动两类事件源：

- **硬件事件（PMU）** ：直接读取 CPU 内置 **性能监控单元（Performance Monitoring Unit）** 的专用硬件计数寄存器（如 `cycles`、`instructions`、`cache-misses`、`branch-misses`、`dTLB-load-misses`），几乎不占软件路径开销。
- **软件事件与 Tracepoint** ：由内核软件维护的计数（如 `task-clock`、`context-switches`、`page-faults`）及静态跟踪点，在云主机未透传 PMU 时依然可用。

抓火焰图之前，养成先跑 `10` 秒 **`perf stat`** 的习惯。它只读计数器汇总，开销极低，却能立刻回答一个决定优化方向的底层问题： **这颗烧到 100% 的核心，到底是指令算得太密集，还是被缓存未命中卡死了流水线？**

核心判据是 **每周期指令数（IPC，Instructions Per Cycle）** ：

$$
\text{IPC} = \frac{\text{instructions}}{\text{cycles}}
$$

现代超标量 x86_64 核心每个时钟周期能同时发射并退休多条指令。把 IPC 和缓存/分支未命中放在一起读，计算型瓶颈立刻劈成两类：

| `perf stat` 指标组合 | 典型异常特征 | 底层硬件真相 | 优先排查与优化方向 |
| --- | --- | --- | --- |
| **高 IPC（`> 1.2–2.0`）** | `cache-misses` 低、`branch-misses` 低 | **指令计算密集（Instruction-Bound）** ：CPU 流水线跑得很顺，纯代码计算量太大 | 火焰图抓高频循环、低效算法、加密/压缩/序列化热点 |
| **低 IPC（`< 0.5–0.8`）** | **`cache-misses`（LLC）高** 或 **`dTLB-load-misses` 高** | **内存停顿受限（Stall-Bound）** ：核心看似 100% 忙，其实大部分周期在原地干等 DRAM 或跨 NUMA 内存返回 | 检查跨 NUMA 访问（`numastat`）、数据结构局部性、大页与缓存行伪共享 |
| **中低 IPC + 高分支误判** | **`branch-misses` 持续 `> 2%–5%`** | 不可预测的条件分支频繁冲刷 CPU 流水线 | 排查无序数据的密集分支判断、虚函数分发或大 `switch` 抖动 |

这就能解释一个经典反直觉现象：同样是 `top` 里的 `100% CPU` ，`IPC = 0.35` 的服务可能大部分时钟周期都在跨 NUMA 节点搬运随机内存页（联动第 05 章 [大页机制与 NUMA 内存亲和](../05_虚拟内存、页表与OOM/04_大页机制与NUMA内存亲和.md) ），此时只看源码算术逻辑根本抓不住重点。

> [!warning] 云主机与混合核的 PMU 静默陷阱
> 许多虚拟化云主机出于隔离考虑未将物理 PMU 透传给 Guest，此时 `perf stat -e cycles` 会明确打印 **`<not supported>`** 。
> 切忌仅凭 `perf record -e cycles` 返回 `0` 且生成 `perf.data` 就认为硬件计数器生效——受限或混合拓扑下，`perf record` 可能静默回退为软件事件 **`task-clock`** 。核验办法只有两条：先看 `perf stat -e cycles` 有无 `<not supported>` ，录完再用 `perf evlist -i perf.data` 确认落盘事件名。

---

## 二、`perf record` 安全采样纪律与调用栈还原

确认方向在代码热点后，用 **`perf record`** 对目标进程做周期性调用栈采样。在生产节点上执行采样，必须守住三条硬底线：

1. **频率锁定 `99 Hz`** ：系统与业务心跳常按 `10 ms`（`100 Hz`）触发，选互质的 **`99 Hz`** 可打破锁相共振，并把 8 核 30 秒最大样本数封顶在 $8 \times 99 \times 30 = 23,760$ 条（CPU 扰动 `< 1%–2%`）。
2. **强制 `timeout` 与落盘隔离** ：采集时长控在 `15–30 s` ，`-o /var/tmp/...` 指向独立充裕目录，防止写爆 `/` 或 `tmpfs` 。
3. **优先 `-p <pid>` 窄化范围** ：锁定异常进程后只采单进程；仅怀疑全机软中断或跨进程内核争抢时，再用 `-a` 全核短采。

### 为什么采出来的调用栈全是 `[unknown]` 或只剩两层？

新手第一次在生产机跑 `perf report` ，最容易撞上两类废数据—— **符号解析失败** 与 **调用栈被截断** ：

| 现象 | 真正原因 | 工程排障与解决方式 |
| --- | --- | --- |
| 满屏十六进制地址或 `[unknown]` | 二进制被 `strip` 剥离符号表；或运行时 JIT 代码无 ELF 符号；或内核受 `kptr_restrict` 隐藏 | 安装发行版 `-dbgsym` 调试包（无需重启）；Java/Node.js 启用 `perf-map` 或 `jitdump`；内核符号需在特权态采集 |
| 调用栈只有 1–2 层，拼不出完整路径 | 编译器默认开启 `-fomit-frame-pointer` 把 `RBP` 当通用寄存器复用，破坏默认 `fp` 回溯 | 按下表在 `fp`、`dwarf`、`lbr` 三种回溯模式间按环境权衡切换 |

`perf record` 的 `-g`（等价 `--call-graph`）支持三种主流栈回溯机制，各有明确适用边界：

| 回溯模式 | 参数写法 | 原理与前提 | 生产代价与适用场景 |
| --- | --- | --- | --- |
| **帧指针（FP）** | `-g` 或 `--call-graph fp` | 沿 `RBP` 寄存器链表逐层回溯；需编译带 `-fno-omit-frame-pointer` | **开销最低、生产首选** （Ubuntu 24.04 官方软件源已默认开启帧指针） |
| **DWARF 栈拷贝** | `--call-graph dwarf,8192` | 每次采样拷贝一段原始用户栈（如 8 KiB），离线按 `.eh_frame` 还原 | 不依赖帧指针，但样本文件大、CPU 开销偏高； **必须降频至 `49–99 Hz` 且限 `10–15 s`** |
| **硬件 LBR** | `--call-graph lbr` | 读取物理 CPU 硬件分支记录寄存器 | 极低开销、不需帧指针，但深度较浅（约 16–32 层）且云虚机普遍不支持 |

---

## 三、如何正确阅读 on-CPU 火焰图：看宽度，盯平顶山

**火焰图（Flame Graph）** 由 Brendan Gregg 提出，是把成千上万条原始调用栈按公共前缀折叠聚合后的二维面积图。它把 `perf script` 枯燥的文本瞬间变成一眼可读的地形图，但初学时极易把坐标轴读反。

下面用一段简化地形示意火焰图的真实结构（底层是入口，顶层是正在 CPU 上跑的叶子函数）：

```text
                       +--------------------------+  <-- 平顶山（Self 46%）：真正烧 CPU 的热函数！
                       |   pcre2_match_internal   |
                       +--------------------------+
      +---+            |    route_regex_filter    |
      | f | <-- 瘦高塔  +--------------------------+   +------------------+
      | e | (调用栈深   |      http_handle_req     |   |   json_encode    |  <-- 第二热点（Self 22%）
      | d |  但宽度窄， +--------------------------+---+------------------+
      | c |  仅占 6%)   |                worker_dispatch_loop             |
      +---+-------------+-------------------------------------------------+
      |                           main / _start                           |
      +-------------------------------------------------------------------+
      <======== 横轴：按函数名字母排序聚合，框宽 = CPU 采样占比（绝非时间顺序） ========>
```

读懂任何一张 on-CPU 火焰图，抓住四条读图要领就够了：

1. **横轴（X 轴）不是时间先后，是采样占比宽度** ：所有相同调用前缀会被合并，再按函数名字母排序。 **一个框越宽，它（含子调用）占总 CPU 采样的比例就越高。** 若同一函数被不同父函数调用，会分散在多处，需累加宽度。
2. **纵轴（Y 轴）不是耗时，是调用栈深度** ：从下往上是从父函数到子函数。遇到又瘦又高的“尖塔”，只代表业务框架封装了十几层，绝不是性能瓶颈！
3. **自顶向下扫视“平顶山（Plateau）”** ：顶层没有被更窄子框盖住的裸露顶部宽度，对应 `perf report` 里的 **Self（自身耗时）** ，这才是真正在核上疯狂空转的指令所在。
4. **颜色默认不代表快慢** ：标准 on-CPU 火焰图随机采用红/橙/黄暖色系，只为把相邻函数框区分开（唯一例外是红蓝差分火焰图，红色代表变更后耗时增加、蓝色代表减少）。

```mermaid
flowchart LR
  accDescr: 从 perf 采样到定位热点函数的四步标准流水线：先用 perf stat 判断算力型还是缓存停顿型，再用 99Hz perf record 限时采样，随后在本地或离线分析机通过 perf report 或火焰图脚本生成图谱，最后锚定宽平顶山定位根因代码。
  A["1. perf stat 10s 定性"] --> B["2. perf record -F 99 限时采样"]
  B --> C["3. perf report / 离线生成火焰图"]
  C --> D["4. 盯宽平顶山锁定 Self 热点"]
```
*图 13-02-01：on-CPU 热点定位四步流水线——先用 `perf stat` 区分算力与内存停顿，再按 99 Hz 采样并聚焦平顶山宽度。*

> [!note] 生产机没装火焰图 Perl 脚本怎么办？
> 生成 SVG 的 `stackcollapse-perf.pl` 与 `flamegraph.pl` 属于外置分析脚本，生产机普遍没有。
> **切勿在故障现场临时往生产机拉取外部脚本** ：既可以直接在机上跑 `perf report --stdio --no-children` 看纯文本 `Self` 占比排行，也可以用 `perf script -i api.perf.data > api.stacks` 导出轻量文本栈，拷回跳板机或本机渲染 SVG。

---

## 四、现场实证：在 `app-node-01` 上锁定 `api-server` 热点

面对 `app-node-01` 上 `CPU 2` 跑满的 `api-server`（PID `2418`），完整走一遍从 `perf stat` 定性到 `perf report` / 火焰图出栈的标准动作：

```bash
# 1. 先用 perf stat 采 10 秒：确认硬件事件是否可用，并直接读出 IPC 与 cache-miss
sudo perf stat -p 2418 \
  -e cycles,instructions,cache-references,cache-misses,branches,branch-misses,dTLB-load-misses \
  -- sleep 10

# 2. 按 99 Hz 限时采样 20 秒落盘至 /var/tmp（若缺少帧指针再改 --call-graph dwarf,8192）
sudo timeout 20 perf record -F 99 -p 2418 -g -o /var/tmp/api-2418.perf.data

# 3. 核对实际记录的事件名，防止虚拟化 PMU 静默切换误导判断
sudo perf evlist -i /var/tmp/api-2418.perf.data

# 4. 无需外置脚本即可直接文本排障：--no-children 按 Self 自身耗时排序，过滤 < 2% 噪声
sudo perf report -i /var/tmp/api-2418.perf.data --stdio --no-children --percent-limit 2

# 5. 如需图形化火焰图，导出折叠文本后拷贝到离线分析机渲染 SVG
sudo perf script -i /var/tmp/api-2418.perf.data > /var/tmp/api-2418.stacks
# （离线分析机执行）stackcollapse-perf.pl api-2418.stacks | flamegraph.pl > api-oncpu.svg
```

下面是一段典型的 **高 IPC 计算热点** 与 **低 IPC 内存停顿** 对照输出：

```text
# 场景 A：高 IPC 计算密集型（api-server 正则匹配热点）
 28,410,200,000  cycles                    # 2.84 GHz
 48,865,544,000  instructions              #  1.72 insn per cycle  <- IPC 高，纯指令计算热点！
    142,800,000  cache-references
      4,141,200  cache-misses              #  2.90 % of all cache refs（正常）
    820,400,000  branches
     11,485,600  branch-misses             #  1.40 % of all branches（正常）

# 场景 B：低 IPC 内存/缓存停顿型（跨 NUMA 随机哈希查表对照）
 28,400,000,000  cycles                    # 2.84 GHz
 11,360,000,000  instructions              #  0.40 insn per cycle  <- IPC 偏低，大量周期卡在等内存！
    420,000,000  cache-references
    163,800,000  cache-misses              # 39.00 % of all cache refs（末级缓存严重失手）
    960,000,000  branches
     10,560,000  branch-misses             #  1.10 % of all branches（正常）
     58,400,000  dTLB-load-misses          # 页表快表频发未命中，须联动 numastat 与大页核查

# 场景 A 对应的 perf report --stdio --no-children 节选（直接聚焦 Self 自身占比）
# Overhead  Command     Shared Object       Symbol
    46.30%  api-server  libpcre2-8.so.0     [.] pcre2_match_internal   # 宽平顶山真凶！
    22.15%  api-server  api-server          [.] json_encode_object
     5.80%  api-server  libc.so.6           [.] __memmove_avx_unaligned
```

两类场景对比分明：场景 A 中 `IPC = 1.72` 排除了访存停顿，`perf report` `Self` 榜首为 `pcre2_match_internal`（`46.3%`），直指热路径低效正则回溯；场景 B 虽同样打满单核，但 `IPC = 0.40` 叠加 `39.00%` 缓存失手与高 `dTLB` 未命中，暴露了访存停顿本质，应优先查 NUMA 与数据局部性。

> [!warning] 第一反应不要做什么
> - **不要把 `perf record` 频率盲目调成 `-F 4000` 以上且不限时** ：高频叠加 `dwarf` 会打爆环形缓冲丢样本，甚至写满磁盘。
> - **不要把 `perf report` 默认 `Children` 列当热点** ：`main` 与框架循环 `Children` 恒近 100%，须切看 **`Self`** （或加 `--no-children`）。
> - **不要对着火焰图里最高最窄的“细塔”猛查** ：高度只是调用层数，真正烧核的永远是顶层宽平顶山。

---

> [!summary] 本篇骨架结论
> 1. 剖析算力先跑 10 秒 **`perf stat`** ：高 IPC 指向纯计算热点，低 IPC 伴高 `cache-misses`/`dTLB-load-misses` 指向访存停顿；云虚机务必核对 `<not supported>` 与落盘事件名。
> 2. 采样恪守 **`-F 99` + `timeout` + 独立落盘** ；缺帧指针时谨慎短采 `--call-graph dwarf` ；读火焰图牢记 **横轴看宽度、纵轴看深度、顶层宽平顶山是真凶** 。

可要是吞吐暴跌而 `perf top` 一片安静，说明时间都花在了“等”上！下一篇 [off-CPU 阻塞分析：wchan、stack、strace 与 ftrace](03_off-CPU阻塞分析：wchan、stack、strace与ftrace.md) 我们专攻阻塞盲区。

> [!info]- 参考资料
> - **`perf` 统计、采样与报告官方手册** ：[perf-stat(1)](https://man7.org/linux/man-pages/man1/perf-stat.1.html) · [perf-record(1)](https://man7.org/linux/man-pages/man1/perf-record.1.html) · [perf-report(1)](https://man7.org/linux/man-pages/man1/perf-report.1.html) · [perf-script(1)](https://man7.org/linux/man-pages/man1/perf-script.1.html)
> - **火焰图原始规范与读图指南** ：[Brendan Gregg — Flame Graphs](https://www.brendangregg.com/flamegraphs.html)
> - **Linux 6.8 `perf_events` 安全与权限文档** ：[Linux Kernel 6.8 — Perf events and tool security](https://docs.kernel.org/6.8/admin-guide/perf-security.html)
> - **FlameGraph 官方折叠与渲染工具仓库** ：[brendangregg/FlameGraph (GitHub)](https://github.com/brendangregg/FlameGraph)
