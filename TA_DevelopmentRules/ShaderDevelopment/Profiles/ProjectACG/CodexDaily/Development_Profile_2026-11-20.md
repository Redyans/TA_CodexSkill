<!-- BEGIN automation:ta date:2026-11-20 layer:PROFILE -->
# ProjectACG Main 云效果与迁移记录｜2026-11-20

> 类型：PROFILE；项目：ProjectACG Main，工作目录消息中为 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`，Unity 客户端在 `Client`。通用方法见 [云层参考](../../../references/CodexDaily/Development_Reference_2026-11-20.md)；模块规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md)，引用 CMP-01、CTL-01、CTL-02、VAL-01～03。本文只记录窗口内会话报告，不代表当前磁盘状态已复核。

## 1. CloudSea 体积云参数与形态

来源：[01a1f3c0-2e56-72b0-b8fe-f36a82746071](../../../../../VA_Worlk_memory/sessions/01a1f3c0-2e56-72b0-b8fe-f36a82746071.md)，北京时间 00:01–17:44。

### 1.1 参数来源与“调整无效”

- **项目事实/现象**：参数曾由场景 Volume/预设、直接调材质和组件参数多路提供；编辑器里修改预设后曾不刷新。用户报告“所有参数都不起作用”，并出现 `CS0120`。
- **根因报告**：`ApplyMaterialParameters` 原为静态方法，却读取实例字段 `previewMobileQualityInEditor`，导致脚本编译失败，Unity 仍可能运行旧程序集。其后又定位到 Shader 属性的负数 `[Range]` 声明解析失败，体积云 Pass 未正常编译；这与前一项 C# 错误是两个独立问题。
- **修正报告**：将参数应用改为实例方法；修正 Shader 属性范围；补充编辑器资产变更通知、材质参数直接调节模式及 Scene 刷新。直接调节模式不再把预设值写回材质；组件仍用 `MaterialPropertyBlock` 更新体积边界、太阳方向和纹理标记。
- **验证报告**：曾报告 C# 编译无错误、Shader 属性映射检查通过；修改范围、参数来源和九个设置资产后，隔离 Unity 工程 Shader 诊断为 0，材质/预设参数断言通过。刷新行为与最终 GameView 没有实际场景验收。
- **排查要点**：先查当前活动对象绑定的预设/材质和质量模式，再检查组件的写入覆盖、Inspector 通知、C# 编译、Shader 属性解析和新日志。影响射线步数的质量参数主要影响质量/成本，不一定明显改变云形。
- **未验证项/回退**：正式场景中预设刷新、旧材质兼容及最终渲染未验。可回到材质/预设模式并恢复原配置；转录未给出完整回退资产清单。

### 1.2 贴图、光照方向与云体位置

- **项目事实/现象**：会话中提出云图、颜色 LUT 与 FlowMap。会话报告生成了 `CloudSea_CloudMap_RGBA.png`、`CloudSea_ColorLUT.png`、`CloudSea_FlowMap.png` 并绑定到五个预设和四个 Volume/Profile 设置。
- **数据职责报告**：CloudMap RGBA 分别承担覆盖率、云类型、边缘侵蚀、环境遮蔽；LUT 提供按云类型/密度查色；FlowMap 为方向数据，随风扰动主形态。导入时需按数据纹理设置线性颜色空间，FlowMap 用 R/G 编码方向。隔离验证报告九个设置资产引用完整、Shader 诊断为 0；未验运行场景画面。
- **资源归档报告**：窗口内确认当前 CloudSea 资产在 `Assets/TA_Test/LYJ/SeaCloud/CloudSea`，分为 Scripts、Shaders、Resources、Settings；移动保留 `.meta` 和已有 GUID。早先检查的 `Assets/Shader/Scene/CloudSea` 当时不存在，不能用作当前资源入口。
- **方向根因报告**：组件从 `RenderSettings.sun` 读取太阳方向；需要在 Lighting 的 Environment 中指定 Sun Source。否则会走默认向下方向。运行时 `MaterialPropertyBlock` 会覆盖材质方向值，因此只改材质向量可能看不到效果。
- **位置根因报告**：默认“保持物体居中”会把 Transform Y 每帧写回云层中点。关闭该项后可整体移动体积；“自动匹配云层高度”可保持包围范围覆盖云层。隔离 Unity 报告直接材质和预设参数两条高度偏移断言通过，Shader 诊断为 0；当前场景视觉未验。

### 1.3 平视时云团高度起伏

- **项目事实/现象**：体积虽使用 3D 噪声，平视仍像一条水平云带。会话分析认为单一顶部/底部高度遮罩与按 XZ 延伸的覆盖轮廓压平了大尺度垂直变化；长视线和较高密度会继续遮住内部差异。
- **修正报告**：先尝试只扰动云顶，用户指出云团本体仍排列规整。最终报告改为稳定的 XZ 低频高度场，让同一位置的底部和顶部一起偏移、厚度保持；Texture3D 继续负责内部密度，未增加 3D 纹理读取。参数报告为“云团高度起伏幅度”默认 24、“高度起伏尺度”默认 0.65。
- **验证报告**：Unity 2022.3.62f3 隔离工程 C# 编译、Shader 诊断 0、材质直调及九个预设参数传递断言通过。
- **未验证项**：GameView、穿云镜头与手机画面/性能未验；值噪声 ALU 成本没有目标设备数据。该实现保留为项目 Profile 经验，不升级为通用 CORE。

### 1.4 高空云海预设未完成

- **项目事实/现象**：17:06 收到高空、冷蓝、铺至地平线的云海参考需求。消息中的图片只以占位记录，日报没有读取图片原件。
- **实现状态**：截至 17:44 的进度报告称新增预设仍在调试：6 km 体积下云体过实、团块偏大、亮边过强，噪声重复明显；计划另配无缝 3D 主形态纹理。
- **未验证项**：窗口内没有最终预设交付、最终截图、目标场景验收或性能结果。不要引用同一会话文件里午夜后的消息补完本段。

## 2. 堆叠平面云与 Shader 匹配

来源：[01a1f768-beb6-7602-a62c-b46702513399](../../../../../VA_Worlk_memory/sessions/01a1f768-beb6-7602-a62c-b46702513399.md)、[01a1f886-a641-7b82-a68a-6e052e39b898](../../../../../VA_Worlk_memory/sessions/01a1f886-a641-7b82-a68a-6e052e39b898.md)、[01a1f907-54be-7ef0-add6-09abf2987766](../../../../../VA_Worlk_memory/sessions/01a1f907-54be-7ef0-add6-09abf2987766.md)。

- **项目事实/现象**：`Assets/Shader/Scene/New/CloudSea/CloudsPlane.shader` 是每个 Quad 采 2D 噪声、按高度形成透明度的堆叠平面路径；`CloudsVolume.shader` 是沿相机射线步进并依赖场景深度/体积矩阵的体积路径。`Assets/GameScripts/AOT/GameArt/Clouds/CloudsVolume.cs` 会提交多张 Quad，并写中心与高度；不会自动提供体积 Shader 所需的世界到体积矩阵。
- **项目约束或修正**：平面材质继续配堆叠组件；体积材质需配套矩阵、射线入口和边界参数，不应只换材质。透明材质在脚本中逐层提交以保证排序，透明情况下跳过 GPU Instancing。
- **模型 UV 修正报告**：仅将噪声切到模型 UV 后，云层仍按世界 Y 排列且高度遮罩也在世界空间，因此云面可沿网格采样却不会整体随模型旋转。会话报告在 `_USE_MODEL_UV` 分支中同时改用模型轴排列切片并沿同轴计算高度；世界空间默认路径仍沿世界 Y。Unity 隔离脚本编译和 UV Shader 变体编译报告通过，场景旋转画面未验。
- **项目现象**：检查 `LayeredClouds` 不显示时，转录静态发现材质 Shader/噪声 GUID 与 Prefab 引用失效、Quad 方向与预制体配置不同，以及编辑模式绘制相机筛选。未修改资产或做 Unity 实渲；这些是排查结果，不是已修复事项。

## 3. CloudsVolume AOT 迁移与资源引用盘点

来源：[01a1f825-1174-78c0-a731-fa10f3ea3b29](../../../../../VA_Worlk_memory/sessions/01a1f825-1174-78c0-a731-fa10f3ea3b29.md)、[01a1f826-a0ee-7113-b2ae-65a2bb318a61](../../../../../VA_Worlk_memory/sessions/01a1f826-a0ee-7113-b2ae-65a2bb318a61.md)、[01a1f82e-8d8b-7272-afe5-888336cb4ea9](../../../../../VA_Worlk_memory/sessions/01a1f82e-8d8b-7272-afe5-888336cb4ea9.md)。

- **组件迁移报告**：原 `CloudsVolume.cs` 迁入 `Client/Assets/GameScripts/AOT/GameArt/Clouds/`，保留 GUID 和序列化字段，标记从 `Assembly-CSharp` 迁移；修复 Read/Write 关闭时网格无可读 UV 导致的回退路径空引用。工程 Unity 报告脚本进入 AOT 并编译，Prefab/材质/Shader 引用匹配；GameView 与目标手机未验。
- **CloudSea 组件迁移报告**：两个 C# 组件归入 `AOT/GameArt/CloudSea`，Shader 归入 `Shader/Scene/New/CloudSea`；保留 GUID/序列化字段，报告修复共享材质串扰、禁用后残留绘制和编辑器刷新问题。隔离工程报告 AOT/Player 脚本编译、四套材质 Shader Pass、模式切换、多云体参数隔离和 20 次启停测试通过；主场景与手机性能未验。该会话由跨日窗口文件独立归纳。
- **Shader 使用盘点报告**：扫描 `Client/Assets` 与 `Client/Packages` 的 6,656 个材质，按 GUID 和内部 Shader 名均未发现 `M_Enviro_assets_01B.shader` 的引用。只代表该次磁盘静态扫描，不覆盖未保存材质、外部包或运行时动态查找。

## 4. CloudSea 封闭代理体积版本恢复

来源：[01a1f7a3-65a4-7952-b312-2724a6458d66](../../../../../VA_Worlk_memory/sessions/01a1f7a3-65a4-7952-b312-2724a6458d66.md)。

- **项目事实/现象**：会话为 `Assets/TA_Test/LYJ/SeaCloud/Clouds` 中另一套封闭代理体积云。查找版本后恢复到最早留存快照 `v001-closed-volume`，恢复前状态另存为安全备份；Unity 重新导入日志未见该 Shader 编译错误。
- **根因报告**：该版本的 `volumeSize` 表示云体总高度，`volumeSamples` 表示层数，每层代理厚度与层距由总高度除以层数决定；代理是封闭立方体，侧面也会进入绘制，噪声控制的云顶/云底起伏随总高度放大。
- **验证边界**：`v001` 只是当前找到的最早快照，不能证明等同于最初导入、完全未修改的状态；场景画面未验。窗口末用户要求不画侧面、并把总高度与单层代理厚度拆开控制；截至 18:29 没有实现或验证答复，保持待办状态。

## 5. 透明云面光照改造进度

来源：[01a1f88b-63bc-7302-8a4a-ddcc6e9d9603](../../../../../VA_Worlk_memory/sessions/01a1f88b-63bc-7302-8a4a-ddcc6e9d9603.md)。

- **实现报告**：`CloudsPlane.shader` 曾报告加入可选迎光亮边散射，并让 Noise03 动态侵蚀和顶点色 R 静态边界遮罩一起乘入 Alpha；缺少顶点色时按白色回退。报告还添加 ZWrite/ZTest/Cull/Blend 参数并保持透明默认值。
- **参考光照分析**：从 `SkyClouds_MobileNoTessellation.shader` 借鉴“标准光照之外单独叠加透光散射”的结构；主光直射、环境 SH、阴影影响与阴影颜色分开。不能把依赖面法线的计算直接照搬到堆叠云平面，也不能仅凭散射公式称为真实体积散射。
- **验证报告**：Shader/脚本静态检查、编译日志和 `git diff --check` 在早前修改中多次报告通过；无 GameView 或目标设备完整验收。
- **窗口末状态**：23:58 用户要求新增独立直射/环境散射、主光阴影坐标、阴影颜色等；截至 23:58:35 只有开始检查/实现的进度消息。该新增要求不能写成已完成。

## 6. 验证汇总与规则候选

- **报告通过**：若干隔离 Unity C# 编译、指定 Shader Pass/变体诊断、GUID/参数断言与静态资源检查。
- **未验证**：Main GameView 的最终云形、各相机/高度/穿云行为、Android/iOS 编译与 GPU 性能、完整 YooAsset 构建、云体积拆分代理改动、23:58 后新光照请求。
- **候选区**：稳定 XZ 高度场、透明切片排序和组件/Shader 参数契约可作为后续项目参考，但当前证据来自特定实现及隔离验证。已存在的 Shader CMP-01、CTL-02、VAL-01～03 足以表达兼容、变体与分层验证要求，不新增 CORE。
<!-- END automation:ta date:2026-11-20 layer:PROFILE -->
