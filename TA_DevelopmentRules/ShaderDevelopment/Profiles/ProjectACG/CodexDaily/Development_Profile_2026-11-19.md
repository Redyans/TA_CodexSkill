<!-- BEGIN automation:ta date:2026-11-19 layer:PROFILE -->
# ProjectACG Shader 开发经验｜2026-11-19

> 类型：PROFILE；日期范围：北京时间 2026-11-19 00:00 至 2026-11-20 00:00，不含结束。通用方法见 [当日 REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-19.md)，总览见 [日报索引](../../../../Codex_Development_Digest_2026-11-19.md)。既有规范引用 [模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 CMP-01、ORG-03、CTL-01/02、VAL-01～03。

## 1. 项目与证据边界

| 本文简称 | 来源中的实际 checkout | 使用范围 |
| --- | --- | --- |
| Main | `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`；Unity 工程位于 `Client` | BaseLit SVC、NBShader 源改动、云海原型、PureNature |
| ProjectACG | `D:\work2025U3D\Valkyria\ProjectACG\Client` | NBShader 目标迁移、BaseLit 强制裁剪、进一步静态分析 |
| Main2 | `D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client` | 透明云与雾的只读判断 |

三者同属现有 ProjectACG Profile，事实不互相替代。编译、资产和 GPU 数字均为当天会话报告；本次只读转录，未读取对应实现、验证产物或实际画面。

## 2. Main：BaseLit 废弃 Keyword 与 SVC/JSON 同步

来源：[01a1e8fa-53c6-7570-8796-c6ec61c5b961](../../../../../VA_Worlk_memory/sessions/01a1e8fa-53c6-7570-8796-c6ec61c5b961.md)，114–115、117–124。

- **项目事实/现象**：`Client/Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants` 的 BaseLit 仍有 334 条，包含已参数化的 `_EMISSION`（122 条）、`_SPECULARHIGHLIGHTS_OFF`（13 条）、`_ENVIRONMENTREFLECTIONS_OFF`（113 条）；次数相互重叠。
- **根因**：采集集合未同步源码的编译轴变化。裁剪器按完整 Keyword 集合匹配，旧词不会自动忽略，因此存在新组合被误剔除的风险；该风险不是已完成 Player 故障复现。
- **项目约束或修正**：仅从 BaseLit 组合移除这三个旧词，按 `PassType + 剩余 Keyword` 去重；同步同目录 `ShaderVariantsCollect.json`。其他 Shader、材质参数和既有脏改动保留；保留 UTF-8、CRLF。强制禁用项仍交由构建配置处理，没有为了裁剪再手工删 SVC 记录。

| PassType | 原 SVC | 废弃轴归一化后 | 再套用当时强制规则 |
| --- | ---: | ---: | ---: |
| 8 | 5 | 5 | 2 |
| 11 | 1 | 1 | 0 |
| 13 | 328 | 173 | 15 |
| 合计 | 334 | 179 | 17 |

- **验证证据**：会话报告 SVC 与 JSON 组合相同、无旧词和重复项，其他 Shader 内容不变。PassType 13 是 SRP 类别，不能当成单个源码 Pass；17 只是集合过滤结果。
- **未验证项/回退**：未打包、未手机验证。回退需成对恢复对应 SVC 与 JSON 并核对源码契约；来源没有完成回退演练。

## 3. Main → ProjectACG：NBShader 三项追加参数化与整套迁移

来源：[01a1ed9b-492e-7e70-8dab-539f69227f1a](../../../../../VA_Worlk_memory/sessions/01a1ed9b-492e-7e70-8dab-539f69227f1a.md)，101–118。

- **项目事实/现象**：用户继续把 `_DISSOLVE_MASK`、`_NOISE_MASKMAP`、`_VERTEX_OFFSET` 改为材质参数。它们沿用 `_DissolveMask_Toggle`、`_noiseMaskMap_Toggle`、`_VertexOffset_Toggle`；`_VERTEX_OFFSET_MASKMAP` 保留编译变体。
- **根因/兼容风险**：源码、Inspector、Tier/runtime、SVC 不一致会破坏旧材质或质量档恢复；扫描出现“子开关为 1、父功能关闭”的历史值，不能据此直接清零。另发现 Soft Particles 原不支持 `Universal2D`，参数化需要保持这个原范围。
- **项目约束或修正**：Shader 位于 `Client/Packages/com.xuanxuan.nb.fx/NBShaders2`，没有强行迁到用户笼统提及的 Assets。更新参数 `if`、Inspector、Tier/runtime 和主 SVC；顶点位移保留全部 8 Pass 的一致性，子功能继续受 `_DISSOLVE` / `_NOISEMAP` 门控。
- **统计口径**：以当时最新集合，清除本次及前批旧轴得到 417→127；只计本批三项的同输入对比为 168→127。不能把两组数字视为同一改动幅度。报告其余 294 个 Shader 保持原记录。
- **验证证据（Main 会话报告）**：Runtime/Editor 两程序集编译通过；1,524 个材质含 12 个继承材质完成有效状态检查；D3D11 的 8 Pass、120 组前后像素差均为 0，带非空画面和实际效果变化检查；265 项断言覆盖质量档往返、父子依赖、顶点位移和两种溶解遮罩模式。原有类型截断等警告仍在。
- **目标迁移报告**：迁入最终 22 个生产文件，含 17 个相关文件和 5 个材质参数补全；整套范围含线性雾、自发光及七个参数功能。目标 4 份质量档 SVC 无 NBShader 条目，保持原样；主 SVC 为 127。目标两程序集与 1,524 材质核对通过，149 个 Shader/runtime 验证输入与已测版一致；源改动保留，未提交 Git。
- **证据限制**：输入一致性不能替代目标工程重跑 GPU。会话只给出报告位置 `outputs/NBShader-parameter-validation/README.md`、`outputs/NBShader-migration/README.md`，日报未读取。目标仓库总检查仍有既有规则文件缺失、无关 GUID 变化及本地化 Key 问题。
- **未验证项/回退**：生产场景完整效果、目标场景复测、移动端性能未验。回退范围包含 Shader、Inspector、Tier/runtime、材质补全和 SVC/JSON，不应只回退其中一层；来源未提供完整回退演练。

## 4. ProjectACG：BaseLit 强制裁剪配置与 NBShader 剩余候选

来源：[01a1f2b4-0882-7862-a82f-5598a734622d](../../../../../VA_Worlk_memory/sessions/01a1f2b4-0882-7862-a82f-5598a734622d.md)，1–11；10/11 是重复交付，合并记录。

### 4.1 已配置的 BaseLit 项

- **项目事实/现象**：用户要求精确治理 `Valkyria/Scene/BaseLit`，配置文件为 `Assets/TEngine/Editor/ShaderStripping/ShaderStrippingProfile.asset`。
- **修正**：增加 `_ADDITIONAL_LIGHTS`、`_ADDITIONAL_LIGHT_SHADOWS`、`_MAIN_LIGHT_SHADOWS`、`_SHADOWS_SOFT`、`_MAIN_LIGHT_SHADOWS_CASCADE`、`_CASTING_PUNCTUAL_LIGHT_SHADOW`、`_ADDITIONAL_LIGHTS_VERTEX`、`INSTANCING_ON` 八个强制排除 Keyword，任一命中即剔除；另强制删除 `Meta` Pass。
- **根因/范围**：这是明确的项目裁剪决策，并非故障修复根因。现有工具已有对应字段，报告其执行在 SVC 白名单与 fallback 之前，所以只改配置。
- **验证证据**：报告字段、执行顺序及 `git diff --check` 通过。
- **未验证项/回退**：未运行 Unity 构建；实际阴影、额外光、Instancing 和烘焙消费者影响未验。回退恢复该 Shader 的配置项并重新构建。

### 4.2 NBShader 当前清单

`Effects/NBShader` 当前 JSON 共 127 条：PassType 13=107、8=18、14=2；不能按旧记录 369 条继续分析。下表出现次数有重叠。

| 类别 | Keyword（出现次数） |
| --- | --- |
| 光照/管线 | `_FX_LIGHT_MODE_UNLIT`（106）、`_ADDITIONAL_LIGHTS`（92）、`EVALUATE_SH_VERTEX`（103）、`FOG_LINEAR`（56） |
| 透明/裁剪 | `_ALPHAPREMULTIPLY_ON`（41）、`_ALPHAMODULATE_ON`（2）、`_ALPHATEST_ON`（6） |
| 贴图/效果 | `_DISSOLVE`（53）、`_NOISEMAP`（60）、`_MASKMAP2_ON`（52）、`_MASKMAP3_ON`（24）、`_COLOR_RAMP`（13） |
| 其他 | `_OVERRIDE_Z`（22）、`_VERTEX_OFFSET_MASKMAP`（4）、`_CHROMATIC_ABERRATION`（3）、`_DISTORT_REFRACTION`（3）、`_DISTANCE_FADE`（2）、`NB_DEBUG_FRESNEL`（1） |

会话确认七项已参数化：`_FRESNEL`、`_MASKMAP_ON`、`_COLORMAPBLEND`、`_SOFTPARTICLES_ON`、`_DISSOLVE_MASK`、`_NOISE_MASKMAP`、`_VERTEX_OFFSET`；材质属性和 tier mask 门控计算，Soft Particles 关闭时跳过场景深度采样。当前标识包括 `NBShaderInput.hlsl`、`NBShaderFeatureCatalog.cs`；本次未读取它们。

**仅分析、未实施的候选：**

| 候选 | 依据和取舍 | 待验边界 |
| --- | --- | --- |
| 混合颜色计算参数化 | 去掉 `_ALPHAPREMULTIPLY_ON` / `_ALPHAMODULATE_ON` 后，静态集合预计 127→约95；保持 `_SrcBlend/_DstBlend` 和 Alpha Test | 透明、Additive、Multiply、UI Gamma、Alpha Test 对照；真实 Player/包体/FPS 未知 |
| 定向裁掉 Unlit 的管线光照组合 | 103 条 Unlit 带 `EVALUATE_SH_VERTEX`，其中92条带 `_ADDITIONAL_LIGHTS` | 先确认运行时不会切 Lit；不能全局禁用这两个管线词 |
| 保留结构性 Keyword | Noise、Dissolve、额外 Mask 会改变采样/顶点数据；`_COLOR_RAMP` 增加插值；`_OVERRIDE_Z` 涉及 `SV_Depth` | 运行分支可能把开销扩散到所有材质；Early-Z 影响未测 |
| 暂不转换低收益项 | Distance Fade 2条、Chromatic Aberration 3条；后者有额外采样 | Debug Fresnel 1条是否进入正式构建仍需审计 |

没有修改 Shader；效果保真、目标平台变体减量和 GPU 成本尚未验证，不提升为 CORE。

## 5. Main2：透明云受到哪一层雾

来源：[01a1f3a7-7833-7e41-8a19-497b6334520d](../../../../../VA_Worlk_memory/sessions/01a1f3a7-7833-7e41-8a19-497b6334520d.md)，2–7。

- **项目事实/现象**：对象使用 `Assets/Shader/Scene/New/SkyCloud/SkyClouds_MobileNoTessellation.shader`，位于 Transparent 队列，用户问两种雾是否影响云。
- **根因/链路**：报告 Forward 片元执行 `MixFog`，因此运行时全局 Linear Fog 及对应变体生效时，会直接混合云表面颜色。`MergedHeightFogRenderFeature` 截图配置在 `Before Rendering Transparents`，其全屏处理时云尚未绘制，只处理已有颜色/深度。
- **项目约束或修正**：只读分析，未改 Shader 或注入点。透明云随后与已雾化背景混合，可能受间接视觉影响，不等于云表面被第二次直接雾化。
- **验证证据**：转录给出了调用名、队列、注入点和路径；两次交付同结论，未构成第二次验证。
- **未验证项/回退**：没有 Unity 运行画面对照，截图在转录中无法独立复核；实际活动 Renderer、Fog Keyword、透明深度及叠加外观待验。无代码改动需回退。

## 6. Main：云海文章分析、旧原型接线与体积盒方向

来源：[01a1f3c0-2e56-72b0-b8fe-f36a82746071](../../../../../VA_Worlk_memory/sessions/01a1f3c0-2e56-72b0-b8fe-f36a82746071.md)，仅 2–8、10–21、23–30；截止北京时间 23:53:28。

### 6.1 文章与已有原型的边界

- **项目事实/现象**：用户最初要求接近参考图的云海，随后要求按两篇文章独立实现，最终明确“不要后处理、要3D Noise、能俯视/平视/穿越”。图片只有占位，日报未看原图或 DOCX。
- **分析报告**：第一篇是密度场 Ray Marching、太阳散射/Dual HG、自阴影、多重散射/Beer-Powder、Cloud Map/LUT、半分辨率与时域重投影等完整技术族；第二篇是 `3D Noise + 多层网格 + Graphics.DrawMeshInstanced`，高度 Cutoff/Alpha 混合与偏移噪声伪阴影，不等于沿光积分，也不等于 `DrawMeshInstancedIndirect`。
- **示例代码风险**：报告 `1/2 * High` 的整数除法、未接收 `clamp` 结果、`_offset`/`_offsets` 不一致、每帧重建矩阵/数组/`MaterialPropertyBlock`、只沿Y轴叠层，以及 ShadowCaster 使用 `_MainTex` 与主密度不一致。它们是文档代码审阅结果，不是本工程已复现故障。
- **方案限制**：厚云、山体穿出、空气透视与金色流线分别涉及云体、深度/雾和独立 VFX。天谕/光遇内部技术未有公开源码证据；会话中的混合路线判断只保留为视觉推测，不作为行业事实。

### 6.2 旧全屏原型的使用记录（后续已改变主路线）

报告链路为 `CloudSeaRendererFeature → CloudSeaVolumeComponent → CloudSeaFullscreen.shader`，目录 `Client/Assets/Shader/Scene/CloudSea`；当时静态检查未接入 Renderer Data/Volume Profile。建议给实际使用的 High Renderer 加 Feature，显式绑定 `Hidden/CloudSeaFullscreen`，启用深度纹理；Global Volume 的 Weight=1、Override 和 Enable Effect 均需有效。

- 当时候选 Renderer 为 `Assets/AssetRaw/Settings/URP-Battle-High-Renderer.asset`，另有 Mid/Low；报告 High 管线已开 Depth Texture。
- 世界Y高度参数，不相对相机；先调高度、密度、Coverage，再调形状/细节、颜色/主光和远景淡出。报告初始建议如下，**没有画面验收，不是通用预设**：

| 参数组 | 建议初值 |
| --- | --- |
| 体积/采样 | Base Height=35、Top Height=95、Density=0.08、Max Distance=1200、Step Count=96 |
| 形状 | Noise Scale=0.012、Detail Scale=0.045、Coverage=0.48、Detail Strength=0.42、Edge Softness=0.18 |
| 风 | Wind=(0.7,0,0.25)、Wind Speed=3 |
| 色彩 | Cloud=(0.62,0.78,0.90)、Ambient=(0.16,0.30,0.42)、Sun=(1,0.82,0.58) |
| 散射/远景 | Sun Intensity=4、Phase Anisotropy=0.6、Silver Lining=1.5、Horizon Fade=0.35 |

- 报告从 `-RenderSettings.sun.transform.forward` 读太阳方向，无太阳时回退 `Vector3.down`；只处理 Base Camera，不单独处理 Overlay、Preview、Reflection。
- 旧原型使用程序化 `ValueNoise3D`，尚无外部3D贴图、光线自阴影、Cloud Map/LUT、半分辨率、时域重投影和完整透明排序。不能把“给出用法”当成接线或效果已验证。
- 消息25报告 High Renderer 已出现另一条未提交 Feature 接线，与较早“未接入”状态不同；来源没有给出独立运行确认，保留为当时磁盘状态报告。

### 6.3 当日最终方向与缺口

- **项目约束或修正报告**：消息28改为世界空间3D体积盒、MeshRenderer 与体积 Shader；盒内部沿相机射线采样 Shape/Detail Noise，场景深度截断；计划保留参数并解除旧全屏 Feature，防止两条路线同时生效。
- **实现进度报告**：消息29称 `CloudSeaVolume` 自动生成体积盒、材质采用背面射线步进，准备检查 Unity2022.3/URP14 的 Texture3D 宏、深度采样、资源生命周期和旧引用；这是进度声明，未有完整交付结论。
- **根因/阻碍**：消息30指出工程被现有 Unity 进程锁定，再开同工程 batchmode 被拒绝；拟用对应程序集做独立 C# 编译、Shader 属性/宏静态检查。
- **验证证据**：窗口内没有该轮最终 C# 编译、Shader 编译、GameView、穿云、参考图匹配或性能结果。Cloud Map/LUT、自阴影、双HG、多次散射等在前文属于实现计划，不能全部标成已验功能。
- **未验证项/回退**：以最终体积对象和实际活动 Renderer 重新核对接线；确认旧 Feature 是否已解除、对象禁用/销毁是否释放资源，验证外部/内部视角、深度、排序与主光。回退保留原脏改动并按任务差异恢复云文件和接线；没有已验证回退方案。次日消息严格排除。

## 7. Main：PureNature Shader 的最终适配状态

来源：[01a1f3c9-2490-78b1-9741-6c958d137d68](../../../../../VA_Worlk_memory/sessions/01a1f3c9-2490-78b1-9741-6c958d137d68.md)，9–22、24–33。完整资源迁移见 [工具 Profile](../../../../ToolDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-19.md)。

- **项目事实/现象**：`CloudsVolume` 是多层网格透明云的 MonoBehaviour，不是 URP `VolumeComponent`；目标 `Assets/AssetRaw/Scene/PureNatureClouds`。源层绘制同时走单独绘制与整组 Instancing，存在重复路径。
- **修正**：绘制路径择一、GPU Instancing 配置与字段对齐、MPB 传高度；最终两张噪声图恢复源 mipmap 开关，保留目标 Unity2022 导入格式和平台压缩。
- **根因与数值修正**：隔离编译对散射 `pow` 报潜在负底数；在指数计算前钳为非负。来源解释正常高度公式应非负，极端参数需要保护；并未报告实际 NaN 场景复现。
- **验证证据（报告）**：Unity 2022.3.62f3 / URP14.0.12 隔离导入完成；二次导入正常退出，Forward/ShadowCaster/DepthOnly 指定变体 `ok=1`，原负底数诊断消失。
- **未验证项/回退**：主场景未修改，GameView、源/目标视觉A/B及设备未验；早期“除脚本外逐字节一致”已被后续 Shader 和 Importer 改动更新，不再作为最终全包等价证明。回退需一起还原组件、Shader 与噪声 Importer。

## 8. 规则候选与适用边界

不修改正式 CORE。废弃轴同步、跨Pass、变体报告和同输入A/B已有 CMP-01、ORG-03、CTL-02、VAL-03 表达，只引用原ID。

- **项目候选：NBShader 混合参数化及 Unlit 定向裁剪**。证据仅静态清单和分支结构；先补透明矩阵、运行时切Lit排查、目标平台构建与设备数据，未满足前保持现状。
- **项目候选：云体完整验收矩阵**。用户要求明确，但当日只有进度；补最终源码/接线确认、编译和穿云画面后再进入功能维护文档，不能据此宣布跨项目方案正确。
- **项目候选：散射数值保护**。隔离编译诊断消失有报告，正常参数等价和极端参数视觉仍缺证据；不扩展为任意 `pow` 统一钳零规则。
<!-- END automation:ta date:2026-11-19 layer:PROFILE -->
