<!-- BEGIN automation:ta date:2026-11-24 layer:PROFILE -->
# ProjectACGMain2 Timeline Overlay 槽位范围澄清｜2026-11-24

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用解释见 [Timeline REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-24.md)；规则入口见 [TimelineDevelopment](../../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-VAL-01`。以下只记录窗口内消息，不据此补写前一日对话内容。

## 1. Clip 选择集合与 Overlay 单槽职责

来源：[01a20880-6fa1-7662-b01d-ff35784aa0ed](../../../../../VA_Worlk_memory/sessions/01a20880-6fa1-7662-b01d-ff35784aa0ed.md)，北京时间 00:00:03–00:00:57。

- 用户指出 Clip 配置材质 ID `0–5` 时，六个槽应都属于已选范围。
- 会话澄清：一个 Overlay Renderer 负责绘制一个材质 ID；每个 Overlay 复用完整 Mesh，并用隐藏材质屏蔽其余槽。其他槽仍可能由 Clip 中对应 ID 的另一个 Overlay 绘制。
- 因此配置六个 ID 时报告创建 6 个 Overlay Renderer，共享原 Mesh；实现不重新生成 Mesh，原 Renderer 的 6 个材质槽保留原材质。先前将“单个 Overlay 不负责的槽”说成“Clip 未选中槽”是术语不准确。
- **验证边界**：该结论是会话对当前实现的说明；本次窗口消息没有 Unity 实际播放或目标场景图像验收。

## CORE 候选

- 无。Overlay 创建与材质槽映射依赖 ProjectACGMain2 当前 Timeline 实现；通用责任划分见参考文档。

<!-- END automation:ta date:2026-11-24 layer:PROFILE -->
