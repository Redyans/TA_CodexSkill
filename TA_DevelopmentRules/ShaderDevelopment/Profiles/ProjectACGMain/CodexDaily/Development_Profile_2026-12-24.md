<!-- BEGIN automation:ta date:2026-12-24 layer:PROFILE -->
# ProjectACGMain 渲染程序集与逐物体阴影 Profile｜2026-12-24

> 类型：PROFILE；工程事实、版本和验证状态来自当天会话报告，本日报未打开 Unity 或重跑设备抓帧。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-24.md)、[渲染参考](../../../references/CodexDaily/Development_Reference_2026-12-24.md)、[Shader 入口](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. GameArt AOT/HotFix 迁移盘点

feature/TA_AOTtoHotFix 分支报告显示，HotFix/GameArt 有 151 个 C# 脚本，原 AOT/GameArt 仍有 9 个 C# 脚本、13 个资源文件和 2 个说明文档。保留在 AOT 的接口/状态包括 BlurOutlineContracts.cs、CapsuleShadowContracts.cs、CharacterLightingContracts.cs、PerObjectShadowContracts.cs、DistortionEffectState.cs、CharacterDistortedOutlineRuntime.cs、ScreenTapEffectPlayer.cs 和 ClickEffectInputGate.cs。PlanarReflectionController.cs 仍保留完整反射相机与 RenderTexture 逻辑，报告建议继续单独评估迁移。

会话给出的依赖方向为 GameLogic.dll → GameArt.dll → AOT.dll，基础包 RendererFeature 通过 AOT 契约与热更组件共享状态。统一渲染桥接接口被认为值得设计，但现有效果全部迁移改动较大，先统一调用入口的风险较低。

## 2. RenderFeature 目录与程序集调整

3 个 ScriptableRendererFeature/ScriptableRenderPass 入口曾被整理到 Assets/Shader/RenderFeature。第一阶段用 .asmref 保持 AOT 归属，检查报告称 3 个脚本哈希、原 .meta GUID 和 4 份大厅 RendererData 引用未变。随后核对发现目标目录多数脚本由默认 Assembly-CSharp 编译，已移除两个 AOT.asmref。最终报告称脚本仍归 Assembly-CSharp，原 GUID 和 RendererData 引用保持不变，未改 RendererData。

**验证边界：**只做静态哈希、GUID、JSON 和引用检查，没有在 Unity 刷新、编译或查看画面。Assembly-CSharp 随基础包编译，不能作为 HotFix 归属。Unity 生成的 .csproj 和导入后的程序集状态待确认。

## 3. 统一渲染桥接候选

会话核对了 16 份 RendererData。大厅四档都启用模糊描边，角色独立阴影只在部分档位和 Timeline 使用，两份 MultiCamera 配置明确关闭独立阴影。报告建议先增加统一桥接入口，保留每个 RendererData 的启用差异，不直接把所有效果迁入热更。

已报告的迁移规模与风险为：RadialBlur 136 行、CharacterDistortedOutline 255 行且风险较低；DistortionGrab 254 行、BlurOutline 361 行为中等；CapsuleShadowUE 725 行、PlanarReflection 约 700 行风险较高；PerObjectShadow 2547 行风险最高。统一调度必须保持 Pass 顺序、相机清理、阴影贴图和资源生命周期，否则可能出现重复绘制、漏绘、跨相机残留或低画质误启用。

## 4. PerObjectShadow 诊断与候选优化

当前直采路径报告称通过 _PerObject*ShadowSamplingParams.w 运行时选择质量，Shader 目录暂未声明 _PCF_LOW/_PCF_MEDIUM/_PCF_HIGH。若环境投影和自阴影保持独立质量选择，编译期方案至少形成 9 种质量组合；Receiver ID → 数组 slot 的 CPU 映射不会增加变体，只减少片元扫描和比较。环境投影按角色/枪械分段可跳过无关数组项，但必须处理对象重建、ID 复用和找不到映射时的无遮挡回退。

## 5. Pixel 10 抓帧线索

会话报告分析 Pixel 10 的第 25687 帧，游戏版本 0.2.783，图形 API 为 OpenGL ES 3.2。实际相机使用 URP-Lobby-Mid-Renderer，而逐物体阴影 Feature 只配置在 Lobby Ultra 与 HighFidelity Renderer，Mid/Low 未启用。该线索更支持“运行时 Renderer 缺少 Feature”方向，仍需用手机日志、RenderDoc 资源/绘制列表和工程配置回读确认。

## 6. 候选与后续验证

- 统一桥接接口暂留候选，不修改正式 CORE。
- 先在 Unity 刷新并检查程序集、RendererData 序列化和代表场景画面。
- 对 _PCF_* 方案输出变体报告，并分别编译 GLES/Vulkan/目标设备档位。
- 对 Receiver 映射和数组分组做 CPU 单测，再做 Forward 片元 GPU 时间对照。
- 复核 Mid/Low Renderer 的真实运行选择，确认是否存在可回退的阴影能力。

## 7. 来源

- [01a279d2-978d-7062-9828-73766e90ec5f](../../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a2a6b6-3bfb-7591-84ff-e119d609e073](../../../../../VA_Worlk_memory/sessions/01a2a6b6-3bfb-7591-84ff-e119d609e073.md)
<!-- END automation:ta date:2026-12-24 layer:PROFILE -->
