<!-- BEGIN automation:ta date:2026-12-15 layer:REFERENCE -->
# 特效 Prefab 指标与安全修复参考｜2026-12-15

> 类型：REFERENCE；适用范围：Unity Editor 中的特效 Prefab 静态审计、指标解释与受控批量修复。数值阈值由目标项目配置；静态估算不能替代运行时 Profiler 或 Frame Debugger。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-15.md)、[ProjectACGMain 项目证据](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-15.md)。资产安全、批处理与验证沿用[Tool CORE](../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CLS-01`、`TOOL-ARC-01`、`TOOL-CMP-01`、`TOOL-OPS-02`、`TOOL-VAL-02`。

## 1. 适用场景

用于扫 Prefab 中粒子系统层数、配置容量、网格引用和可能的普通 Mesh 动态合批限制，并在用户明确要求时提供限字段修复。它不测播放时峰值粒子、不精确推断每个运行时 Shader Variant 的顶点输入，也不能仅凭统计总和判断 Draw Call。

## 2. 前提与依赖

冻结每项统计定义和归属：ParticleSystem 组件数、Prefab LOD 组、每层 `Max Particles` 配置、网格引用顶点总和、按 Mesh 资源去重后的顶点和、普通 `MeshRenderer` 网格属性估算。区分普通网格与粒子系统自有几何/合批机制、`SkinnedMeshRenderer` 以及项目实际动态合批设置。需要实测播放峰值时，可用 `ParticleSystem.Simulate()` 推进播放并逐帧读取 `particleCount`，跨系统求和后取最大值；这只是建议实现，`Max Particles` 是容量上限，不是当前存活数量。

## 3. 实现或排查步骤

1. 把报告字段直接写成用户能理解的口径。相同 Mesh 重复引用时分别显示引用累计与资源去重值；不要将网格顶点数乘以配置粒子容量并称为当前渲染顶点。
2. 动态合批检查按单个受支持的普通 `MeshRenderer` 评估。先查目标 Unity 版本、图形 API 和渲染管线的当前限制，并按 Shader 实际使用的顶点属性计算预算。若静态扫描只能读取 Mesh 声明通道，应将结果标为估算，不能冒称运行时 Shader Variant 的精确输入。粒子 Mesh 不因普通 MeshRenderer 规则自动告警；实际批次在 Frame Debugger 中核实。
3. 修复前保存扫描目标身份、GUID/hash、组件定位键与旧值；显示预览/确认，逐文件备份，并限定写入所选 ParticleSystem 的指定字段。嵌套 Prefab/Variant 按依赖关系设计顺序，保存后重新扫描并核对其他组件、Renderer、Mesh、层级和引用保持不变。
4. 报告成功、跳过、失败、备份位置和刷新后结果。扫描结果是只读，只有明确执行修复动作时才写入资源。

## 4. 风险与不适用边界

- 动态合批静态检查只有在目标项目启用对应路径时才有实际意义；URP 设置和平台会改变适用性。
- 顶点属性估算无法覆盖运行时材质变体、额外流、导入状态或平台差异。粒子系统的合批规则不同，Prefab 汇总顶点数不能判断批次。
- 对 `Max Particles` 统一限值可能改变视觉结果；项目阈值必须来自已批准的制作预算，不能把其他项目阈值当通用值。
- 批量保存 nested Prefab 和 Variant 时，保存顺序、依赖变化和仅改目标序列化字段的检查都可能影响其他资源。恢复原文件备份前须确认没有覆盖用户在扫描后做的外部编辑。

## 5. 验证与回退

构造边界样本：重复/唯一 Mesh、缺失网格、普通/粒子/蒙皮 Renderer、属性预算边界、未激活与嵌套/Variant Prefab；确认每个结果能定位到节点和资源。修复测试应比较项目设定的阈值前后、多系统混合、扫描后资源变化拒绝、保存重开与非目标字段差异。静态测试与真实 Unity 导入/画面分开报告。出错时仅恢复本批次备份并保留失败清单。

来源：[ProjectACGMain 工具会话](../../../../VA_Worlk_memory/sessions/01a279d5-b6f6-76c1-b8e5-ccc21cb18972.md)。该会话早期只读审计与阈值扫描有测试报告；扩展修复/网格检测的最后一轮截至会话结束仍未完成复验。
<!-- END automation:ta date:2026-12-15 -->
