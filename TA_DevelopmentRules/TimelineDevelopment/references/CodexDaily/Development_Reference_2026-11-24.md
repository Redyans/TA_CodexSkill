<!-- BEGIN automation:ta date:2026-11-24 layer:REFERENCE -->
# Timeline Clip 与 Overlay 槽位责任参考｜2026-11-24

> 类型：REFERENCE；适用范围：Timeline 材质 Clip 通过多个 Overlay Renderer 追加绘制 Mesh 子网格时，区分 Clip 总体选中范围和单个 Overlay 的绘制职责。既有规则见 [TimelineDevelopment](../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-ARC-02`、`TML-VAL-01`；项目状态见 [ProjectACGMain2 Profile](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-24.md)。

## 1. 适用场景

- Clip 配置多个材质 ID，但每个 Overlay Renderer 只对应一个 ID。
- 查看单个 Overlay 的材质数组时，其他槽显示隐藏材质，容易被误称为“Clip 未选中”。
- 需要解释原 Renderer 与 Overlay Renderer 的 Mesh/材质槽数量是否变化。

## 2. 前提与依赖

- 读取 Clip 的完整 ID 列表、Renderer 绑定、Mesh 子网格数量和 Overlay 创建规则。
- 确认每个 Overlay 的材质 ID 与目标 SubMesh 的对应关系、未负责槽位如何屏蔽，以及 Overlay 是否复用原 Mesh。
- 区分 Clip 级选择集合、单个 Overlay 的负责范围和原 Renderer 的材质数组；它们不是同一作用域。
- 下述行为来自单一 ProjectACGMain2 会话报告，迁移到其他实现前需要查看其实际代码和运行结果。

## 3. 实现或排查步骤

1. 先枚举 Clip 中所有材质 ID，再确认其是否覆盖目标 Renderer 的全部槽位。
2. 对每个 ID 单独说明 Overlay 的职责：Overlay 复用完整 Mesh 时，只绘制自己的槽位，其余槽位用不绘制/隐藏材质屏蔽。
3. 如果 Clip 包含 ID 0–5，则 Clip 总体覆盖六个槽；六个 Overlay 各负责一个槽，不应把单个 Overlay 未负责的五个槽描述成 Clip 漏选。
4. 分开核对 Overlay Renderer 数量、每个 Overlay 的材质数组、共享 Mesh 和原 Renderer 的材料数组。若实现不重建 Mesh，不要把追加 Overlay 误写为扩展原 Renderer 槽数或 Mesh 再生成。
5. 用用户能检查的对象名称或槽位编号说明谁拥有哪个绘制责任；发现先前表述把局部责任说成总体漏配时，应明确修正。

## 4. 风险与不适用边界

- Overlay 槽位隐藏状态只说明该 Overlay 的责任范围，不等于整个 Clip 不绘制该槽。
- 复用完整 Mesh、隐藏其他槽是当前实现选择，不适用于所有 Timeline 材质替换工具。
- 静态配置报告不能证明 Overlay 在运行时没有重复绘制、排序问题或生命周期残留。

## 5. 验证与回退

- 在目标 Unity 工程检查 Clip 全部 ID、Overlay 数量、每个 Overlay 的目标 ID、Mesh 实例和原 Renderer 材质数组。
- 用至少两个子网格运行 Timeline，检查每个 Clip ID 是否由预期 Overlay 绘制，并观察未负责槽、Seek/Stop/重播和 Overlay 清理。
- 若“已选择”和“由哪个 Renderer 绘制”的说法不一致，先修正文案并复核槽位映射，不要据此重建 Mesh 或修改 Clip 数据。

## 来源

- [01a20880-6fa1-7662-b01d-ff35784aa0ed](../../../../VA_Worlk_memory/sessions/01a20880-6fa1-7662-b01d-ff35784aa0ed.md)

<!-- END automation:ta date:2026-11-24 layer:REFERENCE -->
