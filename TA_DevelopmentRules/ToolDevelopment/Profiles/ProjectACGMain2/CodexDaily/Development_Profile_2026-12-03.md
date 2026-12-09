<!-- BEGIN automation:ta date:2026-12-03 layer:PROFILE -->
# ProjectACGMain2 窗口标题与工具定位记录｜2026-12-03

> 类型：PROFILE。目标开发环境对应 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。仅来自指定 sessions 的当日消息，没有读取当前 VS Code、扩展、配置或工程。导航：[当日总览](../../../../Codex_Development_Digest_2026-12-03.md)、[工具与光照导出参考](../../../references/CodexDaily/Development_Reference_2026-12-03.md)。

## 1. VS Code 只显示路径与分支

来源：[01a239d7-33d0-7280-85a0-40db8022840d](../../../../../VA_Worlk_memory/sessions/01a239d7-33d0-7280-85a0-40db8022840d.md)，消息 1–12，10:58–11:16。

**项目事实/现象**：用户希望标题仅保留工程路径和分支，删除当前文件名与 VS Code 名称。修改用户设置后用户明确反馈“没显示啊，重新打开了”。

**根因**：会话最终查到工作区 `.vscode/settings.json` 的更高优先级 `window.title` 覆盖用户级设置。先前建议 `${gitBranch}` 也被会话自行纠正：该环境分支来自 **Branch in Window Title** 扩展，不是已验证的 VS Code 原生变量。

**项目约束或修正**：用户配置先被设置为 `${rootPath}`；后来改当前 Main2 工程实际生效的标题模板，保留扩展动态分支格式。用户级文件位于 `%APPDATA%/Code/User/settings.json`，工作区文件为上述 Client 下 `.vscode/settings.json`。完整最终模板和扩展版本没有在消息中给出，不自行拼装。

**验证证据**：用户文字直接证明第一次修改未生效；后续配置定位/修改为 Codex 报告。最终只建议执行 `Developer: Reload Window`，没有用户确认新标题已显示。

**未验证项/回退**：仍需观察实际标题、切换分支和重载后的表现；配置回读不能替代 UI 验证。回退只恢复对应层的标题设置，不动仓库分支或项目文件。既有参考见 [窗口、工程路径与分支识别参考](../../../references/development-environment-window-and-branch-context.md)。

## 2. 缺失 PrefabBaker 路径的中断调查

来源：[01a23b07-058d-77e2-b6d3-cf0223dbc579](../../../../../VA_Worlk_memory/sessions/01a23b07-058d-77e2-b6d3-cf0223dbc579.md)，消息 2–5，16:30–16:33。

**项目事实/现象**：用户请求分析 `Assets/Plugins/PrefabBaker`，会话在 Main2 报告该路径不存在，最近匹配的是 `Assets/TA_Tools/Common/MeshBaker` 中 Mesh Baker 的 `BatchPrefabBaker` 与 Editor 扩展；会话保存事件为 Interrupt。

**根因**：只确认了目标路径与当前 checkout 不匹配，尚无完整功能分析；相似名称不是同一工具的证据。

**项目约束或修正**：本日报只记录路径差异与待确认范围。Main 的光照 PrefabBaker 属于另一会话与另一 checkout，见 [ProjectACGMain PrefabBaker 记录](../../ProjectACGMain/CodexDaily/Development_Profile_2026-12-03.md)，不能把其功能、改造、编译结果套到 Main2 的 Mesh Baker。

**验证证据**：仅目录定位的会话报告，没有读取本机目录复验，也没有最终答复或工具运行结果。

**未验证项/回退**：需确认用户真实目标是 Main 的光照导出器，还是 Main2 的 Mesh Baker；功能、用法、版本、缺陷和优化方向均缺失。没有该会话已修改文件的证据，因此无可报告的代码回退。

## 3. Profile 候选

先确认 checkout 和实际路径，再定位同名功能，属于 [工具模块 CORE](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-DOC-03`；标题设置按有效配置层与实际 UI 验收，使用已有开发环境参考即可。不将尚未完成的调查包装成工具说明。
<!-- END automation:ta date:2026-12-03 layer:PROFILE -->
