<!-- BEGIN automation:ta date:2026-11-23 layer:REFERENCE -->
# SVC、URP 屏幕效果与云层排查参考｜2026-11-23

> 类型：REFERENCE；适用范围：Shader Keyword/SVC 清理、RendererFeature 接入、全屏模糊和透明云层诊断；使用前提：以目标 Unity/URP 版本、材质、Renderer、相机和构建重新验证。
> 既有规则见 [ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-01`、`CTL-02`、`ARC-03`、`VAL-01`～`VAL-03`。项目数据见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-23.md) 与 [Pura Profile](../../Profiles/Pura/CodexDaily/Development_Profile_2026-11-23.md)。

## 1. 适用场景

- Shader 中已移除 Keyword，但旧 SVC/白名单仍保留该关键字组合。
- 场景物件、材质和组件存在，URP 下仍看不到效果。
- 需要估算全屏模糊的采样规模，并选择合理的降采样位置。
- 多层透明云从顶部、底部或斜视方向观察时出现相反明暗、亮边或形态不符。

## 2. 前提与依赖

- 变体任务需同时掌握活动 `#pragma`、代码分支、`PassType`、材质序列化状态、SVC 白名单匹配方式、fallback 行为和当前构建日志；旧 SVC 文本不能独立代表 Player 中实际变体。
- URP 效果需确认 Graphics/Quality 到 Pipeline Asset、RendererData、Feature 映射、Camera Renderer Index、Pass 时序、深度/颜色输入和效果组件状态。
- 透明层需记录 Blend、ZWrite、Queue、实例提交方式、视角和层序；CPU 矩阵数组顺序不能单独证明 GPU 透明混合顺序。
- 性能估算要固定分辨率、半径/步数、迭代数、降采样倍率和每个阶段的读写；采样数量是静态工作量，不是 GPU 毫秒。

## 3. 实现或排查步骤

### 3.1 区分 SVC 记录、候选变体与构建结果

1. 从目标 Shader 的每个 Pass 检查关键词声明和条件分支，再核对材质实际开关、运行时参数/Tier 同步及收集范围。
2. 单独查询 SVC 中旧关键词的数量和 `PassType`；按白名单键（常见为 `PassType` 与完整 Keyword 集合）比较它们与当前源码能生成的候选。
3. 若旧行不再对应活动候选，确认剥离器遇到无精确匹配时是报错、fallback 还是扩大保留。白名单 fallback 可能改变最终保留项，即使旧行本身不会原样编译。
4. 将“从旧集合移除一轴后去重”的结果注明为静态投影。实际数量仍需重新收集、执行 Player 构建并检查构建日志。
5. 运行时参数化需检查它控制的 UV、varying、采样、深度读取和各 Pass；静态 SVC 行数下降不证明关闭态成本或总包体下降。

### 3.2 定位 URP 中不显示的 Renderer 效果

1. 从当前 Quality 解析真实 Pipeline Asset 和 RendererData，确认目标 Feature 在正在使用的 Renderer 上，而不是只存在于另一个 Renderer 资产。
2. 检查 Camera 的 Renderer Index、Renderer Feature 序列化映射、Feature 启用状态、Pass 注入时序及其请求的深度/不透明颜色纹理。
3. 然后检查 Shader 编译诊断、Feature 依赖资源、材质绑定和场景参数。场景对象配置合理不能弥补 Built-in `CameraEvent`/`CommandBuffer` 路径没有 URP 执行入口的问题。
4. 兼容旧管线插件时保留旧路径，并按实际消费者迁移云层绘制、深度、MRT 中间结果和相机颜色合成；只包装一个相机回调不足以证明完整移植。

### 3.3 估算并降低全屏模糊工作量

1. 半径为 `r` 的二维方框核直接取样约为 `(2r+1)^2` 次/像素；分离成水平、垂直两遍后约为 `2(2r+1)` 次/处理像素。
2. 若只把第一遍写入低分辨率 RT、第二遍仍在全分辨率执行，第二遍仍占大头。优先在低分辨率 RT 上完成两轴模糊，再做一次放大合成。
3. 用双线性采样合并邻近卷积权重、在迭代间复用 RTHandle、关闭不需要的临时 RT MSAA；保持相机 HDR 格式和相机/Overlay 过滤规则与目标一致。
4. 逐轴核对 texel size 与屏幕空间半径。输入纹素尺寸和输出尺度不一致时，水平、垂直模糊可能不对称。
5. 按真实覆盖分辨率计算采样预算；例如 1920×1080、半径 5 的全分辨率两遍实现约 4560 万逻辑取样，降至 Quarter 并在低分辨率完成两遍的会话估算约 570 万。以上均非 GPU 时间实测。

### 3.4 将透明云层问题拆成排序、方向和形态

1. 先用单层/多层对照确定异常是否来自透明累积，再检查相机视角下真实的混合顺序；不要先用 `abs(dot)` 抹平方向。
2. 从目标 URP 版本的光照 API 确认主光向量定义。若变量已是采样点指向光源，再取负会把顶部/底部受光关系翻转。
3. 独立核对材质属性的 Inspector 名、Shader 变量、Manager/PropertyBlock 覆盖和颜色公式；属性存在不代表运行时没有被上层系统覆盖。
4. 分开解释密度/透射、散射相位、环境色、自阴影和颜色吸收参数。用变量影响范围判断参数是否改变 Alpha、直射光或只改变一个颜色项。
5. 区分“移动采样坐标/多通道形态插值”和真实速度场。若目标是细长顺风云带，可先尝试沿风向拉伸、横风向压缩和方向性侵蚀；坐标变换不增加采样，但形态质量仍需画面验证。

## 4. 风险与不适用边界

- SVC 中存在旧行不等于它会原样打包；源码不再生成的 Keyword 与剥离白名单 fallback 是两层不同问题。
- RendererFeature 或 C# 编译通过不证明 Camera 实际执行 Feature，也不证明 Shader 已在目标平台成功编译。
- 采样算式、静态 SVC 投影、光照方向推导都不能替代构建、目标画面或设备性能证据。
- 固定低到高透明层序只可能适合某个受限观察方向；它不能解决另一侧相机的远近顺序，也不能修复光照方向。
- 各向异性噪声坐标与方向性侵蚀是形态方案，不会把二维噪声自动变成物理流体模拟。

## 5. 验证与回退

- Keyword 改动需重建 SVC、核对所有 Pass 和材质意图、检查剥离 fallback 日志，并完成目标 Player 构建。
- URP 效果需在实际质量档和 Renderer 上检查 Pass 执行、输入纹理、编译日志及 GameView/Frame Debugger。
- 模糊用同分辨率、相机、半径和迭代数做画面对照，再以目标 GPU Profiler 测毫秒；低分辨率边缘、HDR 与 Overlay UI 都应覆盖。
- 云层至少覆盖单层/多层、俯视/仰视、主光方向、材质覆盖开启/关闭和重新加载场景后的画面。
- 回退前保存 Shader、SVC、材质、RendererData 与场景快照；恢复旧集合时不得覆盖后来重新收集的变体。

## 来源

- [01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)
- [01a20299-e353-7f01-99df-364ad723b1c6](../../../../VA_Worlk_memory/sessions/01a20299-e353-7f01-99df-364ad723b1c6.md)
- [01a20395-4f62-7bd2-9859-3540958ae773](../../../../VA_Worlk_memory/sessions/01a20395-4f62-7bd2-9859-3540958ae773.md)
- [01a203ae-acae-7e20-bf09-c46c6e2413a9](../../../../VA_Worlk_memory/sessions/01a203ae-acae-7e20-bf09-c46c6e2413a9.md)
- [01a20462-750a-76d1-bfd8-eeb1c90f57ba](../../../../VA_Worlk_memory/sessions/01a20462-750a-76d1-bfd8-eeb1c90f57ba.md)
- [01a208fa-16be-7340-a02a-4fbfafe03125](../../../../VA_Worlk_memory/sessions/01a208fa-16be-7340-a02a-4fbfafe03125.md)

<!-- END automation:ta date:2026-11-23 layer:REFERENCE -->
