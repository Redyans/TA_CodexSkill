<!-- BEGIN automation:ta date:2026-11-23 layer:PROFILE -->
# Pura 云层、体积雾与 URP 效果记录｜2026-11-23

> 类型：PROFILE；项目标识：Pura；会话报告版本为 Unity `2022.3.62f3`、URP `14.0.12`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-23.md)；规则入口见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ARC-03`、`VAL-01`～`VAL-03`。本日报没有读取工程源码、日志或场景。

## 1. AERO Volumetric Fog 在 URP 下不可见

来源：[01a20395-4f62-7bd2-9859-3540958ae773](../../../../../VA_Worlk_memory/sessions/01a20395-4f62-7bd2-9859-3540958ae773.md)，北京时间 00:24–00:39。

- **现象与根因报告**：`Glacier_Demo` 主相机使用默认 Renderer（`m_RendererIndex=-1`），AERO Feature 先前只挂在单独 Renderer 上；因此效果组件和资源存在仍不代表该相机执行其 Pass。
- **接入修正报告**：将全屏雾和灯光 Feature 加入默认 `URP-HighFidelity-Renderer`，保留已有 Feature 并更新映射；PC、Mobile 和默认 Renderer 显式请求深度；移除材质对 Demo 专用模糊 RT 的依赖。静态检查报告 7 个 Feature ID 与映射一致。
- **第二个根因**：后续图片仍无效果时，Shader 编译日志报告 `EvaluateAmbientProbe` 未声明。会话将 URP 14 分支改为引用 `ProbeVolumeBlendStates.hlsl` 提供兼容回退。
- **验证状态**：Renderer 映射检查通过；第一次导入报告中 Feature 缺失警告消失、Shader 曾有成功编译记录、Tundra 编译和程序集重载成功。但这些编译记录早于最后一次 HLSL 修改。最后修改后的 Shader 未重编译，GameView/Play Mode 未验；会话报告自动审核拒绝了进入 Play Mode 的操作，之后没有结果。
- **环境注意**：独立 `dotnet build` 因缺失生成的 ProBuilder DLL 失败，不等同于 Unity Editor 编译失败。

## 2. BK 多层云的排序、方向光照与颜色控制

来源：[01a203ae-acae-7e20-bf09-c46c6e2413a9](../../../../../VA_Worlk_memory/sessions/01a203ae-acae-7e20-bf09-c46c6e2413a9.md)，北京时间 00:05–11:39。

- **方向光照根因报告**：URP 14 的 `_MainLightPosition.xyz` 被会话确认是采样点指向光源；使用 `normalize(-_MainLightPosition.xyz)` 会翻转顶部/底部入光。改为 `normalize(_MainLightPosition.xyz)` 后，按当时参数估算的顶部/底部因子由约 `0.06/0.56` 变为 `0.56/0.06`。
- **排序与光照是两个因素**：低到高切片顺序影响透明混合；它不能修正主光方向。`abs(dot)` 会对称抬高前向与反向散射，不能当作顶部受光修正。项目报告新增 `Force Low To High Cloud Order`，默认关闭，并调整 `Fix Top View Lighting` 的职责。
- **形态现象**：俯视移动圆斑来自各向同性二维 FBM 噪声与宽频 `cloudBillow` 高度起伏；风主要移动采样坐标，RGB 通道插值使形态重组，并非速度场/Curl 流动，所以增大风速不会自动拉成长云带。
- **形态候选**：降低 `cloudBillowHeight`、`noiseAmount` 与 `noiseCoverage` 可减弱圆岛；建议加入沿风向拉伸、横风向压缩和方向性侵蚀，坐标变换不增加噪声采样。窗口内这些各向异性改造仍是建议，未实施。
- **预设/场景报告**：新增四个俯视 `.mat` 预设：Balanced、Soft、Crisp、Dense；后续报告称 `Glacier_Demo` 已绑定 Balanced 并启用俯视修正。场景/Shader/材质有导入记录，但没有最后修改后的成功编译请求或 GameView 截图。
- **颜色控制根因报告**：Inspector 的 `Clouds → Color` 实际绑定 `_ScatteringColor`，而 `Scattering → Color` 绑定 `_CloudsColor`；Manager 在 `overrideCloudColor` 开启时会每帧覆盖前者。`Absorption=24` 通过高度项 `H^Absorption` 快速压低该颜色贡献；它不改变透明度，也不衰减直射散射，不能按真实体积吸收理解。窗口内最终修复仍是分析建议，未报告完成。
- **未确认项**：用户截图中的编辑器实时状态与保存场景状态不一致；会话报告明确磁盘场景和可见 Inspector 不能互相代替。没有对最终俯视光照/预设作视觉验收。

## 3. Pure Volumetric Fog 参数、流动与散射

来源：[01a20299-e353-7f01-99df-364ad723b1c6](../../../../../VA_Worlk_memory/sessions/01a20299-e353-7f01-99df-364ad723b1c6.md)，北京时间 00:01–23:46。

- **Inspector 与预设报告**：参数标签、悬停说明及枚举已中文化，底层字段、脚本名、组件类名、菜单名和 GameObject 名称保持原样。新增柔和贴地雾、翻涌云雾、强风破碎云、厚重风暴等预设；后续又新增“山谷晨雾”并写入 `Glacier_Demo`。编译报告通过，晨雾参数和场景序列化值相互核对。
- **俯视形态分析**：`PureVolumetricFogNoise.compute` 产生各向同性 value-noise，`largeUV=(positionWS.xz+windOffset)/_LargeNoiseScale` 令俯视轮廓呈圆斑/圆环；`cloudBillow` 会进一步显示噪声的高度等值线。风偏移和多通道插值只移动/重组纹理，不构成沿流线的拉伸。
- **当时给出的临时调参候选**：`cloudBillowHeight` 从 28 降至 6–12、`noiseAmount` 从 0.64 降至 0.35–0.50、`noiseCoverage` 从 0.38 降至 0.18–0.28；大尺度噪声建议 900–1200、细节尺度 160–220。候选值不是已验证最终预设。
- **散射修正报告**：正各向异性现在增强朝光源观察时的前向散射；Inspector 参数改称“散射范围 / 方向性”。接近 0 时角度较宽，正值更集中，负值偏背光；这是角度范围，不是世界空间距离，也未增加 Shader 采样。Runtime/Editor 编译报告通过，Editor 有 4 条测试框架过时 API 警告。
- **功能边界**：现有雾支持场景透射衰减、方向光散射、体积阴影和基于局部密度的近似自遮挡；未实现沿太阳方向的云体厚度积分与多次散射，银边透光不完整。
- **山谷晨雾报告**：新增 Inspector 预设并应用 `Glacier_Demo`，降低密度与高度、暖色雾光、减弱侵蚀/云顶起伏并开启慢风和形态演变。会话按消光公式估算 500/1000 世界单位透射率约 0.67/0.45。Editor/Runtime 构建报告通过，但没有 GameView 截图；日出色彩、太阳角度、天空和曝光未一并调校。

## 4. URP 14 全屏 Box Blur

来源：[01a20462-750a-76d1-bfd8-eeb1c90f57ba](../../../../../VA_Worlk_memory/sessions/01a20462-750a-76d1-bfd8-eeb1c90f57ba.md)，北京时间 01:51–02:27。

- **输入代码问题**：所贴 URP 12 示例 C# 查找 `Hidden/Box Blur`，Shader 声明却是 `Hidden/Blur`，名称不一致会导致材质查找失败。
- **实现报告**：按 URP 14 新增可配置全屏可分离 Box Blur，接入 High Fidelity 与 Balanced Renderer，默认关闭；只处理 Base Game Camera，不模糊 UI Overlay，Performant 档未加入。
- **实现参数/优化报告**：默认半径 5、Quarter 分辨率、1 次迭代；低分辨率 RT 上完成两轴模糊再放大合成，使用双线性采样合并相邻卷积采样、复用 RTHandle、关闭临时 RT MSAA，并保留相机 HDR 格式。
- **静态成本报告**：按 1920×1080 默认设置约 570 万逻辑取样/帧，相较原始全分辨率两遍约 4560 万约少 8 倍；这些是采样计数估算，不是 GPU 毫秒。
- **验证**：独立 URP 14 C# 编译通过、Renderer 资产引用映射核对通过。没有 Unity Shader 导入/编译、实际场景画面或目标 GPU 测试；全工程 `dotnet build` 被缺少 ProBuilder `project.assets.json` 阻断。

## 5. OverCloud 适配请求在窗口结束时的状态

来源：[01a208fa-16be-7340-a02a-4fbfafe03125](../../../../../VA_Worlk_memory/sessions/01a208fa-16be-7340-a02a-4fbfafe03125.md)，北京时间 23:16–23:56。

- `OverCloudDemo.unity` 场景开关、云材质和 `Broken` 预设均有引用，云量不是零值；不可见更可能是管线接入问题，而不是场景预设。
- 会话检查到插件使用 `OnPreRender`、`CameraEvent` 命令缓冲和 `BuiltinRenderTextureType.CameraTarget`，没有发现 URP Renderer Feature。仅调天气参数不能让 Built-in 绘制路径自动进入 URP。
- 用户于 23:52 要求适配 Unity `2022.3.62f3` / URP `14.0.12`。午夜前的进度提出保留 Built-in 路径，并在 URP 分支显式接通相机深度、云颜色/深度 MRT 和最终相机颜色合成；Built-in Deferred GBuffer、`LightEvent` 先按 URP 分支隔离。
- **窗口内状态**：只有开始执行计划的进度消息，没有完成、编译或画面结果。本日报不读取该会话午夜之后内容，因此不能确认后续是否完成。

## CORE 候选与验证缺口

- CORE 候选：无。上述 Shader、材质、场景、Renderer、Feature、关键字和版本均是 Pura / ProjectACG 的 Profile 事实或尚未验证的候选。
- 关键未验证项：AERO 最后一次 HLSL 修正后的 Unity 编译与 GameView；BK 云最终材质颜色和俯视画面；晨雾真实视觉；Box Blur Unity Shader 导入和目标设备帧时；OverCloud URP 14 移植完成度。

<!-- END automation:ta date:2026-11-23 layer:PROFILE -->
