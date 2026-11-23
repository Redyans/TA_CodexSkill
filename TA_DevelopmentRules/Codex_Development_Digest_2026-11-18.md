<!-- BEGIN automation:ta date:2026-11-18 layer:INDEX -->
# Codex 开发制作经验日报｜2026-11-18

> 类型：当日总览与索引；可迁移方法见 REFERENCE，项目状态见 PROFILE；本索引不定义强制规则。
> **日期范围**：Asia/Shanghai，2026-11-18 00:00（含）至 2026-11-19 00:00（不含）；等价 UTC 区间为 2026-11-17 16:00（含）至 2026-11-18 16:00（不含）。
> **来源筛选**：指定 sessions/ 共 119 份 Markdown；16 份文件含窗口消息，共 396 条带时间戳消息。排除本自动化会话 1 份（20 条）后，15 个技术会话、376 条消息进入整理；按消息时间筛选，仓库指令和环境注入不作为开发事实。ADB 安装状态作为当天工具环境事实收入工具 Profile。
> **覆盖主题**：ProjectACG BaseLit/NBShader 变体与材质开关、Android 角色特效/描边与非 Legacy 动画采样、角色池渲染状态恢复、NPC FBX→Prefab 配置、UE 云 Shader 迁移。
> **产出**：本索引、2 份 REFERENCE 和 4 份 ProjectACG PROFILE，共 7 份 Markdown 和 7 个文档 .meta；复用现有 CodexDaily 目录，未修改正式 CORE。
> **未验证项**：Android/Player 构建变体与材质效果未验；角色池修复未在设备复现且 PlayMode 测试未运行；动画采样修复的 dotnet 编译受缺少 .NET Framework 4.7.1 引用程序集阻断、真机未验；NPC 工具未在真实 FBX 上生成 Prefab；云资源生成器未完整运行；描边真实深度格式和参数 A/B 未确认。

## 1. 当日文档索引

| 层级 | 文档 | 内容与定位 |
| --- | --- | --- |
| REFERENCE | [Unity Player 非 Legacy 动画采样与 Animator 宿主](AnimationDevelopment/references/CodexDaily/Development_Reference_2026-11-18.md) | SampleAnimation 在 Player 的前提、Animator 宿主处理和验证边界。 |
| PROFILE | [ProjectACG 非 Legacy 转场采样与菲涅尔问题](AnimationDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-18.md) | CharacterDissolveEffect 采样异常、脚本修正报告和 Android/编译未验证项。 |
| REFERENCE | [Shader 变体、移动端差异与深度问题排查](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-18.md) | SVC 与 Player 变体口径、参数开关迁移、设备对照和描边深度诊断。 |
| PROFILE | [ProjectACG Shader 变体、角色描边与云 Shader](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-18.md) | BaseLit/NBShader、特效材质、V2 描边和 UE 云 Shader 移植状态。 |
| REFERENCE | [Unity 对象池状态恢复与资源命名适配](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-18.md) | Renderer 状态生命周期恢复，以及按源 FBX Mesh 名生成目标名称。 |
| PROFILE | [ProjectACG 角色池、NPC Prefab 与云资源工具](ToolDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-18.md) | forceRenderingOff 修正、NPC 配置和 AnimatedClouds 生成器状态。 |

## 2. 来源会话

- [01a1ea3a-4be0-74a3-a981-0f1fe3627403](../VA_Worlk_memory/sessions/01a1ea3a-4be0-74a3-a981-0f1fe3627403.md)：Android 溶解菲涅尔资源链排查。
- [01a1ecb3-fc1b-7122-812b-8abd94ad97dd](../VA_Worlk_memory/sessions/01a1ecb3-fc1b-7122-812b-8abd94ad97dd.md)：非 Legacy 动画在 Android Player 采样报错及修正。
- [01a1ecb4-858d-7d71-8370-3b6a87f00113](../VA_Worlk_memory/sessions/01a1ecb4-858d-7d71-8370-3b6a87f00113.md)：角色死亡溶解公共 HLSL 采样器错配诊断。
- [01a1ecc6-a069-71d0-802c-e6e9246c99ba](../VA_Worlk_memory/sessions/01a1ecc6-a069-71d0-802c-e6e9246c99ba.md)：本机 ADB 安装与版本确认。
- [01a1e8fa-53c6-7570-8796-c6ec61c5b961](../VA_Worlk_memory/sessions/01a1e8fa-53c6-7570-8796-c6ec61c5b961.md)：BaseLit 材质开关、变体裁剪和 Pass 统计。
- [01a1ece0-7413-7812-a25e-ae0949ac43ab](../VA_Worlk_memory/sessions/01a1ece0-7413-7812-a25e-ae0949ac43ab.md)：UE AnimatedClouds 迁移和透明/交界行为核对。
- [01a1ed9b-492e-7e70-8dab-539f69227f1a](../VA_Worlk_memory/sessions/01a1ed9b-492e-7e70-8dab-539f69227f1a.md)：NBShader 参数功能迁移、材质状态核对与 SVC 收敛。
- [01a1ede0-d35d-7793-bfa7-df195aaf8145](../VA_Worlk_memory/sessions/01a1ede0-d35d-7793-bfa7-df195aaf8145.md)：云 Shader/脚本适配，Unity 生成器未完成运行。
- [01a1edf0-8bc9-7c43-9580-deedc0fda053](../VA_Worlk_memory/sessions/01a1edf0-8bc9-7c43-9580-deedc0fda053.md)：编队角色显示缺失、对象池渲染状态恢复。
- [01a1eec8-eafa-7321-94a5-e047cdc01dd4](../VA_Worlk_memory/sessions/01a1eec8-eafa-7321-94a5-e047cdc01dd4.md)：角色 FBX→Prefab 工具 NPC 配置。
- [01a1eed8-aade-73a1-aa64-16838aeb451d](../VA_Worlk_memory/sessions/01a1eed8-aade-73a1-aa64-16838aeb451d.md)：BaseLit/NBShader 构建日志变体计数口径。
- [01a1eeea-723a-7320-b50c-09ffb070cd54](../VA_Worlk_memory/sessions/01a1eeea-723a-7320-b50c-09ffb070cd54.md)：100501 E 技能 Android 曝光异常与 NBShader 组合风险。
- [01a1ef02-b2c1-7e92-9355-48dff1d327d2](../VA_Worlk_memory/sessions/01a1ef02-b2c1-7e92-9355-48dff1d327d2.md)：剧情角色 RT 描边碎片与相机深度假设。
- [01a1ef0c-4429-7643-9fab-03e9d59560da](../VA_Worlk_memory/sessions/01a1ef0c-4429-7643-9fab-03e9d59560da.md)：Android 真机描边闪烁和深度状态诊断。
- [01a1ef23-3180-7e52-9ba2-b78af2f33c35](../VA_Worlk_memory/sessions/01a1ef23-3180-7e52-9ba2-b78af2f33c35.md)：StoryCharacterRTStage FOV/裁剪范围与描边 A/B 建议。

<!-- END automation:ta date:2026-11-18 layer:INDEX -->
