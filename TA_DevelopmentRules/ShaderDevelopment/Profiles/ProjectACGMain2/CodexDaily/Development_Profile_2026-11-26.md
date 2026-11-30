<!-- BEGIN automation:ta date:2026-11-26 layer:PROFILE -->
# ProjectACGMain2 Shader 阴影、剥除名单与资源记录｜2026-11-26

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。可迁移排查见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-26.md)；既有变体边界见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`、`VAL-01`、`VAL-02`、`VAL-03` 及[变体白名单与剥离参考](../../../references/shader-variant-allowlist-stripping.md)。以下只记录窗口内会话报告；本日报未读取项目源码或构建产物。

## 1. Chara_V2 阴影接收与投射裁剪

来源：[01a216f0-1cdc-76b3-bfe5-d48d95a2949a](../../../../../VA_Worlk_memory/sessions/01a216f0-1cdc-76b3-bfe5-d48d95a2949a.md)，北京时间 16:19–16:55。

- **目标**：从 `Assets/Shader/Character/Chara_V2` 移除 Unity 主光 ShadowMap 接收及点光 ShadowCaster 投射变体/实现，同时不影响其他已有光照与阴影。
- **会话中的范围分析**：该目录里 Unity 主光 ShadowMap 接收与角色自定义 PerObject、Capsule、平面阴影是不同路径。会话报告移除了主光阴影采样、主光/软阴影相关变体，以及 ShadowCaster 中 `_CASTING_PUNCTUAL_LIGHT_SHADOW` 投射分支。
- **保留项**：普通附加点光照明仍计算距离、颜色、漫反射/高光，只取消其 Unity 阴影衰减；方向光 ShadowCaster 与角色自定义 PerObject、Capsule、平面阴影保留。
- **会话报告的静态证据**：目标目录中未发现活跃的主光 ShadowMap 变体/坐标采样、软阴影变体或 `_CASTING_PUNCTUAL_LIGHT_SHADOW` 声明；`git diff --check` 通过。
- **未验证/回退**：当时 Unity 编辑器有多个进程，未触发项目重载或 Shader 编译，也未验场景画面。需在独立且正确的 Editor 上导入编译，并分别验主光、点光、方向光投射及自定义阴影；失败时仅恢复本次涉及的 Shader/HLSL 改动。

## 2. 水晶厚度染色遮罩

来源：[01a2136e-279b-7170-937c-a903577d1199](../../../../../VA_Worlk_memory/sessions/01a2136e-279b-7170-937c-a903577d1199.md)，北京时间 00:00–00:02；窗口只包含跨午夜会话的后续实现说明。

- **会话报告的实现**：`Monst_V2.shader` 新增 `_CrystalThicknessMap`；R 通道控制厚度染色强度，采样使用贴图自己的 Tiling/Offset，默认白图保持旧材质效果。采样位于 `CrystalFeature.hlsl`，绑定位于 `CrystalBindings.hlsl`；共享绑定还在相关 Shadow Pass 中声明，实际采样只在主表面且染色功能启用时发生。
- **验证边界**：`git diff --check` 报告通过；现有 ShaderCompiler 日志早于本次修改，因此没有 Unity 实际编译或场景效果证据。窗口内没有足够信息确认目标材质、具体根因或后续修正。

## 3. Shader 全量剥除名单与打包分析

来源：[01a217a3-23e9-76d2-b028-a9dc16313cd5](../../../../../VA_Worlk_memory/sessions/01a217a3-23e9-76d2-b028-a9dc16313cd5.md) 与 [01a2177e-61d8-7523-bcfb-dcd9d9499d50](../../../../../VA_Worlk_memory/sessions/01a2177e-61d8-7523-bcfb-dcd9d9499d50.md)，北京时间 18:54–20:48。

- **用户目标修正**：原请求先被理解为把截图 Shader 放入 `ShaderVariantsCollect.shadervariants`；用户随后明确改为配置到 `ShaderStrippingProfile.asset` 的“全量剔除 Shader 名称”列表。最终会话报告只扩展该 Profile，保留原 6 项并追加 34 个可识别名称，名单共 40 项；无法确定资源身份的 `<No Name>` 未添加，SVC 文件未修改。
- **原有全量剥除项**：会话列出 `Universal Render Pipeline/Lit`（SVC 中 39 个变体）、`Hidden/TerrainEngine/Details/UniversalPipeline/Vertexlit`（3 个）、`.../WavingDoublePass`（2 个）和 `.../BillboardWavingDoublePass`（2 个）；另有 `Shader Graphs/PhysicalMaterial3DsMax` 与正文省略前缀的 `...Transparent`，当时 SVC 无对应记录。原六项均不属于 Profile 的 8 个 SVC 治理 Shader 名称。
- **会话中的静态构建分析**：自定义剥离器按精确 Shader 名匹配；SVC 仅对 Profile 中的 8 个治理名称作为白名单范围。会话称全量剥除规则会清空目标 Shader 的全部编译变体，因此仅将 Shader 写入 SVC 不足以抵消该规则。截图 34 个可识别名称与原 6 个全量剥除项无精确重名；最初的 SVC 比对称 34 个具名 Shader 已存在于该集合，但经用户澄清后最终操作是扩充全量剥除名单，不是改写 SVC。
- **资源包含边界**：SVC 中有条目不能证明 Shader 资源进入具体 Player/Bundle；材质与资源依赖是否被本次构建包含、YooAsset/场景的实际引用以及构建剥离结果仍需分开核对。会话建议以目标构建的变体报告、资源依赖清单和 `unityshaders` Bundle 复核，但没有运行该构建。
- **另一个 `<No Name>` 查询**：Memory Profiler 截图中的 28.1 MB Shader 最可能对应 `Assets/AssetRaw/Materials/UnityMaterialsASE/Materials/M_ASE_Road.shader`，会话指出源码声明 `Shader ""` 且 `BattleEffects.shadervariants` 收录它。截图没有显示资源路径，故直接身份仍属项目资源交叉比对后的最可能归因；28.1 MB 是运行时 Shader 对象内存，不是 `.shader` 文件大小。它与前述剥除名单截图里未解析的 `<No Name>` 没有证据证明是同一资源。
- **未验证项**：34 个名称的完整清单没有保存在窗口文本中，实际 Player 剥除结果、Shader 依赖是否进入指定包、`M_ASE_Road` 在运行时 Profiler 中的直接对象身份均未由构建或截图路径独立确认。Profile 名称和 8 个白名单属于会话时点状态，不应当作当前配置保证。

## CORE 候选

- 无。上述名单、Shader 家族、路径、Profile 数量和构建状态均依赖 ProjectACGMain2；跨工程解释应使用已存在的 Shader 变体参考并重新核对目标工程。

<!-- END automation:ta date:2026-11-26 layer:PROFILE -->
