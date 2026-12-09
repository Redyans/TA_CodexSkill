<!-- BEGIN automation:ta date:2026-12-03 layer:PROFILE -->
# ProjectACGMain UI 转场与 Gamma UI 记录｜2026-12-03

> 类型：PROFILE；工程：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。来源：[01a23b49-06cd-7713-acc4-afcb5cea94f1](../../../../../VA_Worlk_memory/sessions/01a23b49-06cd-7713-acc4-afcb5cea94f1.md)，消息 8–78，北京时间 17:46–22:07。用户明确要求 Main，当前可见 Main2 编辑器不是验收对象。素材图片在转录中只有占位；本日报没有查看原图、项目文件或 Unity。
> 以下实现、检查与编译结果均为会话报告，用户要求与纠正为直接文字证据。导航：[当日总览](../../../../Codex_Development_Digest_2026-12-03.md)、[渲染分类与转场参考](../../../references/CodexDaily/Development_Reference_2026-12-03.md)；工具安装与预览边界见 [ProjectACGMain PrefabBaker 记录](../../../../ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-03.md)。

## 1. 可替换遮罩的材质转场

**项目事实/现象**：需求从黑灰分格、斜切面板、细斜纹的 UI 遮幕/揭幕，扩展为可直接拖到 UGUI 的材质模板，并通过贴图换形状。早期浏览器页可播放/拖动 01–04 阶段，但用户需要工程内材质与场景预览。

**根因**：固定几何/程序图案难以覆盖多种美术形状；形状、时序、亮度与覆盖范围可分开编码为贴图通道。浏览器示意动画不能证明 Unity 的实际 Pass、裁剪和颜色链正确。

**项目约束或修正**：

| 入口/资产 | 会话报告的职责 |
| --- | --- |
| `Assets/Resources/UITransition/NavigationTransitionMask.shader` | UGUI 转场 Shader；保留原有属性接口并持续补齐颜色、裁剪与 Gamma 路径 |
| `Assets/Resources/UITransition/Materials/` | 可拖用 `.mat`；UGUI `Image.Material` 绑定后驱动 `_Progress` 0→1 |
| `Assets/GameScripts/HotFix/GameLogic/Module/UIModule/IndustrialShutterTransitionEffect.cs` | 接入现有导航转场协调器 |
| `GameModule.UI.NavigationTransitions.IndustrialShutterMask` | 指定遮罩纹理 |
| `UINavigator.SetNextTransition(NavigationTransitionEffectId.IndustrialShutter)` | 指定下一次导航的效果 |
| `Assets/Editor/UITransitionPreview/IndustrialShutterScenePreviewWindow.cs` | `Tools → UI → Transition Material Preview`；编辑模式预览、播放/拖动进度，另有真实场景 Play Mode 临时覆盖预览 |
| `Tools/Codex/generate_ui_transition_masks.py` | 固定随机布局生成遮罩与阶段/方向检查 |

通道合同如下，不把它当作其他 Shader 的默认 RGBA 定义：

| 通道 | 本实现含义 | 美术操作 |
| --- | --- | --- |
| R | 时间顺序，低值先出现、高值后出现 | 改形状和阶段推进；不是直接显示红色 |
| G | 斜纹明暗强度 | 提升/压低斜纹细节 |
| B | 面板亮度 | 定义不同块面的明暗 |
| A | 覆盖/不透明度 | 0 不显示、255 全覆盖；当日预设均全白 |

`_TransitionWidth` 为 0.001–0.5、默认 0.08，控制 R 灰阶在进度轴上渐变的宽度；`_EdgeSoftness` 仍只控制边缘高亮。加宽会使更多区域同时渐变，不能把它误作轮廓贴图模糊。`_DirectionAngle` 为 0–360°：0° 右→左、90° 下→上、180° 左→右、270° 上→下，中间角度旋转同一套遮罩。角度与宽度同步进入 13 个材质和预览滑杆。

**验证证据**：报告脚本验证灰阶段数、逐行默认右向左顺序、全 Alpha 覆盖，角度映射和更大宽度增加过渡像素的检查通过。原始验证脚本输出未附在转录中。

**未验证项/回退**：任意角度在非正方形 UI、边缘采样、缩放和实际设备上的结果没有验收证据；导航调用端的资源加载与时序也未完成 Player 测试。回退需保留材质参数/纹理与运行时消费接口配套，不以浏览器预览正常替代 Unity 验证。

## 2. 最终 13 套预设及方向修正

来源：同一会话，消息 45–69，20:30–21:35。

**项目事实/现象**：用户要求每格随机 1/2/3 段灰阶，并混合单角内凹/外凸四边形，随后明确不要圆形、默认右向左，最后要求任意角度可调。

**根因**：某些早期格子随机旋转把内部顺序转成上下或左向右；仅让整列排序不能保证格内时序。早期 RadialReveal、Rings 不符合后续“无圆形”要求。

**项目约束或修正**：固定随机种子，保留形状和阶段的随机混合，统一默认 R 通道右向左；单角图案移动一个顶点、其余三个固定。最终名单：

- `IndustrialShutter`、`ChevronWipe`、`GridScan`、`BladeWipe`；
- `RightToLeftTriadPanels`、`RightToLeftTriadShards`、`RightToLeftTriadChevrons`；
- `CornerQuadsInward`、`CornerQuadsOutward`、`CornerQuadsMixed`；
- `RandomGridMixed01`、`RandomGridMixed02`、`RandomGridMixed03`。

初始 `RadialReveal`、`Rings` 后改为折线预设，不作为最终可选圆形效果推荐。格子预设会话报告每张 32 格、1/2/3 阶段混排；0.6 秒是格子预览阶段采用的时长，不等于最终运行时全局默认。

**验证证据**：会话报告 13 张贴图逐行时序/Alpha 检查、材质参数、生成脚本语法和 GUID 重复检查通过；只证明数据与静态结构。

**未验证项/回退**：没有 Main 场景实播对照，也没有生成贴图的目标美术验收；随机种子固定有利复现，但不能自动保证合意构图。回退预设时保留资源 GUID 和材质引用，禁止仅恢复旧名字造成纹理错配。

## 3. Shader 编译修正与最终 Gamma UI 接入

来源：同一会话，消息 29–42、70–78，19:21–19:51、21:51–22:07。

**项目事实/现象**：初期出现 `unrecognized identifier 'fixed4'`。修正后有顶点/片元编译成功报告，但随后方向/宽度与 Gamma UI 适配继续改动，不能沿用早期编译结论覆盖最终版本。用户询问后才查明初版缺项目 Gamma UI Pass/LOD/收集链。

**根因**：早期 Shader 混用 HLSL/Cg 约定；后来发现普通 UGUI 单 SubShader 与项目专用 Gamma UI RT 的编码、混合、LOD 选择不是同一合同。

**项目约束或修正**：

1. 初期改为 Unity UI 兼容 `CGPROGRAM`、`UnityCG.cginc`、`UnityUI.cginc`，修正 UV 与进度端点漏底；这是一阶段修正，不是对最终 Gamma 版本的独立验收。
2. 最终报告补 LOD 200 的 `GammaUI` Pass 和 SceneView fallback、LOD 100 的 `GammaUI` Pass，按项目链路编码颜色并输出预乘 Alpha。
3. 保留 Stencil、Alpha Clip、方向和宽度；补 RectMask2D 柔边。
4. 登记 `Assets/GameScripts/HotFix/GameLogic/Module/QualityModule/Runtime/GammaUIShaderLodController.cs` 与 `Assets/Editor/AssetBundleCollector/AssetBundleCollectorSetting.asset` 的 `RuntimeShaders` 收集组。
5. 材质预览窗口选择普通编辑器 fallback，避免直接用 Gamma RT 输出规则预览；`SoftMaskForUGUI` 无此 Shader 的 GammaUI 代理，最终明确不支持 SoftMask。

**验证证据**：19:51 报告阶段 Shader 顶点/片元编译成功；22:07 最终适配只有定向静态检查、资源登记和 13 套预设保留检查。全仓 Unity 资源门禁被既有缺失 `.meta`、VFX GUID 变化拦截；早期 UI 门禁还有本地化 Key 缺项。不可写成全部门禁通过。

**未验证项/回退**：最终 Shader 导入/编译、编辑器脚本编译、Gamma UI Draw 实际命中、颜色空间/预乘边缘、RectMask2D、导航中断与设备 Player/Bundle 均待验；没有 SoftMask 兼容证据。目标场景曾指向 `Assets/TA_Test/Map_LookDev/Map_GameLobby_Debug.unity`，但可见编辑器属于 Main2，未完成 Main 场景可见验收。回退应同步 Shader、LOD 注册和收集项，保留用户未保存场景。

## 4. Profile 候选

- “贴图多通道可编辑转场”候选有生成与静态检查报告，缺项目运行画面，暂不升 CORE。参数必须实际连入计算与预览，不能只增加 Inspector 字段。
- Gamma UI 接入涉及 `LightMode`、LOD、颜色编码、混合、资源加载和预览六处合同，既有 [Shader 模块 CORE](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ARC-03`、`ORG-03`、`VAL-01`、`VAL-02` 已能表达验证要求；只保留本项目缺口与落实记录。
<!-- END automation:ta date:2026-12-03 layer:PROFILE -->
