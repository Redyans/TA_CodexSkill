<!-- BEGIN automation:ta date:2026-11-22 layer:PROFILE -->
# Pura URP 雾效、云层与折射记录｜2026-11-22

> 类型：PROFILE；项目标识：Pura；会话工作目录为 `F:/UnityProject/Pura`；窗口内项目版本报告为 Unity `2022.3.62f3`、URP `14.0.12`。通用排查方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-22.md)；规则入口见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 ARC-03、CTL-01、VAL-01～03。以下实现和测试状态均来自会话报告，本次未独立打开工程。

## 1. Haze 与 AERO Renderer 接入

来源：[01a20212-c3dd-7e42-864c-2b844a0f75ba](../../../../../VA_Worlk_memory/sessions/01a20212-c3dd-7e42-864c-2b844a0f75ba.md)，[01a20395-4f62-7bd2-9859-3540958ae773](../../../../../VA_Worlk_memory/sessions/01a20395-4f62-7bd2-9859-3540958ae773.md)，北京时间 15:05–23:57。

- **现象/根因**：Haze 与 AERO 都出现编译/错误修复后仍不显示。AERO 会话最终定位为活动相机使用默认 High Fidelity Renderer，而此前 AERO 仅挂在独立 Renderer；AERO 的 pass 因而没有执行。Haze 移动端默认 Balanced Renderer 起初也没有挂载 Haze Feature。
- **会话报告的适配实现**：Unity 6 RenderGraph 路径按版本宏隔离；URP 14 使用兼容 `Execute` 路径和 `RenderingUtils.ReAllocateIfNeeded`。Haze 还更换 URP 14 可用的 Compute sampler 名称，并修正 Composite/Bloom 的 Blit 尺寸处理。AERO 的 RenderGraph API、类型标识、Renderer Feature 引用、深度输入与相机 Renderer 配置也做了对应处理。
- **Renderer 接线报告**：AERO Demo 一度增加 Blur/AERO Renderer slot 并设置 Demo 相机 index；随后在当前 Glacier 场景排查时发现相机仍使用项目默认 Renderer，于是把 AERO 灯光与全屏雾 Feature 接入默认 High Fidelity Renderer、显式请求深度，并取消 Demo 专用模糊 RT 依赖。会话报告 Feature 映射为 7/7，Shader 有成功编译记录。
- **验证报告**：Haze、Pure Fog Runtime/Editor、`Assembly-CSharp` 的多次构建报告为 0 错误；AERO Shader 有成功编译记录，Unity Editor 程序集重载成功。某次独立批处理因 Licensing Client IPC 超时退出；另一次 `dotnet build` 因缺少生成的 ProBuilder DLL 未通过，不能据此称 Unity Editor 编译失败。
- **未验证**：AERO/Haze 没有完成最终 Play Mode/Game View 画面验收；AERO 相关场景仍有与其无关的云材质实例化错误。Haze/AERO 在每个目标质量档的最终实际执行状态需要通过活动相机与 Renderer 再确认。

## 2. Haze 移动档与计算简化

来源：[01a20212-c3dd-7e42-864c-2b844a0f75ba](../../../../../VA_Worlk_memory/sessions/01a20212-c3dd-7e42-864c-2b844a0f75ba.md)，北京时间 15:05–18:32。

- **静态预算**：High Fidelity 的 Froxel 网格报告为 `128×128×64`，约 105 万体素；三张 RGBA16F 体积纹理估算约 24 MiB/首个相机，额外相机还需历史缓冲。Tricubic 合成约 8 次 3D 采样/输出像素；Multiple Scattering 开启时最多 5 级模糊，God Rays 当时关闭。上述为会话中的源码/配置估算，不是 GPU 帧时。
- **移动档实现报告**：Android/iPhone 默认 Balanced Renderer 被接入 Haze，降为 `64×64×32`，采样改 Trilinear，关闭 Multiple Scattering 与 God Rays。按体素数和三张 RGBA16F 缓冲估算约 3 MiB/相机；Trilinear 把该采样点的调用数从 8 降到 1。
- **能力保护报告**：运行时增加 Compute、3D 纹理及相关格式能力检查；不支持时跳过雾效，可选散射/光柱能力不支持时单独关闭。不同质量档的 RendererFeature 使用各自渲染 Pass，避免相互覆盖。
- **其他计算优化报告**：体积外 Froxel 跳过后续高度/渐变/密度计算；复用灯光数据数组以去掉每帧临时 NativeArray；正值域的 `pow(x, 1.5)` 改写为 `x * sqrt(x)`。
- **验证边界**：Haze Runtime 与 `Assembly-CSharp` 构建报告通过；新增 Compute/Shader 优化没有新鲜 ShaderCompiler 记录，且没有 Android/iPhone 真机帧时、温升、兼容性或画面对比。

## 3. Pure Volumetric Fog：高度源、算法与移动预算

来源：[01a20299-e353-7f01-99df-364ad723b1c6](../../../../../VA_Worlk_memory/sessions/01a20299-e353-7f01-99df-364ad723b1c6.md)，北京时间 17:33–23:53。

### 高度源与 Mesh 烘焙

- 原实现需要至少一个有效 Terrain 来生成地面高度图与体积 bounds；留空 Terrain 列表表示自动查找，不代表无需高度源。普通 Mesh 深度只能遮挡雾，不能提供贴地高度。
- 会话报告实现了 Terrain、自定义高度图、固定平面三种来源，并把雾体积 Bounds 与高度源分开。自定义高度图资产记录归一化高度、世界 XZ 范围、高程范围和可选 Alpha 覆盖 Mask。
- 新增 Mesh Heightmap Baker，静态或蒙皮 Mesh 可烘焙为可复用高度图；烘焙每个 XZ 位置的最高表面。移动/变形后需重烘焙，多层地面、桥上下层或洞穴不能由单张高度图准确表示。
- Runtime 与 Editor 的 `dotnet build` 报告 0 警告、0 错误；最终 HLSL 未完成 Unity 编译，隔离导入因 Licensing IPC 失败；没有场景画面验收。

### 手机成本与已实现优化

- 按 1080p、雾覆盖全屏、最多 28 步估算，Ray Marching Full/Half/Quarter 分别约 5,810 万、1,452 万、363 万次迭代/帧。实际会受雾覆盖、场景深度、透射率提前退出影响；Quarter 只把低分辨率 Ray Marching 像素减到约 1/16，深度感知全屏合成仍会执行。
- 会话报告合成每个输出像素约 5 次场景深度和 4 次雾纹理读取；1080p 静态约 1,870 万次采样操作。Horizon Shadow 为 512²、4 方向、每方向最多 96 步，完整重建上界约 1.01 亿次高度读取；分 8 帧处理只是把尖峰摊到每帧约 1,260 万次，不减少总工作量。
- 第一轮建议基线是 Quarter、最大步数约 12、最小 4、关闭体积阴影、噪声关闭、缩小 bounds/最大雾距并使用 512–1024 高度图；按会话结论，单纯降低 Density 不一定减少循环步数。Heightmap/格式/Compute 能力和 Shader Model 4.5 都需要在目标手机验证。
- 会话报告落实了地面最低高度以下的确定空步裁切，同时保留原 Ray Marching 采样网格与梯形积分边缘样本；新增 Mobile 地形阴影质量 256²、2 方向、48 步（相对 High 估算约 1/16），实时阴影采样间隔默认 1，调大时复用结果并在 cascade 切换强制刷新。
- Runtime/Editor 构建报告 0 警告、0 错误；隔离导入因 Licensing IPC 失败，没有最终 HLSL/Compute 编译证据，也没有手机画面和帧时数据。高度 Min/Max 空域层级与平面解析积分没有在该会话实施。

### 形态演变与噪声 fallback

- 用户反馈形态主要随风整体平移；会话分析归因为固定 seed 二维 FBM 纹理只移动，且 Demo 的 `Noise Height Distortion` 为 0，细节噪声可能被步长与 mip 过滤削弱。
- 会话报告实现 RGB 不同噪声通道的平滑循环插值，让大/小形态用不同周期、相位、风向和风速演变；每个有效 Ray March 步仍保持两次噪声纹理采样。
- 新增双向 `Cloud Billow Height` 驱动云顶起伏，保留原 `Noise Height Distortion` 作为向下侵蚀；自动 Bounds 与 Shader 最大高度裁切纳入 billow，自定义 Bounds 不自动扩展并由 Inspector 提示。
- Compute 不支持或生成失败时，会话报告改用确定性、可平铺、最高 128² 的 CPU RGBA32 FBM 纹理；Compute 可用时仍优先使用。Demo 场景设置演变预设，新增字段默认值保持旧场景兼容。
- Runtime/Editor 构建报告 0 警告、0 错误，Unity 日志有 35 条雾 Shader 编译成功记录；未在手机验证画面/帧时，也未在无 Compute 设备上触发 CPU fallback。

## 4. 透明云层与俯视光照

来源：[01a203ae-acae-7e20-bf09-c46c6e2413a9](../../../../../VA_Worlk_memory/sessions/01a203ae-acae-7e20-bf09-c46c6e2413a9.md)，北京时间 22:35–23:53。

- **项目事实/现象**：会话报告矩阵按高 Y 到低 Y 生成，`i=0` 位于最高层；所有云 Quad 一次 `Graphics.DrawMeshInstanced` 提交。Unity Quad 的本地法线经 `-90°` X 旋转指向 +Y；Shader `Cull Off` 双面可见，但法线不会自动翻向下。用户报告 `volumeSamples=1` 后凸凹翻转消失，支持“多层混合顺序”是主因的判断。
- **已报告修改**：增加 `Force Low To High Cloud Order`，只重排矩阵提交顺序，不改云层实际高度；关闭维持高到低，开启改为低到高并重建缓存。该固定开关不做相机判断。
- **顺序边界**：`SrcAlpha OneMinusSrcAlpha`、`ZWrite Off` 与高度相关 Alpha/颜色使混合次序不可交换。固定高到低或低到高只适合特定观察方向；单次透明 Instanced Draw 不提供可靠的逐实例远到近排序保证。脚本修改的 `dotnet build` 被缺失的 Unity 临时 `project.assets.json` 阻断；未做画面验收。
- **光照分析与进行中修改**：早期 `abs(dot(View, Light))` 方案只会对称补亮，不能修正层序，也会产生反向散射；场景实例还曾把 Prefab 的 `fixTopViewLighting` 覆盖为 0。23:49 用户批准先做有符号高度受光、顶部入光/底部遮蔽、强前向散射/弱反向散射，暂不做体积步进。窗口截止时消息只报告已改公式并在检查 Pass/CBuffer/编译日志，未见最终编译和画面结果。
- **限制**：当前多层 Quad 是伪体积，没有 3D 密度和太阳光程积分；只能做方向性近似。上下视角是否接受、亮边位置和层序仍需场景 A/B。

## 5. 泳池水 GrabPass 迁移进度

来源：[01a203b4-3d82-7af3-a4aa-e1dc0e1b0e67](../../../../../VA_Worlk_memory/sessions/01a203b4-3d82-7af3-a4aa-e1dc0e1b0e67.md)，北京时间 22:41–23:02。

- 会话报告两条水 Shader 使用 Built-in 命名 `GrabPass`，但工程为 URP 14，现有折射没有可靠 URP 输入。
- 窗口内进度报告称已改为 URP 相机不透明纹理与屏幕坐标，移除旧 `_RefractionTex` 全局赋值并清理两个材质的遗留字段；另修正折射扰动下场景深度与水面眼空间深度的比较，并计划确保三档质量均请求不透明纹理。
- 用户消息“修复正确 效果正确”未附可读取图片事实；会话在窗口末仍在核查 Unity 导入/日志，截图请求超时。不能据此断言最终编译、Console 清零或水面视觉验收已完成。

## 6. CORE 候选与后续

- **CORE 候选：无。** Froxel 数值、Renderer/质量配置、插件路径、云层结构、SVC 与材质计数均为 Pura 当前工程事实。通用评估引用 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-22.md) 与既有 ARC-03、CTL-01、VAL-*。
- 待补证：最低目标 Android/iOS GPU/温升；Haze/AERO 与活动相机的运行画面；Pure Fog 高度图/Compute fallback 兼容性；云层排序与有符号光照 A/B；泳池水折射最终导入、颜色/深度输入及透明物体边界。

<!-- END automation:ta date:2026-11-22 layer:PROFILE -->
