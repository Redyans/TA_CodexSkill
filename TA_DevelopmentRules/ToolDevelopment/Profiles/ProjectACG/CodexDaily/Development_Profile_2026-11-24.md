<!-- BEGIN automation:ta date:2026-11-24 layer:PROFILE -->
# ProjectACG Jenkins 构建失败与 Shader 报告告警｜2026-11-24

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`。通用排查见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-24.md)；工具规则见 [ToolDevelopment](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-VAL-01`、`TOOL-VAL-03`。以下是会话日志分析报告，本日报未重新读取 Jenkins 日志或项目源码。

## 1. Shader 变体报告为空与打包失败

来源：[01a20c1e-7e44-7bf1-8b4c-b93ee5503542](../../../../../VA_Worlk_memory/sessions/01a20c1e-7e44-7bf1-8b4c-b93ee5503542.md)，北京时间 13:54–13:59。

- **现象**：Jenkins 提示 Shader 变体报告目录存在但没有 txt 文件；用户询问是否导致构建失败。
- **因果证据**：会话报告该告警在 13:46:30 的 Post Actions 阶段输出，而 Unity 已在 13:46:28 失败，因此空报告不是本次失败原因。缓存复用导致无 Shader 编译时，工程流程也会将空报告作为告警。
- **失败链报告**：HybridCLR 的 `BuildDLLCommand.cs` 在找不到 `GameLogic.dll` 后主动终止。日志没有最早的 `error CS...` 或完整 Bee/Tundra 编译错误；`CS0618` 与 `CS0414` 被识别为 warning，不是失败根因。
- 会话另见 Unity 授权告警，但未证明它导致脚本编译失败。应在 Jenkins 节点查最早脚本编译/程序集错误；脚本问题修复后再单独用 `FORCE_REBUILD_SHADERS=true` 检查 Shader 报告。
- **未解决**：具体哪段脚本/程序集导致 `GameLogic.dll` 未生成，消息证据不足；授权告警是否独立环境问题也未定。

## CORE 候选

- 无。当前流水线阶段和 HybridCLR 输出属于工程实现事实；缺少编译根因，不能推广为确定诊断结论。

<!-- END automation:ta date:2026-11-24 layer:PROFILE -->
