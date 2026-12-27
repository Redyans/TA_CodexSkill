<!-- BEGIN automation:ta date:2026-12-22 layer:PROFILE -->
# WindowsToolBox TabDock Profile｜2026-12-22

> 类型：PROFILE；项目位置为 `G:\WindowsToolBox`，工具名 `TabDock`。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-22.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-22.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 会话报告实现

TabDock 1.0 报告使用原生 C++、免安装、无额外运行库依赖，支持窗口分组、标签切换、拖拽排序与拆分、多分组、自动隐藏、布局记忆、快捷键、标签改名和颜色标记。后续用户要求按 Unity 工程路径生成标签名、最小化到托盘、直接拖动窗口合并、加号选择同类窗口，以及拖入/分组后自动最大化。

报告数字：EXE 约 231 KiB、10 个窗口私有工作集约 1.95 MiB、空闲 CPU 接近 0%、切换消息平均约 2.32 ms、92 项自动化检查通过。

## 2. 验证边界

只报告独立桌面的跨进程窗口测试；Unity 实际工程、多显示器混合 DPI、任务栏合并和拖入自动最大化没有完整实测。工具应保持“应用独立运行 + 统一管理位置/尺寸/激活”的边界，避免画面捕获转发延迟。

## 3. 来源

- [01a29d0d-4484-7bd0-9ca0-976ec616d77d](../../../../../VA_Worlk_memory/sessions/01a29d0d-4484-7bd0-9ca0-976ec616d77d.md)
<!-- END automation:ta date:2026-12-22 layer:PROFILE -->
