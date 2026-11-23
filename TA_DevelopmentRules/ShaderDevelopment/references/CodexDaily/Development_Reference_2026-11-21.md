<!-- BEGIN automation:ta date:2026-11-21 layer:REFERENCE -->
# URP 云层、Shader 变体与迁移参考｜2026-11-21

> 类型：REFERENCE；适用范围：URP 透明云面、Ray Marching 云体、Shader 变体评估及跨引擎材质/纹理重建；使用前提：按目标 Unity/URP 版本、Renderer、材质和实际构建重新验证。
> 既有规则见 [Shader 开发入口](../../README_Tech_URPShaderDevelopmentRules.md) 的 CMP-01、CTL-01、CTL-02、VAL-01～03。本参考不新增强制规则；项目状态见 [ProjectACGMain](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-21.md)、[ProjectACG](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-21.md) 和 [ProjectACGMain2](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-21.md)。

## 1. 适用场景

- 多层透明平面云与代理体积 Ray Marching 之间的路径判断、成本估算和优化。
- 处理透明层的 GPU Instancing、绘制排序、过绘、阴影和多相机行为。
- 让 Unity 标准 Fog 或自定义 Height Fog 正确作用于透明 Shader。
- 核对 Shader 变体收集数据、PassType、全局/本地 Keyword 与材质覆盖。
- 将 Unreal 材质/纹理资产重建到 Unity，而不是直接复用不兼容的序列化资产。

## 2. 前提与依赖

- 先确认活动场景使用的 Renderer、组件、Mesh、Shader、材质、相机及质量设置。类名含 Volume 不代表它是 URP VolumeComponent，也不代表使用同一种体积算法。
- 记录材质的 Render Queue、Blend、ZWrite、ZTest、Cull、Pass 和实例化开关；同时查清脚本实际写入的矩阵、属性、UV 空间、切片轴和纹理。
- 性能评估要分开统计 CPU 提交、GPU 像素覆盖、每像素循环/贴图采样和深度读取。静态操作数不等于毫秒数。
- Shader 变体结论需要标出收集快照、Unity/URP 版本、目标平台、材质与构建入口；若合并文件存在冲突，先解决冲突再报告数量。
- 跨引擎迁移前确认源资产能否由对应 DCC/Editor 导出纹理、材质参数、网格与动画数据；保留导出清单与通道解释。

## 3. 实现或排查步骤

### 3.1 先对齐驱动组件与 Shader 契约

1. 从活动场景追到实际控制脚本、Renderer、材质与 Shader，确认不是只按资产名或 Inspector 勾选判断。
2. 对照脚本写入和 Shader 读取的属性、矩阵、纹理、坐标空间、深度输入与 Pass；旧控制器不会自动满足新 Shader 的契约。
3. 对模型 UV 模式分别核对 UV 采样、密度/高度空间、体积轴、切片方向和对象旋转。只把噪声坐标改成模型空间，不会自动旋转高度衰减或切片轴。
4. 变更已有 Shader 前冻结代表性材质、层数、镜头和视觉结果；保持效果重构与有意的 Look Change 分开。

### 3.2 分开处理透明排序与 GPU 成本

- 多层透明网格逐层提交有利于显式控制层顺序，但绘制提交、片元覆盖和混合成本都会随层数/屏幕覆盖变化。
- GPU Instancing 能合并部分 CPU 绘制提交，不会消除透明片元的过绘；同一实例批次中的透明层也不能假定按每层正确排序。强制实例化必须作为独立路径做同镜头 A/B，观察混合、层间亮暗与边缘。
- 对 Ray Marching，先建立每层步数、每步密度查询、阴影查询、深度读取和提前返回条件的静态上界，再用 Unity Profiler/Frame Debugger 与目标设备测量。
- 降低平面层数不一定按比例降低 Ray Marching 步数；如果步距由体积高度和固定步长控制，层数减少可能主要减少覆盖与混合。更粗步长会减少采样，但须检查条带、云形和边界。
- CPU 矩阵复用、排序或实例化只能说明提交侧可能变轻；不得用它们推断 GPU 变快。

### 3.3 缩减 Shader 工作与变体

1. 对可选效果分别确认计算、采样和 Keyword 来源。关闭效果时，将昂贵的方向计算、阴影读取或附加贴图采样置于正确的分支/变体内。
2. 只在混合、深度写入和透明语义允许时做空片元早退；若材质可能使用自定义 Blend/ZWrite，先限定适用条件或保留通用路径。
3. 可将颜色、密度和贴图结果尝试为 `half`，同时保留世界坐标、深度与 UV 构造为 `float`；收益依赖后端和设备，需检查精度与目标 GPU 时间。
4. 对每个变体声明核对实际 Pass、互斥组合、全局/本地作用域、材质状态、管线状态和剥离器。不要将所有 Keyword 数直接做笛卡尔积并称为实际编译数。
5. Unity `PassType` 是收集器的分类，不必然对应单个 ShaderLab Pass。收集数据若未记录 `passName`，就不能从聚合条目反推出每个 ShaderLab Pass 的数量。
6. 移除共享 `#pragma` 中一个选项时保留同一声明行上的其他功能；删除 SH 模式关键字也不必然删除 SH 计算，默认分支可能换成另一种求值阶段。

### 3.4 区分标准雾与自定义高度雾

- Unity 标准 Fog 可在最终云颜色形成后使用当前 URP 版本支持的 `ComputeFogFactor` / `MixFog` 路径；若需要可调混合量，可将 Shader 强度参数与场景 Fog Start/End/Color 分开。距离透明度淡出应保持独立，除非需求明确要求 Fog 改变 Alpha。
- 自定义 Height Fog RendererFeature 若在透明物体前处理，后绘制的云不会进入该 pass 的颜色输入。把全屏 pass 移到透明之后也不自动得到透明云的逐层世界位置；云不写深度时，普通场景深度无法重建云的高度和透明度。
- 需要自定义高度雾时，考虑由 Feature 传递雾参数，并在云 Shader 中按每个云片元/采样位置计算；明确 Fog 影响云颜色、散射、Alpha 中的哪些部分。

### 3.5 重建跨引擎材质与资产

1. 用源引擎/编辑器或兼容导出器提取贴图、网格和可读的材质参数；保留导出清单与通道解释。
2. 按目标渲染管线重建 Shader、材质与生成器，明确这属于行为近似还是节点图等价移植。
3. 在隔离 Unity 工程中验证导入、Shader 编译、资源绑定和示例绘制，再同步目标资产及对应 `.meta`。
4. 校验 GUID、网格/贴图引用、Importer 设置、资源收集范围与 Player/Bundle 路径；静态引用完整不代表正式场景画面等价。

## 4. 风险与不适用边界

- 透明实例化可能改变层顺序和混色；不能仅凭材质 Inspector 的 Enable GPU Instancing 勾选认定运行时代码会实例化。
- 关闭自阴影、主光计算或密度采样会改变造型；SH 位置从片元移到顶点也可能改变插值结果。
- 程序生成噪声或静态 Shader 编译结果不能替代正式镜头、真实网格、移动端与包体验证。
- 变体收集快照有冲突、缺少 Pass 名或只来自部分材质时，只能作为不完整证据；未完成场景/资源覆盖盘点前不要据此永久删除功能。
- UE 导出的材质参数重建不等于一比一还原材质节点；代理山体截图也不代表原场景验收。

## 5. 验证与回退

- 对照同一相机、网格、材质、层数、光照和质量档做 A/B；分别记录绘制调用、过绘、GPU 时间、图像差异和目标设备。
- 验证关闭效果时是否真的跳过对应计算/采样，并确认默认材质及既有序列化参数仍兼容。
- 对变体改动检查收集清单、构建保留结果、运行时材质关键字和代表性 Pass；对雾效检查近/远距离、场景 Fog 与透明对象排序。
- 迁移资产后检查 Unity 导入日志、GUID 唯一、引用闭包、目标目录与实际场景渲染；隔离 harness 结果和正式包体结论分开记录。
- 回退时恢复已冻结的 Shader、材质、组件和构建清单；保留原始导出与旧资产，避免让测试资源覆盖生产资源。

## 来源

- [01a1f88b-63bc-7302-8a4a-ddcc6e9d9603](../../../../VA_Worlk_memory/sessions/01a1f88b-63bc-7302-8a4a-ddcc6e9d9603.md)
- [01a1f98a-9ef9-7a31-8b2a-7bb502e4124d](../../../../VA_Worlk_memory/sessions/01a1f98a-9ef9-7a31-8b2a-7bb502e4124d.md)
- [01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)
- [01a1ede0-d35d-7793-bfa7-df195aaf8145](../../../../VA_Worlk_memory/sessions/01a1ede0-d35d-7793-bfa7-df195aaf8145.md)

<!-- END automation:ta date:2026-11-21 layer:REFERENCE -->
