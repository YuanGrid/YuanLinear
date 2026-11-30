# 垣易科技 YuanGrid / YuanLinear

简体中文 | [English](README_en.md)

<p align="center">
  <img src="docs/logo/YuanLinear.png" alt="YuanLinear" width="880">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FPGA-RFSOC%20GEN3-612B9B?style=flat-square&labelColor=B48B2E" alt="FPGA RFSoC Gen3">
  <img src="https://img.shields.io/badge/BAND-1.5--2%20GHz-612B9B?style=flat-square&labelColor=B48B2E" alt="BAND 1.5-2 GHz">
  <img src="https://img.shields.io/badge/SAMPLE-4%20GSPS-612B9B?style=flat-square&labelColor=B48B2E" alt="SAMPLE 4 GSPS">
  <img src="https://img.shields.io/badge/PA-16%20to%20256%20CH-612B9B?style=flat-square&labelColor=B48B2E" alt="PA 16 to 256 CH">
  <img src="https://img.shields.io/badge/LOOP-SAMPLE%20EXACT-612B9B?style=flat-square&labelColor=B48B2E" alt="LOOP SAMPLE EXACT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LATENCY-CONSTANT%20%3C300ns-612B9B?style=flat-square&labelColor=B48B2E" alt="LATENCY CONSTANT <300ns">
  <img src="https://img.shields.io/badge/QUANT-INT8%20%7C%20INT4-612B9B?style=flat-square&labelColor=B48B2E" alt="QUANT INT8 | INT4">
  <img src="https://img.shields.io/badge/PARITY-BIT--EXACT%20L1--L5-612B9B?style=flat-square&labelColor=B48B2E" alt="PARITY BIT-EXACT L1-L5">
  <img src="https://img.shields.io/badge/ACLR-%E2%89%A58dB%20GAIN-612B9B?style=flat-square&labelColor=B48B2E" alt="ACLR >=8dB GAIN">
  <img src="https://img.shields.io/badge/NMSE-%E2%89%A4--40dB-612B9B?style=flat-square&labelColor=B48B2E" alt="NMSE <=-40dB">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTORCH-2.x-612B9B?style=flat-square&labelColor=B48B2E" alt="PYTORCH 2.x">
  <img src="https://img.shields.io/badge/QUANT-BREVITAS-612B9B?style=flat-square&labelColor=B48B2E" alt="QUANT Brevitas">
  <img src="https://img.shields.io/badge/HLS-HLS4ML-612B9B?style=flat-square&labelColor=B48B2E" alt="HLS hls4ml">
  <img src="https://img.shields.io/badge/TOOLCHAIN-VITIS%202023.2-612B9B?style=flat-square&labelColor=B48B2E" alt="TOOLCHAIN Vitis 2023.2">
  <img src="https://img.shields.io/badge/RUNTIME-PYNQ%203.x-612B9B?style=flat-square&labelColor=B48B2E" alt="RUNTIME PYNQ 3.x">
  <img src="https://img.shields.io/badge/SDR-ADRV9009-612B9B?style=flat-square&labelColor=B48B2E" alt="SDR ADRV9009">
  <img src="https://img.shields.io/badge/SISTER-YuanEdge-612B9B?style=flat-square&labelColor=B48B2E" alt="SISTER YuanEdge">
</p>

YuanLinear 是[垣易科技](http://www.yuangrid.com)（[YuanGrid](http://www.yuangrid.com)）面向 6G 宽带前端的开源工程。它把神经网络放进**功放的线性化闭环**里，让预失真逐样本、在每条天线通路上、在采样预算内完成——而不是让神经网络留在基带做后处理。

现有商用预失真用记忆多项式或 Volterra 级数，是固定结构加参数辨识。这套方法在 5G 的 100–400 MHz 带宽下工作良好，但 6G 把瞬时带宽抬到 1–10 GHz、把通道数从 64 抬到 256 起之后，它撞上两堵墙：Volterra 核数量随带宽按多项式增长，模型复杂度失控；器件非线性里热效应与记忆效应耦合更紧，固定基函数拟合不住。**这不是没人做，而是现成方法到不了那里。** 这个空档正是神经网络的位置——用少得多的参数量逼近更复杂的非线性。

需要说清楚的是，这条路的瓶颈从来不是"算力不够"。是**确定性**：每个采样周期都必须完成一次前向计算，丢一个样本频谱就被污染。GPU 算得动这些乘法，但它无法保证最坏情况下的完成时间；而在这个场景里，最坏情况是唯一被在乎的指标。YuanLinear 的做法是把这条链路放进可综合、可逐周期计数的硬件里，然后把每一段的延迟、抖动与频谱改善量实测出来。

这个项目与姊妹工程 [YuanEdge](https://github.com/YuanGrid/YuanEdge) 共享同一套方法论，只是用在两个极端场景：YuanEdge 把神经网络压在"曝光到力矩"的毫秒级预算里，YuanLinear 把它压在"采样到发射"的纳秒级预算里。两者共用全流式 HLS 数据流、Brevitas 低比特量化、以及五级比特级一致性验证。

> 本仓库是 YuanLinear 的开源工程，以 Apache-2.0 协议开放 RTL、驱动与工具源码。

**本项目处于 v0.1 设计阶段。** 技术路线与验证方法已定稿，代码尚未落地；下文描述的是已确定的设计目标与验收指标，不是已完成的功能。每条指标都写明了测量方法——如果你认为某条不可能达成，欢迎开 issue。

## 目录

- [1 项目状态](#1-项目状态)
- [2 设计取舍](#2-设计取舍为什么神经网络必须进射频闭环)
- [3 系统架构](#3-系统架构)
  - [3.1 数据通路](#31-数据通路)
  - [3.2 为什么是 FPGA 而不是 GPU](#32-为什么是-fpga-而不是-gpu)
  - [3.3 四条硬性约束](#33-四条硬性约束)
- [4 时延与吞吐预算](#4-时延与吞吐预算)
- [5 验证方法](#5-验证方法比特级一致--射频指标)
- [6 硬件包](#6-硬件包)
- [7 实现路线](#7-实现路线)
- [8 路线图](#8-路线图)
- [9 仓库结构](#9-仓库结构)
- [10 快速开始](#10-快速开始)
- [11 参与开发](#11-参与开发)
- [12 许可证](#12-许可证)

## 1 项目状态

**v0.1 · 设计阶段。** 技术路线与验证方法已定稿，代码尚未落地。

本仓库当前提供的是**可被检验的设计**：一份写明了测量方法与验收阈值的指标表。它的价值在于，任何人都能拿着这些数字来质疑——延迟预算是怎么算的、ACLR 改善凭什么有 8 dB、比特级一致在什么激励下成立。设计阶段的公开，就是为了让这些质疑在写代码之前出现。

## 2 设计取舍：为什么神经网络必须进射频闭环

先说清楚**不进闭环**的做法，以及它为什么不够。

如果把神经网络放在基带、对已经数字化的信号做后处理，那么它看到的永远是"已经被功放弄脏之前"的理想信号。它学不到功放真实的 AM/AM、AM/PM 与记忆效应，只能学一个统计近似。这在带宽窄、器件稳定时勉强够用；带宽一宽、温度一变，模型立刻失配。

真正的预失真必须形成闭环：发射信号取样 → 反馈耦合 → 下变频与采集 → 与理想信号对齐 → 更新模型 → 作用于下一次发射。**网络在线路的里面，不是在旁边。**

这个区别决定了整个工程的性质：它不是一个机器学习问题，而是一个**实时系统的正确性问题**。

## 3 系统架构

### 3.1 数据通路

```
                    ┌──────────── 非实时域（CPU / GPU）────────────┐
                    │  系数训练 · 温度跟踪 · 量化重标定              │
                    │  速率 10 Hz – 1 kHz，允许慢                   │
                    └───────────────┬─────────────────────────────┘
                                    │ AXI-Lite 系数下发
                                    ▼
  基带样本 ──► ┌──────────────────────────────────┐
               │  实时域（PL）· 每通路独立系数       │
               │                                   │
               │  预失真 NN ──► 插值/上采 ──► RF-DAC │──► PA ──► 天线
               │      ▲                            │      │
               │      │                            │      │
               │  延迟对齐 ◄── 下采 ── RF-ADC ◄──────┼──────┘
               │                                   │   定向耦合器
               │  全流式 · 零 DDR 往返 · 恒定周期    │
               └──────────────────────────────────┘
```

实时域只做一件事：把每个进来的样本，按当前系数前向算完、送出去。系数更新走旁路，慢且不阻塞。

### 3.2 为什么是 FPGA 而不是 GPU

三条约束，软件与 GPU 都过不去：

**一、不能丢样本。** 单通路 4 GSPS 意味着每 250 ps 就要产出下一个样本，256 通路就是每 250 ps 产出 256 个。GPU 的调度粒度是微秒级，一次上下文切换就丢掉几千个样本。

**二、要保证最坏情况，不是平均。** GPU 的平均吞吐完全够用，但 DPD 只在乎最坏情况下的完成时间。一次超时就是一个频谱毛刺，而频谱模板是按最坏情况定义的。

**三、256 路各跑各的模型。** 每个功放的 AM/AM、AM/PM 与记忆效应都不同，系数不能共享。这是 256 个独立的、同截止时间的实时任务，正好是 FPGA 的结构，不是 GPU 的结构。

### 3.3 四条硬性约束

「确定性」不是调出来的，是靠这四条约束保证的：

1. **权重与中间激活全部驻留片上**（BRAM / URAM），前向通路零 DDR 往返。
2. **全流式**（`AXI-Stream` + `#pragma HLS DATAFLOW`），不做逐层寄存器驱动。
3. **网络结构固定**——层数、节点数、迭代步数全部写死，不做动态剪枝、不做早停。只有固定结构才有固定延迟。
4. **实时域不经过操作系统。** PS 上的 Linux 只负责配置、监控与慢速系数更新；进入运行态后，前向通路由 PL 硬件状态机驱动。

## 4 时延与吞吐预算

目标值，单通路 4 GSPS / 瞬时带宽 1.5–2 GHz，阶段二 16 通路：

| 环节 | 承载 | 目标 | 说明 |
|---|---|---|---|
| 前向预失真（每样本） | PL | ≤ 300 ns，**抖动 0 采样周期** | 全流式流水，恒定深度 |
| 反馈捕获与对齐 | PL | ±1 采样 | 归一化增益与相位 |
| 系数更新（温度跟踪） | PS / GPU | 10 Hz – 1 kHz | 非实时，允许慢 |
| 单通路采样率 | RF-DAC | 4 GSPS | Gen3 RFSoC |
| 瞬时带宽 | — | ≈1.5–2 GHz | 阶段五推到 8 GHz |
| 并行通路数 | PL | 16 → 256 | 每通路独立系数 |

吞吐预算（这是本项目的核心工程矛盾）：

| 项 | 数值 |
|---|---|
| 每样本 MAC（int8） | 24 – 48 |
| 单通路 4 GSPS × 32 MAC | 128 GMAC/s |
| 16 通路聚合 | ≈2 TMAC/s ≈ 4 TOPS |
| 每通路权重占用 | < 4 KB，16 通路 < 64 KB（全片上） |
| 要求 | 全部在片上，且延迟恒定 |

4 TOPS 对一颗 ZU4xDR 是紧的——这正是本项目的技术难点，也是低比特量化与流水线设计必须做到极限的原因。**这里的挑战不是把模型塞进去，而是塞进去之后延迟还必须恒定。**

## 5 验证方法：比特级一致 + 射频指标

前半段是数值验证，沿用 [YuanEdge](https://github.com/YuanGrid/YuanEdge) 的五级递进比对，全部纳入 CI：

| 级别 | 参照物 | 判定标准 |
|---|---|---|
| L1 | PyTorch fp32 黄金模型 | 基准，固定随机种子与真实采集数据切片 |
| L2 | Brevitas 量化模型（CPU 模拟） | 与时域波形逐点对齐，NMSE ≤ −40 dB |
| L3 | HLS C 仿真（`csim`） | 与 L2 **逐比特相同** |
| L4 | RTL 协同仿真（`cosim`） | 与 L3 **逐比特相同** |
| L5 | FPGA 硬件实测 | 与 L4 **逐比特相同**（同一批激励向量） |

后半段是射频验证，这一半无法在软件里完成：

| 指标 | 测量手段 | 目标 |
|---|---|---|
| ACLR（邻道泄漏比） | 频谱分析仪，按 3GPP 带宽配置 | 相对无 DPD 基线改善 ≥ 8 dB |
| EVM（误差矢量幅度） | 矢量信号分析仪，标准星座图 | 满足对应调制阶要求 |
| NMSE（模型归一化均方误差） | 采集数据离线比对 | ≤ −40 dB |
| 带外辐射 | 频谱模板比对 | 落入模板内 |
| 温度漂移 | 温控实验，−20℃ ~ +60℃ | 系数更新后回到基线 ±1 dB |

最后一行是本项目的关键论据：**仿真能预测的只有室温、单件、典型器件**。ACLR、EVM 与温度漂移这三项必须让信号真实地穿过功放才能得到——这也正是这条路无法用软件验证的原因。

## 6 硬件包

为了方便学习与实验，[垣易科技](http://www.yuangrid.com)提供两套配套硬件包，完整清单见 **[docs/HARDWARE.md](docs/HARDWARE.md)**。

| 包名 | 内容 | 适用 |
|---|---|---|
| **YuanLinear-HWPKG-R** | 必选包 | 窄带起步：在真实器件上验证网络预失真是否收敛 |
| **YuanLinear-HWPKG-RO** | 必选 + 可选包 | 宽带与多通路：推到 GHz 级带宽与多通道并行 |

两套包的区别只在多出的扩展件。**必选包已能完成阶段一到阶段二的验收**；可选包面向阶段三之后的多通路与宽带验证。

### 6.1 YuanLinear-HWPKG-R · 必选包

| 分组 | 关键器件 |
|---|---|
| 射频收发 | ADRV9009 类宽带收发评估板（75 MHz–6 GHz，支持数百 MHz 瞬时带宽） |
| 功率放大 | 驱动级放大器 + 功放模块 + 散热件 |
| 反馈支路 | 定向耦合器 / 环行器、步进衰减器组、限幅保护 |
| 测量 | 频谱分析仪（支持 ACLR）、矢量信号发生器 |
| 连接 | 50Ω 负载、固定衰减器、射频线缆与转接头 |
| 供电 | 多路直流电源 |

### 6.2 YuanLinear-HWPKG-RO · 必选 + 可选包

包含必选包全部内容，另加：

| 扩展件 | 分组 | 解决什么 |
|---|---|---|
| RFSoC Gen3 开发板 | 计算 | 把带宽推到 GHz 级、通路数推到多路，进入本项目真正的目标区间 |
| 宽带矢量信号分析仪 | 测量 | 分析带宽必须大于被测带宽，窄带 VSA 测不出 GHz 级信号的 EVM |
| 多通道相位一致性夹具 | 测量 | 多通路实验需要幅相一致性基准，否则误差会混进模型 |
| 高带宽采样示波器 | 测量 | 观察时域波形细节与反馈对齐偏差 |
| 温控箱 | 环境 | 温度漂移是本方向的核心论据，没有温控就做不出那条曲线 |

## 7 实现路线

三档递进，权重 **2 : 6 : 2**：

| 档位 | 工具链 | 定位 |
|---|---|---|
| A | 纯 PyTorch + 离线数据 | **只为建立基线**：复现多项式 DPD，确认评测方法可信 |
| **B** | **Vitis HLS + Brevitas + hls4ml** | **主力。**全流式数据流，编译期常量延迟 |
| C | 手写 RTL 前向通路 | 只对关键算子手写，其余仍走 HLS |

选 B 的理由与 YuanEdge 一致：hls4ml 支持低比特量化，全流式架构天然给出常量延迟，Vitis HLS 报告的 `latency` 可直接换算成纳秒——是能写进文档的硬指标。

**适合上 FPGA 的模型形态**：

1. 小型全连接网络（1–2 隐藏层，每层 16–64 节点），每样本 24–48 MAC
2. 带短时记忆的一维卷积（覆盖记忆效应，核长度 ≤ 8）
3. ❌ 大型注意力 ❌ 逐样本递归网络 ❌ 任何需要动态控制流的结构

## 8 路线图

| 里程碑 | 周期 | 交付物 | 验收标准 |
|---|---|---|---|
| **M0** 基线与测量 | 1–3 周 | PA 模型库、测量框架、多项式 DPD 基线 | ACLR / EVM / NMSE 三项测量可复现 |
| **M1** 真实器件上的神经网络预失真 | 4–10 周 | 单通路，数百 MHz 带宽，离线训练 + 在线推理 | 相对多项式基线改善 ≥ 3 dB，且能泛化到未见过的数据段 |
| **M2** 全流式 HLS 引擎 | 11–20 周 | 单通路 4 GSPS，恒定延迟前向通路 | 延迟 ≤ 300 ns 且抖动 0 采样；五级比特级一致通过 |
| **M3** 多通路并行 | 21–32 周 | 16 通路，每通路独立系数 | 聚合算力达标；各路 ACLR 改善一致 |
| **M4** 温度与器件漂移 | 33–44 周 | 温控实验 + 自适应系数更新 | −20℃~+60℃ 内 ACLR 保持 ±1 dB |
| **M5** 宽带宽与规模 | 45 周+ | 8 GHz 级瞬时带宽，256 通路 | 落入 6G 候选频谱模板 |

## 9 仓库结构

一个完整工程，从射频链路一路铺到测量与验收。每个目录都已建好并附有说明，代码将按里程碑逐步落入。

```
YuanLinear/
├─ rf/                  射频链路：耦合器、衰减、反馈支路、链路预算
├─ dpd/                 模型定义、训练、量化、数据集
├─ fpga/
│  ├─ hls/              全流式预失真引擎（hls4ml 产物 + 手写层）
│  ├─ rtl/              顶层、时间对齐、系数分发、多通路调度
│  ├─ constr/           时序约束与多周期路径
│  └─ bd/               Vivado block design + 一键 Tcl 重建
├─ sw/
│  ├─ pynq/             板端驱动、DMA、寄存器映射
│  └─ tools/            系数下发、温度跟踪、标定脚本
├─ bench/
│  ├─ numeric/          五级比特级一致比对，CI 强制执行
│  ├─ rf/               ACLR / EVM / NMSE 测量与报告生成
│  └─ report/           生成的指标卡
└─ docs/
   ├─ HARDWARE.md       硬件包清单（HWPKG-R / HWPKG-RO）
   └─ logo/             品牌标识
```

## 10 快速开始

⚠️ **当前没有任何可运行的代码。** 下面是目标工作流，会在 M1 之后逐步可用。

```bash
git clone https://github.com/YuanGrid/YuanLinear.git
cd YuanLinear
```

计划中的依赖：Python 3.10 · PyTorch · Brevitas · ONNX · hls4ml · Vitis HLS / Vivado 2023.2+ · PYNQ 3.x · scikit-rf · NumPy/SciPy

> 工具链版本将**锁定 2023.2** 并用 Docker 封装——Vitis/Vivado 的版本地狱是这类项目最常见的死法。

## 11 参与开发

YuanLinear 以开源方式推进，也希望以共建方式生长。项目处于早期，现在加入正是最好的时候：

- 在 [Issues](https://github.com/YuanGrid/YuanLinear/issues) 里挑战上面任何一条指标
- 有 RFSoC / hls4ml / 功放建模经验的话，直接认领 M1 的数据采集与基线
- 如果你在别的平台上做过确定性推理，把测量方法带过来

有意参与的单位或个人，欢迎通过邮件 hfli@yuangrid.com 或电话 / 微信 18362630238 与我们联系。

## 12 许可证

[Apache-2.0](LICENSE)。硬件设计文件将另以 CERN-OHL-S-2.0 发布。

## 参考

- [hls4ml](https://github.com/fastmachinelearning/hls4ml) — PyTorch/ONNX 到 FPGA 的全流式编译
- [Brevitas](https://github.com/Xilinx/brevitas) — 量化感知训练
- [YuanEdge](https://github.com/YuanGrid/YuanEdge) — 姊妹工程，同一方法论用于端侧确定性推理
- [AMD Versal RF Series](https://www.amd.com/en/products/adaptive-socs-and-fpgas/versal/rf-series.html) — 集成 18 GHz RF-ADC/DAC 的下一代平台
- 3GPP TS 38.141 / TS 38.104 — 基站射频指标与频谱模板（ACLR、EVM 的判定依据）
