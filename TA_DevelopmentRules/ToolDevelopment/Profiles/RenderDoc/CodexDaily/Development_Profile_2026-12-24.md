<!-- BEGIN automation:ta date:2026-12-24 layer:PROFILE -->
# RenderDoc BreadFrames 与 Android 抓帧状态｜2026-12-24

> 类型：PROFILE；路径、分支、工具和验证状态来自当天会话报告。仅总结指定会话，不读取源码或抓帧本体。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-24.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-24.md)、[工具模块入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. Android/MuMu 诊断结论

会话报告分析 MuMu 中游戏进程仍存活，但在完整等待期内没有 RenderDoc Target Control 握手，进程映射未出现 RenderDoc Layer。现有代码会在 MuMu native bridge 下按宿主 ISA 将 ARM/ARM64 应用映射到 x86_64/宿主图形 ABI，不能仅凭 /lib/arm64 路径切换为 ARM64 helper。游戏包被记录为不可调试，root 检测和 Layer 设置回读成功也没有证明 Layer 已进入游戏进程。

后续抓帧报告还确认实际相机/Renderer 选择是 URP-Lobby-Mid-Renderer，而逐物体阴影 Feature 仅配在 Lobby Ultra 与 HighFidelity Renderer。该线索支持“运行时 Renderer 缺少 Feature”方向，但 Android Layer 未加载和不可调试包限制仍未闭环。

## 2. 两个源码树比较

C:\Users\admin\Downloads\renderdoc 报告为 HelpMe 分支，HEAD 3900cf4b，主要变化为 Windows SetThreadContext 注入、Vulkan bridge 和 HelpMe 命名。G:\renderdocChange 报告为 codex/android-capture-repair，当前 Android 代码包含 MuMu native-bridge ABI 适配、设置回读和超时 PID 诊断。两个仓库一度存在 24 个合并冲突，目标目录原有未提交文件与构建产物均保留。

会话报告明确下载提交没有 Android 抓帧改动，Windows 进程注入不能进入 MuMu guest 游戏进程。为避免增强隐藏注入或伪装身份，未把相关注入/命名改动迁移到当前树。

## 3. BreadFrames 独立模块迁移

在保留 Downloads 目标仓库原有 HelpMe 文件不动的前提下，报告称迁移了 util/frame_analysis 的 42 个文件、RDC/Unity Shader/Mali/RGA/SMOL-V 分析、报告生成、BreadFrames.exe、frame_analysis、PySide2 组件和 glslang.exe。Python 53/53 测试、Python 3.6 语法兼容、空计划 HTML/Markdown/JSON 报告和实际 Sony RDC 样例均有会话报告成功，样例生成 PNG、Shader、报告和 results.json。

未迁移 ReplayLab/MCP/AI 主程序集成、qrenderdoc Shader Performance 面板、Android Layer/ABI 抓帧改动。没有对两边源码目录做提交或覆盖。

## 4. 未验证项与回退

- Android 不可调试包在 MuMu 或真机上仍没有受支持的 RenderDoc 抓帧路径，root、全局 Windows Hook 或切换 helper 都未被证明有效。
- 18:45:41 新日志文件在当时共享目录中不存在，无法逐行核对该次启动。
- Android 设备、MuMu Layer 支持、完整 Target Control 和实际游戏 Draw/Shader 采集未完成。
- 迁移工具模块虽有静态/样例测试报告，尚未证明完整 HelpMe 主程序可构建或所有未提交改动兼容。

## 5. 来源

- [01a2a2db-a09b-75b2-b216-216cbaaecd6f](../../../../../VA_Worlk_memory/sessions/01a2a2db-a09b-75b2-b216-216cbaaecd6f.md)
<!-- END automation:ta date:2026-12-24 layer:PROFILE -->
