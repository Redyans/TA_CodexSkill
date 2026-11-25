<!-- BEGIN automation:ta date:2026-11-24 layer:PROFILE -->
# ProjectACG NBShader 与 Cloth 精度记录｜2026-11-24

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACG/Client`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-24.md)；规则入口见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`CTL-02`、`VAL-03`。以下是窗口内会话报告，本日报未读取项目源码、材质或构建日志。

## 1. NBShader keyword 清点、Ramp 参数化与 SVC 同步

来源：[01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)，北京时间 14:15–20:27。

### 1.1 改造前盘点快照

- **统计口径修正**：会话先报告 NBShader SVC 区块 83 条（PassType 8/13/14 为 46/34/3），之后以 GUID 区块解析报告 503 条（49/451/3）。两次数字不一致，消息未给出原因；以较晚的区块解析结果作为改造前基线。不能把后续 503 条与更早的 83 条混用。
- **编译关键词快照**：Ramp 改造前报告 57 个活动 pragma 关键词，其中 Local / Local Fragment / Local Vertex 共 54 个，Multi Compile 共 3 个：`FOG_LINEAR`、`SOFT_UI_FRAME`、`UNITY_UI_CLIP_RECT`。以下用途是会话对 Shader 语义的说明，不代表本日报重新读取或逐项验证。
- **改造前 SVC 命中**：`_CHROMATIC_ABERRATION` 有 5 条、`_COLOR_RAMP` 有 23 条，均为 PassType 13；`_DISSOLVE_RAMP`、`_PARCUSTOMDATA_ON`、`_PROGRAM_NOISE_VORONOI`、`_PROGRAM_NOISE_SIMPLE`、`_PROGRAM_NOISE` 均为 0 条，但会话报告它们仍出现在 pragma 中。后五项意味着收集覆盖缺口需核对，不能据此判断功能不可用。

| 活动关键词 | 会话报告的用途 |
| --- | --- |
| `_ALPHAMODULATE_ON` | Alpha 调制混合模式。 |
| `_ALPHAPREMULTIPLY_ON` | 预乘 Alpha 混合路径。 |
| `_ALPHATEST_ON` | 使用 `_Cutoff` 裁剪像素，并影响透明、深度和阴影 Pass。 |
| `_CHROMATIC_ABERRATION` | RGB 通道偏移采样的色差效果。 |
| `_COLOR_RAMP` | Ramp 颜色重映射及相关 UV/Varying 路径；后续改为参数。 |
| `_COLOR_RAMP_MAP` | Ramp 数据来源：贴图或材质 Gradient。 |
| `_CUSTOM_LOCAL_TRANSFORM` | 使用材质自定义局部/世界矩阵。 |
| `_DEPTH_DECAL` | 通过场景深度计算贴花 Alpha。 |
| `_DEPTH_OUTLINE` | 通过场景深度差生成描边颜色和 Alpha。 |
| `_DISSOLVE` | 主溶解计算，影响 Alpha、裁剪和边缘。 |
| `_DISSOLVE_RAMP` | 溶解边缘颜色渐变。 |
| `_DISSOLVE_RAMP_MAP` | 溶解边缘使用 Ramp 贴图或内置渐变。 |
| `_DISTANCE_FADE` | 按相机距离或深度衰减 Alpha。 |
| `_DISTORT_REFRACTION` | 噪声扭曲折射方向或采样。 |
| `_FLIPBOOKBLENDING_ON` | 相邻序列帧融合。 |
| `_FX_LIGHT_MODE_UNLIT` | 无光路径，跳过 URP 光照计算。 |
| `_FX_LIGHT_MODE_BLINN_PHONG` | Blinn-Phong 光照模式。 |
| `_FX_LIGHT_MODE_HALF_LAMBERT` | Half Lambert 光照模式。 |
| `_FX_LIGHT_MODE_PBR` | PBR 模式，使用金属度、光滑度和遮蔽等输入。 |
| `_FX_LIGHT_MODE_SIX_WAY` | Six-Way 光照数据采样。 |
| `_HOUDINI_VAT_DYNAMIC_REMESH` | Houdini VAT 动态 Remesh 模式。 |
| `_HOUDINI_VAT_PARTICLE_SPRITE` | Houdini VAT 粒子 Sprite 模式。 |
| `_HOUDINI_VAT_RIGIDBODY` | Houdini VAT 刚体模式。 |
| `_HOUDINI_VAT_SOFTBODY` | Houdini VAT 软体模式。 |
| `_MATCAP` | MatCap 纹理光照并与基础颜色混合。 |
| `_NOISEMAP` | 噪声贴图参与扭曲、溶解、发光、颜色混合或屏幕扭曲。 |
| `_NORMALMAP` | 切线空间法线贴图和光照细节。 |
| `_OVERRIDE_Z` | 写入自定义 `SV_Depth`。 |
| `_PARALLAX_MAPPING` | 按视线方向偏移 UV 的视差映射。 |
| `_PARCUSTOMDATA_ON` | 粒子 Custom Data 路径，主要用于 Universal2D。 |
| `_PROGRAM_NOISE` | 程序噪声总开关。 |
| `_PROGRAM_NOISE_SIMPLE` | Simple 程序噪声算法。 |
| `_PROGRAM_NOISE_VORONOI` | Voronoi 程序噪声算法。 |
| `_SCREEN_DISTORT_MODE` | 屏幕/Opaque Texture 扭曲模式。 |
| `_SCRIPTABLETIME` | 使用脚本传入时间。 |
| `_SHARED_UV` | 公共 UV 处理路径。 |
| `_SPECULAR_COLOR` | 主要用于 Blinn-Phong 的高光颜色路径。 |
| `_STENCIL_WITHOUT_PLAYER` | 不依赖玩家对象 Stencil 的遮罩路径。 |
| `_TYFLOW_VAT_ABSOLUTE` | TyFlow VAT Absolute 模式。 |
| `_TYFLOW_VAT_RELATIVE` | TyFlow VAT Relative 模式。 |
| `_TYFLOW_VAT_SKIN_R` | TyFlow VAT Skin R 模式。 |
| `_TYFLOW_VAT_SKIN_PR` | TyFlow VAT Skin PR 模式。 |
| `_TYFLOW_VAT_SKIN_PRSAVE` | TyFlow VAT Skin PR Save 模式。 |
| `_TYFLOW_VAT_PRSXYZ` | TyFlow VAT PRSXYZ 模式。 |
| `_UNSCALETIME` | 使用不受 `Time.timeScale` 影响的时间。 |
| `_VAT` | VAT 顶点动画总开关。 |
| `_VAT_HOUDINI` | 选择 Houdini VAT 数据布局。 |
| `_VAT_TYFLOW` | 选择 TyFlow VAT 数据布局。 |
| `NB_DEBUG_DISSOLVE` | 输出溶解值的调试路径。 |
| `NB_DEBUG_DISTORT` | 输出扭曲结果的调试路径。 |
| `NB_DEBUG_MASK` | 输出遮罩值的调试路径。 |
| `NB_DEBUG_PNOISE` | 输出程序噪声值的调试路径。 |
| `NB_DEBUG_VERTEX_OFFSET` | 输出顶点偏移方向和强度的调试路径。 |
| `VFX_SIX_WAY_ABSORPTION` | Six-Way 吸收响应。 |
| `FOG_LINEAR` | 线性雾的编译路径。 |
| `SOFT_UI_FRAME` | UI 软蒙版编译路径。 |
| `UNITY_UI_CLIP_RECT` | UI 矩形裁剪编译路径。 |

### 1.2 已参数化特征及行为

改造前已有 10 个不再产生 keyword 变体：

| 原逻辑特征 | 材质属性 | 关闭行为/约束 | 参数掩码 |
| --- | --- | --- | --- |
| `_FRESNEL` | `_fresnelEnabled` | 跳过边缘光、颜色和 Alpha 影响计算。 | `_NBShaderParameterTierMask.x` |
| `_MASKMAP_ON` | `_Mask_Toggle` | 不采样主遮罩，默认遮罩值为 1。 | `_NBShaderParameterTierMask.y` |
| `_COLORMAPBLEND` | `_ColorBlendMap_Toggle` | 不采样颜色混合图。 | `_NBShaderParameterTierMask.z` |
| `_SOFTPARTICLES_ON` | `_SoftParticlesEnabled` | 不执行场景深度软粒子淡化。 | `_NBShaderParameterTierMask.w` |
| `_DISSOLVE_MASK` | `_DissolveMask_Toggle` | 只使用主溶解图。 | `_NBShaderParameterTierMask1.x` |
| `_NOISE_MASKMAP` | `_noiseMaskMap_Toggle` | 不采样噪声遮罩；主 `_NOISEMAP` 仍是编译关键词。 | `_NBShaderParameterTierMask1.y` |
| `_VERTEX_OFFSET` | `_VertexOffset_Toggle` | 不执行顶点偏移。 | `_NBShaderParameterTierMask1.z` |
| `_MASKMAP2_ON` | `_Mask2_Toggle` | 不采样第二遮罩；依赖主遮罩开启。 | `_NBShaderParameterTierMask1.w` |
| `_MASKMAP3_ON` | `_Mask3_Toggle` | 不采样第三遮罩；依赖主遮罩开启。 | `_NBShaderParameterTierMask2.x` |
| `_VERTEX_OFFSET_MASKMAP` | `_VertexOffset_Mask_Toggle` | 关闭时不算遮罩 UV、不读遮罩 Custom Data、不采样遮罩图；需父顶点偏移与开关共同启用。 | `_NBShaderParameterTierMask2.y` |

`_EMISSION` 已由 `_EmissionEnabled` 材质参数控制采样，不属于上述 10 个 Tier 特征。会话还报告下列关键词已移除或屏蔽：`_ADDITIONAL_LIGHTS`、`_ADDITIONAL_LIGHTS_VERTEX`、`EVALUATE_SH_MIXED`、`EVALUATE_SH_VERTEX`、`_CASTING_PUNCTUAL_LIGHT_SHADOW`、`FOG_EXP`、`NB_DEBUG_FRESNEL`。

### 1.3 `_COLOR_RAMP` 参数化结果

- **实现报告**：移除 4 个 Pass 中活动的 `_COLOR_RAMP` pragma，保留独立来源模式 `_COLOR_RAMP_MAP`；用 `NB_COLOR_RAMP_PASS_SUPPORTED` 标记支持该效果的 Pass。
- `_RampColorToggle × _NBShaderParameterTierMask2.z` 作为权重；将 `_COLOR_RAMP` 加入 Feature Catalog 参数化列表，索引 10；FeatureLevel 编译列表排除该功能 keyword。Inspector 不再为 Ramp 主开关写 keyword，Resolver 仍保留逻辑特征映射以生成 Tier 状态和清理旧 keyword。
- Add 模式保持 `result += rampColor.rgb * rampBlend`；Multiply 模式用 `result *= lerp(1, rampColor, rampBlend)`，Alpha 按相同乘法逻辑。现存材质扫描报告 1,976 个 Shader 使用材质中 35 个带旧 `_COLOR_RAMP` keyword；34 个显式保存 `_RampColorToggle: 1`，另一个材质变体从父材质继承开启。会话报告清理了这 35 个旧 keyword，Ramp 参数值不变。
- SVC/JSON 清单同步后，NBShader 区块由 503 条变为 484 条（PassType 8/13/14 为 49/432/3），主 SVC 由 2,046 条变为 2,027 条。原有 `_COLOR_RAMP` 的 23 条记录移除并归并；静态净减 19 条。
- 用户随后询问保留旧材质 keyword 是否有问题。会话回答：Shader 无活动 pragma 后，磁盘旧 keyword 不会产生该变体；运行时应用 NBShader Tier 会清理参数化特征对应的旧 keyword。该同步实际已清理旧 keyword，用户提出的“保留”没有再被实施。

### 1.4 当前验证边界与待复核点

- **报告的静态证据**：材质与 SVC 扫描、JSON 同步、`git diff --check` 通过；ShaderCompiler 日志有 warning，但报告没有语法或未声明标识符错误。
- **未完成验证**：共享编译桥正处理另一 Shader，因此未发起本次专属 Unity Shader 编译；没有 Player 构建、设备画面或移动端性能数据。
- **报告内部需要复核**：早先分析指出仅以无条件 `lerp` 控制结果不会跳过 Ramp 运算；后续完成报告称权重为 0 会跳过贴图采样和渐变计算，但所列实现摘要没有明确显示包住采样的条件分支。因未做 Unity 编译/运行，本日报不将“关闭时确实跳过采样”作为已验证结论。支持 Pass 仍保留 UV/Varying 路径；开关开启且选择贴图来源时，空贴图槽仍可能采样默认白贴图。
- **SVC 解释**：更早的“83 条/25 组合”口径已被后续 503 条区块解析取代；旧关键词会影响该工程的精确白名单匹配/fallback 判断，最终构建保留项仍须实测。

## 2. Character Shader LOD 与 Cloth 精度

来源：[01a20c7d-9329-76b2-8555-e4bd0b49a9aa](../../../../../VA_Worlk_memory/sessions/01a20c7d-9329-76b2-8555-e4bd0b49a9aa.md)，北京时间 15:39–17:12。

- **LOD 分析报告**：UI 控制器显式枚举 UI Shader，Editor 上限 200、Player 上限 100；通过 `maximumLOD` 选择已存在的 `SubShader`，初始化时加载名单资源、关闭时卸载。角色侧扫描的 15 个 `Chara_V2` Shader 均只有一个 `SubShader`：5 个显式 LOD 300、1 个显式 LOD 100，其余使用默认 0。改变上限不会为这些 Shader 生成备用实现；角色低档方案仅为分析结论，未实施。
- **精度迁移报告**：将手动参考版的精度类型应用于 `Assets/Shader/Character/Chara_V2/Chara_Cloth_V2.shader` 和其实际使用的 `Chara_Cloth_V2_Bindings.hlsl`；只迁移 float/half 类型，保留属性、keyword 等其他差异。Bindings 在 float/half 归一化后与参考版本匹配。
- 候选收窄项包括 Base/MRA/Normal/Ramp/F0/MatCap/环境贴图/Emission/死亡遮罩采样结果，以及颜色累计和有界控制参数。位置、屏幕/UV 坐标、法线/方向、核心 GGX/IBL 拟合计算保留 `float`；`shadowCoords` 保留 `float4`；`AccumulateCharacterAdditionalLighting` 的 `out float3` 接口保留，再转 `half3` 做颜色累计。
- **选择性回退**：用户要求普通 Cloth 的 GGX 各向异性高光恢复精度。会话报告恢复其参数、旋转量、返回值、结果累计和对应 Bindings 字段为 `float`；独立 SilkStockings/Fiber 各向异性分支仍为 `half`。Shader 中已有的高光公式改动未覆盖。
- **验证**：精度同步阶段报告 `git diff --check` 通过；回退后报告仍有第 506、782、883 行尾随空格（称为工作区既有）。Unity 编译、画面对比、设备帧时均未验证。
- **CORE 候选**：按数值角色和共享接口逐段评估精度，而非全局替换；目前只有单个 ProjectACG Shader 的证据，具体类型和性能结论必须留在 Profile/待目标设备验证。现有重构契约见 `CMP-01`、验证边界见 `VAL-03`。

<!-- END automation:ta date:2026-11-24 layer:PROFILE -->
