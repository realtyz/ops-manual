---
tags:
  - Linux
  - PSI
  - procfs
  - cgroup v2
  - node_exporter
  - 指标采集
created: 2026-11-22
updated: 2026-11-22
---

# PSI 压力停顿与单机指标暴露边界

业务接口每隔几分钟就抖一次 P99 延迟，监控面板上 CPU 平均利用率却只有 `35%` ，内存也还空余几 GiB——就算把采样周期拉细，传统利用率曲线依然说不清线程到底卡在等什么。

传统指标回答的是“资源用了多少”，却回答不了“有多少任务正在干等资源”。这一篇先引入内核原生的 **PSI（Pressure Stall Information，压力停顿信息）** 直击资源争抢的真实代价，再划清单机只读观测纪律，以及通过 `node_exporter` 向外部监控暴露主机指标时的单机边界。

---

## 一、PSI 压力停顿：从“用了多少”到“卡了多久”

`load average` 把正在等 CPU 的任务和陷入不可中断睡眠（`D` 态）的任务揉成了一个数，而 `top` 或 `sar` 的利用率百分比又只能反映平均忙闲，无法直接度量“因为资源不够，业务损失了多少有效算力时间”。

Linux 内核在调度器、内存回收与块 I/O 等待点内建了 **PSI（Pressure Stall Information）** 统计。主机全局视角位于 `/proc/pressure/{cpu,memory,io}` ， **cgroup v2** 控制组目录下则独立暴露 `cpu.pressure`、`memory.pressure` 与 `io.pressure` 。

### `some` 与 `full` 的精确物理语义

PSI 把任务受阻的状态拆成两条完全不同的基线，读数时绝不能混为一谈：

| 指标行 | 精确定义 | 直观工程含义 | 典型触发信号 |
| --- | --- | --- | --- |
| **`some`** | 统计窗口内， **至少有一个** 非空闲任务因等待该资源而停顿的时间占比 | **局部抖动** ：已有部分请求或线程被拖慢，但主机或组内仍有其他任务在推进 | 轻度 CPU 排队、偶发内存直接回收或局部读盘等待 |
| **`full`** | 统计窗口内， **所有** 非空闲任务同时因等待该资源而停顿的时间占比 | **全面停顿** ：这段时间内有效生产力彻底归零，业务必然出现显著延迟尖刺 | 严重内存抖动（thrashing）、同步直接回收卡死所有工作线程或磁盘队列阻塞 |

这里藏着一处关键内核差异：自 Linux 5.13 起，全局 `/proc/pressure/cpu` 虽为格式兼容保留输出 `full` 行，但无全机同时空转语义、 **数值固定为 `0`** ——整机范围内只要有任务在排队等 CPU，就必然至少有另一任务正在运行。

而在 **cgroup v2 的 `cpu.pressure`** 中，当服务受 `cpu.max` / `CPUQuota=` 硬限流时，组内所有线程会被同时挂起，因此它 **同时提供 `some` 与 `full` 两行** 。

---

## 二、读懂 `avg10/60/300` 与 `total` 差分，穿透采样盲区

打开 `/proc/pressure/memory` 或 cgroup v2 下的 `memory.pressure` ，看到的固定是下面这种双行结构：

```text
some avg10=12.40 avg60=4.85 avg300=1.62 total=184920341
full avg10=3.10 avg60=1.05 avg300=0.38 total=42108912
```

这四个字段在排障中分工明确，尤其是 **滑动平均** 与 **单调累计值** 的配合，直接决定你会不会漏掉短脉冲故障：

- **`avg10` / `avg60` / `avg300`** ：最近 `10` 秒、`60` 秒、`300` 秒的指数加权移动平均停顿百分比（单位 `%`）。它们适合一眼看清持续性趋势，但 **先天会稀释短脉冲** ——例如 60 秒内只有 2 秒发生了严重内存卡顿，等监控在第 59 秒来抓 `avg10` 时，数字早已回落到接近 `0.00` 。
- **`total`** ：自开机（或 cgroup 创建）以来的 **单调累计停顿时间（单位：微秒 $\mu\text{s}$）** 。它只增不减，因此 **单次裸值没有意义，两次读数相减才是最硬的证据** 。

只要在时刻 $t_1$ 与 $t_2$（单位：秒）分别读取一次 `total` ，就能算出这段采样间隔内 **零遗漏的真实停顿时间占比** ：

$$
\text{窗口停顿占比} = \frac{\text{total}_2 - \text{total}_1}{(t_2 - t_1) \times 10^6} \times 100\%
$$

例如每 `60` 秒读取一次 `/proc/pressure/io` ，两次 `full` 的 `total` 分别为 `50,000,000` 与 `53,600,000` 微秒，差值 `3.6` 秒（即 `6.0%` 全面停顿）。哪怕采样瞬间 `avg10` 已回落到 `0.00` ，`total` 增量依然会忠实留证！

> [!tip] PSI 与第 05 章内存监控的联动读法
> `memory.pressure` 的 `full` 持续抬升（如 `avg60 > 5%` 或 `total` 快速增长）意味着陷入持续直接回收与抖动，远早于 OOM Killer。
> 此时应立刻联动核查第 05 章的 `memory.events`（`high`、`max`）与 `/proc/vmstat` 的 `pgsteal_direct` ，不要等到退出码 `137` 才救火。

---

## 三、单机只读观测纪律：别让排障动作毁掉现场

串联起前几篇的 `journald`、`logrotate`、`chrony`、`sysstat` 与本篇的 PSI，生产值班必须先立住一条红线： **判断每条命令是“无害只读”还是“改变系统状态”，永远先取证、后动作。**

| 动作分级 | 典型单机命令与接口 | 是否改变系统状态 | 生产现场执行准则 |
| --- | --- | --- | --- |
| **一级：严格只读观测** | 读 `/proc/*`、`/sys/*`、PSI、`journalctl`、`sar`、`chronyc tracking`、`lsof +L1`、`vmstat 1 2`、`logrotate -d`、`curl /metrics` | **否** （执行前后系统等价） | **生产随时安全执行** ，作为故障定性的第一批证据 |
| **二级：有副作用的状态变更** | `journalctl --vacuum-*`、`logrotate -f`、手工 `rm` 历史日志、重启采集或业务服务 | **是** （销毁历史、改 status 账本或重置内存计数） | 须在保留必要证据后按变更流程执行，严禁拿来当探测手段 |
| **三级：扰动性能基线的测量动作** | `echo 3 > /proc/sys/vm/drop_caches`、`chronyc makestep`、`swapoff` | **剧烈改变** （诱发读盘风暴或时间跳变） | **生产故障期严禁执行** ，仅限隔离实验机压测使用 |

最常被误划进第一级的两匹“伪装狼”，正是 **`journalctl --vacuum-*`** 与 **`logrotate -f`** ——它们看起来像常规日志维护，实际都会 **永久销毁历史日志证据** 。

---

## 四、单机指标暴露边界：`node_exporter` 与 Textfile Collector

单机本地的 `sar` 与 `/proc` 适合登机精查，但在多台主机运维中，通常还需要把单机状态暴露给外部监控系统集中拉取。 **本节严格停在单机暴露接口这一侧** ——讲清主机如何低开销、高保真地吐出指标，不展开平台侧时序库治理、查询语言、告警路由或分布式追踪。

```mermaid
flowchart LR
  accDescr: 单台主机内核观测接口与本地脚本经 node_exporter 暴露给外部监控拉取的边界示意图，虚线右侧为外部监控平台，单机侧重点管好 collector 裁剪、标签基数与 textfile 原子写入。
  subgraph Host["单台 Linux 主机（本章边界）"]
    direction TB
    K["内核接口 · /proc · /sys · PSI"] --> NE["node_exporter · 裁剪 collector · 控制基数"]
    S["本地巡检脚本 · systemd.timer 定时跑"] -- "写临时文件后原子 mv" --> TF["textfile 目录 · *.prom"]
    TF --> NE
  end
  NE -- "HTTP GET :9100/metrics" --> EXT(["外部监控系统 （平台侧，本章不展开）"])
```
*图 11-04-01：单机指标暴露边界——单机侧负责“采集开销可控、指标类型准确、文本文件原子替换”，平台侧负责拉取后的存储、规则判定与告警编排。*

在单机侧部署和维护 **`node_exporter`** 时，必须守住三条硬核工程边界：

### 1. 抓取开销与 Collector 裁剪

`node_exporter` 默认工作在 **按需拉取（Pull）** 模式：每收到一次 `GET /metrics` ，它就会实时遍历启用模块的 `/proc` 与 `/sys` 文件并拼装文本响应。即便在一台空闲的 8 vCPU 主机上，默认启用的数十个 collector 单次也会吐出 **超过 1,500 行指标** 。

因此必须警惕两类本机反噬风险：

- **高频抓取放大内核读开销** ：把抓取间隔压得过密（例如 `1–2` 秒）或同时接入多套监控重复拉取同一台机器，会让频繁遍历 `/proc` 与锁争用消耗可观的 `%system` CPU。
- **高开销或易阻塞 Collector 按需裁剪** ：若挂载不稳定 NFS 需排除对应挂载点防卡死；主机有数千临时 scope 时慎开 `--collector.systemd` 。生产应只开必需模块，确认 `scrape_duration_seconds` 维持在百毫秒级。

### 2. Counter vs Gauge 与标签基数纪律

主机暴露的指标分两类： **Counter（只增不减的累计量，如 `node_cpu_seconds_total`）** 与 **Gauge（瞬时量，如 `node_memory_MemAvailable_bytes`）** 。

单机侧定指标和标签时，有一条绝不能碰的红线—— **严控标签基数（Cardinality）** 。一条唯一时间序列由“指标名 + 全部标签取值组合”乘积决定：

$$
\text{时间序列总数} = \prod_{i} \left| \text{Label}_i \right|
$$

在单机自定义脚本里， **绝对禁止把无界动态值（PID、请求 ID、完整文件路径、临时容器名、时间戳）塞进标签** 。哪怕只有一台主机在 `textfile` 里塞进了含几千个不同取值的标签，每一次抓取都会瞬间制造数千条死序列，既拖垮本机文件解析，又会直接撑爆外部监控存储。

### 3. 自定义 `textfile` Collector 的原子写入与陈旧检测

磁盘 SMART 寿命、本地备份退出码等状态不在 `/proc` 中。`node_exporter` 提供 **`textfile` collector** （`--collector.textfile.directory`），每次拉取时扫描目录下 `*.prom` 文件一并暴露。

使用 `textfile` 必须守住两条生产底线：

1. **先写同目录临时文件再 `mv` 原子替换** ：直接 `> backup.prom` 覆写若撞上 `GET /metrics` ，会读到半截文件触发 `node_textfile_scrape_error=1` ；同文件系统 `mv` 走原子 `rename(2)` ，可彻底杜绝竞态。
2. **联动文件更新时间防“僵尸绿灯”** ：定时脚本崩溃停跑后旧 `.prom` 仍会返回“成功”；须核对自带的 **`node_textfile_mtime_seconds`** 指标，及时揪出停更失效的本地脚本。

---

## 五、现场实证：PSI 差分采样与 Textfile 原子写入脚本

在 `app-node-01` 上，下面这套只读观测命令可以立即验证 PSI 实时停顿、cgroup v2 级压力与本机 `node_exporter` 暴露开销：

```bash
# 1. 读取整机 CPU、内存、I/O 三维 PSI 现状（只读，微秒级返回）
head -n 5 /proc/pressure/cpu /proc/pressure/memory /proc/pressure/io

# 2. 读取单个高负载 systemd 服务的 cgroup v2 级 PSI（注意 cpu.pressure 含 full 行）
head -n 5 /sys/fs/cgroup/system.slice/api-server.service/{cpu,memory,io}.pressure

# 3. 间隔 10 秒做一次 memory full total 差分，穿透 avg10 稀释盲区（只读）
t1=$(awk '/^full/{sub(/total=/,"",$5); print $5}' /proc/pressure/memory)
sleep 10
t2=$(awk '/^full/{sub(/total=/,"",$5); print $5}' /proc/pressure/memory)
awk -v a="$t1" -v b="$t2" 'BEGIN{printf "10s 内内存全面停顿: %.2f ms (占比 %.2f%%)\n", (b-a)/1000, (b-a)/1e5}'

# 4. 本机核对 node_exporter 单次抓取耗时、总行数与 PSI 指标是否已暴露
curl -sS -w '\n--- scrape_time=%{time_total}s ---\n' http://127.0.0.1:9100/metrics \
  | grep -E '^(node_pressure_|node_textfile_scrape_error|node_textfile_mtime_seconds|--- scrape_time)'
```

典型规范的 `textfile` 本地原子写入脚本片段（搭配第 10 章 `systemd.timer` 周期执行）：

```bash
#!/usr/bin/env bash
set -euo pipefail

DIR="/var/lib/node_exporter/textfile_collector"
TMP="${DIR}/.backup_check.prom.$$"
OUT="${DIR}/backup_check.prom"
trap 'rm -f "$TMP"' EXIT

# 假设此前已检查本地备份状态，exit_code=0 表示成功，ts 为当前 Unix 秒
exit_code=0
ts=$(date +%s)

cat <<EOF > "$TMP"
# HELP host_local_backup_exit_code Exit code of the latest local backup job (0=ok).
# TYPE host_local_backup_exit_code gauge
host_local_backup_exit_code ${exit_code}
# HELP host_local_backup_last_run_timestamp_seconds Unix timestamp of last backup check.
# TYPE host_local_backup_last_run_timestamp_seconds gauge
host_local_backup_last_run_timestamp_seconds ${ts}
EOF

chmod 0644 "$TMP"
mv -f "$TMP" "$OUT"   # 同文件系统 rename(2) 原子替换，绝不让抓取读到半截文件
```

> [!warning] 第一反应不要做什么
> - **不要只看 `/proc/pressure/*` 的 `avg10=0.00` 就断定过去一分钟没卡过** ：短脉冲会被滑动平均稀释，务必核对两次 `total` 增量。
> - **不要把全局 `/proc/pressure/cpu` 的 `full` 恒为 `0` 当成“CPU 从未全员受限”** ：全机级 CPU `full` 仅为格式兼容固定置 `0` ，查单服务限流停顿应看 cgroup v2 下的 `cpu.pressure`。
> - **不要在 `textfile` 脚本里直接 `> metric.prom` 覆写目标文件** ：必然与周期拉取竞态产生解析失败，必须同目录临时文件 + `mv` 原子替换。
> - **不要往单机指标标签里塞 PID、文件路径或时间戳** ：单台机器的基数爆炸就足以拖垮下游监控与自身导出性能。

---

> [!summary] 本篇骨架结论
> 1. **PSI（`/proc/pressure/*` 与 cgroup v2 `*.pressure`）** 用 `some`（至少一任务受阻）与 `full`（全员停顿）直接量化资源争抢代价；`avg10/60/300` 看趋势，`total` 两次差分穿透采样盲区。
> 2. 生产排障恪守只读优先纪律；单机侧经 `node_exporter` 对外暴露指标时，管好 collector 裁剪与抓取开销、严控标签基数，自定义 `textfile` 一律遵循同分区原子 `mv` 并盯住 `node_textfile_mtime_seconds`。

至此，单台 Linux 主机的日志留证、文本轮转、时钟基线、历史回溯、PSI 停顿与指标暴露六大支柱已经全部立稳。接下来我们不依赖实机，在 [单机日志丢失与历史故障回溯的综合检验](99_单机日志丢失与历史故障回溯的综合检验.md) 中用 3 套完整脱敏现场证据包，把整章知识拧成一线排障的肌肉记忆。

> [!info]- 参考资料
> - **Linux 6.8 内核 PSI（Pressure Stall Information）权威文档** ：[Linux Kernel 6.8 — PSI](https://docs.kernel.org/6.8/accounting/psi.html)
> - **cgroup v2 `cpu/memory/io.pressure` 控制组级 PSI 规范** ：[Linux Kernel 6.8 — Control Group v2](https://docs.kernel.org/6.8/admin-guide/cgroup-v2.html)
> - **`/proc` 虚拟文件系统通用手册** ：[proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html)
> - **`node_exporter` 采集器开关与 Textfile Collector 原子写入规范** ：[Prometheus node_exporter — GitHub](https://github.com/prometheus/node_exporter)
> - **单机指标文本暴露格式与类型约定（Counter / Gauge）** ：[Prometheus Exposition Formats](https://prometheus.io/docs/instrumenting/exposition_formats/)
