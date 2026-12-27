<!-- BEGIN automation:ta date:2026-12-23 layer:PROFILE -->
# RenderDoc Bread Android 诊断与裁剪 Profile｜2026-12-23

> 类型：PROFILE；版本、目录与体积为当天会话报告/估算，本日报未打开源码或便携目录、未重新抓帧。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-23.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-23.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. Bread AI 体积与外置 Codex 分析

会话按当时目录估算完整便携包约 2.5 GB：`replaylab` 约 1.06 GB、`frame_analysis` 约 780 MB、RDC 快照约 396 MB、RenderDoc 核心约 200 MB。报告称体积主要来自 AI/ReplayLab 运行时、RGA/Mali 工具和快照，而非 RenderDoc 核心。此为当时分析口径，未在本日报复测。

会话建议按用途提供分层组合：仅 RenderDoc 核心；核心加 Shader 分析工具；或核心加 `BreadMCP`/`renderdoc_mcp_bridge` 并通过 ACP/Codex App Server 连接外部 Codex。外置模型循环仍需 MCP 桥接来传递当前 RDC、EID、Shader 与回放上下文。删除 Unity 解析器、RGA、Mali 或快照前需确认调用依赖；没有实际裁剪结果或新版体积验证。

## 2. Android 启动/超时诊断版部署

会话报告在 `RenderDocBread-1.46.151-151c-MuMu-Snapshots` 便携版更新 Android 启动输出与 Target Control 超时诊断、启动失败日志路径、`logs` 默认位置、中文翻译及 HTML 转义；维持 Android helper `151d` 兼容，并保留原版备份和旧日志。

会话报告 Development x64 编译成功，`RdcBread.exe` 与 `BreadCore.dll` 已更新，清单哈希同步；未发现正在运行的 `RdcBread.exe`。由于需要管理员权限，实际启动验证没有完成；没有重启游戏或重新抓手机帧。

## 3. 下载源码比较与不可调试包边界

会话比较了 `C:\Users\admin\Downloads\renderdoc` 与 `G:\renderdocChange`，说明两仓库没有共同 Git 基线。下载版提交 `3900cf4b` 报告增加 Windows `SetThreadContext` 注入、Vulkan 多 capturer bridge 和 HelpMe 命名；`SetThreadContext` 是 Windows 注入路径，不提供 Android 抓帧能力。

当前版本的 MuMu native-bridge ABI 适配报告会按宿主 ISA 选择 Layer ABI；下载版按游戏包声明 ABI 选择，可能不适合 ARM64 游戏运行于 x86_64 图形环境。以上差异不能证明不可调试 Android 包可抓帧，也未解决目标进程没有加载 RenderDoc Layer 的现象。继续排查应围绕当前 Android Layer 加载与 MuMu ABI 路径；本次没有合入下载版修改。

## 4. 未验证与回退

Android 黑屏/超时根因、实际 Layer 加载、不可调试包捕获、目标设备回放、管理员启动和新版体积均未验收。便携目录保留旧程序、日志和未提交改动；不得把下载仓库的 Windows 注入变化当作 Android 修复。后续按 [TOOL-VAL-03](../../../README_Tech_TAToolDevelopmentRules.md) 保留设备现场并单独验证。

## 5. 来源

- [01a28734-7a71-7340-a19c-46d9584804de](../../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)
- [01a2a2db-a09b-75b2-b216-216cbaaecd6f](../../../../../VA_Worlk_memory/sessions/01a2a2db-a09b-75b2-b216-216cbaaecd6f.md)
<!-- END automation:ta date:2026-12-23 layer:PROFILE -->