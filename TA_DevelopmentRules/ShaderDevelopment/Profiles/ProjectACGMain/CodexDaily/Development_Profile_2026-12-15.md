<!-- BEGIN automation:ta date:2026-12-15 layer:PROFILE -->
# ProjectACGMain 渲染与场景控制记录｜2026-12-15

> 类型：PROFILE；对象为会话中的 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`。本 Profile 汇总当天文字转录中的项目事实、报告结果与候选，不代表本次重新检查仓库或运行 Unity。

导航：[总览](../../../../Codex_Development_Digest_2026-12-15.md)、[可迁移参考](../../../references/CodexDaily/Development_Reference_2026-12-15.md)、[Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. 草地与水体 LOD、预热集合

来源：[会话](../../../../../VA_Worlk_memory/sessions/01a26eb9-dfd9-7bb1-8117-5b26fd8eb13b.md)。

- **项目事实/现象**：目标为 `Client/Assets/Shader/Scene/New/BattleScene_Grass/` 与 `Client/Assets/Shader/Scene/New/Water/`。会话报告新增 LOD 100；草地低档去掉法线采样、附加光、假光、环境反射、高光、SSAO 与 `DepthNormals`，保留主光、烘焙 GI 和阴影投射。水体低档去掉波浪、折射、焦散、海岸线、反射及阴影质量变体，保留可选法线、交界泡沫、透明混合和简化高光，并复用一次场景深度采样。
- **根因/取舍**：目标是低档减少计算与变体；增加 SubShader 不会自行切换游戏画质，运行时仍需 `maximumLOD` 设置者选档。
- **项目约束或修正**：会话报告更新 `BattleEffects.shadervariants`、相关 JSON、ShaderVariantsCollect 集合及 JSON；水体/草地目标签名逐项一致。用户随后要求草地高光恢复，LOD 300 的主光、附加光和场景假光路径恢复原 URP BRDF（GGX），LOD 100 继续无高光；这次没有增加预热变体。
- **验证证据**：变体集合与 JSON 的静态签名比对和 `git diff --check` 报告通过；后续独立 Unity 工程报告草地 5 个 Pass 编译通过。
- **未验证项/回退**：第一轮低档改动没有 Unity 导入/场景视觉验收；高光恢复没有画面对比或移动端验收。`maximumLOD` 运行时选择未在本次会话验证。可按目标 Pass/LOD 单独回退，保留另一档与集合原始记录。

## 2. EyeReveal 深度预 Pass 的关闭入口

来源：[会话](../../../../../VA_Worlk_memory/sessions/01a27468-0feb-7a52-a837-fe198c80d97a.md)。

- **项目事实/现象**：会话给出的控制项为 `Enable Eye Reveal Depth Prepass` / `enableEyeRevealDepthPrepass`，位于活动 URP Renderer Data 的 `PerObjectShadowFeature`。答复列出的战斗配置为 `Battle-High`、`Battle-Ultra`、`Battle-MultiCamera`、`Battle-Timeline`；Lobby 两份配置当时已关闭。
- **根因/约束**：开关属于 Renderer Data 配置，不是独立场景后处理选项；关闭后已分配 RT 未必立即释放。
- **项目修正建议**：对目标活动 Renderer 关闭该项；若只影响一个场景，需先确认该场景实际使用的 Renderer 资产，不要按资产名推断。
- **验证证据**：以上为会话中的配置操作建议；没有本次资产回读或实际场景运行验证。
- **未验证项/回退**：Profiler 仍见 RT 时可重启 Editor 后再观察创建行为，但该操作结果当日未报告。回退为恢复原 Renderer Data 值。

## 3. 抽卡展示的清晰中间层与 Layer 配置

来源：[Layer 配置会话](../../../../../VA_Worlk_memory/sessions/01a277b4-c62b-79a2-b07a-765bb1c54615.md)、[后处理时序会话](../../../../../VA_Worlk_memory/sessions/01a27992-692b-7a83-b0a3-724192f1b187.md)。

- **项目事实/现象**：会话分析抽卡背景与角色共用 `URP-Battle-Timeline` 相机，后处理中的 DOF 会模糊同一画面中的角色和特效；`Screen Space - Overlay` 前景 UI 位于全屏 3D 图像之上。该 Renderer 上的建议绘制层为现有 `BattleWorldUI`（Layer 24）。会话报告普通战斗 Renderer 在 `AfterRenderingTransparents` 绘制该层，`URP-Battle-Timeline` 则在 `AfterRenderingPostProcessing` 绘制。
- **根因/取舍**：After-PostProcessing 的 Render Objects 可保持对象清晰，但会绕过其后的 Bloom、Tonemapping、Color Grading。会话提出在项目定制 URP `PostProcessPass` 的 DOF 之后、Bloom 之前绘制，继续参与后续合成；同时需保留场景深度并以 `LessEqual` 测试、关闭深度写入。此为设计方案，不是已实现代码。
- **项目修正/配置建议**：复用 `BattleWorldUI`，让展示相机 Culling Mask 可见该层、Renderer 普通 `Transparent Layer Mask` 排除它，专用 Render Objects/中间层的 `Layer Mask` 仅绘制它，避免重复绘制。最初的 Render Objects 建议为 `AfterRenderingPostProcessing`（600）、`Transparent` 队列、关闭 Override Material、`LessEqual` 深度测试、关闭深度写入和 Camera Override。World Space Canvas、UIParticle、普通粒子与 Mesh 特效可作为候选内容；Canvas 与材质须支持对应绘制 Pass 和深度测试。截图示例的 Canvas 为 World Space、1920×1080、位置 `(0,0,6)`、缩放约 `0.003826`，只适用于 FOV 38°、距离 6、16:9 的配置。运行时 `GachaStageLayers.Apply` 会将 `_rewardInfoEffect` 递归改回 `Timeline` 层，需在正式接入时调整 Layer 管理。
- **验证证据**：会话报告完成源码、Prefab、Renderer 配置和运行日志分析；截图配置被文字答复评为大体正确。没有实际 Render Objects/After-DOF 绘制、颜色或深度遮挡验证。
- **未验证项/回退**：尚未编译定制 `PostProcessPass`。建议在 DOF→TAA→Motion Blur 之后、Panini/Bloom/UberPost 之前插入绘制，保留景深后的颜色和场景深度，以 `SRPDefaultUnlit`、`UniversalForward`、`UniversalForwardOnly` 标签绘制透明队列，使用 `LessEqual` 且不写深度；同时覆盖无 DOF、MSAA sample 数、深度保留及项目 Bloom mask。会话估算自定义阶段可复用颜色缓冲，但深度保留/RT 切换可能抵消收益；Render Objects 也可能引入最终 Blit。两者没有真机 GPU 耗时数据。回退是移除新增后处理绘制入口并恢复原 Renderer 配置；Layer 复用方案需确认战斗与抽卡对象不会串画。

## 4. POS 自阴影闪烁诊断

来源：[会话](../../../../../VA_Worlk_memory/sessions/01a277c0-0e64-71c3-83d8-d62b323b5a7f.md)。

- **项目事实/现象**：角色 shadow proxy `mesh_hero_100901_01_shadow_QHigh` 与角色网格重叠时出现闪烁。用户报告将可见角色网格加入 `Stencil Renderers` 后似乎不闪；关闭 Self Shadow 或关闭 POS 也不闪。
- **根因/诊断**：会话源码分析报告代理 Shader 的 `ShadowCaster` 有 `ZWrite On` 与 `ColorMask 0`，因此不写颜色仍可写 POS 阴影深度；Stencil Renderer Pass 写对象 ID 并按相机深度裁剪。关闭 Self Shadow 会跳过相应自阴影合成/采样。最符合 A/B 现象的候选是 proxy 接收区域与角色可见表面覆盖/深度不匹配；单靠截图和源码无法排除 shadow acne、bias 或 PCF 影响。
- **项目修正**：没有改 Prefab 或 Shader。会话建议用同一镜头比较 proxy、可见网格、两者同时，并临时切 Hard 阴影；若仍闪再分开检查 bias 与代理动作贴合。
- **验证证据**：用户报告的 A/B 观察与会话报告的静态源码路径；没有 receiver ID 纹理、阴影图或同帧 Frame Debugger 对照。
- **未验证项/回退**：唯一根因未定，不把候选升级为已修复结论。验证试验只改接收 Renderer/阴影选项并恢复原设置即可回退。

## 5. Lobby 高画质管线与单场景 Volume 覆盖

来源：[会话](../../../../../VA_Worlk_memory/sessions/01a277cc-3dd7-7950-a2e2-b9d02340be18.md)。

- **项目事实/现象**：会话报告 `URP-Lobby-HighFidelity.asset` 在启动/登录 `main.unity`、`Map_ACG_GameLobby`、`Map_MainStoryExploration`、`Map_ACG_CharacterDetail`、`Map_ACG_AIchat_Spacehouse` 等局外场景使用；战斗切 `URP-Battle-High`。质量档、PC 与移动端运行时会再选择对应管线。
- **根因/约束**：`Map_ACG_AIchat_Hall` 的 Volume Profile 被 `Map_ACG_AIchat_Hall_light` 共用；直接改共享 Profile 会同时影响两个场景。会话报告 `pp_LookDevVolume_bedroom0720 1.asset` 同时被 `Map_ACG_AIchat_Hall` 与 `Map_ACG_AIchat_Hall_light` 使用；现有 `PerObjectShadowVolume` 提供 `selfShadowEnabled` Override。
- **项目修正建议**：只影响 `Map_ACG_AIchat_Hall` 时先 Clone Volume Profile；添加 `Per Object Shadow` Override，仅勾选 `Self Shadow` 的 override 并将值关闭，保留 Environment Shadow 与其他默认值。
- **验证证据**：会话报告对运行时切换、Volume 读取路径与 Profile 引用做了源码/资源交叉核对；没有 Frame Debugger 或真机场景验证。会话称关闭后跳过对应绘制并释放 Self Shadow RT，此性能效果尚未测量。
- **未验证项/回退**：确认目标质量档、运行时覆盖顺序和重新加载后的行为；回退为移除该 Override 或恢复原 Profile 引用。

## 6. 候选与已有规则

抽卡绘制阶段、EyeReveal 资源释放、POS receiver 匹配都只是项目候选；没有足够的运行时证据升级为 CORE。本模块已有行为保真、Pass/资源接口和变体验证要求可参照 `CMP-01`、`ARC-03`、`ARC-04`、`VAL-02`、`VAL-03`，见[Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md)。
<!-- END automation:ta date:2026-12-15 -->
