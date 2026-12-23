<!-- BEGIN automation:ta date:2026-12-14 layer:PROFILE -->
# ProjectACGMain 渲染开发记录｜2026-12-14

> 类型：PROFILE；对象为会话中的 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`，项目路径均相对该仓库。会话报告的源码、日志、编译和画面结果未在本次独立复验。本次未读项目源码、外部日志或图片。

导航：[总览](../../../../Codex_Development_Digest_2026-12-14.md)、[可迁移参考](../../../references/CodexDaily/Development_Reference_2026-12-14.md)、[Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md)。以下只保留当天消息；交接摘要和次日结果不作为补证。

## 1. 草地与水体：已有优化和晚间 LOD 工作分开记账

来源：[01a26eb9-dfd9-7bb1-8117-5b26fd8eb13b](../../../../../VA_Worlk_memory/sessions/01a26eb9-dfd9-7bb1-8117-5b26fd8eb13b.md)，当天范围 48–99，排除交接 56/64/95 与不可用历史 91/92。

### 1.1 已有优化及预热清单核对

- **项目事实/现象**：对象为 `Client/Assets/Shader/Scene/New/BattleScene_Grass/BattleScene_Grass.shader` 与 `Client/Assets/Shader/Scene/New/Water/Valkyria_StylizedWater.shader`。当天上午解释既有修改：草地删除胶囊阴影和地表融合，简化光照可能使高光/环境反射减弱；水体不再接收阴影和阴影染色，其余水效当时保留。不能将这些有意变化描述为完全保真。
- **根因**：水体移除阴影关键字后，原集合的部分组合变为重复；另发现 `BattleEffects.json` 仍保存旧记录。一次脚本把跨行 YAML 的 8 条误计成 7 条，属于统计解析错误。
- **项目约束或修正**：水体主集合从 11 条归并为 8 条，移除 `LIGHTMAP_SHADOW_MIXING`、`SHADOWS_SHADOWMASK`、`_MAIN_LIGHT_SHADOWS*`、`_ADDITIONAL_LIGHT_SHADOWS`、`_SHADOWS_SOFT`。报告已同步 `BattleEffects.shadervariants`、`ShaderVariantsCollect.shadervariants`、Windows/iOS 集合与 `BattleEffects.json`。保留光源方向、颜色和距离衰减供水体高光使用。草地普通阴影不与胶囊阴影一起删除。
- **验证证据**：消息 49 报告已有优化编译通过；55/63/69 报告源码、SVC 与 JSON 核对。13:02 的消息 69 说主集合有草地 8 条 Forward；22:33 的消息 90 又说当前集合没有草地条目。这两次快照冲突，消息未说明中间变化，本日报不推断最终草地数量。
- **未验证项/回退**：未有正式平台构建、真机画面对比或 GPU 性能数据；SVC 记录不等于最终包体剔除。当天没有可直接复用的精确回退提交证据，回退需围绕相关 Shader 和集合保留原有条目。

### 1.2 LOD 300/100 的最终需求与当日截止状态

- **项目事实/现象**：早期分析参考 `Chara_V2` 双档，共用材质/ShaderGUI，不增加质量 Keyword 和 Tonemapping。消息 73 报告扫描 78 个草地材质（14 个法线强度非零、6 个 Smoothness 非零）和 6 个水体材质；水体当时法线/折射/交界泡沫 6/6、焦散及自定义 Cubemap 5/6、海岸线 4/6、波浪和平面反射 0/6。这些是会话报告的当时素材使用快照，不是本次扫描。
- **根因/取舍**：低档重点移除水体高成本效果、草地逐像素光照。早期建议的水体约 11+→5 次采样仅是方案估算，随后用户扩大了反射等删减范围，不能当最终实现成本。
- **项目约束或修正**：用户明确“只把 Shader 和预热修改好”，撤回扩展到 `QualityModule` 和 `RuntimeShaders` 的计划。最终水体低档目标保留两层滚动法线、交界泡沫、透明混合和直射高光，移除波浪、折射、焦散、海岸线及整个反射组。交界泡沫不是海岸线。草地低档去法线贴图、附加光、环境反射、高光、SSAO；消息 76/87 说保留主光阴影和烘焙组合，88 又提出移除低档 Forward 主光阴影关键字但保留投射/Meta，最终接收阴影契约未在当天交付中确认。
- **实现进度**：消息 86 采用独立低档 Water Forward、草地共用 Forward 宏分支；93 报告低档 Water 主体已补，正在补公共 HLSL 的主光高光入口和深度复用；94 仍需显式设置高档 `LOD 300`、整理低档深度采样并保持 CBUFFER 布局一致；98/99 仍在收尾低档输入、预热与白名单覆盖。
- **验证证据**：当天没有这轮双档修改的成功编译、最终变体数或完成答复。上午旧优化的编译结果不能覆盖晚间新增低档。
- **未验证项/回退**：`maximumLOD` 自动随场景画质切换没有实施，不能宣称 Low 已选中 100。预热入口报告仅调用 `BattleEffects`，水体还有 `ShaderVariantsCollect` 精确白名单约束。需要完成两档编译、集合覆盖、LOD 手动切换和目标平台构建；高档画面保持只是目标，尚非验收结论。次日继续消息不计入本日。

## 2. 景深叠色：最终改为编辑器专用，验收按版本区分

来源：[01a272a6-83e6-7da1-a638-083dd31601d2](../../../../../VA_Worlk_memory/sessions/01a272a6-83e6-7da1-a638-083dd31601d2.md)，重点 4–25、48–64；交接与 UI 指令不作事实补充。

- **项目事实/现象**：用户选择 Game 视图前/背景叠色。入口 `Show Blur Ranges In Game View`，状态存在本机 `EditorPrefs`，默认关闭，不写 Volume 资产；Gaussian 显示 Start/End 范围，Bokeh 以蓝色/橙色表示焦点两侧离焦。用户随后明确反馈开关勾选但 Game 几乎无变化。
- **根因**：报告指出 Bokeh CoC 数值太小、编码尺度不匹配；Shader 的 `UNITY_EDITOR` 条件可能裁掉诊断代码，属于当时排查假设；编辑模式仅重绘窗口可能没有刷新相机。不能将三个方向全部写成已独立复现的根因。
- **项目约束或修正**：先归一化 CoC、修正开关刷新，并曾将诊断分支留在运行时 Shader、默认值为零。用户要求仅编辑器使用后，最终撤掉 Player 中的调试判断，拆到编辑器叠色实现；Gaussian/Bokeh 运行时 Shader 报告恢复为改动前一致。此过程涉及嵌入式 URP，属于当前项目案例，不推广为修改管线包的通用许可。
- **验证证据**：早期 Runtime/Editor 程序集编译通过（不同轮次警告数不同）；消息 59 报告在当前地图 Game 视图看到远树/天空橙色、近地蓝色。消息 64 的最终拆分版本只报告 C# 与编辑器叠色 Shader DX11 编译、运行时两 Shader 与基线一致；明确未再次目测。
- **未验证项/回退**：完整 Player 构建和手机性能未做。最后版本 Game 视图需重验；不能沿用 16:51 的画面报告证明 17:15 拆分版本。关闭编辑器开关是调试回退入口，正式景深路径保留基线。

## 3. 自动追焦：运行时组件与编辑模式预览

同一[会话](../../../../../VA_Worlk_memory/sessions/01a272a6-83e6-7da1-a638-083dd31601d2.md)，消息 26–47、59–73；组件为 `Client/Assets/GameScripts/AOT/GameArt/DepthOfFieldFocusTracker.cs`。

- **项目事实/现象**：用户要求目标清晰且后方持续模糊，并希望不进入 Play 即可调试、能把脚本挂在角色身上。
- **根因/实现**：景深以相机空间深度计算，应沿相机 forward 跟踪；`GaussianFarBlur` 更符合只模糊后方，Bokeh 同时可能模糊目标前方。报告实现平滑、可选 Renderer 边界、目标赋值、独立 `Volume.profile` 和停用恢复；更新发生在相机 Volume 混合前。消息 34 提出补同 Volume 控制冲突保护，47 提醒一个 Volume 只由一个追踪器控制；重复控制的实际保护行为未有独立测试报告。
- **使用步骤**：实际 Game 相机开启后处理；组件绑定 Camera、参与混合的 Volume、Hierarchy 角色实例的 `Focus Target`；可把身体 `SkinnedMeshRenderer` 放入 `Focus Renderer`。示例起点偏移 `0.25`、范围 `3` 只是调参起点。运行生成角色通过 `SetFocusTarget(spawnedCharacter.transform)` 赋值。挂在相机上可省略 Camera；挂角色上则明确指定相机和目标自身，脚本不会自动把挂载对象当目标，相机不用再挂第二份。
- **验证证据**：新增 Tooltip 时重复 `[SerializeField]` 引发 AOT 编译错误，消息 36/38 报告修复。消息 47 最终阶段 AOT 为 0 错误/41 项目警告，URP 两程序集 0 警告/0 错误，日志确认脚本和 Bokeh Shader 导入。消息 71 报告独立 Unity 编辑模式测试覆盖 Gaussian/Bokeh 距离更新与禁用后恢复原 Profile。
- **未验证项/回退**：当前地图移动角色追焦、最终画面未目测；多 Volume 权重/优先级、Layer Mask 仍需实际检查。组件仅启用时更新；若因此开启原本关闭的景深，主要 GPU 成本来自模糊。没有 CPU/GPU 实测，不称零开销。禁用组件后核查原 Profile 恢复。

## 4. TAA 相机运动矢量的共享 Mesh 生命周期

来源：[01a2728d-3a85-7dd1-8121-159e318f8fa1](../../../../../VA_Worlk_memory/sessions/01a2728d-3a85-7dd1-8121-159e318f8fa1.md)，消息 3–9。

- **项目事实/现象**：首错报告位于 `MotionVectorRenderPass.cs:188`，为 `DrawCameraMotionVectors()` 写共享全屏三角形的法线；不是场景模型 Mesh。该路径属于项目的 TAA 相机运动矢量改造。
- **根因**：URP/Core `14.0.12` 的 `Blitter.cs:85` 创建 Mesh 未加 `HideFlags.HideAndDontSave`；切场景销毁 Unity 对象，静态引用仍在，继续 `SetNormals` 触发 MissingReference。
- **项目约束或修正**：建议创建三角形/四边形时增加上述标记，并继续由 `Cleanup()` 释放；当天仅只读定位，未修改工程。两个 Unity 编辑器共用默认日志，最新 `Editor.log` 属另一 checkout，Main 的 `Editor-prev.log` 有相同堆栈，不能混用现场归属。
- **验证证据**：会话报告同版本隔离测试复现普通 Mesh 切场景销毁，加标记后保留。
- **未验证项/回退**：当前项目切场景、TAA、深度复制尚未复验；`CopyDepthPass.cs:161` 空引用与首错的因果关系未确认。尚无项目修复可回退。

## 5. 衣物半透明导致角色 RT 漏背景

来源：[01a273fd-ef09-7422-a807-47455112594f](../../../../../VA_Worlk_memory/sessions/01a273fd-ef09-7422-a807-47455112594f.md)，消息 2–12；目标 `Client/Assets/Shader/Character/Chara_V2/Chara_Cloth_V2.shader`。

- **项目事实/现象**：不透明身体后方本应遮住背景，半透明衣服覆盖后 RT 在 UI 合成却漏背景。
- **根因**：高低档 Forward 共用 RGB 因子处理 Alpha，`As=0.5, Ad=1` 得到 `0.75`；旁边 `Blend 1 Zero OneMinusSrcAlpha` 控制第二 MRT 附件，不能修复主 RT Alpha。
- **项目约束或修正**：两个 Forward 改为 `Blend [_SrcBlend] [_DstBlend], One [_DstBlend]`。RGB 和既有材质参数保留，不新增参数或批量重存材质；不透明 `One/Zero` 保持。空背景薄纱由 Alpha 平方恢复正常值，因此最终画面并非完全不变。
- **验证证据**：会话报告定向 diff 与 505 组 Alpha 数值验证通过。
- **未验证项/回退**：Unity 导入和场景对照未完成；需分别查看有身体垫底、悬空薄纱和 RT A 通道。可恢复两处 Blend 做同条件对比，避免回退无关材质。

## 6. Android 101301 品红：尚未定因

来源：[01a27372-16e1-7260-b6c5-e9015eddea45](../../../../../VA_Worlk_memory/sessions/01a27372-16e1-7260-b6c5-e9015eddea45.md)，采用 2–6、8–11、13–16，排除交接 7/12。

- **项目事实/现象**：`Client/Assets/AssetRaw/character/hero/101301/prefab/cPre_hero_101301_battle.prefab` 出现大块洋红；用户怀疑 Shader 绑定错误。会话确认材质引用可解析，身体、衣物、丝袜对应各自专用 Shader，丝袜为 `Valkyria/Chara/Chara_SilkStockings_V2`。
- **根因**：未知。附带运行日志被报告为 Android、Adreno 830/Vulkan；能看到角色详情与 Dissolve 流程，未见直接编译错误，缺实际绘制 Shader、Pass 和变体状态。粒子资源警告不能单独解释整人变紫。
- **项目约束或修正**：只读排查，未改 Prefab/材质。现有证据不支持替换成普通衣物 Shader；后续候选是编译、裁剪、资源包或运行材质问题。
- **验证证据**：仅会话报告的静态引用解析和日志排查；没有设备抓帧、对应包内保留报告，也未定位出错 Renderer/槽位。
- **未验证项/回退**：补设备实际 Draw 与对应构建裁剪证据；没有已实施修复或可声称成功的回退。

## 7. EyeReveal 深度 RT 的疑似遗留开销

来源：[01a27468-0feb-7a52-a837-fe198c80d97a](../../../../../VA_Worlk_memory/sessions/01a27468-0feb-7a52-a837-fe198c80d97a.md)，消息 2–6。

- **项目事实/现象**：`CharaEyeRevealDepthTexture_1440x1440_Depth` 是动态深度 RT；`PerObjectShadowFeature` 调用 `CharaEyeRevealDepthPass.cs`，按相机尺寸申请 32 位深度，截图名称的 1440×1440 是当时尺寸。
- **根因/诊断**：报告在当前 `Assets/Packages` 搜不到 `EyeRevealDepth` Shader Pass 或 `_CharaEyeRevealDepthTexture` 采样，只有编辑器预览保存/恢复全局变量；因此疑似只分配、清空、绑定而未参与画面，尚非运行时证明。
- **项目约束或修正**：开关 `enableEyeRevealDepthPrepass` 在 Battle High/Ultra/MultiCamera/Timeline 为 1，Lobby HighFidelity/Ultra 为 0。当天未改配置或删除 Pass。
- **验证证据**：源码搜索报告；没有抓帧或显存/耗时测量。
- **未验证项/回退**：旧 Bundle Shader 可能仍消费，需抓帧确认。任何禁用实验应保留 Renderer 原值；本日报不建议直接批量删除。

## 8. 候选与已有规则对应

Alpha 分离与材质兼容对应 `CMP-01`/`ARC-03`；资源生命周期与消费者排查对应 `ARC-04`；LOD、预热和包体证据对应 `VAL-03`；画面与性能边界对应 `VAL-02`，均见[既有 CORE](../../../README_Tech_URPShaderDevelopmentRules.md)。不重复定义规则。TAA 标记补丁、EyeReveal 下线、草地低档阴影契约仍保留为项目候选；本自动化不修改正式 CORE。
<!-- END automation:ta date:2026-12-14 -->
