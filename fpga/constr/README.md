# constr — 时序约束

> 状态：规划中 · 目标里程碑 M2–M5 · 当前无代码

Vivado 约束文件（XDC）。

计划内容：
- `timing.xdc`：RF 采样时钟、DSP 时钟、AXI 时钟的主时钟与生成时钟定义
- `multicycle.xdc`：多周期路径（系数更新路径，非每采样）
- `false_paths.xdc`：跨域灰信号（必须配 CDC 同步器，不能只靠 false path 掩盖）
- `pins.xdc`：载板引脚分配

检查项：每次综合后必须确认 `report_timing_summary` 无 WNS/WHS 违例，`report_cdc` 无未约束跨域。

里程碑：M2 起持续维护。
