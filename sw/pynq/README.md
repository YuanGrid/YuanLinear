# pynq — 板端驱动

> 状态：规划中 · 目标里程碑 M2 · 当前无代码

PYNQ 板端驱动、DMA 控制、寄存器映射。

计划内容：
- `overlay/`：`.bit` + `.hwh`，以及加载后的 Python 接口
- `drivers/`：RF 数据转换器配置、DMA 缓冲管理、AXI-Stream 收发
- `regmap.py`：寄存器映射（从 `fpga/bd/address_map.md` 生成）
- `examples/`：最小可运行示例（单通路前向、系数下发）

注意：这一层只负责配置与观测，不参与实时前向通路。

里程碑：M2。
