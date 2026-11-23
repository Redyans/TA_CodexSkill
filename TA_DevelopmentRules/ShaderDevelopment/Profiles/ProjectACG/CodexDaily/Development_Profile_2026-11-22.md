<!-- BEGIN automation:ta date:2026-11-22 layer:PROFILE -->
# ProjectACG NBShader 变体治理记录｜2026-11-22

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录为 `D:/work2025U3D/Valkyria/ProjectACG/Client`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-22.md)；规则入口见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 CTL-01、CTL-02、VAL-03。以下只依据窗口内会话消息；本次未访问工程源码、材质或日志。

## 1. NBShader 光照与雾效关键字调整

来源：[01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)，北京时间 00:19–23:58。

### 已报告实现

- 在 `Effects/NBShader`（NBShaders2）范围内移除 `_ADDITIONAL_LIGHTS`、`_ADDITIONAL_LIGHTS_VERTEX`、`EVALUATE_SH_MIXED`、`EVALUATE_SH_VERTEX`、`_CASTING_PUNCTUAL_LIGHT_SHADOW` 的变体与计算；隔离范围限于该 Shader，没有修改 Legacy Shader 或 URP 全局行为。
- 报告修改包括：Shader Pass 删除对应 pragma 并局部屏蔽宏；输入阶段去除 SH/顶点附加光数据并将 `bakedGI`、`vertexLighting` 设为零；Forward 路径移除相关计算；ShadowCaster 固定使用 `_LightDirection`；材质同步不再自动设置目标关键字。
- 主清单快照从 424 条变为 405 条；报告的 JSON 项目总数从 1,967 变为 1,948。主 SVC、平台集合和预热集合共 7 份均做了目标 Shader 清理，JSON 与主 SVC 条目相符。该差值是 SVC 记录变化，不是 Player 实际编译数量。
- 随后将 NBShader 雾效限定为无雾或 `FOG_LINEAR`：会话报告 6 处声明均为 `#pragma multi_compile _ FOG_LINEAR`，清除了旧 `FOG_EXP` 记录。主集合报为 389 条，其中 211 条带 `FOG_LINEAR`、178 条不带雾关键字。扫描的 1,714 个材质没有序列化 `FOG_EXP`；4 个指数雾场景的静态场景/Prefab 依赖中没有 NBShader 材质。未来若需指数雾，需先恢复明确的 Shader 支持。
- `_EMISSION` 已由 `_EmissionEnabled` 参数控制，发光采样和叠加保留；清理旧 SVC 记录后，主集合被报告从 389 条降到 334 条。另移除 `NB_DEBUG_FRESNEL` 的变体、灰度调试输出、属性/Inspector/Tier/项目设置入口，并清理两份曾启用该调试项的材质旧状态；正常 Fresnel 效果保留。Unity ShaderCompiler Bridge 报告 0 错误、27 条 warning。
- `_MASKMAP2_ON` 与 `_MASKMAP3_ON` 后续改为材质参数：`_Mask2_Toggle`、`_Mask3_Toggle` 在运行时控制 UV/采样，仍受父 `_Mask_Toggle` 和 FeatureLevel 限制；新 TierMask 默认值为全 1。静态材质核对报告 1,714 个材质中有 255 个 Mask2、71 个 Mask3 开启；未发现“旧 Keyword 开、属性关”。另有 35 个属性开而旧 Keyword 缺失的材质，其父 Mask 关闭，按旧路径也不会采子遮罩。主 SVC/JSON 报告从另一份 424 条基线归并到 349 条，PassType 13 为 322、8 为 25、14 为 2。

### 验证边界与快照差异

- 五类光照关键字变更的匹配编译请求未回写；隔离 Unity 工程因 LicensingClient IPC 超时（返回码 199）未进入导入编译。已有诊断快照只覆盖部分 Pass，不可作为该变更全 Pass 通过证据。
- 雾效清理后的 Bridge 诊断比删除遗留注释更早；对删除动作没有单独重新编译。发光/Debug 组合阶段有 Bridge 0 错误、27 警告的报告，但没有像素级对照。Mask2/3 参数化阶段的 Bridge 请求没有匹配结果 ID；SVC/JSON 局部校验与 `git diff --check` 报告通过，移动端分支/插值性能未测。
- 主 SVC 在不同阶段分别报告 424→405→389→334，以及另一后续快照 424→349。窗口对话没有给出能够核对所有重写/收集时间点的统一文件基线；应按阶段保留各自计数，不把其中某个数作为最终 Player 变体数。
- 材质扫描分别出现 1,714 与 1,828 个 NBShader 材质的报告；后一次光照模式盘点为 1,826 Unlit、2 Blinn-Phong。计数范围/快照未在窗口内统一解释。
- 移除附加光和 SH 后，两个 Blinn-Phong 材质会失去 SH 间接光，灯光模式下附加光贡献也关闭。这是会话报告中的明确行为取舍，仍需确认目标运行场景是否接受。

## 2. 参数化评估与变体投影

下表只记录会话对当前集合做的静态估算；未执行相应迁移的项目仍是候选，不是已实现功能。

### 当日 Keyword 用途盘点

| 功能 | 会话中的用途说明 | 当日状态/边界 |
| --- | --- | --- |
| `_FX_LIGHT_MODE_UNLIT` | 无光照的光照模式。 | 可以考虑改成无关键字的默认编译路径；不是运行时参数候选，实际 Lit 分支仍需保留。 |
| `_ALPHAPREMULTIPLY_ON`、`_ALPHAMODULATE_ON`、`_ALPHATEST_ON` | 预乘透明、Alpha 调制透明、按 Cutoff 裁剪。 | 均仍参与变体；混合模式参数化要核对 Blend 状态、Gamma UI 和裁剪语义。 |
| `_COLORMAPBLEND`、`_EMISSION` | ColorBlend 按所选 UV 采样颜色贴图并乘到当前颜色；Emission 采样发光贴图并叠加。 | ColorBlend 已由材质参数/Tier 控制；Emission 由 `_EmissionEnabled` 控制，旧 SVC 名称可能残留。ColorBlend 的 Alpha 可控制 RGB 调色强度，或在 Alpha Multiply 模式下同时乘材质 Alpha。 |
| `_COLOR_RAMP`、`_FRESNEL`、`NB_DEBUG_FRESNEL` | Ramp 根据 UV/通道映射渐变；Fresnel 根据视线与法线角度产生边缘效果；Debug 将 Fresnel 值显示为灰度。 | Ramp 仍为变体；Fresnel 已参数化；Debug 功能与变体已移除，正常 Fresnel 保留。ColorBlend 是直接采样颜色贴图，不等同于 Ramp。 |
| `_DISSOLVE`、`_DISSOLVE_MASK` | Dissolve 按贴图/阈值裁剪或淡出像素；Mask 限制溶解区域。 | 主 Dissolve 仍为变体；Dissolve Mask 已参数化并依赖主功能。 |
| `_NOISEMAP`、`_NOISE_MASKMAP`、`_DISTORT_REFRACTION` | NoiseMap 产生 UV 扰动；Noise Mask 限定扰动区域；折射扰动利用法线/视线产生偏移。 | NoiseMap 与 Distort Refraction 仍是变体候选；Noise Mask 已参数化，折射扰动依赖 NoiseMap。 |
| `_MASKMAP_ON`、`_MASKMAP2_ON`、`_MASKMAP3_ON` | 第一、第二、第三遮罩层。 | 当日会话称均以材质参数控制；第二/第三层还受主 Mask 开关与 FeatureLevel 限制。 |
| `_SOFTPARTICLES_ON` | 用场景深度淡化粒子与场景表面的交界。 | 已参数化；若其他深度效果也启用，深度读取可能仍然发生。 |
| `_OVERRIDE_Z`、`_DISTANCE_FADE` | 自定义写入片元深度；按视距淡出 Alpha。 | 仍为变体。Override Z 的动态化可能影响深度测试/Early-Z。 |
| `_VERTEX_OFFSET`、`_VERTEX_OFFSET_MASKMAP` | 顶点阶段偏移几何；遮罩贴图控制顶点偏移强度。 | 偏移本身已参数化；Mask 仍为顶点阶段变体，且依赖偏移主功能。 |
| `_CHROMATIC_ABERRATION` | 分开 RGB 通道采样形成色差。 | 仍为变体。 |

| 功能/Keyword | 会话报告的集合信息 | 评估与取舍 |
| --- | --- | --- |
| `_MASKMAP_ON`、`_SOFTPARTICLES_ON` | 当前已由材质参数控制；SVC 仍含有旧名字记录。 | Mask 关闭时可跳过遮罩 UV/采样；Soft Particles 的深度读取若被其他深度效果需要，仍可能保留。应重建集合再确认有效数据。 |
| `_DISSOLVE` | 349 条原始记录静态去轴并去重，估算约 349→266（少 83）。 | 尚未参数化；影响多个 Pass、`TEXCOORD15`、UV、采样、裁剪。uniform 分支可省变体但会让部分接口/分支常驻，不能承诺无性能影响；若关闭态成本必须不增加，建议保留编译 Keyword。 |
| Alpha 混合组：`_ALPHAPREMULTIPLY_ON`、`_ALPHAMODULATE_ON` | 归一化 75 条投影上单项约少 21；前五项组合的边际减少约 15。 | 是候选，但须一起验证 `_SrcBlend`/`_DstBlend`、Gamma UI、Alpha Test、材质序列化和所有 Pass。 |
| `_NOISEMAP` | 记录 157 条；在 75 条投影中单独移除约少 21，约余 54。 | 影响主贴图、Mask、Dissolve、ColorBlend 等多处 UV 扰动和 `TEXCOORD2`；要做全路径材质审计，不宜只改一个采样点。 |
| `_OVERRIDE_Z` | 在 75 条投影中单独移除约少 14。 | 控制 `SV_Depth`；参数化可能影响深度输出与 Early-Z，不宜只按 SVC 降幅排序。 |
| `_COLOR_RAMP` | SVC 20 条；75 条投影单项约少 11。 | 控制 UV/varying 与 Ramp 采样，且与法线路径共用插值资源。参数化会让关闭材质也保留部分传输/分支；`lerp` 不保证跳过采样。会话建议先保留编译 Keyword。 |
| `_VERTEX_OFFSET_MASKMAP` | SVC 8 条；75 条投影单项约少 5。 | 仅影响顶点偏移遮罩，已有材质开关；范围较局部但收益有限。运行时开关仍有顶点分支，需保持父 `_VERTEX_OFFSET` 门控。 |

以 75 条归一化投影为基础，`_DISSOLVE`、Alpha 混合组、`_NOISEMAP`、`_OVERRIDE_Z`、`_COLOR_RAMP` 按顺序处理后估算余 21 条（总边际少 54）；单项减少不可相加。原始 349 条中还保留已参数化/已删除关键词的旧 SVC 名称，75 条不是重新收集结果。

### Unlit 模式评估（未实施）

- 会话后续扫描报告 1,828 个材质中 1,826 个为 Unlit、2 个为 Blinn-Phong；两个 Lit 材质是 `mat_fx_lzf_smoke_14`、`mat_fx_lzf_smoke_15`，被活动粒子 `ePre_scene_A2C3L1_dust_smoke.prefab` 引用。
- 删除 `_FX_LIGHT_MODE_UNLIT` 作为显式关键词，不等于删掉 Unlit 路径：可把无关键词定义为默认 Unlit，保留四个 Lit 模式关键词。不能只删 `#ifndef _FX_LIGHT_MODE_UNLIT`，否则无关键词分支可能进入受光代码，应改为仅在显式 Lit 模式下计算。
- 对当时 349 条集合静态投影，去掉 Unlit 显式关键词后只估算 349→348；不是运行时参数候选，也没有实施。SVC 没采到 Blinn-Phong 组合，若改动需补集合并验证那两份材质。
- 当日其他只读结论：`_COLOR_RAMP` 是按所选 UV 直接采样 `_ColorBlendMap` 并乘到当前颜色的另一功能不同于 Ramp；`_DISSOLVE` 是尚未参数化项。没有因此改写这些功能。

## 3. 规则候选与来源

- **CORE 候选：无。** 本日变体数量、材质分布、Keyword 名称、Pass、SVC 采集状态和动态分支成本都依赖 ProjectACG 当前 Shader/资源快照。跨项目评估继续引用 CTL-01、CTL-02、VAL-03，不复制正式规则。
- 本 Profile 的来源会话：[01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)，北京时间 00:19–23:58。

<!-- END automation:ta date:2026-11-22 layer:PROFILE -->
