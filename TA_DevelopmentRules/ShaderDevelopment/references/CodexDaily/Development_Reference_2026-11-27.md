<!-- BEGIN automation:ta date:2026-11-27 layer:REFERENCE -->
# Shader 变体裁剪与 PBR 调用链核对参考｜2026-11-27

> 类型：REFERENCE；适用范围：评估 Shader 关键字/功能裁剪的影响，或比较两个 Shader 是否共用实际光照流程。使用前必须按目标工程的材质、URP 配置、构建规则和源码重新验证。
> 既有边界见 [ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`、`DOC-03`、`VAL-03`，以及[变体白名单与剥离参考](../../references/shader-variant-allowlist-stripping.md)和[构建安全参考](../../references/shader-variant-stripping-and-build-safety.md)。本参考补充会话中反复出现的核对点，不增加与 CORE 并行的强制规则。

## 1. 适用场景

- 通过关键词名单移除某 Shader 家族的功能分支，需确认存量材质、URP 运行配置和构建变体是否仍会请求这些功能。
- 评估移除透明、Alpha 混合或 ShadowCaster 分支时，避免把接收阴影、投射阴影、AlphaTest 和透明混合误当作同一开关。
- 比较两个 Shader 的 PBR 光照是否同源，或判断改动一个 Shader 的项目光照 Include 是否会影响另一个 Shader。

## 2. 前提与依赖

- 同时收集 Shader 的 `#pragma`、条件分支、Pass、表面数据组装、光照入口、材质关键字/序列化参数、剥离配置、SVC 与 URP Renderer/Quality 配置。
- 核对材质消费者和运行时脚本是否会切换 Keyword、Blend、Render Queue、`ZWrite` 或 `_Surface`；材质数量本身不能证明功能是否仍被使用。
- 比较 PBR 时沿实际调用链从 Fragment 入口追到 BRDF、阴影、GI、环境反射和附加效果，不以 Shader 名称、共享 `SurfaceData` 或相同 BRDF 函数推断整套流程相同。

## 3. 实现或排查步骤

1. 先按职责列出候选关键字对应的 Pass 和代码路径：表面透明状态、AlphaTest 裁剪、预乘/乘法混合、主光阴影接收、附加光照/阴影、ShadowCaster 投射及 ShadowCaster 中的点光/聚光 bias 分支应分别核对。
2. 对每个候选关键字统计现有材质序列化使用情况，并检查对应属性组合。透明关键字、Alpha 模式关键字和 `_ALPHATEST_ON` 不是可互相替代的功能；透明还要结合 Blend、Queue、`ZWrite` 和 `_Surface` 判断。
3. 检查剥离规则的真实匹配语义和优先级。若规则“命中名单中任意一个关键字就移除整条变体”，需逐项判断组合；SVC 白名单不能自动抵消更早或更强的强制剥离。规则提到 Shader 未声明的关键字通常不会因而让构建报错，但也不能证明相应功能受保护。
4. 删除功能时同步检查 `#pragma`、HLSL 分支和全部相关 Pass；只移除用户明确放弃的语义。移除预乘/乘法分支不等于移除普通透明或 AlphaTest；移除 ShadowCaster Pass 则另行评估 AlphaTest 物体的投射阴影。
5. 比较光照时记录两边的调用入口和共享底层函数，再逐项比较 Specular AA、实时阴影、自定义阴影/AO、场景假光、环境反射、折射、MatCap 及进入 `emission` 的附加贡献。相同的基础 BRDF 只说明局部算法同源，不证明完整画面行为一致。
6. 验证按层推进：源码残留扫描 → 材质与运行时关键字清单 → 目标 Renderer 配置 → Unity 编译 → 代表材质画面对照 → 目标 Player/Bundle 变体报告。不要用 Editor 正常运行或 SVC 中存在条目代替构建结果。

## 4. 风险与不适用边界

- `_SURFACE_TYPE_TRANSPARENT`、`_ALPHAPREMULTIPLY_ON`、`_ALPHAMODULATE_ON` 和 `_ALPHATEST_ON` 具有不同作用；删掉一个关键字既不自动改变其他模式，也不保证 Blend 状态与 Shader 代码一致。
- `_CASTING_PUNCTUAL_LIGHT_SHADOW` 描述 ShadowCaster 对点光/聚光投射方向与 Bias 的分支，不等同于接收主光或附加光阴影。若整个 ShadowCaster Pass 已剥除，该分支不会挽回投射能力。
- 已移除的 Shader 分支可能仍被材质序列化；即使构建成功，材质外观也可能变化。强制剥除与某些质量档仍启用的 URP 功能冲突时，Editor 预览不能代表 Player。
- 仅凭共同调用 URP 的 `InitializeBRDFData` / `LightingPhysicallyBased`，不能推出共享完整光照、阴影、GI 或环境反射行为。
- 静态调用链核对不能证明颜色、曝光、透明合成和目标设备性能相同；视觉结论需用同输入、同场景、同 Renderer 的实际对照支持。

## 5. 验证与回退

- 变体改动后分别验证存量材质、实际运行配置、关键词切换者和目标构建的变体/资源依赖；将源码命中数、材质命中数和构建包含数分开记录。
- 比较 Shader 时保存调用链与代表材质画面对照；如果只完成源码追踪，应将结论标为静态分析，不能记为视觉验收。
- 回退时只恢复本次明确移除的 `#pragma`、HLSL 分支或剥离名单条目，并复核材质序列化状态；不要顺手恢复不相关 ShadowCaster、AlphaTest 或项目自定义阴影逻辑。

## 来源

- [01a21cf6-1d53-7e43-abcd-1346048ab44f](../../../../VA_Worlk_memory/sessions/01a21cf6-1d53-7e43-abcd-1346048ab44f.md)
- [01a21d4c-29cd-77d0-970a-abff59f31e09](../../../../VA_Worlk_memory/sessions/01a21d4c-29cd-77d0-970a-abff59f31e09.md)

<!-- END automation:ta date:2026-11-27 layer:REFERENCE -->
