<!-- BEGIN automation:ta date:2026-12-02 layer:PROFILE -->
# ProjectACGMain2 Gamma UI 与角色 Mask 记录｜2026-12-02

> 类型：PROFILE；项目目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。以下仅记录指定 sessions 的 12 月 2 日消息；源码、编译、测试和画面结果均为会话报告，本次日报未复核工程文件。可迁移方法见[渲染分类与构建证据方法参考](../../../references/CodexDaily/Development_Reference_2026-12-02.md)；规则引用 [Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-03`、`ARC-04`、`VAL-01`、`VAL-02`、`VAL-03`。

## 1. Gamma UI Shader LOD 与 World Space 血条颜色

来源：[01a234d9-f8a7-7ee1-a0fd-a147d7951981](../../../../../VA_Worlk_memory/sessions/01a234d9-f8a7-7ee1-a0fd-a147d7951981.md)，消息 2–22，11:43–14:50。

**项目事实/现象**：会话报告 `GammaUIShaderLodController.cs` 在 `QualityModule.OnInit()` 持有指定的 19 个 Gamma UI Shader 并设置 `maximumLOD`：Editor 为 200，Player 为 100；`GammaTMPMobile` 与 `GammaTMPMobileDistanceField` 是 Player LOD 100 仍保留普通相机 Pass 的例外。LOD 选择已有 SubShader，不等同于构建裁剪或纹理降级。该数值和清单未由本次日报重新读取源码。

会话检查 `MonsterHeadHpBar.prefab` 为 World Space Canvas、Layer 10，Image 使用 `GammaUIDefaultScene.mat`。当时 Shader 的可见 Pass 是 `UniversalForward`，但颜色路径按 Gamma 数值输出；会话判断这与工程 Linear 场景颜色目标不匹配，可能导致偏色。场景相机绘制的血条仍进入场景后处理，修正颜色空间不能自动避开曝光、调色或 Tonemapping。

**根因/项目约束或修正**：会话报告已将 `GammaUIDefaultScene.shader` 的 RGB 计算改为线性输入相乘并预乘 Alpha 输出，并把 Pass `Name "GammaUI"` 改为 `"SceneUI"`，保留 `LightMode = UniversalForward`。改名用于减少误导；渲染路径仍由 Pass Tag/相机过滤决定。`GammaTMPMobileScene` 的模式调整仅作为建议，没有报告当天已修改。普通血条如改为世界锚点投影到 HUD，图形应由 HUD Canvas 在场景后处理之后绘制；同时需单独决定遮挡策略。

**验证证据**：`git diff --check` 和静态修改检查为会话报告；未报告 Unity 编译、实际颜色对比或后处理 A/B。会话提出通过战斗相机投影锚点并以限定墙/地形层的 `Physics.Raycast` 隐藏整条血条；这是实现建议，未报告落地或运行验证。

**未验证项/回退**：需在项目 Linear 色彩空间检查纹理/顶点色/材质色输入、预乘混合、Mask/Alpha Clip、Scene/Game 视图，以及场景后处理前后的颜色。屏幕 HUD 的射线遮挡需要 Collider、明确遮挡层并排除目标自身；若要求墙体逐像素遮挡，应改做深度比较。会话当天没有这些验收结果。

## 2. 角色后处理公共 Mask、禁用补画回退与深度问题

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 166–309，11:44–23:53；其中新 Stencil 实施只纳入至消息 309 的进度状态。

**项目事实/现象**：角色/场景后处理分离默认为关闭；会话报告此前 47 项兼容性测试通过，但用户扩大到角色、怪物、枪械后提出重复角色遮罩开销。Bloom 和调色使用同一分类规则时，先合并重复遮罩；随后会话报告 Unity D3D11 隔离测试 53 项通过，覆盖 HDR/LDR、旧曝光、Panini、MSAA、透明混合、Layer 和多相机切换，且共享/独立路径输出一致。该隔离测试没有覆盖用户现场 Renderer Feature 组合。

用户现场看到角色跟随场景调色。会话诊断称当时角色 Mask 全白，`ZTest Equal` 未绘制角色、`Always` 才能画出轮廓；Bloom Mask 复用条件未启用，实际走独立角色 Mask。关闭 `NB Post Process` 后遮罩恢复。会话将问题定位到其全屏 Shader 有 `ZTest Off`、此前未显式关闭 `ZWrite`，推断全屏 Pass 改写了相机深度，导致后续角色遮罩深度测试失配。

**根因/项目约束或修正**：会话报告在 `NBPostProcessUber.shader` 加入 `ZWrite Off`；隔离 Unity 导入编译通过，主工程大厅画面未复验。用户随后要求把分类 Mask 接入正常角色渲染，并明确禁止公共 Mask 不可用时额外重绘几何补 Mask。

公共路径的会话报告实现包括：角色本体及眼睛/眉毛、头发 Fringe/FringeOuter、可见 Outline 在各自可见绘制输出 Mask；保留 `UniversalForward` 并在同一颜色 Pass 中写 MRT，不增加只画 Mask 的 Pass。未支持/不可用时不补画：角色独立调色与角色 Bloom 权重按项目逻辑禁用或回到场景权重；HDR 特效颜色捕获是独立 RGB 路径，不应与角色覆盖 Mask 混为一项。会话报告在更改后 Mask 采用 R 通道并限制在兼容的 Forward/Base Camera/MRT 等路径；用户要求不要把 `LayerMask` 作为已分类 Shader 的门槛，分类以 Shader 输出约定为准。精确实现范围和条件应以会话当时 Main2 分支为准。

**验证证据**：会话报告静态扫描、`git diff --check` 与 OpenSpec 校验通过；修正公共 Mask 不可用时的补画逻辑后，测试 Shader/测试用例也有更新。另报告过 RendererFeature 关闭 Mask 后未恢复绘制目标的缺陷，修正 `RenderObjectsPass` 状态后静态检查通过。除此之外，代码进入 Unity 当前编译、Editor 测试、Frame Debugger、正式场景画面和手机性能的结果均未得到有效确认；旧 `Editor.log` 早于最终修正，不能作为通过证据。

**未验证项/回退**：项目仍需在真实大厅/战斗 Renderer Feature 组合中检查角色 Mask、透明头发/眼睛、描边、关闭/启用状态和深度遮挡。公共 Mask 不可用时不允许隐式重绘；设备能力不满足会停用角色分离，应确认可接受的场景权重结果。会话估计 Mask 附件写入/带宽可能是成本，但没有手机帧时测量。

## 3. Stencil Binary 可切换方案（候选，未实现）

来源同上，消息 292–309，22:08–23:53。

**项目事实/现象**：用户询问 OpenGL ES 2.0 兼容。会话判断当前公共 MRT 路径依赖 MRT、独立附件混合和 `#pragma target 3.5`，因此 ES2 不支持，ES3 也须检查独立混合能力。用户要求不能用额外角色绘制补 Mask；之后提出添加一套可切换 Stencil 方案。

**根因/项目约束或修正**：Stencil 只能保存二值像素分类，不等价于 MRT 的半透明覆盖率。会话指出角色脸、眼睛、刘海已有 Stencil 规则，不能直接复用或覆盖其位；若做可选路径，建议在正常角色绘制中写独立分类位，并在后处理清理模板前转成现有公共 Mask，继续沿用 Bloom、双 LUT 与 Panini 消费链。用户给出的外部文章示例中，`Pass Keep` 不会写入新值，写入需正确的 `Replace`/`WriteMask`；绑定已有深度模板时需保留内容（`Load`），不能用 `DontCare` 假定原 Stencil 仍在。会话还指出 `_CameraOpaqueTexture` 不一定包含透明头发/眼睛，且 SMAA 时序可能清理模板。

**验证证据**：截至窗口最后一条相关进度（23:53），只完成源码/架构调查；明确把新模式定位为可切换的 `Stencil Binary`，保留 MRT 默认，不新增几何重绘回退。尚无实现、编译、画面或性能证据。

**未验证项/回退**：待实现前先确认空闲 Stencil 位、所有可见与 RendererFeature Pass、相机模板附件生命周期、SMAA/后处理消费时序、MSAA/相机堆叠和效果开关，再做 MRT/Stencil 切换 A/B。半透明边缘的二值误差属于方案限制；若无法在不破坏已有 Stencil 语义下稳定保留分类，应维持 MRT 并关闭不兼容设备上的角色分离。
<!-- END automation:ta date:2026-12-02 layer:PROFILE -->
