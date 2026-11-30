<!-- BEGIN automation:ta date:2026-11-27 layer:PROFILE -->
# ProjectACGMain2 BaseLit 变体与 PBR 核对记录｜2026-11-27

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。可迁移核对方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-27.md)；既有变体边界见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`、`VAL-03` 及[变体白名单与剥离参考](../../../references/shader-variant-allowlist-stripping.md)。以下项目状态来自当天会话；本次日报未重新读取工程源码、材质或构建产物。

## 1. BaseLit 变体剥除与功能删除

来源：[01a21cf6-1d53-7e43-abcd-1346048ab44f](../../../../../VA_Worlk_memory/sessions/01a21cf6-1d53-7e43-abcd-1346048ab44f.md)，北京时间 20:23–21:42。

- 会话报告现有全量剥除关键词名单包含 15 项：`_MAIN_LIGHT_SHADOWS`、`_MAIN_LIGHT_SHADOWS_CASCADE`、`_MAIN_LIGHT_SHADOWS_SCREEN`、`_ADDITIONAL_LIGHTS_VERTEX`、`_ADDITIONAL_LIGHTS`、`_ADDITIONAL_LIGHT_SHADOWS`、`_SHADOWS_SOFT`、`_SHADOWS_SOFT_LOW`、`_SHADOWS_SOFT_MEDIUM`、`_SHADOWS_SOFT_HIGH`、`_LIGHT_COOKIES`、`_LIGHT_LAYERS`、`_FORWARD_PLUS`、`LOD_FADE_CROSSFADE`、`_SCREEN_SPACE_OCCLUSION`。会话核对称 BaseLit 声明了这些候选中的相关关键词；当前中高质量档仍有主光阴影、逐像素附加灯和部分软阴影配置，因而“强制删除”可能与运行时请求冲突。
- 会话分析的剥除语义是：命中名单内任一关键词即删除整条变体，优先于 SVC 白名单/回退路径。没有相应 Shader 变体的关键词通常不会导致构建报错，但对该 Shader 也不起保护作用。
- 会话报告在 `Assets` 下扫描到 537 个 `Valkyria/Scene/BaseLit` 材质：48 个带 `_SURFACE_TYPE_TRANSPARENT`，5 个带 `_ALPHAPREMULTIPLY_ON`，未发现 `_ALPHAMODULATE_ON`。5 个预乘透明材质位于 `Assets/AssetRaw/Scene/Map_ACG_AIchat_Hall/`，文件名为 `New Material2.mat`、`mat_AIchat_Light01.mat`、`mat_AIchat_Light02.mat`、`mat_AIchat_Light03.mat`、`mat_AIchat_Light04.mat`。这是会话扫描结果，不是本次重新扫描。
- 用户随后要求从 BaseLit Shader 删除 `_ALPHAPREMULTIPLY_ON`、`_ALPHAMODULATE_ON` 两个变体与功能。会话报告只修改：
  - `Assets/Shader/Scene/New/PackedMaskPBR/BattleSceneBaseLit.shader`：移除 `ForwardLit` / `SceneViewColorBake` 对应变体声明。
  - `Assets/Shader/Scene/New/PackedMaskPBR/Common/PackedMaskPBRSurface.hlsl`：移除 AlphaModulate 底色处理。
  - `Assets/Shader/Scene/New/PackedMaskPBR/Common/PackedMaskPBRLighting.hlsl`：屏蔽 URP BRDF 预乘 Alpha 分支。
- `_SURFACE_TYPE_TRANSPARENT` 与 `_ALPHATEST_ON` 保留。会话确认 `_ALPHATEST_ON` 仍用于现有 ForwardLit、ShadowCaster、DepthOnly、DepthNormals、Meta 裁剪；但项目配置已整体剥除 BaseLit 的 ShadowCaster Pass，因此 AlphaTest 物体不会由 BaseLit 投射阴影。移除 `_CASTING_PUNCTUAL_LIGHT_SHADOW` 与 AlphaTest 是不同语义，也不会恢复被剥除的 Pass。
- **风险与未验证项**：5 个材质仍序列化旧预乘关键字和 `Blend One` 参数，Shader 已不提供对应功能，画面变化需由需求方接受并在场景验证。静态检查与 `git diff --check` 报告通过；Unity Shader 导入编译、材质画面和 Player/Bundle 构建未验证。剥除配置对存量材质和目标质量档的影响仍未闭环。

## 2. BaseLitGlass 与 BattleSceneBaseLit 的 PBR 调用链

来源：[01a21d4c-29cd-77d0-970a-abff59f31e09](../../../../../VA_Worlk_memory/sessions/01a21d4c-29cd-77d0-970a-abff59f31e09.md)，北京时间 21:58–22:19。

- 会话报告 `BaseLitGlass.shader` 直接调用 URP `UniversalFragmentPBR(inputData, surface)`；`BattleSceneBaseLit` 则经 `ShadePBRWithPosition → ShadePBRInternal` 的项目封装路径。
- 两边的底层 BRDF 都使用 URP `InitializeBRDFData` 和 `LightingPhysicallyBased`，因此金属度/粗糙度对应的基础 BRDF 算法同源；完整光照流程并不相同。
- `BattleSceneBaseLit` 另接入 Specular AA、实时/项目自定义阴影与 AO、场景假光，以及项目环境反射组合；玻璃 Shader 另有 Cubemap、Fresnel、背景折射和可选 MatCap 等效果，并把玻璃附加项写入 `surface.emission`。不得把玻璃最终亮度全归因于 PBR。
- **验证边界**：以上为对当前 Main2 源码调用链的会话报告。未修改 Shader，也未做 Unity 画面对照；没有证据证明相同材质参数下两者视觉等价。

## 3. URP CopyDepth 与已销毁 Mesh 异常候选

来源：[01a21bbe-d5d6-7382-9cf7-9d2f35c77b29](../../../../../VA_Worlk_memory/sessions/01a21bbe-d5d6-7382-9cf7-9d2f35c77b29.md)，北京时间 14:43–14:45。

- 截图中的 `NullReferenceException` 堆栈指向 URP `CopyDepthPass.ExecutePass`，访问目标为 `destination.rt.graphicsFormat`；会话据此判断 Copy Depth 收到的 RTHandle 目标无有效 RenderTexture。
- 相机/Renderer 组合的深度目标未创建或已释放、相机栈和 Renderer Feature 时序均是待核对方向；若报错紧随启用 `URP-Lobby-HighFidelity-Renderer` 出现，禁用其中 `CustomSkyRendererFeature` 可作为 A/B 排查，不是已确认修复。
- 截图中另有 `MissingReferenceException: Mesh has been destroyed`，其展开堆栈没有提供，暂不能定位对象/脚本，也没有证据证明它与 CopyDepth 异常同源。
- **未验证项**：没有记录报错场景、相机、Renderer 组合，也没有完整 Mesh 异常堆栈或复现；尚无可确认根因。后续需补充完整堆栈并在对应相机/Renderer 下对照，不能据单张截图归因到 CustomSkyRendererFeature。

## CORE 候选

- 无。剥除名单、BaseLit 材质、Main2 Shader 路径、当前 URP 配置和异常截图均依赖项目与时点；跨项目仅引用 Shader REFERENCE 并重新验证。

<!-- END automation:ta date:2026-11-27 layer:PROFILE -->
