<!-- BEGIN automation:ta date:2026-12-03 layer:PROFILE -->
# ProjectACGMain2 角色后处理与深度记录｜2026-12-03

> 类型：PROFILE。目标为 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`；URP 包路径在会话中为 `Packages/com.unity.render-pipelines.universal@14.0.12/`。仅采用北京时间 12 月 3 日消息。长会话元数据当前指向 C 盘 `bloom-source-weights-recovery`，但窗口内多次明确实际实现位于 D 盘 Main2；两份 checkout 不合并。
> 证据口径：用户文字反馈是直接可见的反馈；源码、构建、日志、截图判断均为会话中 Codex 的报告。本次没有读取工程源码、截图、文章原件或日志，没有独立运行 Unity。总览见 [当日总览](../../../../Codex_Development_Digest_2026-12-03.md)，可迁移方法见 [渲染分类与转场参考](../../../references/CodexDaily/Development_Reference_2026-12-03.md)。

## 1. 截至当日结束的角色 Mask 实现

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 441–472，21:22–23:37。

**项目事实/现象**：用户要求不额外绘制角色，并在最后一次方案调整中明确允许先不保证旧 Shader Stencil 值的效果。最终报告保留 `MRT` 与 `Shader Stencil` 两种来源，移除“独立 Stencil（调试）”和“正式绘制 Stencil（实验）”两个旧选项，旧序列化值迁移到 Shader Stencil。这不是当天早期的兼容性保证版本。

**根因**：独立附件分类会重绘角色；专用替代 Pass 虽在同一次正式 Draw 中执行，仍增加 Shader Pass 和变体组织成本。用户最后要求直接改原可见 Pass，因此固定 Stencil 状态进入原 Pass。ShaderLab 固定状态不能仅凭后处理下拉框或普通 HLSL keyword 自动关闭。

**项目约束或修正**：

| 角色 Shader | 最终职责与覆盖 | 边界 |
| --- | --- | --- |
| `Chara_Cloth_V2.shader`、`Chara_Face_V2.shader`、`Chara_Hair_V2.shader`、`Chara_SilkStockings_V2.shader`、`Chara_Skin_V2.shader` | 位于 `Assets/Shader/Character/Chara_V2/`；原可见 Forward、Hair 的 `Fringe/FringeOuter` 及对应 `Outline` 写角色分类位 `0x20` | 五个生产者，不代表全部角色 Shader 家族已接入 |
| `Chara_Eye_V2.shader`、`Chara_Brow_V2.shader` | 比较和写入避开、保留分类位 | 不独立生成 Mask；超出 Face 底层覆盖的眼眉像素可能漏分类 |
| 五个目标 Shader 的 `PlanarShadow` | 增加 `ReadMask 223`、`WriteMask 223`；原 `Ref 0 / Comp Equal / Pass IncrWrap` 保留 | 若原效果依赖 `0x20`，仍可能改变表现 |

- URP 的 `UniversalRendererData.cs`、`UniversalRendererDataEditor.cs`、`UniversalRenderer.cs` 负责来源选择、迁移、中文提示和调度；`Runtime/Passes/CharacterPostProcessStencilPass.cs` 与 `Shaders/Utils/CoreBlit.shader` 负责解析。最终静态报告为 CoreBlit 共 26 个 Pass，唯一 Stencil 解析索引为 25；这是当次实现值，迁移时需重新核对。
- 私有深度复制、角色分类重绘和 `CharacterPostProcessStencil*` 克隆 LightMode 路径报告已移除；角色在原可见 Draw 中写位，再做一次全屏解析。公共 Mask 供 Bloom 与角色调色消费。
- 固定写位即使切到 MRT 或当前不需要 Mask 也可能发生。切换来源只改变后处理取 Mask 的方式，不能当作恢复原 Stencil 行为的开关。
- Face 从原 `_FaceStencilWriteRef` 改为值 `35`，Hair 增加写位，Eye/Brow 改掩码；“未有意修改光照计算”不等于“现有画面不变”。

**验证证据**：22:32 的最终报告称 URP Runtime、Editor `dotnet build --no-restore` 均为 0 警告、0 错误，旧重绘入口扫描与定向 `git diff --check` 通过；Unity 日志报告五个目标 Shader 已重新导入且未见其自身报错。OpenSpec `integrate-shader-classified-character-postprocess-mask` 为 7/9，剩余画面与设备性能。没有原始日志或 Frame Debugger 数据随转录提供，以上均不是本日报重新验证的结果。

**未验证项/回退**：眼眉、头发、描边、透明与遮挡边缘、全部自定义 Stencil 消费者和手机 GPU 耗时未验收；最终版本的完整相机/API/队列支持矩阵未在最终答复重新列全，不把早期版本条件当作最终支持承诺。回退需恢复相互配套的 Shader 状态、URP 路径与序列化配置，仅选 MRT 不足以撤掉固定写位；会话没有可复用的最终回退提交号。

## 2. 被替代方案的失败点与性能判断

来源：同一会话，消息 310–333、351–390、393–440；以下按设计问题归纳，不作为当前启用步骤。

**项目事实/现象**：早期 `StencilBinary` 使用值 `8`（`0x08`，bit 3），曾报告“兼容旧效果、无几何重绘”；用户随后反馈眼睛、眉毛、头发效果错误，并要求回退只留 MRT。后续隔离式方案又出现额外 `RenderLoop.Draw`，用户指出不满足减少绘制目标。

**根因**：

- Face 原值 3、Eye/Brow 的 16、Hair 的材质控制比较、PlanarShadow 的全值比较/递增、逐物体阴影动态 ID 共同使用相机 Stencil。只合并一个分类位或对部分 Pass 加 `247/0xF7`，并不能保护其余原有位。
- 独立 Stencil 先复制最终相机深度，再以原角色材质 Pass 在私有深度模板附件分类；不写颜色仍可能执行原片元着色，隔离成功不能作为性能优化证明。
- `FormalStencil` 阶段使用专用替代 Pass，在同一个 `DrawObjectsPass/RenderObjectsPass` 中优先选择，正常 Draw 不等于重绘。窗口截图被会话解释为 `DrawOpaqueObjects`、`_CameraColorAttachmentA`、`ColorMask RGBA`，区别于额外 `Character Post Process Stencil Classification`。用户亦明确表示先前选错模式。
- 初拟 `0x08` 被发现与特效值 200 重叠；`128` 也不是可随意占用的空位。随后改为 `0x20` 并审计读写者，说明模板位需要以实际使用者为依据。

**项目约束或修正**：

| 阶段 | 方案与结论 | 当日最终地位 |
| --- | --- | --- |
| 15:36 MRT 基线 | 撤掉 Stencil 新增指令/开关，保留正式 `UniversalForward` MRT 输出；不支持时不额外重绘补 Mask | 曾完成中间回退，后来继续改动；不能当作最终工作区状态 |
| 17:09 私有附件 | 保留相机旧 Stencil；默认分类层纠正为 Characters 9，Monster 10 可选；Timeline 实为 18 | 额外角色绘制，最终已移除 |
| 20:43 FormalStencil | 专用替代 Pass 正式绘制写 `0x20`，透明绘制前解析并清位；限定不透明队列 | 最终已合并移除，不能再按旧菜单操作 |
| 22:32 Shader Stencil | 五类 Shader 原 Pass 固定写位，一次全屏解析 | 当前实验版本，旧模板行为没有保真保证 |

Stencil 无法保留 MRT 连续 Alpha 覆盖；Alpha 为零但未 `clip` 的片元仍可能写位。晚画的场景物体覆盖角色却不清分类位，会使 Mask 残留；透明覆盖也不天然衰减二值分类。曾采用前到后排序检查或不透明限定，仍不构成最终像素正确性证明。

**验证证据**：用户的“旧效果错误”“选错模式”“不接受重绘”在文字中可直接确认；各种 Draw 目标、数量（阶段报告约 30/34 Draw Mesh）来自会话对截图的解释。本日报不把截图占位当作亲眼观察，也不把不同阶段数字相加。

**未验证项/回退**：MRT 增加颜色附件写入，Stencil 增加模板写入、深度模板 Store、Mask RT 与解析，MSAA 会改变附件成本；没有目标手机帧耗或带宽数据。不能宣称 Shader Stencil 一定快于 MRT，不能把 Pass 名称或 Draw 总数当作 GPU 时间。公开引擎方案比较属于建议，不是任何具体商业游戏的内部实现证据。

## 3. PerObjectShadow：当日已改，但最后一次迭代未再改

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 351–374、470–472，12:19–15:36、23:35–23:37。

**项目事实/现象**：用户确认禁用 `mesh_hero_100101_shadow_QHigh` 上的 `PerObjectShadowProjector` 后异常消失。会话报告代理缺普通 `UniversalForward` 彩色 Pass；Stencil Renderer 列表为空时使用代理本身，阴影流程把从 2 开始的对象 ID 写到相机模板。

**根因**：共享附件的整字节 Replace/清理有覆盖角色模板的风险。禁用 Projector 同时移除阴影贡献与 ID 写入，因此这个开关实验只缩小问题链路，不能单独证明所有可见异常均由某个模板位引起。第一次“避开 `0x08` 并使用 `0xF7`”修复后来被用户的眼眉/头发回归反馈推翻。

**项目约束或修正**：会话随后把接收者 ID 移至独立屏幕纹理，补齐格式解析、旧 Stencil 清理引用删除、相机缓存释放与全局状态复位。中间报告为 R8/RGBA8 格式路径；最后答复确认 `_StencilRef` 名仍保留，但实际写入接收者 ID 贴图 R 通道，不再表示相机硬件 Stencil。相关实现位于 `Assets/Shader/RenderFeature/PerObjectShadowV2/` 的 C# Pass、Caster Shader 及 Include。

**验证证据**：中间回退报告 URP Runtime/Editor 与 `Assembly-CSharp` 构建 0 错误；23:37 仅对最后一次 Shader Stencil 修改做静态差异说明，称 PerObjectShadow 采样、投影器和 Pass 本轮未改。两者并不矛盾：不能将“最后一次没改”写成“全天从未改”。

**未验证项/回退**：独立 ID 纹理的采样边缘、透明覆盖、资源释放及真实阴影效果没有最终场景证据；固定模板实验与独立 ID 修复应分开审查/回退。用户说代理的 DepthOnly 将移除、PlanarShadow 将关闭，是后续计划，本日报不视为已执行。

## 4. 废弃 LayerMask 与后处理开关

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 334–350，11:05–12:15。

**项目事实/现象**：角色分类已由 Shader 公共 Mask 决定，`Character Layer Mask` 不再被渲染读取；用户要求删除无用控件、提示中文化，又询问 Bloom 与独立调色开关是否重复。

**根因**：过时 UI 控件与底层序列化兼容是两件事。`ColorAdjustments.characterColorGradingLayerMask`、`Tonemapping.characterLayerMask` 仍被旧 Profile 和生成的 Timeline Clip 引用，直接删除字段可能破坏资源或生成代码。Bloom `Use Source Weights` 控制来源权重，`Separate Character Color Grading` 控制独立 LUT/调色，功能不同。

**项目约束或修正**：普通 Volume 和 `TimelineVolumeClipAssetEditor` 移除旧控件，全选/全不选跳过旧字段；底层字段保留隐藏，曝光迁移不再复制它们。角色调色、曲线、曝光迁移和 Timeline 提示/悬停说明中文化。两个效果开关报告主要使用运行时参数，不各自新增关键词轴；Mask 路径会用到 UberPost 已有曝光变体。上层总控仅是建议，没有实现报告。

**验证证据**：URP Runtime/Editor、Timeline Editor 和相关测试程序集报告编译通过，定向空白检查通过；测试只编译未运行。

**未验证项/回退**：Inspector 实际显示、旧 Timeline 求值与迁移行为未验；需要按旧资产验证，保留隐藏字段而非批量重建旧 Clip。规则关联：[Timeline 模块 CORE](../../../../TimelineDevelopment/README_Tech_TimelineDevelopmentRules.md) 的 `TML-CMP-01`，[Shader 模块 CORE](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`，不另建重复规范。

## 5. 用代理 DepthOnly 替代脸部深度的有限条件

来源：[01a23a09-c78c-71c2-b4f2-388dcc5d3891](../../../../../VA_Worlk_memory/sessions/01a23a09-c78c-71c2-b4f2-388dcc5d3891.md)，消息 2–9，11:55–12:09。

**项目事实/现象**：用户询问 100901 QHigh 的 `mesh_hero_100901_shadow_QHigh` 是否可替代 `Chara_Face_V2` 的 DepthOnly。会话静态报告：脸在代理生成候选中，排除眼睛、眉毛、眼影与表情材质；代理和角色位于 Layer 9，代理 Shader 有 `LightMode=DepthOnly`。

**根因**：共享 Shader 的全局 Pass 删除会影响没有代理的其他角色。Face 深度处理溶解偏移/裁剪，而代理只有代理网格位置与屏幕抖动，且不保留 BlendShape；静态外形覆盖不能保证动画/溶解深度一致。

**项目约束或修正**：建议仅对 `Assets/AssetRaw/character/hero/100901/mat/mat_hero_100901_face_QHigh.mat` 调用 `Material.SetShaderPassEnabled("DepthOnly", false)`；示例流程为加载材质、`Undo.RecordObject`、设置、`SetDirty`、`SaveAssets`，再用 `GetShaderPassEnabled` 及 `disabledShaderPasses` 回读。所有共享该材质的 Renderer 都需代理覆盖，相机包含 Layer 9，并按该会话建议保持 Depth Priming Disabled。没有证据表明示例已运行或材质已修改。

**验证证据**：仅会话中的配置/源码核对与示例，没有 Unity A/B。

**未验证项/回退**：检查脸部表情、溶解、侧面、角色换装与画质档；若覆盖不合适，设回 `true` 并保存。此建议只针对这套代理配置，不能推广为所有角色删除 DepthOnly，也不能与另一会话的代理后续删除计划混为已实施事实。

## 6. Profile 候选与下一步

- 共享模板位审计、生命周期和定向清理已由 [Shader 模块 CORE](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ARC-04` 与 [共享 Stencil 与渲染时序参考](../../../references/renderer-feature-stencil-and-timing.md) 表达。本例补充失败证据，不新增 CORE；最终实验明确放弃旧效果保真，不能成为默认生产模板。
- “Face 可替眼眉分类”候选：100101 Face 虽为一个 Renderer，报告有 7 个材质槽（Face/Eye/Eyebrow/EyeShadow/EyeBlend/两组 Emotion），同 Mesh 不保证同 SubMesh 覆盖。验证需覆盖正侧面、表情、外扩轮廓与不同角色。缺口是像素级 Mask 对照。
- “原 Pass Stencil 可替 MRT”候选：证明了会话所报无独立角色重绘的结构，但仍缺全部模板兼容、透明语义和设备测量；只留 Profile。
- 文中方案解析曾遭中文路径编码失败，最终文章内容仅在会话中被转述：`Pass Keep` 不写新值、全屏 DrawMesh 不等于重绘角色、`DontCare` 不保证保留目标。原文未由本日报读取，不能背书文章全部论断。
<!-- END automation:ta date:2026-12-03 layer:PROFILE -->
