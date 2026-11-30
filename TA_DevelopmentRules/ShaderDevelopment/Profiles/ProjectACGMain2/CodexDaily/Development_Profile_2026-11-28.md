<!-- BEGIN automation:ta date:2026-11-28 layer:PROFILE -->
# ProjectACGMain2 Shader 变体与移动端材质排查记录｜2026-11-28

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。可迁移的阶段限定、保真重构和构建证据方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-28.md)。以下版本、路径、材质计数、构建报告和修改状态只来自当天会话报告；本次日报未重读工程源码、材质或构建产物。

## 1. BaseLit 与角色变体治理

来源：[01a22015-97c1-7f81-8b07-34e56db01239](../../../../../VA_Worlk_memory/sessions/01a22015-97c1-7f81-8b07-34e56db01239.md)，北京时间 10:58–12:20；[01a2211a-e1b6-7681-a70a-a2f216f30c92](../../../../../VA_Worlk_memory/sessions/01a2211a-e1b6-7681-a70a-a2f216f30c92.md)，北京时间 15:42–17:46。

- BaseLit 强制剔除列表新增 `DYNAMICLIGHTMAP_ON` 与 `INSTANCING_ON`，报告称列表从 18 项变为 20 项，仅作用于 BaseLit；没有重新运行 Unity 构建，实际剔除结果未确认。
- 当前会话先按“Mixed 灯光 + Shadowmask”分析 `LIGHTMAP_SHADOW_MIXING`：Quality 使用 `Shadowmask` 时，URP 仍可能请求该关键字，即使 BaseLit 不接收主光实时阴影；只把开启变体加入黑名单会造成精确匹配缺失。报告给出的稳妥选择是保留该声明，或把每个质量档改为 `Distance Shadowmask`，使 URP 关闭 `LIGHTMAP_SHADOW_MIXING` 但保留 `SHADOWS_SHADOWMASK`。本次没有改 Quality 配置，也没有画面回归。
- `DIRLIGHTMAP_COMBINED` 对应方向性 Lightmap；若要移除，应先把 Lighting 的 Directional Mode 改为 Non-Directional 并重新烘焙，不能按“没有实时阴影”直接删除。项目烘焙和目标质量档未在本次验证。
- `BattleSceneBaseLit.shader` 报告称 6 个 Pass 的普通 GPU Instancing 声明及相关选项已移除，MotionVectors 的 DOTS Instancing 也移除；共用 HLSL 的实例宏保留为空编译路径。静态检查通过，但 Unity 编译、场景和目标包体未验，BaseLit 预期不再支持 GPU 实例化绘制。
- `Chara_V2` 目录报告称 13 个 Shader 共移除 60 条普通 `multi_compile_instancing`、`renderinglayer` 指令和 29 行旧注释，保留 20 条 `DOTS_INSTANCING_ON`。`Assets` 下未找到启用 `m_EnableInstancing` 的材质或角色运行时开启证据；仍需确认没有 DOTS/BatchRendererGroup 消费者。未做 Unity 编译和场景回归。

## 2. Chara_V2 关键字与材质证据

来源：[01a22015-97c1-7f81-8b07-34e56db01239](../../../../../VA_Worlk_memory/sessions/01a22015-97c1-7f81-8b07-34e56db01239.md)；[01a220da-5f1b-7a52-affe-f9cd72f9ab5f](../../../../../VA_Worlk_memory/sessions/01a220da-5f1b-7a52-affe-f9cd72f9ab5f.md)。

- `Chara_Face_V2.shader` 的 `_CUSTOMENVIRONMENTLIGHT_ON`、`_CUSTOMENVCUBEMAP_ON`、`_CUSTOMMAINLIGHT_ON` 在会话报告中只有 pragma，没有对应 `#ifdef` 分支；它们是该 Shader 的无效变体候选，但其他角色 Shader 的同名功能不能据此删除。未修改。
- FaceV2 的 Forward Pass 中 `_OUTLINE_ON` 没有控制分支，可以删除该 Pass 的声明；独立 `Outline` 和 `CharacterExposureOutlineMask` Pass 仍需保留自己的 `_OUTLINE_ON`，并由对应 `LightMode`/Renderer Feature 调用。未修改或做实渲验证。
- `Chara_Hair_V2` 的 `_ANISOTROPIC_ON` 和 `_DOUBLE_SPECULAR_ON` 在共用 HLSL 中有实际分支，且双高光嵌套在各向异性开关内。按 Shader GUID 扫描到 18 个材质：17 个保存 `_ANISOTROPIC_ON`，16 个保存 `_DOUBLE_SPECULAR_ON`，15 个同时启用；这只是材质序列化证据，不等于场景当前引用。
- HairV2 Forward Pass 的双高光 pragma 报告为拼写错误 `shader_featur_fragmente`，FringeOuter Pass 的声明正确；应在修复前确认目标 Pass 的实际调用和材质变体，避免把拼写错误误判成“功能未使用”。本次未修改。
- `Chara_Hair_V2` 的 `_REFLECTION_PROBE_BLENDING` / `_REFLECTION_PROBE_BOX_PROJECTION`、`Chara_Cloth_V2` 自定义 `_EnvMap` 和 FaceV2 的 SH/自定义光照路径分别独立，不能仅按“角色”统一删除反射探针变体。

## 3. ES_AdvancedParticle ASE 整理与构建报告

来源：[01a22064-1dd9-75c1-8ea6-4bd97a546fbe](../../../../../VA_Worlk_memory/sessions/01a22064-1dd9-75c1-8ea6-4bd97a546fbe.md)；构建组合报告：[01a22200-a854-7530-a8e8-4bd7661ac394](../../../../../VA_Worlk_memory/sessions/01a22200-a854-7530-a8e8-4bd7661ac394.md)。

- 目标文件为 `Assets/AssetRaw/Shaders/ES_AdvancedParticle.shader`，报告称约 3,418 行、268 KB，约 2,061 个材质引用；文件尾部约 620 行 `ASEBEGIN`/`ASEEND` 节点数据不参与运行时着色，但删除会失去 ASE 继续编辑能力。
- 已把两个 Pass 的入口整理为 `ParticleVertex`、`EvaluateParticleFragment`，共同 varying 阶段命名为 `BuildParticleVaryings`，并抽取 `RotateParticleUV`；会话报告保持原 `sin/cos` 与旋转矩阵形式、属性、关键字和 ASE 数据不变。静态结构和预处理块检查通过，视觉等价未验证。
- 已移除两套 hull/domain 曲面细分分支、细分参数和注释，保留普通顶点阶段及贴图驱动的顶点偏移；ASE 图中的 Tessellation 原本关闭。Unity 重新导入未报告该 Shader 编译错误，但没有场景画面对比。
- 已移除无效 Unity 阴影残留：阴影坐标计算、接收阴影宏、`unity_ShadowMasks`、未使用字段和 `Lighting.hlsl` 引用。会话报告称 Forward 只构造 `ShadowCoord` 而未消费，且没有显式主光阴影 pragma 或 ShadowCaster Pass；雾效、深度淡化、顶点位移和两个 Pass 保留。
- 前一轮变体清理报告还称 Forward 移除了未被使用的 `DIRLIGHTMAP_COMBINED`、`LIGHTMAP_ON`、`DYNAMICLIGHTMAP_ON`，DepthOnly 只保留影响顶点位置的四组关键字；示例 `ES_AdvancedParticle.mat` 的失效 Shader GUID 已修正为 `e9df813b221608849b7cdb8417cbc302`。当前报告没有重新测量最终构建差异。
- 构建报告中 `VFX_Tc/ES_AdvancedParticle` 有 27 组 local keyword group、322 个唯一 keyword 组合；Forward Vertex/Fragment 均为 `3864 → 322`，DepthOnly Vertex/Fragment 均为 `552 → 322`，四个编译单元组合逐条一致，共 1,288 条程序/Pass 记录。实际出现的功能覆盖顶点动画、CustomData 位移、主/混合/遮罩/溶解贴图的通道与 UV 偏移、扰动、菲涅尔和 Clamp；这些是构建报告口径，不等于所有材质都需要全部组合。
- 材质扫描曾发现约 103 个材质启用 Alpha Clip，多个 CustomData 通道、遮罩、溶解、扰动和 Fresnel 有实际使用；不能整组删除本地关键字。报告建议先保留影响深度的位移/Alpha 路径，再评估纯颜色功能在 DepthOnly 的重复组合。

## 4. 构建报告中的 `_DEATH_ON`

来源：[01a22192-b429-7d80-b8c6-d82e054ff545](../../../../../VA_Worlk_memory/sessions/01a22192-b429-7d80-b8c6-d82e054ff545.md)；[01a22194-7288-7bf1-8045-47cdcdee362d](../../../../../VA_Worlk_memory/sessions/01a22194-7288-7bf1-8045-47cdcdee362d.md)。

- 报告 947（会话称时间为 2026-11-28 12:28）覆盖 15 个 Shader；最终变体列表仍含 `_DEATH_ON`，但剔除日志也有带 `_FORWARD_PLUS` 的死亡组合被剔除。按 Shader 去重前/后统计如下，括号内为独立关键词组合数：

| Shader | 保留记录（独立组合） | 剔除记录（独立组合） |
| --- | ---: | ---: |
| `Chara_Brow_V2` | 4（1） | 未记录 |
| `Chara_Cloth_V2` | 80（40） | 256（192） |
| `Chara_Eye_V2` | 6（3） | 未记录 |
| `Chara_EyeBlend_V2` | 6（2） | 未记录 |
| `Chara_EyeShadow_V2` | 2（1） | 未记录 |
| `Chara_Face_V2` | 34（28） | 736（704） |
| `Chara_Hair_V2` | 88（42） | 1,392（672） |
| `Chara_SilkStockings_V2` | 46（42） | 696（672） |
| `Chara_Skin_V2` | 38（20） | 36（24） |
| **合计** | **304（去重组合另计）** | **3,116（去重组合另计）** |

- 另一份 Logs 报告的角色结果称 9 个 Shader 的最终记录含 `_DEATH_ON`，共 26 个 Pass/程序回调区块、120 条带该关键字的记录；这仍可能跨 Pass/阶段重复。报告未标明目标平台，所以只能说通过该报告阶段，不能确认指定平台最终包体的编译产物。

## 5. Billboard 与 Planet 移动端排查

来源：[01a220da-5f1b-7a52-affe-f9cd72f9ab5f](../../../../../VA_Worlk_memory/sessions/01a220da-5f1b-7a52-affe-f9cd72f9ab5f.md)；[01a2221b-85f7-7e61-bf4b-60ed91e24087](../../../../../VA_Worlk_memory/sessions/01a2221b-85f7-7e61-bf4b-60ed91e24087.md)。

- `Valkyria/Scene/Billboard` 实际文件报告为 `Assets/Shader/Scene/Shader_Scene_Plane.shader`。`_USEEMISSION_ON` 分支存在，但片元先通过 `AlphaModulate` 乘 RGB，Blend 仍为 `SrcAlpha` 时，发光贡献近似 `原值 × Alpha²`；这是透明区发光变暗的高概率候选。
- 发光计算还受 `_EmissionTex` 默认黑图、`_EmissionColor.a` 和强度影响；黄色颜色不能穿过黑色贴图。会话建议先填白图验证，并区分 Shader 输出变亮与 Bloom 光晕；没有修改文件或在场景中复现。
- 截图材质与磁盘材质状态不一致：会话报告截图使用 Billboard Shader，而磁盘同名材质引用 PackedMask Shader，且 `_EmissionEnabled` 为 0；需先确认实际资产/实例。
- 手机排查设备报告为 Pixel 10、Android 16、arm64，包 `com.xverse.projectacg`、版本 `0.2.653`。`Planet.shader` 仍能显示几何与轮廓但颜色大面积发白；材质 `mat_MSE_planet.mat` 的环境光强度为 2、场景环境光为 1.25，HDR Fresnel 颜色约 `(72.66, 25.12, 6.83)`、强度 0.04，报告认为过曝比编译失败更可能。建议临时将 `_FresnelIntensity`/`_Fresnel2Intensity` 设为 0、`_AmbientIntensity` 设为 0.35 做 A/B；本次没有改文件或完成上机复测。

## CORE 候选

- 无。所有删除、关键字状态、材质计数、构建报告和移动端参数都依赖 ProjectACGMain2 当前 Shader、URP 配置、资源和构建时点；可迁移方法已留在 REFERENCE，不能据此修改正式 CORE。

## 未验证项与回退

- 需要在 Unity 中重新导入/编译 BaseLit、Chara_V2 和 `ES_AdvancedParticle`，用代表材质检查 Forward、DepthOnly、ShadowCaster、MotionVectors、Alpha Clip、深度和透明效果，再用目标平台构建报告确认变体。
- `_DEATH_ON` 报告的完整组合清单和跨 Pass 去重结果来自会话生成的外部 CSV/Markdown，当前日报只保留汇总；目标平台和最终包体仍待确认。
- 回退时仅恢复本次会话明确删除的普通 Instancing、曲面细分、阴影残留或 DepthOnly pragma；保留 ASE 节点、材质 GUID 和用户其他工作区改动。

<!-- END automation:ta date:2026-11-28 layer:PROFILE -->
