<!-- BEGIN automation:ta date:2026-12-26 layer:PROFILE -->
# ProjectACGMain2 渲染与角色 Shader 记录｜2026-12-26

> 类型：PROFILE；工程为 `D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client`。以下源码检查、构建、截图、离线编译和回放结果均为指定会话中的报告，本轮仅核验会话文本，未读取项目源码、报告附件或运行 Unity/设备。时间均为北京时间。

## 1. 来源与状态

| 来源会话 | 本日消息 | 主题 |
| --- | --- | --- |
| [01a2b1ac-7394-7292-8e12-d564c3927905](../../../../../VA_Worlk_memory/sessions/01a2b1ac-7394-7292-8e12-d564c3927905.md) | M2–15；M1 环境注入排除 | 大厅/战斗深度调度与 DepthOnly |
| [01a2b1cf-2515-7840-a0f4-7538c8d717ea](../../../../../VA_Worlk_memory/sessions/01a2b1cf-2515-7840-a0f4-7538c8d717ea.md) | M2–21；M1 排除 | 透明深度移除、Receiver ID 与代理 |
| [01a2b204-f99a-7940-b1e0-1a837e752ca8](../../../../../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md) | M2–34；交接 M9/20/29、UI 标记 M24/35、M1 排除 | Pass/参数清理、SRP Batcher、半精度进行中 |
| [01a2b21b-32b4-7a80-8b60-d84476c21c32](../../../../../VA_Worlk_memory/sessions/01a2b21b-32b4-7a80-8b60-d84476c21c32.md) | M2–13；M1 排除 | Captured TAA 多余 CopyColor |
| [01a2b228-204d-7a70-aa25-5824ffce6263](../../../../../VA_Worlk_memory/sessions/01a2b228-204d-7a70-aa25-5824ffce6263.md) | M2–11；M1 排除 | F2280 头发双 Pass、寄存器与离线对照 |

## 2. 深度图生产与消费者时序

- **项目事实/现象**：大厅 HighFidelity 开启相机深度，启用 `PerObjectShadowFeature`，Depth Priming 关闭；截图约 `2303×1295`、6 次深度 Mesh Draw。大厅特性运行于 `AfterPrePasses`，战斗运行于 `AfterOpaques`；两边都请求深度、CopyDepthMode 相同。战斗截图顺序是 `DrawOpaqueObjects → CopyDepth → PerObjectScreenSpaceShadow`。来源：depth M5/8/11。
- **根因**：会话对 URP `14.0.12` 的检查报告认为，早期 Pass 请求深度迫使大厅预先生成 `_CameraDepthTexture`；战斗可等不透明绘制后复制。早先“角色 Shader 采样深度会自动触发 Prepass”的解释在 M11 被明确修正。采样消费者、深度生产者、输入声明和执行时机是不同环节。
- **项目约束或修正**：这条大厅路径不需要再安排同用途的普通 CopyDepth；不能直接用 opaque 后 CopyDepth 替换早期深度。仅改 `Name "DepthOnly"` 不等于删除 `LightMode="DepthOnly"` 的匹配能力。删除整个 Pass 可能使早期深度图缺少角色；战斗该帧没有用到它也不能证明大厅无需它。来源：depth M8/13/15。
- **验证证据**：只有会话报告的配置/源码分析与截图解释，没有 GPU 净收益测量，也未识别全部 6 次 Draw 的材质。6 次 Draw 不足以判断预通道是否值得移除。
- **未验证项/回退**：战斗 opaque 中启用 DepthRim 的角色是否读到当帧深度仍待核查。当天另一会话随后实际删除角色 Pass，不能继续把“建议保留”写成当日最终状态；应对最新包复查角色深度、遮挡、阴影与边缘光。回退建议是按修改基线恢复所需 Pass/时序，未执行回退。

## 3. 透明深度专用链路移除

- **项目事实/现象**：用户要求移除 `PerObjectShadowFeature` 的 `Enable Transparent Depth Prepass`。该开关不仅是 Inspector 字段，还控制额外透明深度绘制；阴影体积读取其结果进行裁切。来源：shadow M4–10。
- **根因**：仅隐藏面板会保留运行时 Pass、全局采样和资产序列化依赖，无法完成链路删除。
- **项目约束或修正**：会话报告已移除专用额外深度 Pass、阴影采样引用、角色专用 Pass 和 Renderer 旧序列化字段；两个截图全局名报告无源码残留，但导出文本未提供名称，不补写。生成版 `Assembly-CSharp.csproj` 的已删除脚本引用也为本地编译同步清理。
- **验证证据**：C# 编译报告 0 错误、存在既有警告；修改源码 `git diff --check` 通过。资源配对检查通过，但全资源检查因 7 个无关 `.meta` GUID 已变化而未完整通过。
- **未验证项/回退**：Shader 变体编译、透明头发与阴影交界、场景画面未复验。不能把 C# 编译当作渲染验收；必要时恢复整条专用生产/消费链，而非只补一个开关。未改动那 7 个无关 GUID 的结论属于会话报告。

## 4. Receiver ID 的真实用途和自阴影代理限制

- **项目事实/现象**：`PerObjectShadowStencil` 名称沿用旧叫法，实际 `ZWrite Off`、`ColorMask R`，向独立单通道颜色纹理写接收对象 ID；不是硬件 Stencil 写入，也不是相机深度写入。片元利用 `_CameraDepthTexture` 剔除遮挡，后续阴影体积用 ID 限制作用对象。截图 `(7)` 是 Pass 索引。来源：shadow M13。
- **根因修正**：M16 根据 123 个 Prefab 的 `m_StencilRenderers` / `m_StencilRendererRoot` 为空推断回退到完整角色；M19 追到实际 `100101` Prefab 后撤回，截图匹配的是已有 ShadowProxy。QHigh 为 63,622 顶点、84,633 三角形；QLow 为 34,875 顶点、39,779 三角形。代理只合并并剥离 UV/法线/切线，没有证明做过减面。
- **项目约束或修正**：同一代理参与 ShadowMap 与 Receiver ID，意味着重复提交几何，不代表重复分配 Mesh。M19 推荐降到一万面并推算约 88% 面数减少，随后 M20–21 因用户指出自阴影问题而收回该推荐。自阴影精度依赖原始几何；可讨论独立环境投影代理，但不能将其替换所有自阴影几何。
- **验证证据**：仅会话报告的 Prefab/网格计数匹配；没有减面实现或性能 A/B。独立颜色 ID 图与已删除的透明深度链路不同，后者删除不意味着前者可删。
- **未验证项/候选**：角色直接采样自身 Shadow Atlas、取消 Receiver ID 绘制只是候选；多角色隔离、遮挡、自阴影和环境阴影协议尚未验证。本轮不能借用其他 checkout 的方案证明 Main2 已实现。

## 5. Chara_V2 功能删除与固定策略

- **项目事实/现象**：范围限 `Assets/Shader/Character/Chara_V2` 根目录 11 个 Shader：Brow、Cloth、Eye、EyeBlend、EyeShadow、Face、Hair、HairShadow、SilkStockings、Skin、Unlit；不包含 Gun_V2、Monst_V2。按截图移除 `DepthOnly` / `PlanarShadow` 目标 Pass；有效目标集中于 Face/Hair/SilkStockings/Skin/Unlit，Cloth 已有本地清理。没有有效 `DepthNormals`，4 个注释模板被纳入清理。chara M3–5 为执行进度，hair M9/11 另报告当前分支已删除旧抓帧中的 DepthOnly/PlanarShadow。
- **根因/动机**：用户明确要求参数和逻辑一起去掉；处理对象包含 Properties、CBUFFER、宏、关键字/变体、include 和实际计算，不能只隐藏 Inspector。功能移除属于有意表现变更，不能宣称行为完全不变。
- **项目修正**：chara M13 报告完成最终颜色渐变、特效平行光、间接漫反射模式切换、背光补偿、Rim 模式/DepthRim 分支、逐对象阴影模式控制的清理；Face/Silk 残留渐变 include 删除。固定结果如下。

| 项目 | 固定策略 |
| --- | --- |
| Rim | Fresnel |
| 逐对象阴影 | Cloth/Silk/Skin = Off；Face = POSOnly；Hair/Unlit = Both |
| 间接漫反射 | Cloth/Hair/Silk = 平面；Face/Skin = 体感 |
| Cloth Specular AA | 高/低配始终执行 `FilterCharacterRoughness`；删除 Inspector 开关和两处 CBUFFER 字段（M17） |

- **验证证据**：参数残留、括号、diff 检查报告通过；仓库 harness 有两个既有文档入口问题。Unity 导入、Shader 编译、场景视觉均未复验。
- **未验证项/回退**：主流材质默认值不能代表全部材质，少数非主流设置可能变化。hair M10/11 在较早时点观察到 `100101` 使用 DepthRim，晚间固定 Fresnel 的清理可能与该状态冲突；两份会话并列记录，不能替用户判定最终画质。需要以最新源码和新包重新验收；保留修改前属性/逻辑基线供定向恢复。

## 6. SRP Batcher 与精度收窄

### SRP Batcher 静态审计

- **事实/根因**：chara M22–25 报告 11 Shader 的材质参数基本集中于 `UnityPerMaterial`，高低 LOD 与 Forward/MotionVectors/Outline 基本复用布局，未发现必须重排字段的明确结构性问题。这只是静态兼容候选。
- **项目约束**：`CharacterRedTint.cs`、`CharacterDeath.cs` 等使用 `MaterialPropertyBlock` 实现逐角色泛红、死亡/溶解；即使 Shader 结构兼容，相关 Renderer 仍可能不入批。SRP Batcher 主要降低 CPU 状态设置成本，不自动减少 Draw Call，不能为入批破坏逐角色效果。
- **旁支问题**：会话诊断发现 Hair 第 318 行 `#pragma shader_featur_fragment _DOUBLE_SPECULAR_ON` 拼写错误；另一个 Pass 拼写正确。修正可能启用额外变体并改变画面，故未作为纯批处理修复执行。
- **验证/未验证**：本次审计未改 Shader；未取得 Unity Inspector 的实际不兼容原因，Frame Debugger/真机批处理未验。BatchMode 受已打开主工程影响，隔离导入也未完成；`Client/Temp/SrpBatcherAuditProject_20261226` 及 `_v2`、`_v3` 因清理策略阻断保留，不在日报任务中处理。

### 半精度任务截至午夜仍在进行

- **事实/约束**：用户 M26 指定函数内部也评估 `float → half`，但 UV、深度、顶点与位置计算保留 `float`。M32–34 报告先完成 Eye/Brow/Shadow/Unlit 局部收窄，其余家族仍待合并和统一检查。
- **修正**：公共 helper 的死亡遮罩 UV 旋转和 Fresnel 世界位置参数被发现已有半精度风险，报告改回 `float`；其他 Common 函数还被 Gun、怪物、场景 Shader 共用，不能把目标范围扩散到这些调用方。
- **验证/回退**：截至 12 月 26 日 24:00 没有完成整体合并、目标 Shader 编译、画面或 GPU 收益验证的消息。次日结果不纳入。本日不写“11 Shader 全部半精度改造完成”；坐标边界和共享调用应按类型差异回退，实际回退未执行。

## 7. Captured TAA：去掉冗余 Color 输入

- **项目事实/现象**：关闭 Opaque Texture 后仍有 CopyColor。`CapturedTaaFeature.cs` 的 ResolvePass 原请求 `Color | Depth | Motion`；TAA 当前色来自 `cameraColorTargetHandle` 经自身 Blit，Shader 消费 `_TaaCurrent`、`_TaaHistory`、深度和运动向量，不读 `_CameraOpaqueTexture`。来源：taa M4/8。
- **根因**：URP 根据已入队 Pass 的 Color 输入汇总自动插入 CopyColor；TAA 自己的 `Blitter.BlitCameraTexture(cmd, source, s.input)` 与此是两次不同拷贝。`BlurOutlineRendererFeature` 曾列为可能来源，用户 M9 明确本帧来源是 Captured TAA，不应把 BlurOutline 写成已确认根因。
- **修正**：M13 报告只改为 `Depth | Motion` 并同步 README。大厅 Renderer 的 Intermediate Texture 为 Always，是当时判断去掉 Color 后仍保留中间颜色目标的前提；不能自动推广到其他 Renderer 配置。
- **验证/未验证**：diff 检查通过，未在 Unity 编译或用 Frame Debugger 确认 CopyColor 消失、TAA 画面和 GPU 时间。Changed harness 因嵌套入口、旧链接、无关 GUID 等问题并在资源一致性检查卡住后中止。若其他 Pass 仍请求 Color，CopyColor 仍可能存在；如颜色目标或表现回归，应恢复原输入声明后重查资源需求。

## 8. F2280 头发优化：离线指标与回放结果分开使用

- **项目事实**：hair M4–11 报告两份 JSON 对应 EID 904 VS/FS；原始 GLSL 统一 LF 后 SHA-256 与报告一致。来源标注小米 15 Ultra / Adreno 830、大厅 HighFidelity、F2280；Mali-G78 仅为离线编译目标。完成 80 组 FS、8 组 VS 离线对照，无工程源码修改。

| Pass | 三角形提交 | 会话标注 GPU 回放耗时 | 全帧占比 | 颜色变化像素 |
| --- | ---: | ---: | ---: | ---: |
| Fringe | 23,092 | 1.143 ms | 7.75% | 52,784 |
| FringeOuter | 23,092 | 0.525 ms | 3.56% | 75 |

两层合计 1.668 ms / 11.31%。以上计时按该会话标注保留，本轮不能独立核验回放上下文；不可与 RenderDoc 工具会话中的 **PC 回放 EID904 = 2.884 ms** 混用。75 是最终颜色差异，不是实际片元调用数或可直接删除的成本。

- **根因候选**：FringeOuter 重复提交整套网格但主要影响眼眉附近；片元同时保留调试、抖动/溶解、附加灯、虚拟灯、多高光等路径。该帧相关参数为零不代表其编译资源成本为零。Mali 静态 LS/寄存器压力高于采样，但不能直接等同 Adreno 瓶颈。

| FS 对照 | 主层 LS / 溢出 | 外层 LS / 溢出 |
| --- | --- | --- |
| 原始 | 153 / 136 B | 167 / 172 B |
| 仅移除调试 | 141 / 122 B | 145 / 122 B |
| 仅关闭发尾高光 | 151 / 150 B | 156 / 132 B |
| 仅移除附加/虚拟灯循环 | 99.2 / 112 B | 99.2 / 90 B |
| 常态移除调试、抖动、溶解裁剪 | 102 / 94 B | 109 / 90 B |
| 再限定 Fresnel Rim | 71 / 78 B | 78 / 62 B |
| 再限定无附加/虚拟灯 | 32.5 / 36 B | 46.2 / 36 B |

原版两层均 64 工作寄存器、50% 线程占用、4.5 纹理周期，ALU 分别 48.5/49.13。单关发尾高光的主层溢出反而增加，说明不能按源码删除量推断收益。VS 插值简化候选报告 Varying LS 从 14 降至 11。

- **实现候选**：先评估发布调试裁剪、普通状态与死亡/溶解状态分离；再评估仅眼眉相关发束的外层网格、独立轻量着色、按场景裁掉灯循环和材质半精度。保留主高光、法线与阴影，不把静态指标改善写成性能保证。
- **验证证据**：四组片元替换候选报告本帧颜色与角色遮罩逐像素一致；深度附件读回全零，因此深度/模板等价未确认。`100101` 后来从 Fresnel 改 DepthRim、阴影模式 3 改 2；模拟 DepthRim 后有 10,510 颜色像素改变，不能全局删深度边缘光。
- **未验证项/回退**：旧抓帧与当前已删 Pass 的源码不同，早深度剔除条件可能变化；最新包、其他角色、动画、效果状态、深度/Stencil 和真机 GPU 均待重测。实验副本不回写工程，候选只能在保留基线后分项实施。

## 9. 规则候选与阅读入口

本日不升级 CORE。资源时序与 Pass 行为继续引用 Shader 入口的 `ARC-03` / `CMP-01`，几何与跨 Pass 语义引用 `ORG-03`，编译、视觉和变体门槛引用 `VAL-01`～`VAL-03`：[README_Tech_URPShaderDevelopmentRules.md](../../../README_Tech_URPShaderDevelopmentRules.md)。

待验证候选：接收代理实际绑定审计、自阴影与环境投影几何分离、Shader 兼容与 Renderer 入批分项报告、功能删除后新包回归、精度按数值域而非文件批量替换。可迁移排查步骤见 [Development_Reference_2026-12-26.md](../../../references/CodexDaily/Development_Reference_2026-12-26.md)；工具端的映射/计时差异见 [Development_Profile_2026-12-26.md](../../../../ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-26.md)。
<!-- END automation:ta date:2026-12-26 -->
