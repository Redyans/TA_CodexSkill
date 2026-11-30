<!-- BEGIN automation:ta date:2026-11-25 layer:PROFILE -->
# ProjectACG Animation Window 骨骼搜索入口记录｜2026-11-25

> 类型：PROFILE；项目标识：ProjectACG；涉及工作区：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client` 与截图对应的 `D:/work2025U3D/Valkyria/ProjectACG/Client`（分支 `feature/BTTest`）。可迁移的 Editor 工具迁移/入口排查见 [Unity Editor 工具跨工程迁移参考](../../../references/unity-editor-tool-cross-project-migration.md)。事实来自窗口消息，本日报未重新检查两个工程。

## 搜索工具恢复与界面未显示

来源：[01a2075a-7ca7-7b31-951e-668b64818320](../../../../../VA_Worlk_memory/sessions/01a2075a-7ca7-7b31-951e-668b64818320.md)，北京时间 15:42–16:25。

- **现象**：用户截图中的 Animation Window 没有骨骼搜索入口。最初搜索脚本和本地化项缺失于工作区，之后已从先前验证副本恢复并同步到两个工作区。
- **实现报告**：入口应在动画片段下拉框旁，菜单 `TA_Tools > Animation > Animation Window Bone Search`；窗口布局调整为搜索框位于片段选择栏旁。位置代码与本地化、`.meta`、Editor asmdef 均做过静态检查。
- **验证报告**：一轮程序集边界编译和 16 项功能测试通过；后续独立 smoke 中搜索/轨道筛选前 10 项通过，但合成 Escape 输入检查失败。较早布局版本的 16 项测试不能代替后续布局状态的全部回归。
- **目标工作区差异**：截图指向 `ProjectACG/Client` 的 `feature/BTTest`，此前恢复首先发生在 `ProjectACGMain/ProjectACG/Client`。会话报告已同步脚本和本地化项，但截图目标 `Library/ScriptAssemblies` 中没有搜索工具程序集。`Editor.log` 实际属于 Main2，不能用于判断 `feature/BTTest` 的编译错误；正确工程自己的 Console 状态仍未确认。
- **结论边界**：缺少目标 Editor 生成/加载程序集和实际 Animation Window 截图证据，不能判定入口已显示，也不能仅凭截图判断代码再次回退。需要在正确工作区刷新/等待域重载，并检查该工程自己的编译错误和程序集。

## 未解决项

- `feature/BTTest` 当前 Editor 是否成功编译、程序集是否生成，以及 Escape smoke 差异的原因仍未知。
- 搜索框在正确目标 Animation Window 中的最终位置没有视觉确认；本日报没有操作 Unity 界面。

## CORE 候选

- 无。菜单路径、程序集位置和两个 checkout 的状态是项目事实；排查入口不可见时按正确目标工程核实程序集的做法已由既有工具迁移参考覆盖。

<!-- END automation:ta date:2026-11-25 layer:PROFILE -->
