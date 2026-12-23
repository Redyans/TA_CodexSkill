<!-- BEGIN automation:ta date:2026-12-12 layer:PROFILE -->
# ProjectACGMain 怪物粉色排查与变体补充｜2026-12-12

> 类型：PROFILE；工程：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。当天只报告排查与 SVC 修改；没有 iOS 根因闭环或设备验收。本轮仅阅读指定会话 Markdown，没有打开工程、日志附件、截图或构建报告原件。

导航：[当日总览](../../../../Codex_Development_Digest_2026-12-12.md)、[Shader 技术参考](../../../references/CodexDaily/Development_Reference_2026-12-12.md)。既有规范引用 [Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-01`、`CTL-02`、`ORG-02`、`VAL-02`、`VAL-03`，不新增强制规则。

## 1. 来源与证据边界

| 来源会话 ID | 当日消息 | 内容 |
| --- | --- | --- |
| [01a26905-3a9e-7a32-bed8-922a77092fe7](../../../../../VA_Worlk_memory/sessions/01a26905-3a9e-7a32-bed8-922a77092fe7.md) | 2–27；1 为环境注入 | iPhone 怪物粉色、流光开关与模式关键字、构建报告不匹配 |
| [01a26a3f-4c89-79f2-9acf-712d95a29618](../../../../../VA_Worlk_memory/sessions/01a26a3f-4c89-79f2-9acf-712d95a29618.md) | 2–10；1 为环境注入 | 上传日志精确组合补入 BattleEffects，随后移除本次 ShadowCaster |

直接可见证据是用户文本、关键字组合表、数量报告和最终范围修正。源码、磁盘资产、截图色值及构建分析均为会话中的 Codex 报告，不是本轮直接复验。会话没有可信标题字段，按 ID 标识。

## 2. iPhone 枪爬虫粉色：证据不足，尚未定因

- **项目事实/现象**：用户报告怪物变紫。会话称截图中可采到 `#FF00FF`，由血条“突变精英-枪爬虫”定位 `2013003`；高低模共用 `Assets/AssetRaw/character/monster/2013003/mat/mat_monster_2013003_body_QHigh.mat`，Shader 为 `Valkyria/Chara/Monster_V2`。
- **根因**：尚未确认。缺少可用 Metal 着色程序只是优先排查假设，不能直接写成 `_FLOW_VIEW` 漏收或剥离已证实。
- **项目约束或排查路径**：该材质关键字为 `_CRYSTAL_ON + _RIM_ON + _FLOW_VIEW`。当时 `BattleEffects.shadervariants` 的 Monster 条目未含 `_FLOW_VIEW`；`ShaderVariantsCollect.shadervariants` 有 `_FLOW_VIEW + _RIM_ON`，但缺少同时带 `_CRYSTAL_ON` 的组合。会话同时报告 `ShaderStrippingProfile.asset` 没有对该 Shader 启用精确白名单剥离，因此集合缺项不能推出包内缺项。
- **验证证据**：`20261211_164351_107_iPhone.log` 中 51 条 `UnityFramework` 消息正文均为 `<private>`，无法读到实际 Shader 错误。附件 `ShaderVariantReports (2).zip` 被识别为 Android 构建 #31；实际构建/剥离明细仅覆盖 `FinalPost`、`UberPost`，Monster 只在追踪名单，缺少 `UniversalForward` 明细。这份报告不能解释 iPhone 问题。
- **未验证项/后续入口**：取得手机实际加载的同版 iOS AssetBundle 构建报告，在 `ShaderVariantBuild.txt` 查 `Monster_V2` 的 `[ShaderVariantFinal]`，再与 `ShaderVariantStripping.txt` 对照 Metal 编译结果和完整组合。未提供同版 iOS 报告、重建包或设备抓帧；没有修复完成或回退执行记录。

## 3. 流光开关、模式与变体选择是两套控制

### 3.1 当前实现与解释

- **项目事实/现象**：`Assets/Shader/Character/Chara_V2/Monst_V2/Monst_V2.shader` 使用 `[KeywordEnum(View, UV0, UV1, Screen, World, Polar)]`。`_Flow = 0` 对应 View，材质保存 `_FLOW_VIEW`；这组 `shader_feature_local` 原列表没有 Off。
- **根因**：关键字先选择编译变体，选中的程序再执行 `if (_FlowEffectToggle > 0.5)`。枪爬虫 `_FlowEffectToggle = 0`，会跳过流光计算，但普通浮点开关不负责清除 `_FLOW_VIEW`。View 模式在流光开启时按相机视角计算流光采样坐标。
- **项目约束**：收集器 `Assets/TEngine/Editor/ShaderStripping/ShaderVariantUsageCollector.cs` 读取 `mat.enabledKeywords`；功能浮点值为 0 并不使该关键字自动从收集输入消失。只关闭开关不能减少这组编译模式。
- **验证证据**：会话对 `New Material.mat` 的磁盘检查报告 `m_ValidKeywords` 里有 `_FLOW_VIEW`，且 `_FlowEffectToggle = 1`；枪爬虫材质为 0。它证明当时保存状态，不能证明新材质刚创建且从未操作 Inspector 时的关键字写入时机。当天后续回答明确收回了此前对该时机的过度确定表述。
- **未验证项**：没有重新创建材质、导入/重载或逐种 Inspector 路径测试，不能把当前磁盘状态外推为所有新建材质的初始状态。

### 3.2 两个备选方案，均未实施

| 方案 | 实现方向 | 代价与边界 |
| --- | --- | --- |
| 普通参数选择 UV 模式 | 保留功能开关，将 `_Flow` 作为普通材质数值；先判断启用，再按模式选 UV；移除 `_FLOW_*` pragma 维度 | 仍能记住模式，开启时增加模式判断。只是变体管理建议，没有性能实测或 iPhone 修复证据 |
| 保留关键字并补无关键字状态 | 使用下方声明，并在 Inspector 关闭功能时清除全部 `_FLOW_*`、开启时恢复所选模式 | 候选状态从 6 变 7；只改 pragma 不会清除当前材质关键字，不是自动减变体方案 |

```hlsl
// 会话中讨论的候选声明；没有实施或编译验证。
#pragma shader_feature_local _ _FLOW_VIEW _FLOW_UV0 _FLOW_UV1 _FLOW_SCREEN _FLOW_WORLD _FLOW_POLAR
```

已有 [KeywordEnum 参考](../../../references/keyword-enum-feature-switch-and-gui-sync.md) 中“不额外加 `_`”的场景是选项 0 已经承担默认/关闭档；这里的 View 是一种 UV 模式，另有独立功能开关，不能忽略这个前提套用结论。Inspector 初始化时机仍需目标工程验证；本日报不修订旧参考，也不把候选写入 CORE。若后续实施，需一起核对存量材质、关键字同步、各 Pass 与动态加载，再提供版本控制回退；当天没有具体迁移或回退实测。

## 4. BattleEffects：20 条日志去重为 17 组，最终保留本轮 14 组

- **项目事实/现象**：上传日志 `Uploaded shader variant to the GPU drive311111111.txt` 共 20 条，按 `Shader GUID + PassType + 完整关键字集合`、忽略关键字顺序后为 17 组；修改前均未精确命中 Main 的 `Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants`。
- **缺口范围**：`BattleScene_Grass` 和 `Universal Render Pipeline/Terrain/Lit` 当时整个 Shader 未收录，另四个 Shader 已收录但缺下表组合。缺少组合的形成原因没有进一步确认。
- **项目修正**：先补全部 17 组，737→754；用户随后要求去掉 ShadowCaster，实际移除的是本次新增的 3 组，保留原有全部 737 组，最终净增 14 组。按会话数字算术合计为 751，不是本轮读取 SVC 得到的新统计。

以下保留完整关键字，以便后续准确复查；“保留”仅指会话报告的最终 SVC 状态。

| 原日志行 | Shader / Pass | 完整关键字集合 | 最终状态 |
| --- | --- | --- | --- |
| 1–2 | `BattleScene_Grass / ShadowCaster` | `INSTANCING_ON` | 本轮新增后移除 |
| 3–4 | `BattleScene_Grass / ShadowCaster` | 无关键字 | 本轮新增后移除 |
| 5–6 | `Universal Render Pipeline/Terrain/Lit / ShadowCaster` | 无关键字 | 本轮新增后移除 |
| 7 | `TerrainMeshBlend4 / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _ENABLE_ARRAY_NORMALS` | 保留 |
| 8 | `TerrainMeshBlend4 / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _ENABLE_ARRAY_NORMALS _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV` | 保留 |
| 9 | `3DScene_StoneV2_Lite / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK` | 保留 |
| 10 | `3DScene_StoneV2_Lite / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION` | 保留 |
| 11 | `Billboard / ForwardUnlit` | `FOG_LINEAR _ALPHATEST_ON _GRADIENTMODE_VERTICAL` | 保留 |
| 12 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK` | 保留 |
| 13 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION` | 保留 |
| 14 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK` | 保留 |
| 15 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION` | 保留 |
| 16 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR INSTANCING_ON LIGHTMAP_ON LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK` | 保留 |
| 17 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR INSTANCING_ON LIGHTMAP_ON LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION` | 保留 |
| 18 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR INSTANCING_ON LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK` | 保留 |
| 19 | `BattleScene_Grass / ForwardLit` | `EVALUATE_SH_VERTEX FOG_LINEAR INSTANCING_ON LIGHTMAP_SHADOW_MIXING SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION` | 保留 |
| 20 | `Monster_V2 / <Unnamed Pass 0>（UniversalForward）` | `_ALPHATEST_ON _FLOW_VIEW _RIM_ON` | 保留 |

- **验证证据**：首次添加后会话报告原日志 20 条全部命中、17 组各出现一次；最终撤回后报告原有 737 条全部保留、Grass 剩 8 个 ForwardLit。不能继续把“20 条全部命中”当作最终目标，因为三组已明确撤回。
- **未验证项/回退**：没有打包后保留报告、SVC 预热或设备验证；会话未给 PassType 数值和各 Shader GUID，本表不补造。需要回退时按本轮增量键定位，而不是整体覆盖已有集合；未实际回退剩余 14 组。
- **避免误合并**：此处 Monster 新增的是 `_ALPHATEST_ON _FLOW_VIEW _RIM_ON`，不是 iPhone 枪爬虫所需核查的 `_CRYSTAL_ON _FLOW_VIEW _RIM_ON`。当天 SVC 修改不能作为粉色问题修复证据。

## 5. 规则候选与下一步

“关闭功能仍保留模式关键字”“Android 报告不能证明 iOS Metal 保留”“按本轮新增键撤回指定 Pass”均作为本项目证据案例，沿用 `CTL-02`、`VAL-03` 和既有 [构建安全参考](../../../references/shader-variant-stripping-and-build-safety.md)。候选提升前尚缺同版构建、存量材质迁移和设备行为证据，不修改 CORE。
<!-- END automation:ta date:2026-12-12 -->
