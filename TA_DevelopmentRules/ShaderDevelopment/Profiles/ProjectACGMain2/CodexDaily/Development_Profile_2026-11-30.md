<!-- BEGIN automation:ta date:2026-11-30 layer:PROFILE -->
# ProjectACGMain2 后处理、变体与 UI 合成记录｜2026-11-30

> 类型：PROFILE；项目目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。以下事实仅来自当天 sessions 消息；本次未读取工程代码、日志、图片、压缩包或测试产物，未运行 Unity。所谓“通过/复现/检查到”均指会话报告；用户反馈与未实施方案单独标明。可迁移方法见 [Shader方法参考](../../../references/CodexDaily/Development_Reference_2026-11-30.md)；规则引用 [Shader模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-03`、`ARC-04`、`ORG-03`、`CTL-01`、`CTL-02`、`VAL-01`～`VAL-03`。

## 1. Bloom 恢复、阶段编译错误与来源权重

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 58～97（10:41～15:40）；恢复工作区操作见 [Main2工具记录](../../../../ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)。

**项目事实/现象**：主工程处于 `master`，恢复工作树为 `C:/Users/admin/.codex/worktrees/bloom-source-weights-recovery/ProjectACG/Client`；会话早先称另一分支，随后已纠正。用户反馈 Game、Scene 中全部 Bloom 参数均不生效，不能仅用 Effect Layer Mask 未勾 Override 或 Scene View 开关解释。

**根因**：会话从实际运行主工程日志定位 `Bloom.shader(189)` 的 `SamplePrefilterInput` 未声明。辅助函数只在 Fragment 定义，`HLSLINCLUDE` 中调用它的 Prefilter 入口没有同等阶段保护，Vertex 编译仍解析调用。另有主工程与恢复树版本不同，修改恢复树不一定影响当前 Unity。

**项目约束或修正**：

- 核心文件位于 `Packages/com.unity.render-pipelines.universal@14.0.12/`：`Runtime/Overrides/Bloom.cs`、`Runtime/Passes/PostProcessPass.BloomSources.cs`、`Shaders/PostProcessing/Bloom.shader` 及 Inspector。恢复 Scene/Character/Effect 权重、Effect 未显式覆盖时跟随 Scene、透明特效 HDR 贡献捕获、相机深度保护及 NB 全屏 Pass `ZWrite Off`；五种 Bloom 算法共用原金字塔。
- 给 Unity、Standalone、BloomToon、Beautify 四个 Prefilter 入口补一致的 Fragment 条件保护。场景与 Volume Profile 没有随修复改写。
- BloomToon 的解释公式仅为近似：`max(min(亮度, Clamp) - Threshold, 0) × Scaler × 来源权重`，再经金字塔与 Intensity 合成。低于阈值的像素不会仅因权重增大就发光；显式 Effect Weight=0 与取消 Override 是不同语义。
- 1080p 单采样 HDR 特效纹理会话估计约 15.8 MiB，另约 4 MiB 遮罩及一次特效几何重绘；不是设备帧耗实测。不支持可混合 RGBA16F 时退回覆盖率方案，仍可能串扰。

**验证证据**：12:24 报告 URP Runtime、Editor、Editor.Tests 编译与 diff 检查通过，但 GPU 受编译器内存不足影响尚未重跑；14:54 报告重新导入后未再见该编译错误。17:07 的后续调色任务报告 Bloom 22 项回归通过，含特效提取与 NB 接入；这些是逐阶段不同证据，不能把前期失败抹去或将历史测试套用当前文件。

**未验证项/回退**：生产 Game/Scene、透明效果 fallback、全部移动 API 和 GPU 毫秒仍无最终验收。恢复源文件时与其依赖、测试一并核对，避免回退用户场景/配置。包内修改只记录此次 Main2 授权事实，不将其改成通用允许修改 URP 的规则。

## 2. 七组角色/场景独立调色与统一曝光

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 100～130（15:53～17:44）。

**项目事实/现象**：原来的四项调色共用一张 LUT，旧独立角色曝光不能实现各自调色。用户要求独立参数，并将曝光统一到 Color Adjustments；随后追加三组 LUT 参数。

**根因**：共享 LUT 与曝光字段的消费阶段不同；只拆 LUT 不会自动拆 Post Exposure，旧偏移再次累加会导致双重曝光。

**项目约束或修正**：

| 组件 | 当天报告的角色能力 | 继承/兼容 |
| --- | --- | --- |
| Color Adjustments | Post Exposure、Contrast、Color Filter、Hue Shift、Saturation；总开关 `Separate Character Color Grading` 与角色 Layer Mask | 未勾 Character Override 跟随场景；显式中性值可独立 |
| White Balance | Temperature、Tint | 沿用 Volume 混合 |
| Shadows Midtones Highlights | 三段色轮及范围 | 场景/角色分开 |
| Channel Mixer | 独立通道混合参数 | 各自进入 LUT |
| Lift/Gamma/Gain | 三色轮 | 按权重渐变 |
| Split Toning | Shadows、Highlights、Balance | 按权重渐变 |
| Color Curves | `Scene / Shared`、`Character` 页签，各八条曲线，独立 Override/编辑/重置 | 沿用 Unity 原生整条曲线切换，不做曲线形状连续插值 |

渲染继续共用 Tonemapping 曲线，最多两张 LUT、一个调色分类 Mask；只改曝光时复用原 LUT。两张 LUT 使用独立材质，避免命令延迟执行时角色参数污染场景。总开关开启后旧 Tonemapping 曝光偏移不再重复累加；旧 Profile 有可撤销转换入口，旧字段保留兼容。Timeline 与 Painter 导出适配见 [Main2 Timeline记录](../../../../TimelineDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md) 和 [Main2工具记录](../../../../ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)。

**验证证据**：17:17 报告前四项 36 项专项测试通过；17:44 报告扩展后的 47 项专项测试分批通过，涉及实际相机 HDR/LDR、曲线刷新、Bloom 回归、Timeline/Painter。36、47 与 Bloom 22 存在阶段/套件重合，不能相加为总通过数。测试曾出现曲线默认值、浮点精确比较与反射调用问题，后续报告修正复验。还报告修正了角色遮罩变体依赖 Tonemapping 的剥离隐患。

**未验证项/回退**：生产透明边缘、移动设备性能仍待验。实验 RenderGraph 没有常规调色链，不能宣称本次覆盖；2D 路径完整接入证据缺失。仓库总检查另有配置仓入口、文档断链、本地化和移动权限白名单问题；专项成功不代表全仓检查通过。关闭独立调色回原共享设置，旧资源转换用 Undo/备份回退，不能自动覆盖所有 Profile。

## 3. 当前遮罩成本、描边与两种优化候选

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 133～158（17:54～19:25）。此节代理/MRT 均为分析方案，未实施、未测 GPU。

**项目事实/现象**：`Render Character Exposure Mask` 已供曝光和七组调色使用，白=场景、黑=角色、灰=部分覆盖。会话截图解释为 22 次角色 Draw 加一次清屏；那是特定截图而非每角色固定成本。Bloom 和调色目前各重绘一组原 Mesh/材质，共享绘制代码但未共用结果；景深、运动模糊、暗角不使用该分类。

**根因/取舍**：原材质重绘保留形变、溶解、镂空与 Alpha，但完整 Shader 仍运行。当前 `CharacterExposureOutlineMask` 另画描边，复用正式外扩算法；生效需对象在 Layer Mask、不透明队列、专用 Pass 存在且局部/全局描边开启。会话核对皮肤、头发、脸、衣服、丝袜及 V2 武器/怪物具有对应 Pass。

**候选 A：代理＋公共 Mask**：`Assets/AssetRaw/character/hero/100101/mesh/mesh_hero_100101_shadow_QHigh.asset` 为单 `SkinnedMeshRenderer`、单 SubMesh/材质，63,622 顶点、84,633 三角形；保留位置/骨骼索引/权重，删除 UV、法线、切线、顶点色和 BlendShape，配置还排除了相关眼眉 SubMesh。可用专用简单 Pass 绘制 SubMesh 0，保留深度测试并关闭写深度；复用现有蒙皮 Renderer，避免每帧 BakeMesh。代理接管后才跳过原重绘。表情、布料、镂空、眼眉、武器和描边不保证吻合；`Equal` 可能漏画，`LEqual` 可能过度覆盖。代理＋少量特殊部位补画更精确，但不再严格一次 Draw。

**候选 B：正式绘制输出公共 Mask＋现有双 LUT**：

1. Renderer 在正式绘制前按相机分辨率/MSAA 创建清屏分类附件；无消费者时不分配/绑定，统一相机堆叠、释放和 Panini 变换。
2. 适配实际 `ForwardLit`、Eye、Fringe、FringeOuter、Outline 等 Pass，在同次形变/裁剪输出颜色与分类。Rendering Layers 可能占 `SV_Target1`，需要统一附件布局。
3. 不透明场景覆盖角色时也写回场景分类；透明有独立覆盖率 Blend；未适配 Shader 明确 fallback。分类按实际 Renderer 所在 Layer，不按英雄/怪物名称或 Shader 类型硬编码。
4. 公共结果有效时，跳过 `RenderCharacterExposureMask()` 与 `RenderBloomSourceMask()` 中角色重绘和专用描边重绘。保留双 LUT、曝光解析、Bloom 金字塔和 `_BloomEffectSource` 颜色捕获。
5. Bloom 对扣除特效后的底图分类；若调色需要最终透明覆盖，不应强行合一，需不同通道/语义。保留旧重绘作对照并验证 MSAA、TAA、Panini、相机堆叠。

Outline 本身只补轮廓，不能代替角色内部分类。Stencil 方案也可考虑，但项目眼睛、刘海及阴影已经占用，需先做位/生命周期协议。英雄与怪物使用同套已适配 Shader/Pass 后可共用角色参数；三类独立调色需要更多分类/LUT，当前只有场景与角色两类。

**验证证据与未验证项/回退**：仅结构分析。若两组各 22 Draw，代理目标约 44→1，MRT 目标删除约 44 次额外 Draw；不是实测、也不能额外再重复扣描边。MRT 新增带宽、存储与 Resolve，代理仍有几何/蒙皮成本；移动端比较总 GPU 时间。候选首版保留原路径和开关。

## 4. 眼部灰色 Mask 的隔离复现

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 159～165（20:02～20:18）。

**项目事实/现象**：用户指出所有角色眼眉/瞳孔半透明叠层位置出现灰色，但其底下仍是角色。会话检查 100101 EyeBlend 为队列 3000 且 ZWrite 开启；眼影也为透明队列。

**根因**：先画不透明眼球/脸，再由透明叠层写更近深度；最终重绘 Mask 时底层 `ZTest Equal` 失败，透明层只把白底变为 `Mask × (1 − Alpha)`，丢失完整角色覆盖。规则入口在 `Runtime/Passes/PostProcessPass.BloomSources.cs`。

**项目约束或修正**：这是分析与隔离复现，没有修改主工程。建议在透明写深度前保留不透明 Mask，再累积透明覆盖，或后续采用正式 MRT。不要全局阈值化灰色，也不要批量关闭所有眼部 ZWrite。

**验证证据**：会话称以相同遮罩代码构造不透明角色底层＋Alpha=0.5 叠层，ZWrite 开启时调色/Bloom 两张 Mask 都约 0.502，关闭时都为 0。此为会话报告的真实相机隔离测试，源日志/像素数据本次未读取。

**未验证项/回退**：关闭特定透明叠层 ZWrite 可作为局部 A/B，但还需验证刘海、眉毛、侧视和表情遮挡；存在其他透明深度写入者时仍可能失效。Mask 黑色恢复不等于正常画面验收。失败时恢复原材质，修正分类时机；MRT 仍未实施。

## 5. BaseLitGlass：6,144 → 96 的具体功能取舍

来源：[01a21d4c-29cd-77d0-970a-abff59f31e09](../../../../../VA_Worlk_memory/sessions/01a21d4c-29cd-77d0-970a-abff59f31e09.md)，消息 7～18（12:00～12:16）；目标 `Assets/Shader/Scene/New/PackedMaskPBR/BaseLitGlass.shader`。

**项目事实/现象**：修改前 Forward 有 5 组 local、7 组管线，共 12 组/13 个具名关键词；local 32 × 管线192 = 6,144 理论组合。DepthOnly、SceneSelectionPass、ScenePickingPass 各一组显式组合；6,147 的合计也不是 GPU 程序数。

**项目约束或修正**：用户要求自发光与 MatCap 改 `lerp`，高光/环境反射固定开启，玻璃不烘焙。会话报告移除 `_GLASS_EMISSION`、`_GLASS_MATCAP`、`_SPECULARHIGHLIGHTS_OFF`、`_ENVIRONMENTREFLECTIONS_OFF`、`LIGHTMAP_ON`、`SHADOWS_SHADOWMASK` 六组；保留原自发光/MatCap 参数名、默认关闭。关闭仍会采样计算；GI 改用 SH/光照探针。唯一 local 为 `_USECUBEMAP_OFF`，只控制 Fresnel 边缘乘 Cubemap，不关闭基础 Cubemap。

| 剩余 multi_compile 组 | 状态与作用 |
| --- | --- |
| 附加灯 | `_` / `_ADDITIONAL_LIGHTS_VERTEX` / `_ADDITIONAL_LIGHTS`：无/顶点/像素 |
| 反射探针混合 | `_` / `_REFLECTION_PROBE_BLENDING` |
| 反射探针盒投影 | `_` / `_REFLECTION_PROBE_BOX_PROJECTION` |
| 调试 | `_` / `DEBUG_DISPLAY` |
| 线性雾 | `_` / `FOG_LINEAR` |

五组管线 `3 × 2⁴ = 48`，乘 local 二态后为 96。透明/法线/URP Emission 固定宏、折射/淡出参数和 Render State 不额外产生开关组合。会话未列出实时主光阴影、附加灯阴影、软阴影、SSAO、Forward+、Instancing 等新增支持。

**验证证据**：报告 Unity 2022.3.62f3/D3D11 隔离工程预热全部96组合且无编译错误，自发光/MatCap 0和1端点逐像素等于旧变体、0.5为线性插值；diff检查通过。

**未验证项/回退**：实际场景、其他平台与最终构建未验；已被关闭的高光/环境反射旧材质及烘焙材质不在等效保证内。回退需同时恢复被删功能和界面，不将此次取舍扩展到其他 Shader。

## 6. Stone Lite 与 Terrain 的高光/反射参数化

来源：[01a22b2a-67e5-7043-8776-fbcc0de6b4f3](../../../../../VA_Worlk_memory/sessions/01a22b2a-67e5-7043-8776-fbcc0de6b4f3.md)，14:36～16:36。

**项目事实/现象**：`3DScene_StoneV2_Lite` 原 local 为 `_CRYSTAL_ON`、`_SPECULARHIGHLIGHTS_OFF`、`_ENVIRONMENTREFLECTIONS_OFF`。参照 `BattleSceneBaseLit` 的普通材质开关；其非 Lite 原版未要求迁移。

**项目约束或修正**：属性从 `[ToggleOff]` 改 `[ToggleUI]`，补 `UnityPerMaterial`，共享光照接参数分支。高光通过 `specularHighlightsOff`，环境反射关闭保留 `_GlossyEnvironmentColor.rgb` 与漫反射 GI。固定宏 `SCENE_CUSTOM_PBR_RUNTIME_MATERIAL_SWITCHES` 隔离已适配消费者；最初 Lite 隔离，后按请求让 `TerrainMeshBlend4` 接同一路径。两个二态轴合一，其他条件相同 Forward 理论组合降至1/4；不是测得最终包数量。

目标路径分别是 `Assets/Shader/Scene/New/PBRStoneCover/3DScene_StoneV2_Lite.shader` 与 `Assets/Shader/Scene/New/TerrainCustomLit/TerrainMeshBlend4.shader`。保留属性名/默认值/材质开关值；反射仍接探针混合、盒投影与 Forward+，但新路径传真实屏幕坐标，旧路径传零，Forward+ 可能有视觉差异。

| 当前 local | 功能 |
| --- | --- |
| Stone Lite：`_CRYSTAL_ON` | 晶体表面、发光与 SSS 路径 |
| Terrain：`_ENABLE_ARRAY_NORMALS` | 各层法线数组采样混合 |
| Terrain：`_ENABLE_ARRAY_SMOOTHNESS` | 不只光滑度；MaskMap R金属/G AO/A光滑与重映射 |
| Terrain：`_USE_BASE_HSV` | 混合后底色 HSV |

Terrain 三组 local 共8组合。`_SpecularHighlights`、`_EnvironmentReflections`、`_ReceiveShadows` 均为普通参数。会话的管线声明清单如下，分组并不表示全部同时启用：

| 维度 | Stone Lite | Terrain |
| --- | --- | --- |
| 主光阴影 | `_MAIN_LIGHT_SHADOWS` / `_MAIN_LIGHT_SHADOWS_CASCADE` / `_MAIN_LIGHT_SHADOWS_SCREEN` | 同左 |
| 附加灯 | `_ADDITIONAL_LIGHTS`，无顶点灯轴 | `_ADDITIONAL_LIGHTS_VERTEX` / `_ADDITIONAL_LIGHTS` |
| SH | `EVALUATE_SH_MIXED` / `EVALUATE_SH_VERTEX` | 同左 |
| 阴影/探针/SSAO/Forward+ | `_ADDITIONAL_LIGHT_SHADOWS`、`_REFLECTION_PROBE_BLENDING`、`_REFLECTION_PROBE_BOX_PROJECTION`、`_SHADOWS_SOFT`、`_SHADOWS_SOFT_LOW`、`_SHADOWS_SOFT_MEDIUM`、`_SHADOWS_SOFT_HIGH`、`_SCREEN_SPACE_OCCLUSION`、`_FORWARD_PLUS` | 同左 |
| 烘焙 | `LIGHTMAP_SHADOW_MIXING`、`SHADOWS_SHADOWMASK`、`DIRLIGHTMAP_COMBINED`、`LIGHTMAP_ON`、`DYNAMICLIGHTMAP_ON` | 同左 |
| 其他 | `FOG_LINEAR`；Forward/ShadowCaster/DepthOnly 的 `LOD_FADE_CROSSFADE` 与 `multi_compile_instancing`；ShadowCaster 的 `_CASTING_PUNCTUAL_LIGHT_SHADOW` | `FOG_LINEAR`、`_LIGHT_LAYERS`、`_LIGHT_COOKIES`；Forward/DepthOnly 的 `INSTANCING_ON`（`multi_compile_instancing`） |
| include带入 | Foveated/Rendering Layers 的具体词当天清单未展开 | `_WRITE_RENDERING_LAYERS` 要求 target4.5；`_FOVEATED_RENDERING_NON_UNIFORM_RASTER` 在特定 Metal/PS5 条件是 dynamic_branch，不增编译组合 |

Lite 实际有 ForwardLit、ShadowCaster、DepthOnly、Meta，技术说明的 DepthNormals 与源码不符。Terrain 只有 ForwardLit、DepthOnly 启用；注释的 ShadowCaster、DepthNormals、Meta 不计入能力或变体。

**验证证据**：参数绑定、共享分支比较、diff静态检查通过。**未验证项/回退**：未做 Unity 编译/像素对照或设备性能；两开关四组合与 Forward+ 探针场景优先验证。回退要考虑共享文件消费者，不能只回退单一 Shader 声明。

## 7. Android 构建1661的后处理保留清单

来源：[01a22bb2-715d-7371-b8a3-a8da8c287be5](../../../../../VA_Worlk_memory/sessions/01a22bb2-715d-7371-b8a3-a8da8c287be5.md)，17:04～17:10；会话分析输入为 `ShaderVariantReports.zip`，本日报未读取压缩包或临时清单。

**项目事实/现象**：UberPost 576种唯一关键字集合、1,152条保留记录；FinalPost 96种、两个 SubShader 各192条共384条。不能把阶段/程序重复记录当成新组合。

| UberPost 轴 | 状态/作用 |
| --- | --- |
| 畸变/色差 | 各关闭或 `_DISTORTION` / `_CHROMATIC_ABERRATION` |
| Bloom | 关闭或 `_BLOOM_LQ`，低质量合成 |
| Tonemap | 关闭 / `_TONEMAP_ACES` / `_TONEMAP_CUSTOM` |
| 分类曝光 | 关闭或 `_TONEMAP_CHARACTER_EXPOSURE` |
| 颗粒/抖动 | 各关闭或 `_FILM_GRAIN` / `_DITHERING` |
| 输出 | 默认 / `_GAMMA_20` / `_LINEAR_TO_SRGB_CONVERSION` |

全部笛卡尔组合 `2×2×2×3×2×2×2×3=576`；报告未包含高质量Bloom、Dirt、两种Genshin Bloom、`_HDR_GRADING`、Neutral，未见显式左眼/XR词。

| FinalPost 轴 | 状态/作用 |
| --- | --- |
| 采样 | 默认 / `_POINT_SAMPLING` / `_RCAS`，双线性/点采样/锐化 |
| AA | 关闭或 `_FXAA` |
| Alpha | 关闭或 `_FINAL_POST_SOURCE_ALPHA`；关闭Alpha=1，开启从独立源恢复 |
| 颗粒/抖动 | 各关闭或 `_FILM_GRAIN` / `_DITHERING` |
| 输出 | 默认或 `_LINEAR_TO_SRGB_CONVERSION` |

全部 `3×2⁵=96`；两个 SubShader 关键字相同，但报告的源码说明 RCAS 仅 target≥4.5 执行。

**验证证据**：会话称逐条/去重/组合覆盖核对完成。**未验证项/回退**：构建结果字段为 `Unknown`，只能称预处理保留，最终APK内容未验证。会话给出临时全组合清单但未在转录内展开，本日报只保留可由转录支持的轴和数量；无项目改动，无需资源回退。

## 8. 眼影渲染状态与晶体开关使用证据

来源：[01a22c65-cf8d-7030-995d-98a5a066f18d](../../../../../VA_Worlk_memory/sessions/01a22c65-cf8d-7030-995d-98a5a066f18d.md)（20:20～20:22）、[01a22d02-7e81-7d91-a996-01579a5d1619](../../../../../VA_Worlk_memory/sessions/01a22d02-7e81-7d91-a996-01579a5d1619.md)（23:11～23:12）。

**眼影事实/修正**：`Assets/Shader/Character/Chara_V2/Chara_EyeShadow_V2.shader` 加入混合预设按钮及 ZWrite、ZTestMode、CullMode、Src Blend、Dst Blend；会话报告由现有 ShaderGUI 显示预设，参数接入真实 Render State，默认保留原眼影透明混合和双面行为。静态检查通过，Unity 面板/画面未验。与上一节眼部 Mask 复现有关联，但不能声称已修复全部眼部灰洞；回退保留原材质状态。

**晶体事实/根因**：按 `Valkyria/Chara/Monster_V2` 的 Shader GUID 找到54材质，37含 `_CRYSTAL_ON`（正式 monster目录35、TA_Test2）；`Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants` 也有开启组合。`Assets/Shader/Character/Chara_V2/Monst_V2/CrystalFeature.hlsl` 中厚度染色、流光、视差、内发光、MatCap、SSS受其控制，`_CrystalUseXXX` 再控制子效果。例 `mat_monster_2012002_shuijing2_QHigh.mat` 配了视差、MatCap、SSS、流光、厚度及非零颜色。

**项目约束/验证**：只做静态核查，没有删词/改 Shader。若转普通总参数，需要迁移计算分支；只删 pragma 保留 ifdef 会使晶体路径失效。最终构建/实际渲染未验；此 Main2 证据不能直接证明 Main 手机上安装包已收录。

## 9. 结算角色 RT 的 Gamma UI 半透明变暗

来源：[01a22cea-2872-7661-a86d-31ca3d796ffb](../../../../../VA_Worlk_memory/sessions/01a22cea-2872-7661-a86d-31ca3d796ffb.md)，22:48～23:09。

**项目事实/现象**：用户报告角色 RT 自身半透正常，使用 `GammaUIDefault` 后变暗，换 `Valkyria/UI/Default` 正常。会话核对工程 Linear，`Assets/AssetRaw/UI/Settlement/SettlementRoleRT.renderTexture` 为 `R16G16B16A16_SFloat`、`m_SRGB: 0`。

**根因**：会话源码分析认为线性场景 RT 被送入 Gamma UI 编码域混合路径：`Assets/Shader/UI/GammaUI/GammaUIDefault.shader` 转sRGB并预乘Alpha，`Assets/Shader/RenderFeature/UICorrectGamma/GammaUIComposite.shader` 编码域合成后转回Linear。`Assets/Shader/UI/Shader_UI.shader` 则保留线性RGB、普通 SrcAlpha 混合。数值域差异可解释变暗；“RT已预乘后再次预乘”只是待像素读回验证的附加假设。

**项目约束或修正建议**：未实际改文件。目标 RawImage 可先用 `Valkyria/UI/Default`、普通Alpha、关闭加法、颜色/透明强度1及白色RawImage/Alpha1。其 `UniversalForward` 不依赖 `GammaUICompositeFeature`。若必须参与Gamma UI专用排序/遮罩，需独立线性RT通道，不能通用删掉Gamma转换/预乘。

**验证证据**：用户的对比描述与会话源码核对一致；本次未见原图，也没有逐像素复现。**未验证项/回退**：完整结算页面、邻近Gamma UI元素穿插顺序、裁剪和相机堆叠待验；普通UI先绘、Feature后合成可能偏离Canvas顺序。保留原材质供局部回退。

## 10. 候选归档与优先验收

- **阶段保护候选**：证据为Bloom编译错误与重导入报告；适用于共享HLSL中阶段限定函数及调用者。已有 `ORG-03`、`VAL-01` 可表达，不另增CORE。
- **分类时序候选**：透明ZWrite灰洞有隔离复现，但生产眼部画面未修复；保留为本Profile候选。先验双Mask/正常画面，再决定提前生产或MRT。
- **公共Mask候选**：代理/MRT/Stencil取舍只有分析，缺设备帧耗与集成证据；当前不升级规则，不将参数接口成功等同于分类准确。
- **变体迁移候选**：玻璃隔离测试与Stone/Terrain静态检查证据级别不同；引用 `CTL-01`、`CTL-02`、`CMP-01`、`VAL-03`，生产场景/构建验证仍保留。

<!-- END automation:ta date:2026-11-30 layer:PROFILE -->
