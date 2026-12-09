<!-- BEGIN automation:ta date:2026-12-07 layer:PROFILE -->
# ProjectACGMain 精度、LDR/LOD、变体与渲染模式记录｜2026-12-07

> 类型：PROFILE。目标工程 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。所有路径相对该 Client；本轮未读项目、截图、上传日志或外部报告，源码/编译/测试结论均为指定会话中的报告。导航：[总览](../../../../Codex_Development_Digest_2026-12-07.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-07.md)、[LOD 预览工具](../../../../ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-07.md)。

## 1. 来源与证据边界

| 简称 | 来源会话 ID | 当日消息与用途 |
| --- | --- | --- |
| 精度 | [01a24e66-def7-78c1-819a-a0c01ac0c048](../../../../../VA_Worlk_memory/sessions/01a24e66-def7-78c1-819a-a0c01ac0c048.md) | 2–17；角色/场景精度 |
| Cloth/工具 | [01a24e82-3b0f-7081-b924-459dc7ec49d9](../../../../../VA_Worlk_memory/sessions/01a24e82-3b0f-7081-b924-459dc7ec49d9.md) | 2–59；工具另见 Tool Profile，本文主要采用 25–59 |
| LDR/LOD | [01a24eaf-d8d3-7aa0-a7c1-be077ab5a32f](../../../../../VA_Worlk_memory/sessions/01a24eaf-d8d3-7aa0-a7c1-be077ab5a32f.md) | 2–128；曲线、11 Shader 分档、Gun/Monst 分析 |
| SVC/云层 | [01a25083-e6ae-7150-a944-ed64949f9838](../../../../../VA_Worlk_memory/sessions/01a25083-e6ae-7150-a944-ed64949f9838.md) | 2–54；日志/材质/SVC 核查、写入和云层实例化 |
| hit | [01a250fd-cb21-7923-9753-dc622fabea59](../../../../../VA_Worlk_memory/sessions/01a250fd-cb21-7923-9753-dc622fabea59.md) | 2–5；NBShader 特效集合覆盖 |
| FlowMap | [01a25136-23bd-7953-be7d-e82fd1e4ae11](../../../../../VA_Worlk_memory/sessions/01a25136-23bd-7953-be7d-e82fd1e4ae11.md) | 2–5；透明改不透明 |

六个会话消息 1 的仓库/环境注入均排除；Cloth 消息 51 和 LDR/LOD 的 18、58、80、118 为交接摘要，未用于补充事实。图片只有占位，保留用户文字与会话解释，不把它们称为本日报直接目视证据。

## 2. 精度：参数与高光运算分开处理

**项目事实/现象**：用户要求 `Assets/Shader/Character/Chara_V2` 中非顶点/UV/采样相关内容降 half，随后明确 `_ST` 保留 float；高光参数仍 half，高光计算为 float。最后扩展至 `Assets/Shader/Scene/New` 及 `Assets/Shader/Scene/Shader_Scene_Plane.shader`。

**根因**：第一次批量精度调整没有完整保留纹理变换参数；“高光保持 float”的初始理解又被用户收紧为只提升计算，不能把参数一并升回 float。

**项目约束或修正**：

| 数据/范围 | 最终会话约定 |
| --- | --- |
| 位置、UV、屏幕坐标、采样相关路径 | 保留 float |
| `_BaseTex_ST`、`_NormalMap_ST` 等 | `float4` |
| 高光参数与函数输入 | half |
| GGX、各向异性、相关 Fresnel/BRDF 计算 | float |
| 其他普通参数与计算 | 按该次范围改 half/half2/half3/half4，不推广到任意项目 |
| ShaderLab Properties | 保持原类型；不当成 HLSL 算术精度声明 |

首次报告覆盖 49 个 Shader/HLSL；后续在 13 文件恢复 42 处 `_ST`，扫描无 half `_ST`。场景目录同口径处理，未给出最终文件数。

**验证证据**：各阶段 `git diff --check`、残留扫描通过；本精度会话没有可用 dxc/fxc，也没有 Unity 编译/画面复验。当天其他会话只验证部分 Shader，不可据此补称 49 文件及场景目录全通过。

**未验证项/回退**：移动端数值稳定性、材质外观、实际 ALU/寄存器收益均未验；没有提供精度回退提交。候选为参数/运算精度分离和纹理坐标链审计，保留 Profile，不定义“全部用 half”的 CORE。

## 3. LDR 颜色：从峰值预览转向固定 Hable 拟合

**项目事实/现象**：用户报告关闭管线 HDR 后角色颜色不对，并要求低配关闭 HDR、尽量接近高配。早期调查曾指向 NBShader，用户随后限定 `Chara_V2`，最终记录以 V2 为准。四状态对比中用户文字说关闭 Tone 时 HDR 开/关接近，主要差异在 Tone 链路。

**根因/分析边界**：会话静态分析认为 HDR 光照输出写入 LDR 目标会先截断，再执行 Tone 无法恢复高亮信息；Tone 本身也改变 0～1 内的颜色。实际目标 RT/像素没有本日报证据。后续源码解释纠正了“关 HDR 就不执行 Custom Tone”的误解：项目 LDR 后处理仍执行 Custom 曲线，Inspector 提示不代表分支停用。

**项目约束或修正**：

- 先新增 `Common/Chara_LdrColorOutput_V2.hlsl` 和默认关闭的 `_CharacterLdrColorCompression` 材质预览项。峰值大于 1 时 RGB 等比例缩放至峰值 1，Alpha 不变；覆盖共享最终颜色和直接返回的角色/描边出口。它不自动跟随 HDR，也不能复现完整曲线。
- 最终采用项目 `HableCurve.Init()` 对应的固定 Custom Tone 拟合，六个参数为 `0.2 / 0.488 / 0.15 / 4 / 0.25 / 1`。正文没有完整列出六项参数名，不补猜。
- 公共文件最初带 ProjectACG 前缀，后改为 `Assets/Shader/Tonemapping/LdrTonemapping.hlsl`，函数 `ApplyCustomTonemapLdr`，保留原 meta GUID。
- 按 R/G/B 分别拟合整条曲线，默认曝光 0 EV；输入 1 报告映射约 0.646。实现无额外纹理采样、无 `pow/log/exp`。
- 在 LOD 100 最终材质效果合成后、写 LDR 目标前只处理 RGB。预览组合为 `maximumLOD=100`、HDR 关闭、后处理 Tonemapping 关闭；恢复 300 时还要确认全局 LOD 上限允许。
- 固定拟合不自动同步每场景 Volume/曝光。早期材质高亮压缩开关与后来的固定 LOD 拟合不是同一功能；当天正文未完整确认所有旧预览开关的最终清理状态，不能声称已移除。

接入示例（来自已改名接口，需目标项目复验）：

```hlsl
#include "Assets/Shader/Tonemapping/LdrTonemapping.hlsl"
// 在最终线性颜色写入 LDR 目标前执行；不改变 Alpha。
finalColor.rgb = ApplyCustomTonemapLdr(finalColor.rgb);
```

**验证证据**：约 110 万输入点相对固定参数 Hable 解析曲线最大线性误差约 `0.00031`，D3D11 两接口编译通过，均为原会话报告。参数固定/数值误差不证明透明混合或最终场景匹配。

**未验证项/回退**：透明先映射后混合与 HDR 混合后映射不同；Bloom、剩余后处理、非零曝光和场景材质都影响匹配。高配与低配的外观差异、真机性能待验。关闭 HDR 不必然少 RT：RGBA16F→RGBA8 的字节成本为 8→4，R11G11B10 HDR 本身为 4，实际收益看目标格式与剩余全屏 Pass。回到高配需配套恢复 HDR/Tone/LOD，不只改材质开关。

## 4. 11 个角色 Shader 的最终 LOD 100

**项目事实/现象**：首轮保留头发单主高光、丝袜单方向高光、Skin 法线，后续用户明确进一步删除；本表记录当日最终状态，不沿用首轮建议。来源为 LDR/LOD 消息 63–123，Cloth 的 IBL 修正另见下节。

| Shader（均在 Chara_V2） | 最终低配保留/裁剪要点 |
| --- | --- |
| `Chara_Cloth_V2` | 保留法线/MRA/Ramp、基础高光、完整 Cubemap/IBL 与间接漫反射、必要角色效果；去附加灯/虚拟灯循环、F0 精修、各向异性/MatCap、复杂阴影、材质特效平行光、最终颜色渐变等扩展 |
| `Chara_Hair_V2` | 最后移除 LineNoise、LineMask、Aniso 三贴图及全部高光/高光 Ramp；AO 随相关贴图删除改无遮挡；保留两个刘海颜色 Pass 的遮挡/透明路由与必要角色效果 |
| `Chara_SilkStockings_V2` | 保留厚薄染色/控制遮罩与间接漫反射；最终删除全部基础/各向异性高光和环境 Cubemap/IBL；环境强度改乘间接漫反射，不影响直接光 |
| `Chara_Skin_V2` | 保留肤色 LUT、Ramp、基础高光等；最终去法线图采样/解码/TBN，使用模型法线；裁灯循环、复杂阴影、DepthRim |
| `Chara_Face_V2` | 保留主光 SDF、肤色/表情/下巴、遮罩与脸部 Stencil；去逐灯 SDF、虚拟边缘灯循环、复杂阴影；最终边缘光改真正 Fresnel |
| `Chara_Eye_V2` | 物理折射降便宜视差，去虚拟灯循环；保留虹膜、亮度、Eye 路由与必要裁剪/效果 |
| `Chara_Brow_V2` | 补高低档与低配最终 RGB 拟合；仍保留原虚拟灯循环、运动向量 |
| `Chara_HairShadow_V2` | 补高低档与最终 RGB 拟合；保留 Alpha、Blend、脸部 Stencil |
| `Chara_Unlit_V2` | 增加低配拟合；仍可接收独立阴影，保留必要 Alpha/雾/效果；最后移除低配 DepthOnly |
| `Chara_EyeBlend_V2` | 由单一 LOD 100 补为高低档与低配拟合；保留眼睛高光/表情及原混合 |
| `Chara_EyeShadow_V2` | 补高低档与低配拟合；保留遮罩/透明与角色效果 |

共同最终状态：

- LOD 100 都没有独立 `DepthOnly`；原颜色/运动向量 Pass 的 ZWrite 保留。主体低配沿 Cloth 裁 Outline、PlanarShadow；仍保留所需 MotionVectors、自定义颜色路由、Stencil、Alpha 与游戏效果，不代表每个 Shader 原本都有全部 Pass。
- Cloth/Hair/SilkStockings/Skin 忽略材质 Depth/Add 边缘光模式，固定 Fresnel；Face 用法线与视线夹角计算，保留遮罩、方向、颜色、强度和开关。没有普通 Rim 的 Shader 不新增此功能。
- LOD 300 目标是保留原行为；会话报告预处理/HLSL 比对一致，不等于全部画面回归。
- 各档补中文注释。低配不执行的属性仍可在面板显示供高配使用，不应据面板存在判断采样还在。
- 丝袜环境强度的低配语义：1 保持这部分间接漫反射，0 关闭，0.227 保留约 22.7%；未恢复 Cubemap 或高光。
- 头发 AO 移除可能让暗部变亮，Skin 模型法线降低细节，丝袜全部高光删除削弱光泽。这些为已授权取舍，仍待视觉验收。

## 5. 两个实际缺陷及 Gun/Monst 未实施方案

### 5.1 Cloth 环境反射发黑

**现象**：用户先要求低配删除 IBL，随后两次报告金属黑色。**根因**：完全删除 Cubemap 会切断金属主要间接反射；后来即使恢复采样，最终合成仍漏加 `indirLightSpecular`。

**修正**：撤回简单 Schlick Fresnel 近似，恢复 LOD 100 原完整 IBL BRDF、多次散射补偿、Cubemap 与最终颜色合成；仍保留已要求删除的附加灯和 F0 精修。早期 Depth 模式“不显示 Rim”的阶段状态，随后改为 Fresnel 回退。

**证据/边界**：用户文字证明发黑现象；最终修复是静态/代码报告，没有用户确认金属画面恢复。回退或复验时同时检查计算与最终合成，不能只看采样还在。

### 5.2 Skin 公共 HLSL 重复注入

**现象**：用户截图后会话报告 `_ScreenSpaceShadowMap` 重定义，Skin 编译失败。**根因**：新增的两个 `HLSLINCLUDE` 被 Unity 拼接注入 Pass，产生重复声明和低配宏影响高配风险；先前原生编译未覆盖 ShaderLab 拼接。

**修正**：改为每个 Pass 独立包含公共代码、隔离高低配宏并补 include guard。

**证据/边界**：消息 75–76 报告当前 Unity 中 Skin/Hair/SilkStockings/Face/Eye/Cloth 六个 Shader 0 错误，Skin 22 项原生编译通过，保留公共警告；实际画面未验。后来的修改仍需各自验证，不能复用该次成功覆盖一天所有改动。

### 5.3 Gun/Monst 候选（只分析，未实施）

LDR/LOD 消息 124–128 分析 `Gun_V2` 与 `Monst_V2` 两目录共 4 Shader：Gun 未显式 LOD，另外三个只有 LOD 300，均无低配分支。建议如下，不计入上述 11 个完成项：

| Shader | 建议保留 | 建议裁剪与风险 |
| --- | --- | --- |
| `Gun_V2/Gun_V2.shader` | Base/Normal/MRA、主光 Toon/基础高光、AO、自发光、武器溶解/顶点偏移、Fresnel | 去灯循环、复杂阴影、RefineF0、复杂 IBL/Cubemap、晶体多步视差；以便宜环境高光承接环境颜色/强度是待验证近似，不能同时清零所有金属贡献 |
| `Monst_V2/Monst_V2.shader` | 基础光照/高光、法线/通道遮罩、简化晶体流光、死亡/韧性/元素反应反馈 | RG 为法线、B 为 Effect、A 为晶体；不能整图删掉。保持 Add/Lerp 语义，Lerp=1 时返回黑会替换主体为黑；1～32 步视差建议降单层滚动采样 |
| `Monst_V2/Monst_Effect.shader` | 简化主光、AlphaMask、Fresnel、自发光、元素反应与一层流光 | 去完整 PBR/IBL、灯循环/复杂阴影、视差搜索、经纬度层及 atan2/acos、噪声扭曲；内深度感与复杂流动减少 |
| `Monst_V2/Monst_Flowmap.shader` | 1 次 FlowMap＋2 次火焰双相位采样、颜色/透明度/Fresnel/反馈 | 去法线/TBN、DepthRim/渐变与多余 Pass；强降一次火焰采样可能造成周期跳变 |

怪物韧性边缘光独立调用 `DepthMask`，建议单独换 Fresnel，并保留自身提示参数。共性建议为 LOD 300 保持原样、100 接公共 Tone、裁 DepthOnly/Outline/PlanarShadow；Effect/Flowmap 的 DepthNormals 是否可删取决于低配消费者，均未落地。

另报告 `Assets/TEngine/Editor/ShaderStripping/ShaderStrippingProfile.asset` 将 `Monst_Effect` 全变体剔除，但 AssetRaw 仍有 1 个材质引用。实际材质路径未在正文给出，构建冲突未闭环，不能靠增加 LOD 解决。

## 6. 日志变体、材质候选与 BattleEffects 增量

### 6.1 项目事实与计数口径

SVC/云层会话报告上传日志含 371 次上传、55 Shader，按 `Shader + Pass + Keywords` 去重 158 个：9 匹配、149 缺失。原 BattleEffects 有 41 Shader、304 条。

缺失分为 36 个整体未收录 Shader 的 109 组合、16 个已收录 Shader 的 40 组合。149 个日志组合转换为 `Shader + PassType + Keywords` 后为 141 个缺失键。不能把日志 Pass 数与集合条目数混用，也不能把这些日志当成全部可能变体。

主要缺口：ES_AdvancedParticle 54、Bloom 7、CustomSkyCloudSurface 7、Gun_PBR 5、Chara_Hair_V2 4、3DScene_StoneV2_Lite 4、BaseLit 4、Billboard 3、ES_BaseParticle 2。完整 149 项报告只在会话中被提及，本日报未打开该外部报告，也不补造未转录的清单。

### 6.2 根因：静态材质不是全部运行时关键字

扫描 8,120 个 `.mat` 与内嵌材质的报告结果：

| 分类 | 日志缺失组合数 | 证据含义 |
| --- | --- | --- |
| 材质配置匹配且有资源引用 | 101 | 有候选配置/引用，不代表精确上传身份 |
| 动态关键字切换候选 | 22 | 找到运行时控制路径 |
| 代码创建临时材质 | 19 | 如 Bloom/UberPost/模糊/运动向量，没有独立 mat 不等于不用 |
| 内置/错误 Shader 未定位材质 | 6 | 身份仍缺失 |
| 同 Shader 材质但组合未匹配 | 1 | 不能算精确匹配 |

Cloth 扫描 201 个材质均未保存 `_DEATH_ON`，但 `CharacterDeath` 会同时开启 `_DEATH_ON`、`_RIM_ON`，叠加 URP 附加灯后形成日志组合。68 个 AssetRaw 材质为候选，其中 46 个引用 Prefab 还包含 CharacterDeath；不是 46 次上传已经锁定。

22 动态候选包括 20 个角色死亡组合：Hair 4、Brow/Cloth/EyeBlend/Eye/Face/SilkStockings/Skin 各 2、EyeShadow/Gun_V2 各 1；涉及主 Pass、Hair 的 FringeOuter 和 MotionVectors。另 2 个为 UI 裁剪：GammaDefaultScene 的 `UNITY_UI_CLIP_RECT`，GammaTMPMobile 的 `OUTLINE_ON UNITY_UI_CLIP_RECT`。若把 19 个临时材质组合也归“运行时”则为 41，但雾/光照/Lightmap 等其他组合也受运行时影响，这不是全部动态组合总数。

### 6.3 已转录的具体组合与作用

**Cloth** 原 7 条：PassType 12 空关键字；PassType 13 的空、`_ADDITIONAL_LIGHTS`、`_ADDITIONAL_LIGHTS _NEEDREFINEF0_ON _RIM_ON`、`_ADDITIONAL_LIGHTS _RIM_ON`、`_OUTLINE_ON`、`_PLANARSHADOW_ON`。缺失两条为：

- Forward / PassType 13：`_ADDITIONAL_LIGHTS _DEATH_ON _RIM_ON`。
- MotionVectors / PassType 12：`_DEATH_ON`。

PassType 13 可对应多个 SRP Pass，不等于每条都是 Forward。

**Gun_PBR** 整体未收录，5 缺失：ShadowCaster/8 空关键字；Forward/13 的基础 `_ADDITIONAL_LIGHTS _CUSTOMENVIRONMENTLIGHT_ON _MAIN_LIGHT_SHADOWS`，再分别组合 `_CUSTOMMAINLIGHT_ON` 与 `_REFLECTION_PROBE_BOX_PROJECTION` 的四种开关。阴影上传 8 次，其余各 2 次，共 16 上传而非 16 变体。不带自定义主光的两个组合匹配 `mat_fx_Daodan_GL_01.mat`，带自定义主光的两个匹配 `mat_fx_zjj_object_09.mat`，均有引用报告。

关键字作用报告：`_ADDITIONAL_LIGHTS` 为 URP 逐像素附加灯；`_MAIN_LIGHT_SHADOWS` 为主光实时阴影、级联另有关键字；`_CUSTOMENVIRONMENTLIGHT_ON` 控制自定义环境色间接漫反射，关闭时用场景 SH，可由材质或角色灯光控制器设置。历史追溯报告前两者在 2026-04-23 的 `4bf6da4236` 已有，自定义环境光于同日 `0a00319315` 引入、4 月 29 日暂固定开启、5 月 5 日恢复变体；仅保留为当天报告的历史信息，本轮未查 Git。

**BaseLit** 原有 85 条，仍缺 4 个 ForwardLit/13 完整组合，均不含 `_ADDITIONAL_LIGHTS`：

| 完整关键字组合 | 材质配置匹配数量与示例 |
| --- | --- |
| `EVALUATE_SH_VERTEX _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT` | 29；`mat_A2C2_cloudA01.mat` |
| `EVALUATE_SH_VERTEX FOG_LINEAR _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT _USE_BASE_HSV` | 16；`mat_A2C1L3_sunA.mat` |
| `EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION` | 53；`mat_A1C4L1_zerg_GuanmuA01.mat` |
| 上一完整组合再加 `_USE_BASE_HSV` | 49；`mat_A1C4L1_zerg_GuanmuB.mat` |

147 个匹配材质只证明材质端透明/裁剪/HSV 等配置与引用；其余关键字还由环境决定。ES_AdvancedParticle 的 54 组合全部有匹配材质，例如 `mat_fx_glow_34_fc.mat` 被 `ePre_boss_2015002_appear_skill_001.prefab` 引用。

### 6.4 项目修正、验证与回退

用户先从统计排除 ES_AdvancedParticle 54 和 Gun_PBR 5，得到 90；写入授权又排除 BaseLit 4 与 ES_BaseParticle 2，实际范围 84 个日志组合。按 SVC 键去重新增 76 条到 `Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants`，阶段结果 74 Shader、380 条，原条目保留。

随后用户要求移除 Custom/Clouds 的两条 INSTANCING_ON 完整记录，最终为 **73 Shader、378 条**。阶段增量与末次移除分别记录，不能把 380 当成最终数，也不能把未选择的 Shader 当成“已经补齐”。

会话报告去重、增量、diff 检查通过；Unity 导入、构建剥离、正式预热未验，发布前需重新打资源包。原日志没有材质身份，实际上传触发者仍需 Unity 绘制记录。回退需按本次明确增量/移除恢复集合，保留原记录；未给出完整可回放增量文件，不能本日报凭摘要生成回退脚本。

## 7. 云层实例化与集合/绘制一致性

**项目事实/现象**：SVC 粘贴片段首个完整 GUID `d9a04e58e9828794cbdf3864a69debfd` 对应 `Custom/Clouds`，源为 `Assets/Shader/Scene/New/CloudSea/CloudsPlane.shader`。片段共 33 Shader，开头两行空关键字 PassType 13 属上一项 Monst_Flowmap，不属于云。

新增后又移除的两条云组合，均 PassType 13：

- `FOG_LINEAR INSTANCING_ON _USEFOG_ON _USE_DARKNESS_DETAIL _USE_MODEL_UV`。
- `FOG_LINEAR INSTANCING_ON _USE_MODEL_UV`。

**根因/修正**：仅移除 SVC 不会取消 Shader 或 CPU 实例化路径。后续删除云 Shader 的 `#pragma multi_compile_instancing`，并令 `CloudsVolume` 使用此 Shader 时走已有普通 `DrawMesh`，避免继续 `DrawMeshInstanced`。StoneV2_Lite 原有 `INSTANCING_ON`、ShadowCaster/8 条目保留。

**验证证据**：会话报告 AOT 编译 0 错误和静态检查。**未验证项/回退**：Unity Shader 导入、云海画面与 Draw Call 未验；普通绘制可能增加 Draw Call。回退需要配套恢复 Shader pragma、绘制路径和所需集合记录，不能只改其中一层。

## 8. hit 特效覆盖与 FlowMap 不透明

### 8.1 Main 的 2013002 hit

**项目事实/现象**：检查 `ePre_monster_2013002_skill01_hit`，13 材质均使用 Effects/NBShader。初始进度说 7 组关键词，最终按当前主 Pass 有效声明归并为下列 4 组；各有无雾和 FOG_LINEAR 两版，PassType 13：

- `_FX_LIGHT_MODE_UNLIT`。
- `_DISSOLVE _FX_LIGHT_MODE_UNLIT`。
- `_ALPHAPREMULTIPLY_ON _FX_LIGHT_MODE_UNLIT`。
- `_ALPHAPREMULTIPLY_ON _DISSOLVE _FX_LIGHT_MODE_UNLIT`。

**根因/约束**：材质保存的 `_PARCUSTOMDATA_ON`、`_MASKMAP_ON`、`_EMISSION`、`_SOFTPARTICLES_ON` 已不是当前主 Pass 变体声明，不能全文比对。当前剥离配置指向 `Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants`，4×2 条均报告覆盖。

**证据/未验**：只读静态核查，未改文件；构建保留与真机显示未验。本会话没有验证 Main 的 BattleEffects 预热，不能借 Main2 fire 结论补齐。

### 8.2 FlowMap 副本改不透明

**项目事实/现象**：用户要求 `Assets/Shader/Effect/Effect_FlowMap 1.shader` 改不透明，原为预乘透明。

**修正**：设 `Opaque / Geometry`、关闭 Blend、开启 ZWrite；输出 Alpha 固定 1，取消透明度对最终 RGB 的衰减；Shader 名改 `Valkyria/Effect/FlowMapOpaque` 避免重名。

**证据/未验/回退**：静态检查通过，Unity 编译与画面未验；只改 Queue 不能替代 Blend/RGB/深度语义调整。回退需恢复该副本原状态及名称，正文未给出旧名称，不推断。

## 9. 验证矩阵与规则候选

下表均为会话报告，属于不同阶段/范围，不相加，也不覆盖后续改动。

| 阶段 | 报告结果 | 剩余边界 |
| --- | --- | --- |
| 固定 Tone include | D3D11 两接口；约 110 万点，最大误差约 0.00031 | 固定参数数值检查，非全场景 |
| 首轮五 Shader LOD | 138 原生编译通过；当时 Unity 桥未返回 | 后来 Skin 拼接错误证明原生检查不足 |
| Skin 修复 | 六 Shader Unity 0 错误；Skin 原生 22 | 后续裁剪仍需另验 |
| Brow/HairShadow | Unity 0 错误，28 原生用例；3 旧警告 | 透明画面未验 |
| Hair/丝袜/皮肤进一步裁剪 | Unity 0 错误，74 原生用例；11 旧警告；资源绑定检查 | AO/光泽/法线变化未实渲 |
| 丝袜环境强度 | Unity 0 错误，22 编译用例；2 旧警告 | 最终亮度待看 |
| Unlit 初次接入 | Unity 0 错误，36 用例 | 后来 DepthOnly 被删，不复用为最终验证 |
| 11 Shader 整理 | 228 D3D11、267 分档/状态/资源检查 | 该次 Unity 桥未返回；Hair 高配 `shader_featur_fragment` 拼写问题留存未修 |
| 最终 Fresnel | 128 D3D11 用例通过，高配预处理一致 | 最新 Unity 桥未返回，Face 轮廓/场景/设备未验 |
| SVC/云层/FlowMap | 集合静态检查；云层 AOT 0 错误；FlowMap 静态检查 | 均无最终 Unity 渲染与真机预热结论 |

候选留在本 Profile：

- Skin 案例为 [Shader 模块](../../../README_Tech_URPShaderDevelopmentRules.md) `VAL-01` 的具体证据：原生检查不能替代 Unity 拼接/导入；不是新增平行规则。
- Cloth 发黑和面板保留项可补充 `CMP-01`、`VAL-02` 的材质语义与最终合成验收，未取得最终画面确认，不升级 CORE。
- 变体两种去重键、动态关键字与实例化绘制一致性可作 `CTL-02`、`VAL-03` 的项目检查候选；仍缺正式构建/设备证据。
- Gun/Monst LOD、Monst_Effect 剥离冲突仍为分析/待办；精度、透明模式和性能收益不由静态成功补成已验收。

本轮没有修改正式 CORE、项目源码或现有规则；回退说明为后续建议，不声称已执行恢复。
<!-- END automation:ta date:2026-12-07 layer:PROFILE -->
