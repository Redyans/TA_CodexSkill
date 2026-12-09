<!-- BEGIN automation:ta date:2026-12-04 layer:PROFILE -->
# 2026-12-04 ProjectACGMain2 渲染开发经验

> 类型：PROFILE；当日边界：北京时间 2026-12-04 00:00（含）至 2026-12-05 00:00（不含）。事实仅来自指定 sessions。以下“已实现/通过”均是会话中的报告，本次没有读取项目源码、运行日志、原截图或执行 Unity。

项目归属由当日回答中的 Main2 路径与会话工作目录确定，工程根为 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。遮罩会话元数据工作目录另指向 `bloom-source-weights-recovery` worktree；不能据此把当日回答指向 Main2 的修改归到另一个 checkout，也不能证明两份目录已同步。证据未提供可读会话标题，以下按 ID 引用。

来源 A：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 473–510，排除 480 交接摘要；511 为 510 去掉引用后的重复回答。来源 B：[01a23f31-a46d-7421-aff0-5e418bac9dea](../../../../../VA_Worlk_memory/sessions/01a23f31-a46d-7421-aff0-5e418bac9dea.md)，消息 2–73，排除 38、62 交接摘要；74 为重复末尾回答。通用方法见 [当天 Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-04.md)；规则仅引用 [Shader 模块](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ARC-03`、`ARC-04`、`ORG-03`、`VAL-01`、`VAL-02`、`VAL-03`。

## 1. 屏幕纹理复用：存在候选，没有统一空闲通道

### 项目事实/现象

用户希望把分类 Mask 放入深度 G 通道。会话报告嵌入 URP `14.0.12` 的常规深度副本是 `R32_SFloat`；深度预通道也可能使用深度模板格式。既有资源排查结果如下（A：473–482）：

| 资源 | 当日报告的用途 | 候选与限制 |
| --- | --- | --- |
| `_CameraDepthTexture` | 单通道深度或深度模板 | 没有普通可写颜色 G |
| 相机颜色/不透明颜色 | HDR 优先 R11G11B10 | 通常没有 A；其他格式也未证实 A 可空用 |
| PerObjectShadow 屏幕纹理 | RG8 两路被角色/Timeline 使用 | 此判断属于当天阴影改造前的检查，不能视为后续新链路已复核 |
| `_MotionVectorTexture` | RG 运动、B 物体标记、A 写零且本地消费者未读 | TAA 本来开启时可研究 A；TAA 不满足条件时可能无纹理 |
| `_CapsuleShadowUEFullResolution` | RGBA16F，RG 阴影，B/A 恒一 | 部分大厅配置可研究 B；功能关闭或无投射体时可能绑定默认白图 |
| 相机法线 | Forward A 可能空闲 | 检查的 Renderer 未请求生成，不是现成资源 |

### 根因

“少一张纹理”不等于少数据：同分辨率、无 MSAA、R8 Mask 前提下，R32＋R8 是 5 字节/像素，RG32 是 8 字节，RG16 是 4 字节但损失深度精度。硬件深度附件仍需保留。

### 项目约束或修正

Battle High、Lobby HighFidelity 的报告顺序为“运动矢量生成 → Stencil 解析 → TAA/后处理”。候选做法是解析只写 A，保留 RG/B，消费者改读 A；仍需全屏解析。胶囊阴影可在生成后写 B，但不能在角色采其 RG 时同时把同一资源绑定为 MRT 写目标。不同采样数、初始化、过滤与功能关闭回退都需重审。

### 验证证据

只有源码和保存配置的会话分析；没有运行帧 RT、修改或性能测量。前期“法线 A 候选”已被后续配置检查收窄。

### 未验证项/回退

所有通道复用尚未实施；跨品质、非 TAA 相机与真实带宽未验。保留独立 R8 Mask 是当日建议，不宣称复用已经节省 GPU 时间。

## 2. Scene 预览、透明分类与降级行为

### 项目事实/现象

MRT 和 Shader Stencil 两模式都只在 Game 显示调色。半透明支持、MRT 不支持时是否自动转 Stencil，也是当日问题（A：483–492）。

### 根因

会话报告 `UniversalRenderer.cs` 中两条 Mask 路径均限制为 Game 相机，Scene 相机拿不到公共 Mask。透明分类的另一限制是 Stencil 仅二值，当前解析又在透明队列前；不是打开 Scene 预览即可修复的同一问题。

### 项目约束或修正

- 两处判断已报告改为支持 Scene，相应 Inspector 提示同步更新。使用时还需开启 `Scene → Effects → Post Processing`。
- 眼睛、眉毛覆盖于可见不透明 Face 时可沿用底层分类；超出轮廓的睫毛、透明发梢、薄纱、整人渐隐不能以此保证正确。
- 当前 Eye MRT 按 `_Alpha` 写覆盖率，已有完整角色覆盖不会被透明眼睛降低为半覆盖。真正透出场景的透明优先使用 MRT。
- “不透明 Stencil 解析＋透明正式绘制补 MRT”仅为方案；Eye/Fringe 是提前的自定义 Pass，需重排/协调解析，避免覆盖已有透明 Mask。它仍依赖 MRT。
- 当前模式手动选择：R8 不可用可换 RGBA8，仍属于 MRT；缺 MRT、独立混合或两种格式都不支持时关闭公共 Mask，不自动切 Stencil，也不补画角色。角色独立调色/曝光及 Bloom 分类失效，调色使用场景参数。
- 自动模式“MRT → Stencil → 关闭分离”只提出可行性，未实现；二值退化不等价于透明连续覆盖。

### 验证证据

Scene 修正报告 URP Runtime/Editor C# 编译、diff 检查通过；无 Unity 画面复验。透明与自动降级仅分析。连续 Mask 仍不能从已混合颜色中还原独立角色/背景层。

### 未验证项/回退

Scene/Game 对照、半透明交界、质量和设备能力仍待验证；回退需恢复本次相机过滤改动及原配置，不能把切 Stencil 当作等价视觉回退。

## 3. 新 Shader 接入后处理分离与功能文档

### 项目事实/现象

分类来自 Shader 正式绘制输出，不由 Layer 或材质名称自动决定；新怪物/枪械沿用现有角色参数，不自动获得独立调色组（A：493–500）。

### 根因

颜色、Mask、渲染目标、质量版本和自定义 LightMode 必须一致接入，仅加一个 Shader 输出不足以覆盖所有路径。

### 项目约束或修正

Renderer 选择 MRT 或 Shader Stencil，Color Adjustments 开角色独立调色及字段覆盖，Bloom 开来源权重并设置明显差异。Scene 另开后处理预览。

MRT 普通 Forward 的示例契约为：

~~~shaderlab
// 追加在原有颜色混合设置之后；附件 1 必须确实是公共 Mask。
Blend 1 Zero OneMinusSrcAlpha
ColorMask R 1
~~~

~~~hlsl
#pragma multi_compile _ _CHARACTER_POSTPROCESS_MASK_MRT
// 仅在上述变体下向 SV_Target1 输出；原颜色仍为 SV_Target0。
// coverage：不透明/裁剪存活片元为 1，普通半透明为实际混合 Alpha。
characterMask = half4(0, 0, 0, coverage);
~~~

这是接入片段，不是独立可编译 Shader。R 存场景透射率，白为场景、黑为角色；Alpha 控制向黑累积。关键字由 Renderer 控制，不在材质上常开或改成 local。不透明纹理 A 可能是其他数据，不直接当 coverage。裁剪/溶解、本体/描边、所有质量 SubShader 及构建变体都需一起检查。新 Shader 已使用其他 MRT 附件时，先审计索引。

无既有模板功能的不透明正式颜色 Pass，可参考如下状态：

~~~shaderlab
Stencil
{
    Ref 32
    ReadMask 223
    WriteMask 32
    Comp Always
    Pass Replace
    Fail Keep
    ZFail Keep
}
~~~

已有头发遮挡/眉毛穿透等模板效果不能覆盖为此示例；保留其他位不等于保留旧比较逻辑。只接可见绘制，不无差别加到深度/阴影 Pass。当前固定模板写入在 MRT 模式也不会自动关闭；透明队列晚于解析时不会进入本帧已解析 Mask。

普通 `UniversalForward` 已由当前管线绑定 MRT；新的自定义 Feature/LightMode 还要绑定公共 Mask、配置关键字并保证早于消费。Eye、Fringe、Outline 的既有专门接入不能自动覆盖任意新标签。

### 验证证据

报告把接法写入 `Assets/Shader/Character/Chara_V2/README_Tech_CharacterExposureOutlineMask_V2.md`，并同步后处理 README、美术说明；后三者中的其余文件完整路径未在普通消息中给出。三文档编码、链接、代码块与差异检查通过。全仓检查因已有缺失文件、失效链接、GUID、本地化和权限白名单问题未通过，不等于本次功能已通过仓库验收。

### 未验证项/回退

当天新增接入内容是说明文档，不表示所有新怪物/武器 Shader 已适配。实际接入后用强角色色滤镜查本体、描边、透明和遮挡；回退按资产及 Shader 改动集恢复，不删除无关模板职责。

## 4. 材质调色、实时/离线 LUT 工作流候选：仅完成设计

### 项目事实/现象

用户要求场景/角色各自调色、角色额外调色且保留全屏、实时/离线 LUT、逐场景读取及配套工具。会话报告生成 `openspec/changes/add-material-color-grading-lut-workflow/design.md` 与 `tasks.md` 等设计/行为规格，并通过 strict 校验；未改渲染代码、未测性能（A：501–510）。

### 根因

只把调色加进角色 Shader 后，角色仍会受到全屏场景调色。现有 `LutBuilderHdr.shader` LUT 已包含 Tonemapping，直接移到材质会提前压缩 HDR 并可能再次映射；不能只删除一个 Tonemap 调用而忽略 ACES 工作空间往返。

### 项目约束或修正（设计约定，尚未实现）

| 总模式 | 材质阶段 | 全屏调色阶段 |
| --- | --- | --- |
| 兼容模式 | 保持旧行为 | 公共 Mask＋双 LUT |
| 材质分组调色 | 场景/角色分别采本组 LUT | 共同 Tonemapping 与输出转换；Bloom/AA 可保留 |
| 角色额外调色 | 角色局部 LUT，参数独立 | 保留原全屏调色，仍影响角色 |

一份算法服务七组控制：Color Adjustments、White Balance、Channel Mixer、Shadows Midtones Highlights、Lift/Gamma/Gain、Split Toning、Color Curves。实时与离线共享生成器、编码和采样函数；材质 LUT 输入/输出为线性 HDR，不压到 0–1；曝光、强度作配套常量，仅改曝光无需重烘焙。

离线资源包含纹理、源参数、曝光、色域/范围/版本；场景和角色分别选择“实时”“离线优先”“锁定离线”。离线优先遇到 Timeline/局部 Volume 覆盖时从源参数重建实时结果，匹配后回离线，不在已调色图上重复调色；锁定离线对不支持的动画提示冲突。

场景配置保存执行模式、两组 LUT/曝光/来源及品质/过渡；角色继承所在场景，不逐角色复制 LUT 或材质。展示/Timeline/截图相机允许覆盖，Scene 指定预览场景；材质可继承、关闭或指定离线 LUT，指定默认替换分组。逐相机绑定，卸载释放，异步晚到不能覆盖新场景。

拟议 `TA_Tools → Render → 场景与角色调色` 工作台包含模式/有效来源、实时七组控制、单组/配对/批量烘焙、16/32/64 精度、实时/离线 A/B 与 HDR 差异、过期资源/未接入 Shader/变体检查。重烘焙保留 GUID，失败留旧结果，预览退出恢复临时状态。

默认候选 32³ RGBAHalf 2D Strip：单张 256 KiB，两组 512 KiB；16³ 为 32/64 KiB，64³ 为 2/4 MiB（单张/两组），不含缓存、过渡或旧 LUT。每片元采本组一表，通常两次双线性；不增几何，数量不随角色数增长，参数未变不重建，动画复用工作纹理；七组不分别扩关键字。过渡先混小 LUT，运行时不 GPU 回读，稳定零托管分配只是目标。

实施顺序候选：“同源算法/烘焙工具 → 角色额外调色试点 → 场景接入 → 分组模式 → Timeline、加载与手机验收”。Bloom 分类仍开启时 Mask 不能删；提前调色会改变 Bloom 阈值输入及透明合成，水/折射/屏幕雾需防二次调色。

### 验证证据

只有方案和 OpenSpec 校验报告；没有实际工具、资产格式实现、LUT 误差或设备数据。通用条带采样沿用 [既有 LUT 参考](../../../references/packed-3d-color-lut-sampling-and-debugging.md)，不把该参考视为新系统已实现证据。

### 未验证项/回退

待验实时/离线误差、HDR 范围、ACES 往返、相机隔离、场景卸载/异步竞态、透明/折射/雾、Timeline 和手机 GPU 成本。设计的回退为逐场景返回兼容模式；该入口尚未实现。

## 5. 代理仍有 Tris：关闭视觉与停止提交不同

### 项目事实/现象

`mesh_hero_100101_shadow_QHigh` 在关闭多个效果后仍有面数。会话报告网格 84,633 三角形、63,622 顶点，对应截图约 84.7k/63.7k 差值（B：2–29）。原链路全开可有相机 Depth、Planar、环境 ShadowMap、自阴影 ShadowMap、Receiver ID 五份；对象 ID 列表为空时回退到代理。Self 开启增加约两份代理，统计与两次几何加小体积合成吻合，但未逐事件抓帧确认。

### 根因

`PerObjectShadowProxyCaster.shader` 的 Planar 关闭分支为 `clip(-1)`，不阻止提交；材质仅禁用 DepthOnly，没有禁用 PlanarShadow。若用户实际关的是整个 Feature/全局调度，不能直接把剩余 Draw 归因于此机制。Batches 少 7 也不能推成七份代理。

### 项目约束或修正

真正禁用材质平面 Pass 的 API 是 `material.SetShaderPassEnabled("PlanarShadow", false)`；本段为诊断方法，不是已实施的平面阴影开关修复。

代理 `Name "ShadowCaster"` 用于 `shadowMaterial.FindPass("ShadowCaster")`，自定义 `LightMode "PerObjectShadowProxy"` 避免常规主光自动选中；`cmd.DrawRenderer` 按索引显式调用。Projector 当前指定 `mat_common_shadow_proxy`，不是必然另一个材质；删该 Pass 会使查找失败并跳过，不自动补默认材质。

### 验证证据

以上为会话源码/资源核对及对截图数字的文字分析；本次未读原图。当天前段只读，原残留 Draw 的逐事件归属没有直接证据。

### 未验证项/回退

原图最后一份 Draw 的准确事件、Planar 材质开关联动是否已修复仍未证实。保持代理 Active 不必然产生 Tris，但三条调用链都必须真正停止。

## 6. 共享 ShadowMap 与稳定 Receiver Slot：实现报告及限制

### 项目事实/现象

B：30 起获得完整实现授权；51 报告共享 Atlas、每有效代理每相机一次阴影生成，移除 Receiver ID RT/几何和自阴影屏幕体积合成，角色直接采自己的 tile，环境纹理供场景接收。相机 DepthOnly/PlanarShadow 仍独立计费。

### 根因

原屏幕合成靠对象 ID 防串影；直接删 ID 会裁掉自阴影或污染其他角色。改为各角色采自己的矩阵/tile 后可移除此依赖。两张图合并只容许一套生成参数，不保留两套独立分辨率、范围和写入 Bias。

实现中 CPU MPB 正确但 GPU 全亮，报告定位到 `PerObjectShadowPass.Execute` 写入时相机已剔除。另有 AOT `PerObjectShadowProjector` 引用 `Assembly-CSharp` 工具常量导致编译失败。

### 项目约束或修正

- 角色启用/`OnCameraPreCull` 前保证稳定索引；MPB 仅持 `_PerObjectShadowDirectReceiverIndex`，Pass 上传本相机 `WorldToShadow`、`UvScaleOffset`、`Binding` 和滤波数据表。容量契约放在 AOT 可见层，渲染侧对齐。
- 同一角色根 QHigh/QLow 共槽，首个有效 caster 优先；禁用 `ShadowRenderingEnabled` 不重新分槽；溢出按无自阴影。相机 Layer 剔除、嵌套武器被父角色接管问题也有修正报告。
- 最终保留 GLES2/3 16 slot、桌面/Metal/Vulkan 32 slot。中途把“先别动”误解为撤限制，随后纠正，用户明确只是询问含义；不把撤限制的进度写作最终状态。16 表示不同角色根容量，不是采样数或 ShadowMap 数，也不证明 GLES2 可运行。
- 移动容量依据是会话报告 32 槽表约占 192 个 vec4、GLES3 预算约 224；这是该实现预算分析，不作为所有设备统一硬件结论。
- both 使用环境投影方向/覆盖范围、两项较高分辨率、较大 Far Plane、自阴影写入 Bias；self-only 保留自身近景设置。强度/PCF 独立，both 时自阴影 Follow Camera 不再单独生效。
- PCF 成本报告：Hard 1、Soft Low 4、Medium Tent 9/Disk 8、High 16 次。减少几何/RT/合成，增加角色显色片元的索引、矩阵、边界检查及 Shadow Compare；透明 overdraw 可放大成本。

主要报告落点：`Assets/GameScripts/AOT/GameArt/PerObjectShadow/PerObjectShadowProjector.cs`、`Assets/Shader/RenderFeature/PerObjectShadowV2/Script/PerObjectShadowPass.cs`、同模块 `HLSL/PerObjectShadowDirect.hlsl`。

### 验证证据

会话报告 AOT、Assembly-CSharp 0 errors，diff 与 OpenSpec strict 通过；隔离 D3D11 slot 像素验证覆盖 self/both 变暗、邻居保持亮、env-only 不污染角色、off 零阴影代理、禁用 caster 与场景环境接收。

测试过程区分了缺 `CommonMaterial.hlsl` 的夹具编译问题、旧逐 Renderer 矩阵断言过期与真实 MPB 时序缺陷。最终首写保护/GLES 容量补丁只报告 C# 构建；后续全 Shader 变体重跑被 ShaderCacheRemote 自动审查阻止，不能写为通过。原 `Chara_EyeShadow.shader` 问题另被列为已有编译错误，未给出修复闭环。

### 未验证项/回退

无目标 Android/iOS GPU 时间、正式大厅/战斗或 100101 新旧固定截图 A/B。投影范围/分辨率/Bias 变化与可见表面替代代理轮廓会改变脸、头发、衣褶、脚底阴影，不能保证像素等价。没有证据证明旧路径一键回退仍保留；若回退须协调恢复生成、绑定和接收整条链路，不能只恢复 ID Pass。

## 7. 环境开关引发深度预通道，以及最终角色 DepthOnly 范围

### 项目事实/现象

用户报告 both 下 Tris 翻倍、自阴影似乎叠加。会话对所述事件的分析为“Clear＋Draw”，环境投影盒只有 8 顶点/36 索引（12 三角形），不能视为又画一份角色。环境投射要求提前相机深度，触发 DepthPrepass；100101 身体/衣服/头发原本仍开 DepthOnly（B：60–73）。

### 根因

关闭代理 DepthOnly 不会关闭可见角色 DepthOnly。共享图又会在环境打开时改生成参数：当时 self 512、Far Plane Scale 0.5；environment 2048、3。texel 大小改变可改变实际 Bias，看似更深不等于乘了两遍。会话源码核对没有发现标准角色再乘环境阴影，但最终画面变深原因尚未实测闭环。

### 项目约束或修正

最后明确要求在角色 Shader 层统一关闭：报告 `20 个 Shader、21 个有效 DepthOnly Pass` 退出 URP 深度标签匹配，包含 Cloth 高低 LOD；公共材质 `Assets/AssetRaw/character/common/shadow/mat/mat_common_shadow_proxy.mat` 开启 DepthOnly。显色、ShadowCaster、Planar 保持原职责。具体新替代标签及逐 Shader 名单未在普通消息完整给出，不补编。

此前“仅关闭代理已覆盖部位”的建议已被最后全角色 Shader 范围替代；因此所有使用这些 Shader 的模型都依赖代理预通道深度，无代理/未覆盖部位是明确风险。未简化代理可能仅减少 Draw，不减少面数；此改动也不解决共享投影参数变化。

### 验证证据

仅报告静态检查和 `git diff --check` 通过；全资源检查被既有 VFX meta GUID 变更阻断。没有最终 Unity 画面或 Frame Debugger 复验；本节不能继承较早 D3D11 测试为最终版本通过证据。

### 未验证项/回退

逐角色检查代理覆盖、动画/透明轮廓及所有深度消费者；抓帧确认深度只剩预期代理。若不满足覆盖，候选回退为恢复对应角色深度标签或收窄配置，并同时处理代理重复深度；当天未报告执行该回退。

## 8. 规则候选与待办边界

不修改正式 CORE。资源/时序所有权、跨 Pass 一致性和验证分别引用 `ARC-03/04`、`ORG-03`、`VAL-01/02/03`，不新定义同义规则。待项目验证的候选包括：按能力显式记录 Mask 实际模式；按相机生命周期绑定稳定接收索引；建立共享投影参数与深度代理覆盖清单；材质 LUT 源参数/颜色域/版本成套管理。适用范围限此 Main2 链路，推广前需完成上文缺口。
<!-- END automation:ta date:2026-12-04 layer:PROFILE -->
