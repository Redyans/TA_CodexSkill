<!-- BEGIN automation:ta date:2026-12-01 layer:REFERENCE -->
# 渲染链路与资源恢复方法参考｜2026-12-01

> 类型：REFERENCE；适用范围：Unity URP 的 Mesh 天空、运行时模型描边、环境反射和 Shader 资产恢复。使用前以目标项目源码、材质、Renderer、版本和设备重新验证；本参考提炼实现与排查方法，不声明所有目标工程行为相同。
>
> 对应项目事实见 [ProjectACGMain Profile](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-01.md) 与 [ProjectACGMain2 Profile](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-01.md)。相关规则引用 [Shader 模块入口](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-03`、`ARC-04`、`ORG-03`、`WRK-01`、`VAL-01`、`VAL-02`、`EVO-01`；不另定义强制规则。

## 1. 跨设备天空深度异常排查

**适用场景**：Mesh 天空在桌面正常、移动设备变黑或部分消失，且实现依赖关闭深度裁剪。

**前提与依赖**：读取目标设备实际图形 API、运行时 Quality/URP Renderer、相机 Near/Far、天空几何变换、实际打包的 Shader/材质/贴图及 Pass 状态。工程配置支持某 API，不等于当前设备正在运行该 API；Inspector 有开关，也不等于 Shader 当前分支实际读取该属性。

**实现或排查步骤**：

1. 从设备日志确认当前场景、Quality 覆盖和实际图形 API；再读取安装包/热更版本使用的 Sky Shader、材质、贴图及网格数据，避免只看本地工程。
2. 将 Mesh 半径、Transform 缩放/位置与相机 Far Clip 比较，确认顶点是否远超裁剪范围；确认天空底层 Draw 是否存在，以及白天/夜晚贴图、插值参数和编译程序是否匹配。
3. 区分 `ZClip`（近远平面裁剪）、`ZTest`（深度比较）与 `ZWrite`（深度写入）。`ZClip Off` 不保证所有 API 都对超远几何表现一致，也不意味着不受场景遮挡或 CPU 视锥剔除。
4. 若需要固定天空深度，在顶点阶段先按原深度计算 Fog，再保留投影 XY 与 UV，将裁剪空间 Z 设为 `UNITY_RAW_FAR_CLIP_VALUE * clipPos.w`。同时按背景绘制语义检查 `ZWrite Off`、`ZTest LEqual` 及建筑遮挡。
5. 核实 Inspector 属性在目标 Shader、Pass 和当前宏分支中确有读取点；仅有序列化字段并不会启用未接入的功能。

**风险与不适用边界**：远平面深度处理依赖正确的 API 原始深度宏及投影约定；不能无条件复制到其他 Render Pipeline、非背景几何或有自定义深度排序的天空系统。修正深度可能改变天空与云层、透明物体及相机堆叠的排序。桌面端静态导入不能代替移动 API 实测。

**验证与回退**：针对同一关卡、同一质量档和相同贴图，在目标 API 上更新实际 Shader 资源后复验背景恢复、近远裁剪、建筑遮挡、云层排序、Fog 与 Scene/Game 相机。记录包内资源版本和 Frame Debugger/设备截图。若排序或雾效回归，回退单点深度改动，并重新核对 Far Clip 与天空几何尺寸。

## 2. 运行时描边的宽度、透明队列和方案选择

**适用场景**：需要在 Game/构建版本中选中模型显示描边，模型可能由多个 Renderer 组成、使用透明材质，或要求固定屏幕宽度。

**前提与依赖**：明确效果只用于 Scene View 还是运行时、要描边的目标 Renderer 列表、多个子网格是否合并、遮挡策略、材质 Alpha/Alpha Clip、溶解/顶点动画、Stencil 合约、相机与透明排序。Unity Scene View 的 `Selection Outline` 是编辑器显示能力，不等于 Game View 的运行时描边。

**实现或排查步骤**：

1. 区分常见路径：顶点外扩 + Stencil 通常无需屏幕 Mask、适合轮廓规整且预算紧的情况；模型 Mask + 屏幕空间扩张更容易保持固定像素宽度并合并子网格外轮廓；SDF/JFA 更适合宽线和复杂渐变但增加距离场处理；深度/法线检测适合整场景内部边缘，不是少量目标轮廓的默认首选。
2. 对现有顶点外扩检查实际偏移空间。世界空间距离会随相机距离、视角和物体缩放改变投影宽度。将偏移量换算成像素仍不充分：沿模型法线的向量未必垂直于屏幕轮廓切线，因而不保证视觉上等宽。稳定的屏幕像素宽度优先考虑 Mask 膨胀后减去原 Mask，只合成外环。
3. 透明材质消失时，按 RendererFeature 的 Queue 筛选、Pass 的 `LightMode`、`RenderPassEvent`、Layer、Stencil 和 Alpha 输出顺序逐项定位。若保留顶点外扩，可为目标 Shader 增加专用透明 Pass，放在透明主体之后，并用专用 Tag 与原 Layer 限定目标。
4. 把主体透明度和描边不透明度分开控制。Stencil 排除内部区域时，需确认主体 Pass 确实写入所需值，透明排序及遮挡深度也符合预期；若透明主体没有写场景深度，不能假定普通深度测试能表达其遮挡。
5. 使用 Mask 方案时，选中系统需提供 Renderer 列表；区分整体半透明（Mask 可按完整几何覆盖绘制）与 Alpha Clip/网孔（Mask 必须复用 Alpha 裁剪语义）。多个子 Mesh 共用 Mask 后可按整体轮廓生成边线。
6. 描边很细时先测试小邻域扩张，并限制屏幕处理区域；无选中对象时跳过相关 Pass。成本取决于重绘几何、Mask 覆盖范围、采样半径、分辨率、透明 Overdraw 和设备，不能没有目标设备测量就报固定毫秒数。

**风险与不适用边界**：覆盖材质不会自动复现任意原 Shader 的 Alpha、溶解、顶点位移和法线语义。共享 Renderer 配置上的新 Feature/Pass 即使有专用 Tag，也需验证序列化子资源、Feature 列表映射、相机过滤和其他透明对象不匹配。只做裁剪空间顶点偏移不等于屏幕空间几何扩张；描边可见也不表示宽度均匀。

**验证与回退**：在目标相机中检查 Opaque/Transparent、多个子网格、Alpha/透明度极值、Stencil 内外、前后景遮挡、分辨率/视角/缩放变化和构建设备。用 Frame Debugger 核对专用 Pass 被绘制的位置与目标附件；用 GPU Profiler 测量目标设备成本。回退时同步移除 Renderer Data 序列化引用和 Shader 专用 Pass，保留原不透明描边。

## 3. 按反射来源核对盒投影

**适用场景**：判断两个相似材质是否都支持 Reflection Probe Box Projection，或材质面板已有 Cubemap 与盒投影开关但画面不一致。

**前提与依赖**：查找实际执行的反射分支、宏条件、URP 反射采样重载、世界位置输入、Probe Blend/Box Projection 管线设置、Renderer 与材质 Keyword。区分管线 Reflection Probe 与材质手动 Cubemap，它们是不同的数据来源和采样路径。

**实现或排查步骤**：

1. 将反射分为独立来源：URP 标准 PBR/Reflection Probe、手动 Cubemap、项目自定义环境图。分别追踪“属性/Keyword → active preprocessor branch → 采样函数 → 输入坐标 → 最终合成”。
2. 检查 Box Projection 路径是否取得表面世界位置并调用相应 URP 函数；只声明或编译一个盒投影 Keyword，不代表实际运行分支已使用它。
3. 确认手动 Cubemap 的采样是否显式按 Probe 包围盒修正方向。直接 `reflect()` 后采样指定 Cubemap 一般不等价于 URP Probe 的位置修正与探针混合。
4. 场景验证时使用已知 Probe 盒和靠近墙角/地面的表面，对照 Box Projection 开关、世界坐标、Probe Blend 和手动 Cubemap 路径。

**风险与不适用边界**：不同 URP 版本可能更改重载、Keyword 和反射数据来源。源码调用链证明的是当前分支能力，不证明目标 Renderer/Probe/材质状态启用了它，也不等同于画面验收。

**验证与回退**：用代码路径表逐项记录反射源、宏条件、输入、采样函数和合成方式，再在 Unity 场景运行时验证 Probe 盒投影、探针混合、手动 Cubemap 与关闭反射的回退。需要移植时只改对应来源分支并做同输入 A/B，异常时恢复旧采样路径。

## 4. 恢复缺失 Shader 与材质引用

**适用场景**：新增 Shader/Include 曾在工作树中通过验证，但之后文件消失，依赖材质仍保留。

**前提与依赖**：定位项目与分支，核对 Git 跟踪状态、材质 Shader GUID、缺失文件清单和仍可读取的临时验证副本。把回退是否发生、未跟踪文件如何消失等原因与已观察到的缺失事实分开。

**实现或排查步骤**：

1. 先列出缺失的 Shader、HLSL Include、`.meta`、材质/预设和引用 GUID；确认资产是否在其他工程副本或隔离测试目录中。
2. 将恢复来源与目标工程对应文件比较哈希或内容，确认来源和目标是同一实现；逐个恢复源码及原 `.meta`，保留原 GUID。
3. 核对依赖材质的 `m_Shader` GUID 与恢复后的 `.meta` 一致；保持材质和无关资源不变。
4. 检查 `git ls-files`/状态：此前未跟踪的新增文件删除后，Git 通常不会像受跟踪文件那样显示删除记录；这不足以确定具体删除原因。
5. 让 Unity 刷新或 Reimport，再做目标版本编译与材质/场景验证；文件恢复和引用修复只是恢复闭包的一部分。

**风险与不适用边界**：临时副本可能是旧版本、未完整验证版本或来自另一工程；同名文件不足以证明 GUID 与接口兼容。不能覆盖现有人工修改或重建 GUID，否则可能断开引用。没有操作日志时不推断是哪种回退/清理造成缺失。

**验证与回退**：比较恢复前后文件哈希、所有恢复 `.meta` GUID、材质引用、Unity 导入日志和实际 Shader 显示。若导入或画面失败，先保留备份，再恢复文件组和材质到恢复前版本；记录 Git 跟踪/未跟踪状态，避免把静态引用检查写成编译通过。
<!-- END automation:ta date:2026-12-01 layer:REFERENCE -->
*** Add File: G:/Connect/ConnectDocs/Doc/Resume/作品/工程/Codex/规则/TA_DevelopmentRules/TA_CodexSkill/TA_DevelopmentRules/ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-01.md.meta
fileFormatVersion: 2
guid: b8c1239e8d8647f68a385c84a729db13
TextScriptImporter:
  externalObjects: {}
  userData:
  assetBundleName:
  assetBundleVariant:
