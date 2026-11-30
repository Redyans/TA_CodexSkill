<!-- BEGIN automation:ta date:2026-11-25 layer:PROFILE -->
# ProjectACGMain Shader 构建报告与 Pass 剔除记录｜2026-11-25

> 类型：PROFILE；项目标识：ProjectACGMain；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`。变体报告口径见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-25.md)；工程规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`、`VAL-03`。本日报只依据会话报告，没有重新读取 Jenkins 报告、Profile 或工程源码。

## 1. Jenkins #1624 变体报告

来源：[01a2121d-0661-7f33-a2e3-338d6a8d35ae](../../../../../VA_Worlk_memory/sessions/01a2121d-0661-7f33-a2e3-338d6a8d35ae.md)，北京时间 17:50–19:14。报告时间为 2026-11-25 16:47:51。

- **会话报告的统计**：追踪器覆盖 15 个 Shader，共 3,150 条保留记录；按 Shader/Pass/keyword 组合去重为 1,575 组。`Program: vp+fp` 被报告解释为一条同时承载顶点与片元阶段的记录，不应再乘二。该数据是所选 Shader 的预处理器报告，不是整包 Player 变体总量。
- **BaseLit**：15 条记录、9 组唯一组合；`ForwardLit`、`SceneViewColorBake`、`MotionVectors`、`ShadowCaster`、`DepthOnly`、`DepthNormals`、`Meta` 的拆分见源会话。`Meta` 为 0 组。
- **Effects/NBShader**：报告记录 267 条、按 Pass 去重 134 组。`ShadowCaster` 有 16 条记录、8 组唯一 keyword 组合；它们与主 SVC 中的 8 组匹配，因此本轮构建流程放行。这里能证明的是构建候选被保留，不能证明游戏运行时实际使用了这些材质或组合。
- **报告差异**：`Universal2D` 在构建报告中为 0 组，而剥离报告显示保留 48 条；会话没有闭环解释差异。完整的 BaseLit/NBShader 逐 Pass 列表保留在来源会话中，不能用总记录数替代唯一组合数。

## 2. 收集与白名单解释

- 会话报告的采集器通过 YooAsset `ShaderVariantCollector` 扫描 `DefaultPackage`、指定场景和补充材质根目录，收集结果追加到 `ShaderVariantsCollect.shadervariants`，不自动删除旧条目；它不是运行游戏时观察实际绘制的采样器。
- 对由该 SVC 治理的 Shader，剥离器按 `PassType + 完整关键字集合` 精确匹配。即使材质当前未使用，只要条目仍在白名单，构建就可能保留对应候选。若要移除目标组合，应清理相应 SVC 条目并避免收集流程再次追加。
- 用户随后要求强制剥除 `Effects/NBShader` 的 `ShadowCaster`；会话报告已在 `ShaderStrippingProfile.asset` 中添加 Shader/Pass 配置。该 Pass 会在 SVC 匹配前被清空，并使相关效果失去此 Pass 的阴影投射能力。

## 3. 验证与未解决项

- #1624 报告说明的是配置前的构建状态；添加强制 Pass 规则后没有新的 Player/AssetBundle 构建报告，无法确认新配置的 `After: 0`，也没有场景画面验收。
- `Universal2D` 两份报告的 0 与 48 条差异未解决。构建报告中记录的组合和运行时材质使用情况也未建立对应关系。
- 新规则可能使 NBShader 特效失去 ShadowCaster 投影。该行为和接收对象影响没有通过新构建或画面复验。

## CORE 候选

- 无。收集根、SVC、剥离顺序和具体 Shader/Pass 都是 ProjectACGMain 构建配置；新 Pass 配置尚无构建后证据。

<!-- END automation:ta date:2026-11-25 layer:PROFILE -->
