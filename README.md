# Ops Manual · 基础设施与 SRE 技术笔记

> 面向 **运维 / SRE 与基础设施工程师** 的技术笔记仓库，覆盖 **单机 Linux 系统 → 容器与 Kubernetes 编排 → GPU / RDMA 基础设施** 三层内容。

---

## 一、内容总览与层级关系

```mermaid
flowchart TB
  accDescr: 仓库各系列内容的层级关系图，单机 Linux 向上支撑 Kubernetes 容器编排与 AI-Infra 算力基础设施，Python 目录规划用于运维自动化。
  subgraph L3["GPU / RDMA 与算力集群"]
    AI["AI-Infra (v2.0 · 20 章) · GPU / RDMA / NCCL / 训推调度"]
  end
  subgraph L2["容器与编排控制面"]
    K8S["Kubernetes (重构中) · 容器运行时 / 对象模型 / 调度与网络存储"]
  end
  subgraph L1["单机操作系统与内核基础"]
    LNX["Linux (v2.0 · 15 章) · 启动 / 进程与隔离 / 内存存储网络 / 性能追踪"]
  end
  subgraph L4["脚本与自动化"]
    PY["Python (规划中) · 运维自动化与工程脚本"]
  end
  LNX --> K8S
  LNX --> AI
  K8S --> AI
  PY -. "自动化支撑" .-> LNX
```
*图 00-01：仓库内容分层关系——单机 Linux 为容器编排与 AI 基础设施的共同前置，同一主题只在所属层次展开。*

| 目录 | 主题范围 | 状态与规模 | 学习大纲 | 基线与术语 |
| --- | --- | --- | --- | --- |
| `Linux/` | 单机 Linux 系统机制、数据面与生产排障 | 已完成（v2.0 · 15 章 · 92 篇 · 21 图） | [学习大纲](Linux/00_学习大纲.md) | [全书基线与术语速查](Linux/00_全书基线与术语速查.md) |
| `AI-Infra/` | GPU 集群、RDMA 网络、训推并行与 K8s 编排 | 已完成（v2.0 · 20 章 · 170 篇 · 58 图） | [学习大纲](AI-Infra/00_学习大纲.md) | [全书基线与术语速查](AI-Infra/00_全书基线与术语速查.md) |
| `Kubernetes/` | 容器技术底层与 Kubernetes 集群编排 | 重构中（已有部分章节，待按 v2.0 调整） | [第 01 章 容器技术](Kubernetes/01_容器技术/00_导读与知识地图.md) | [旧版导览](Kubernetes/00_简介.md) |
| `Python/` | 运维自动化与工程脚本 | 规划中 | — | — |

---

## 二、系列导览

### 1. `Linux/` · 单机系统机制与生产排障（15 章）

参考基线为 **Ubuntu 24.04 LTS + Linux 6.8+ LTS** （存在实质差异处标注 **RHEL 9 / Rocky 9** 对照），以 `procfs`、`sysstat`、`ss`、`tcpdump`、`perf` 等常用工具为主线，同时说明 EEVDF、MGLRU、blk-mq、cgroup v2 与 nftables 等机制的概念与观测入口，内容限定在单机范围。

| 阶段              | 章节范围     | 主要内容                                                                                          | 部分章节入口                                                                                                       |
| --------------- | -------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **一、主机基础与隔离**   | Ch 01—04 | 系统分层、ELF 与操作纪律；启动链与 `kdump`；进程信号与 EEVDF 调度；Namespace / cgroup v2 / OverlayFS 容器地基             | [01 系统全景](Linux/01_Linux系统全景与操作纪律/00_内容大纲.md) · [04 容器地基](Linux/04_Namespace、cgroup%20v2与容器宿主机地基/00_内容大纲.md) |
| **二、内存、存储与网络**  | Ch 05—08 | 虚拟内存、页表与 cgroup v2 OOM；块设备、存储栈与容量对账；协议栈、路由与 TCP 拥塞；Netfilter / `nftables` / `conntrack` 与抓包排障 | [05 内存与 OOM](Linux/05_虚拟内存、页表与OOM/00_内容大纲.md) · [07 协议栈](Linux/07_网络协议栈、路由与连接生命周期/00_内容大纲.md)                |
| **三、安全、服务与观测**  | Ch 09—11 | 文件访问判定、Capabilities 与 MAC；`systemd` 装载链、依赖与定时任务；`journald`、`logrotate`、`sar`、`chrony` 与 PSI   | [09 权限安全](Linux/09_权限模型、提权面与主机安全加固/00_内容大纲.md) · [10 systemd](Linux/10_systemd、服务托管与定时任务/00_内容大纲.md)         |
| **四、性能、高可用与串联** | Ch 12—15 | USE 方法论、排队模型与假空闲识别；`perf` 火焰图、off-CPU 阻塞与 eBPF 入口；Keepalived/VRRP 与快照回滚；跨子系统故障串联              | [12 性能方法论](Linux/12_性能分析方法论与经典子系统观测/00_内容大纲.md) · [15 场景串联](Linux/15_用完整场景串联整套Linux知识/00_内容大纲.md)            |

> 全部 15 章逐章说明与链接见 [Linux/00_学习大纲.md](Linux/00_学习大纲.md) 。

### 2. `AI-Infra/` · GPU 集群与 AI 基础设施（20 章）

参考基线为 **Linux 6.8+ / CUDA 13.2 / NCCL 2.27 / containerd 2.3 (CDI) / Kubernetes v1.36 / Volcano & Kueue** ，同时覆盖 **分布式训练** 与 **大模型在线推理（Prefill/Decode、KV Cache、量化、PD 分离与尾延迟 SLO）** 两类负载。

| 阶段 | 章节范围 | 主要内容 | 部分章节入口 |
| --- | --- | --- | --- |
| **一、单台 GPU 服务器** | Ch 01—04 | 设备分工与 PCIe/NUMA 拓扑；SM/HBM 计算与 Roofline；驱动与 CUDA 依赖链；P2P 与 NVLink/NVSwitch 单机多卡路径 | [01 设备分工](AI-Infra/01_从一台GPU服务器认识基础设施/00_内容大纲.md) · [02 计算与显存](AI-Infra/02_GPU如何计算与显存/00_内容大纲.md) |
| **二、多机互联与存储** | Ch 05—09 | 训推并行形态与 PD 分离；RDMA Verbs 与 GPUDirect RDMA；InfiniBand / RoCEv2 拥塞控制；NCCL 算法与排障；存储、Checkpoint 与权重/KV 缓存 | [06 走向 RDMA](AI-Infra/06_从普通网络通信走向RDMA/00_内容大纲.md) · [08 NCCL 通信](AI-Infra/08_NCCL如何组织GPU间的通信/00_内容大纲.md) |
| **三、Kubernetes 交付与调度** | Ch 10—16 | 容器设备注入与 CDI；Device Plugin 与 DRA；GPU Operator；Multus + SR-IOV 附加网；Time-Slicing/MPS/MIG/HAMi 共享切分；Gang 调度与 Volcano/Kueue | [11 发现与分配](AI-Infra/11_Kubernetes如何发现与分配GPU/00_内容大纲.md) · [14 共享切分](AI-Infra/14_GPU共享、切分与隔离/00_内容大纲.md) |
| **四、观测、排障与交付** | Ch 17—20 | DCGM 与训推遥测关联；Xid/ECC/慢 Rank/KV 抖动分层定位；节点交付、排空升级与回滚；多节点训推集群场景串联 | [18 分层排障](AI-Infra/18_从故障现象追到具体层次/00_内容大纲.md) · [20 场景串联](AI-Infra/20_用完整场景串联整套知识/00_内容大纲.md) |

> 全部 20 章逐章说明与链接见 [AI-Infra/00_学习大纲.md](AI-Infra/00_学习大纲.md) 。
