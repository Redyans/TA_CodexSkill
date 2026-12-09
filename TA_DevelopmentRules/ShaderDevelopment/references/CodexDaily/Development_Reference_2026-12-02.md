<!-- BEGIN automation:ta date:2026-12-02 layer:REFERENCE -->
# 渲染分类与构建证据方法参考｜2026-12-02

> 类型：REFERENCE；适用范围：Unity URP 的场景 UI、屏幕后处理分类和 Shader 变体分析。使用前以目标项目源码、相机、Renderer、版本与设备重新验证；本文提供可迁移的排查和实现方法，不另设强制规则。
>
> 项目事实见 [ProjectACGMain Profile](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-02.md) 和 [ProjectACGMain2 Profile](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-02.md)。相关规则引用 [Shader 模块入口](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-01`、`ARC-03`、`ARC-04`、`VAL-01`、`VAL-02`、`VAL-03`；变体裁剪再参照[变体裁剪与构建安全参考](../shader-variant-stripping-and-build-safety.md)。

## 1. 适用场景

- 判断 World Space Canvas 应走 UI 专用相机还是普通场景相机，以及 Shader 是否与实际 Pass 和颜色目标匹配。
- 为角色/场景调色或 Bloom 分类，比较正式绘制时同步输出 MRT Mask 与 Stencil 分类。
- 从 Android Shader 日志分析变体数量、图形 API 重复记录和裁剪配置效果。

## 2. 前提与依赖

- 确认 Canvas `Render Mode`、`CanvasRenderer`、有效材质 Shader、Pass 的 `LightMode`、Render Queue、Layer、相机栈、Renderer Feature 和 `cullingMask`；材质名或 Shader 名中的“UI/Gamma”不能单独证明实际渲染通道。
- 确认目标颜色空间、Render Target 的 sRGB 属性、贴图/顶点色输入约定、透明混合方式和 Alpha 预乘约定。
- Mask 方案需核对颜色附件槽位、MRT 与独立附件混合能力、清屏/Load/Resolve 时序、MSAA、XR、相机堆叠及所有额外 RendererFeature 绘制。
- 变体统计需同时读取构建目标、图形 API 设置、Shader 编译/剥离日志、SVC 和运行时关键字来源。SVC 条目数是允许集合，不等于某次 Player/Bundle 的实际编译数量。

## 3. 实现或排查步骤

### World Space UI 与后处理

1. 先确认对象由哪台相机、哪个 Pass 真正绘制。`LightMode` 与 Renderer Feature 的 Pass 过滤决定是否参与绘制；Pass 的 `Name` 主要用于标识，不会因名字含 `GammaUI` 就自动进入 UI 合成通道。
2. 对普通 Linear 场景颜色目标，检查 Shader 是否把 Gamma 数值直接写入 Linear 目标；颜色链路应与输入、目标格式和混合约定一致。修正颜色空间只能解决颜色计算，不会自动让对象避开场景曝光、调色或 Tonemapping。
3. 若需要保持世界锚点但让颜色避开场景后处理，可将锚点投影到后处理之后的 HUD；血条图形由 HUD Canvas 绘制。战斗相机负责投影位置，HUD/UI 相机负责最终绘制。
4. 屏幕 HUD 若要“被墙整条遮住”，用战斗相机视线对锚点做有限距离的 `Physics.Raycast`，只检测墙/地形层并排除目标自身 Collider；若要墙体逐像素遮住部分血条，则需要场景深度比较。World Space UI 可直接使用场景深度，但通常会进入场景后处理。
5. 仅关闭 UI 相机自身后处理不足以保证隔离：若血条仍合入场景颜色，或后续全屏 Pass 再处理整个目标，颜色仍会改变。保留深度遮挡的后处理后绘制也必须绑定并正确使用场景深度。

### MRT 公共 Mask 与 Stencil 分类

1. 若需要省去角色 Mask 重绘，让角色原本的可见颜色 Pass 同时写入颜色和 Mask；先规划 Render Target 槽位，避开 Rendering Layers 等已有输出。凡是单独绘制的眼睛、头发、描边等 Feature Pass，也必须按相同分类规则输出。
2. 半透明 Mask 要按最终片元 Alpha 累积覆盖率或透射率，并让 Mask 附件采用独立混合；Mask 的清屏值、通道语义与后处理消费方向必须匹配。透明折射/采样场景颜色的材质可能无法用单一 Alpha 覆盖率精确表达。
3. 公共 Mask 不可用时，先明确行为：关闭角色/场景分离、让角色权重回到场景，或启用经过确认的另一方案。若需求明确禁止额外几何重绘，就不要静默补画角色来生成 Mask。
4. Stencil 可在对象本来的绘制中记录离散分类，再用 Stencil 测试筛选全屏结果；但不能像颜色纹理一样采样灰度，也不保留半透明覆盖率。写入分类值要核对 `Pass` 操作、`ReadMask`/`WriteMask`，保留既有角色 Stencil 位，并保证后处理绑定相同模板附件且使用 `Load`。Bloom 可用 Stencil 限制亮部提取，但光晕合成不可再被角色轮廓裁切。
5. 若现有后处理消费链读取纹理 Mask，可在后处理清理 Stencil 前将 Stencil 分类转换成 Mask，再沿用后续 Bloom/LUT 消费；这仍有全屏转换与附件成本，不能未经测量就判定优于 MRT。`_CameraOpaqueTexture` 也不保证包含后续透明绘制的头发、眼睛或描边。
6. 对屏幕范围小的效果，区分节省的角色重绘、Mask 附件带宽/分配和新增全屏绘制成本；使用目标设备 GPU/CPU Profiler 和同输入 A/B 决策，避免只用 Draw Call 或理论带宽推断帧时。

### Shader 变体日志口径

1. 分开记录“编译/剥离记录数”“去重后的关键字组合数”“每个 Pass/API 的记录数”和“某个 SVC 的允许组合数”。
2. 同一关键字组合多次出现时，先按 Pass 和图形 API 归组；Android 同包启用 Vulkan 与 OpenGLES3 时通常需要各自的编译产物，但需用该次构建日志核实重复的来源，不能只凭 `×2` 推断。
3. 对确认永不使用的状态可模拟黑名单裁剪；当某关键字必须开启时，应使用明确的保留/包含约束，而不是把必须开启的关键字加入“包含即剔除”的黑名单。
4. 先用真实日志离线模拟并报告变化，再重新构建目标平台，从最终 Player/Bundle 日志或运行时回读验证；日志不含目标 Shader 的剥离明细时，不能用追踪名单或 SVC 组合数替代实际打包数量。

## 4. 风险与不适用边界

- 世界空间 UI 可能需要自然透视和真实场景遮挡；改成屏幕 HUD 会把逐像素深度遮挡变成显隐或深度查询问题。
- MRT 的附件槽位、独立混合、Load/Store、Resolve 与透明层顺序均依赖具体管线和设备。Stencil 是二值分类，不是透明覆盖率 Mask；复用已有 Stencil 位或让管线丢弃模板内容会造成角色遮罩错误。
- 兼容设备不支持 Mask 时关闭分离，会改变视觉功能；必须明确记录该设备上的退化行为。没有目标手机实测时不得声称性能提升。
- 日志数量受 Pass、图形 API、平台和编译批次影响；重复记录既不必然是冗余，也不能直接当作包内唯一变体数量。

## 5. 验证与回退

- 使用 Frame Debugger/RenderDoc 检查目标 Canvas 的真实 Draw、相机、Pass、颜色/深度附件和后处理顺序；在场景、遮挡物、透明材质与 HUD 路径上做同输入 A/B。
- Mask 路径逐项检查附件清屏、角色本体、眼睛、头发、描边、半透明极值、遮挡、关闭/切换开关与不支持设备；记录 Unity 编译、设备/API 和性能证据层级。
- 变体报告保存目标构建号、平台/API、Shader/Pass、原始记录数、去重规则、裁剪前后组合及最终 Player/Bundle 证据。回退时恢复旧剥离条件并重新构建，不能只恢复 SVC 计数。
- 当只有源码扫描或日志模拟时，将结果标为静态/会话报告；不得写成 Unity、Player 或设备已验证。
<!-- END automation:ta date:2026-12-02 layer:REFERENCE -->
