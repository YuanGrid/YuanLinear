# hls — 全流式预失真引擎

> 状态：规划中 · 目标里程碑 M2–M3 · 当前无代码

Vitis HLS 加速器 IP 与 hls4ml 生成的产物。

计划内容：
- `hls4ml/` 导出目录（`io_stream` + `dataflow` 配置）
- 手写层：定点重缩放、饱和保护、延迟对齐
- 多通路系数分发与切换逻辑
- 每份 IP 附带的 `latency` / `II` / 资源占用报告

四条硬性约束（详见 README 第 3.3 节）：
1. 权重与中间激活全部驻留片上（BRAM/URAM），零 DDR 往返
2. 全流式 AXI-Stream + `#pragma HLS DATAFLOW`
3. 网络结构固定，不做动态剪枝、不做早停
4. 实时域不经过操作系统

里程碑：M2 出单通路 4 GSPS 引擎，M3 出 16 通路并行。

> 工具链锁定 Vitis HLS 2023.2。
