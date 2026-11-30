<!-- BEGIN automation:ta date:2026-11-27 layer:PROFILE -->
# ProjectACGMain BlendShape 绑定路径修复工具｜2026-11-27

> 类型：PROFILE；项目标识：ProjectACGMain；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。曲线根路径和窄范围重映射方法见 [Animation REFERENCE](../../../../AnimationDevelopment/references/CodexDaily/Development_Reference_2026-11-27.md)；工具交互方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-27.md)。以下实现与验证状态来自当天会话。

## 工具目标与实现报告

来源：[01a21bd8-09b6-7b50-bde3-ae7ade6d5f06](../../../../../VA_Worlk_memory/sessions/01a21bd8-09b6-7b50-bde3-ae7ade6d5f06.md)，北京时间 15:11–16:10。

- **入口与文件**：`TA_Tools/Animation/表情绑定路径修复`；窗口脚本为 `Assets/Editor/TA_Tools/Animation/BlendShapeBindingPathFixerWindow.cs`。
- **输入与路径选择**：手动选择 AnimationClip 和带 Animator 的参考角色 Prefab；工具扫描 Clip 中有 BlendShape 曲线的源网格路径，并从参考 Animator 根层级列出目标 Renderer 路径。源路径、目标路径由用户选择，不写死角色 ID 或网格名。
- **写入范围**：只重映射所选源路径下 `SkinnedMeshRenderer` 的 `blendShape.*` 曲线，不改同路径 Position/Rotation。默认原地覆盖 `.anim`，执行前确认并显示变更数量；若目标路径已有同名曲线则停止，避免覆盖现有关键帧。
- **空目标原因与提示**：单独的 `pre_hero_100101_QHigh` 模型 Prefab 没有 Animator，因此不能作为参考根提供目标路径；应选实际播放动画的战斗角色根 Prefab，例如 `cPre_hero_100101_battle`。会话报告已增加“参考角色没有 Animator”的警告提示。
- **会话报告验证**：Unity `2022.3.62f3` 编辑器程序集编译和定向差异检查通过。Unity 界面及 Clip 实际播放未验证；当时有多个 Unity 实例运行。仓库 harness 报告的文档链接、UI 本地化和 Android 权限白名单问题被会话归为与本工具无关，未在该会话修复。

## CORE 候选

- 无。菜单、文件路径、覆盖策略和 Unity 版本属于 ProjectACGMain 当前工具实现；可迁移路径与曲线处理方法见 REFERENCE。

<!-- END automation:ta date:2026-11-27 layer:PROFILE -->
