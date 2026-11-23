<!-- BEGIN automation:ta date:2026-11-22 layer:REFERENCE -->
# URP 变体、RendererFeature 与雾效性能参考｜2026-11-22

> 类型：REFERENCE；适用范围：URP Shader 变体治理、RendererFeature 接入、透明层排序、屏幕折射和体积雾的实现/预算评估；使用前提：按目标工程的 Unity/URP 版本、材质、Renderer、相机与构建重新核实。
> 既有规则见 [Shader 开发入口](../../README_Tech_URPShaderDevelopmentRules.md) 的 CTL-01、CTL-02、ARC-03、VAL-01～03。本参考不新增强制规则；项目数据见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-22.md) 和 [Pura Profile](../../Profiles/Pura/CodexDaily/Development_Profile_2026-11-22.md)。

## 1. 适用场景

- 在不丢失材质功能的前提下清理旧 Keyword、SVC 记录或评估编译 Keyword 转材质参数。
- 将依赖旧管线 API 的 Shader/RendererFeature 迁移到 URP 14，并排查“编译通过但效果不显示”。
- 估算 Ray Marching、3D Froxel、体积阴影和全分辨率合成的静态工作量。
- 排查透明实例矩阵顺序、视角变化导致的混色差异，或将 Built-in `GrabPass` 改为 URP 屏幕纹理输入。

## 2. 前提与依赖

- 确认活动 Unity/URP 版本、目标质量档、实际 RendererData、相机的 Renderer Index、RendererFeature 顺序、Volume/组件启用状态和相机输入纹理设置。独立 Renderer 资产存在，不代表当前相机正在使用它。
- 对 Keyword 变更同时检查 Shader 声明与条件分支、材质序列化值、运行时同步/Feature Tier、所有受影响 Pass 和 SVC 来源；保留带版本与收集范围的快照。
- 记录透明材质的 Blend、ZWrite、ZTest、Queue、实例提交路径和层位置；检查层序数组是否等于实际 GPU 绘制顺序。
- 性能算式只给静态上界或估算。记录分辨率、覆盖率、循环上限、采样数、资源格式、相机数及提前退出条件，不能把操作数直接写成毫秒。

## 3. 实现或排查步骤

### 3.1 核对变体与材质功能

1. 从每个候选 Keyword 追到 `#pragma`、HLSL 分支、顶点/片元数据、运行时材质写入和 GUI/Tier 控制。删除 Keyword 时检查无关键字默认分支是否会反向启用别的代码；需要时用正向的 Lit 模式条件限定计算。
2. 将可选效果改成 uniform 参数前，列出被该开关控制的 UV 生成、varying、贴图采样、深度读取及跨 Pass 计算。uniform `if` 有机会跳过昂贵路径，但 varying、动态分支或地址计算可能变成所有材质的常驻成本。
3. `lerp` 通常在选择结果前需要已有两侧值；不能据此认定纹理采样或计算会被跳过。三目表达式也不保证重型采样路径一定生成硬分支。若关闭态成本必须不增加，编译期 Keyword 通常更适合，仍需以目标编译器和设备确认。
4. 在离散的现有 SVC 上，按 `PassType + 剩余 Keywords` 删除候选轴并去重，只把结果称作“静态投影”。另外记录 PassType 是否聚合多个 ShaderLab Pass、数据是否过期、是否与当前 pragma/材质一致；最终数量以当前源码重建的集合与 Player 保留结果为准。
5. 变体删除应保持在目标 Shader 的边界内。若需屏蔽管线注入的全局宏，只在目标 Shader 范围隔离；不要为了一个 Shader 删除共享 URP/Include 中仍被其他消费者使用的实现。

### 3.2 让 URP 14 效果实际运行

1. 把 Unity 6 专用 RenderGraph 类型和回调放进版本条件；URP 14 使用其兼容的 `Execute` 路径及该版本存在的 RTHandle 分配 API。不要只改 C# 类型就假定 compute/shader 接口可用。
2. 追踪当前 Quality → Pipeline Asset → RendererData → Feature 列表/序列化映射 → Camera Renderer Index。再核对 RendererFeature 是否创建自己的 Pass、Pass 注入时序、Shader 深度/不透明纹理要求和场景组件状态。
3. 如果效果消失，先确认实际相机是否执行目标 Renderer/Pass，再看 Shader 编译、输入纹理和参数。为 Demo 增加一个独立 Renderer 不会自动让生产场景使用它；质量档未挂载 Feature 时，组件本身也不会绘制。
4. 对屏幕折射，URP Opaque Texture 可作为透明水读取此前的不透明颜色；需在实际使用的 Renderer/质量档打开输入。深度比较要统一到可比的线性/眼空间量，且明确 Opaque Texture 不包含之后绘制的透明物体。

### 3.3 给雾效建立可解释的预算

- Ray Marching 上界可估为：`处理像素数 × 最大步数`。Half 分辨率约处理全分辨率的 1/4 像素，Quarter 约 1/16；全分辨率合成、深度感知上采样和纹理读取不会随之全部按相同比例下降。
- Froxel 体积纹理内存可估为：`宽 × 高 × 深 × 每体素字节数 × 缓冲数量`。例如 RGBA16F 每体素约 8 字节；多相机历史缓冲需另计。
- 阴影重建需单独估算：`阴影图像素数 × 方向数 × 每方向步数`。将工作摊到多帧只降低单帧尖峰，不降低完整重建的总工作量。
- 先减少实际参与雾积分的像素、步数、阴影查询和噪声采样，再考虑复杂的空域层级或解析积分。降低 Density 不一定缩短循环。
- 能证明某段射线位于雾/地面有效范围外时，可裁掉该段；若积分使用固定采样网格或梯形积分，保留原采样位置及边界样本，避免为了跳空而重新分配步长并改变有效区的积分。
- 低成本形态演化可复用同一噪声贴图已有的独立通道，按不同时间相位平滑插值，减少新增采样；先确认通道确为不同噪声内容，并在移动/静止相机下检查周期接缝和闪烁。
- 数学改写（如正输入域下的 `pow(x, 1.5)` 转为 `x * sqrt(x)`）只说明表达式等价候选，不代表所有后端必然更快；要核对输入范围、精度和编译结果，再测 GPU 时间。

### 3.4 分开处理透明顺序与云体光照

1. 先验证单层和多层：将层数暂时降到 1。若凸凹/亮暗反转随多层消失，优先排查透明混合及顺序，而不是先翻转 Quad 法线。
2. 对 `SrcAlpha OneMinusSrcAlpha` 且关闭 ZWrite 的多层平面，混合顺序会改变结果。单次 Instanced Draw 的矩阵数组顺序不是“Unity 已按相机距离排序”的证据；固定从低到高/高到低只适合指定观察方向的诊断或受限方案。
3. 排序问题和方向光照分开验证。只对 `dot(View, Light)` 取绝对值会把前向与反向散射都抬高；伪体积云若要区分顶/底受光，还需要有符号高度与主光入射方向。没有太阳光程积分的多层 Quad 只能近似，不能称为物理体积光照。

## 4. 风险与不适用边界

- 参数化可能以统一 varying、动态分支、采样或寄存器占用换取较少变体；SVC 行数下降不证明包体、构建时长、启动时间或 GPU 帧时改善。
- RendererFeature 成功编译不证明活动场景调用它；资源存在、Renderer 资产正确和 Camera 实际选用该 Renderer 是不同验证层。
- Opaque Texture 不包含后画透明物体；透明水的折射不能自动覆盖其他透明对象，也不能把深度采样当成颜色抓取。
- 单一固定矩阵顺序不能同时满足上下两侧相机的远到近混合；按视角逐层排序会增加 Draw Call，透明实例化批次也可能无法提供逐实例排序保证。
- Froxel 采样数、阴影操作数、内存预算是静态估算，不是特定手机的实测。格式/Compute 能力检查也不能替代目标 Metal/Vulkan 设备导入与画面验证。

## 5. 验证与回退

- 变体改动：保存改动前基线；逐材质核对属性与 Keyword 意图；重建 SVC 并检查重复/缺项；验证所有 Pass、动态加载和目标 Player；用代表材质比较开启/关闭画面及目标设备 GPU 时间。
- RendererFeature：检查实际 Quality、RendererData 映射、相机 Index、Feature 顺序、深度/不透明输入和 Pass 执行；之后做运行场景截图或 Frame Debugger 检查。
- 雾效：分别记录 Ray Marching、阴影重建、合成的 GPU 时间和内存；覆盖最低目标设备、持续温升、不同相机/雾体积，并区分编译、运行画面和移动端数据。
- 透明云/水：用同一相机、层数、深度输入和质量档做 A/B；检查单层、多层、上下视角、透明物体遮挡和轮廓处漏雾。
- 回退按冻结的 Shader、材质、Renderer/质量设置及 SVC 文件恢复；不要用一个旧 SVC 数字覆盖后来重新收集的数据。

## 来源

- [01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)
- [01a20212-c3dd-7e42-864c-2b844a0f75ba](../../../../VA_Worlk_memory/sessions/01a20212-c3dd-7e42-864c-2b844a0f75ba.md)
- [01a20299-e353-7f01-99df-364ad723b1c6](../../../../VA_Worlk_memory/sessions/01a20299-e353-7f01-99df-364ad723b1c6.md)
- [01a20395-4f62-7bd2-9859-3540958ae773](../../../../VA_Worlk_memory/sessions/01a20395-4f62-7bd2-9859-3540958ae773.md)
- [01a203ae-acae-7e20-bf09-c46c6e2413a9](../../../../VA_Worlk_memory/sessions/01a203ae-acae-7e20-bf09-c46c6e2413a9.md)
- [01a203b4-3d82-7af3-a4aa-e1dc0e1b0e67](../../../../VA_Worlk_memory/sessions/01a203b4-3d82-7af3-a4aa-e1dc0e1b0e67.md)

<!-- END automation:ta date:2026-11-22 layer:REFERENCE -->
