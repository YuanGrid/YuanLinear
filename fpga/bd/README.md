# bd — Vivado Block Design

> 状态：规划中 · 目标里程碑 M2 · 当前无代码

Vivado block design 与一键重建脚本。

计划内容：
- `system.tcl`：从零重建整个 block design（禁止 GUI 手工操作）
- PS 配置：RFSoC 的 RF 数据转换器 tile 配置、时钟规划、AXI 互联
- 地址映射表 `address_map.md`
- 导出的 `.xsa` 用于 PYNQ 镜像

为什么全脚本化：Vitis/Vivado 的版本地狱是这类项目最常见的死法，所有设计必须能从 Tcl 完全重建。

里程碑：M2。
