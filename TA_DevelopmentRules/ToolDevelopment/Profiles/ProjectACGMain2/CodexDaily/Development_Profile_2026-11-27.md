<!-- BEGIN automation:ta date:2026-11-27 layer:PROFILE -->
# ProjectACGMain2 SVC 整理窗口方向与行对齐修正｜2026-11-27

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。可迁移交互方式见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-27.md)；SVC 写入/序列化细节见[多来源合并工具参考](../../../references/shader-variant-collection-merge-tool.md)。本文只记 11 月 27 日窗口内的交互修正；本日报未重新读取工具源码或打开 Unity 窗口。

## 修正报告

来源：[01a2177e-61d8-7523-bcfb-dcd9d9499d50](../../../../../VA_Worlk_memory/sessions/01a2177e-61d8-7523-bcfb-dcd9d9499d50.md)，会话从前一日延续；本文仅采用北京时间 11:56–14:46 的窗口消息。

- **单行箭头行为**：用户从 A 行点击箭头时，先前交互会弹出目标新建对话框，未实现预期的 A 合并到 B。会话报告现改为 A 行提供“去重合并到 B / 覆盖合并到 B”，B 行对称合并到 A；缺少另一侧集合或两栏指向同一资产时禁用箭头。第三栏保留批量合并目标用途。
- **行对齐**：用户指出各行控件未对齐。会话报告改用基于行宽的固定坐标绘制 Shader 名称、变体数、方向按钮和删除按钮，并使目标栏删除列与 A/B 栏对齐，不再受 Shader 名称长度影响。
- **会话报告验证**：项目 Unity `2022.3.62f3` 编辑器程序集编译与差异检查通过。

## 未验证项

- 没有在 Unity Editor 实际打开窗口检查行对齐、最小/最大宽度、空集合/同资产状态或点击后的操作语义。
- 没有真实执行去重合并、覆盖、删除、Undo 或目标 SVC 回读；编译和差异检查不能证明资产写入正确。
- 本次日报未读取项目源码和 SVC 资产，以上是会话报告而非本轮独立验证。

## CORE 候选

- 无。窗口方向、布局与 Unity 版本属于 ProjectACGMain2 工具状态；可迁移交互方法见 REFERENCE，不修改正式 CORE。

<!-- END automation:ta date:2026-11-27 layer:PROFILE -->
