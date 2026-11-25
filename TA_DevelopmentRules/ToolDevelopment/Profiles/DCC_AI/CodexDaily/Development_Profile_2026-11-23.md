<!-- BEGIN automation:ta date:2026-11-23 layer:PROFILE -->
# DCC_AI Windows 工具分发记录｜2026-11-23

> 类型：PROFILE；项目标识：DCC_AI；会话工作目录位于 `G:/Connect/ConnectDocs/Doc/WorkDoc/Repor/Work_word/Valkyria/DCC_AI`。通用方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-23.md)；项目事实来自 [01a20681-bd12-7913-9c96-c26baa9ee298](../../../../../VA_Worlk_memory/sessions/01a20681-bd12-7913-9c96-c26baa9ee298.md)。

## 1. 可分发目录与前置条件

- 会话识别的 Windows 工具目录为 `C:/Tools/AppInstaller`（包含 ADB 依赖）和 `C:/Tools/iOS`（包含 `ios.exe` 等依赖）。
- 仅发送右键菜单快捷方式不完整；接收方需拿到工具依赖，并分别运行各目录的 `Register-ContextMenu.ps1` 注册菜单。
- Android 使用前需开启 USB 调试并授权目标电脑；iOS 需安装 Apple 设备驱动、信任电脑，且 IPA 签名满足目标设备安装条件。

## 2. 身份文件与验证状态

- 打包时排除 `selfIdentity.plist`；会话明确指出该文件含当前电脑身份私钥，不能随工具分发。
- **验证边界**：会话确认当前目录和脚本可迁移，但没有在另一台电脑执行安装/注册/卸载流程；目标 Windows 版本、设备驱动、USB 授权和签名仍未实测。
- CORE 候选：无。目录、脚本名和设备依赖是该工具部署事实；分发包需清除本机身份材料的通用考虑见 Tool REFERENCE。

<!-- END automation:ta date:2026-11-23 layer:PROFILE -->
