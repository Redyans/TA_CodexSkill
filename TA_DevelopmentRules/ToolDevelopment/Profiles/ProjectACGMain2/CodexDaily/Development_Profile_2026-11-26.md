<!-- BEGIN automation:ta date:2026-11-26 layer:PROFILE -->
# ProjectACGMain2 SVC 快速整理工具记录｜2026-11-26

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用多集合交互见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-26.md)；SVC 序列化、去重和覆盖边界见[多来源合并工具参考](../../../references/shader-variant-collection-merge-tool.md)；相关既有工具规则为 `TOOL-CMP-01`、`TOOL-ARC-01`、`TOOL-UI-01`、`TOOL-OPS-01`、`TOOL-OPS-02`、`TOOL-VAL-01`、`TOOL-VAL-02`。实现和测试状态只取窗口内会话报告。

## 工具目标与实现报告

来源：[01a2177e-61d8-7523-bcfb-dcd9d9499d50](../../../../../VA_Worlk_memory/sessions/01a2177e-61d8-7523-bcfb-dcd9d9499d50.md)，北京时间 18:54–20:48。

- **入口与文件**：Unity 菜单 `TA_Tools/TA/SVC 快速整理`；窗口实现为 `Assets/Editor/TA_Tools/TA/ShaderVariantCollect/ShaderVariantCollectionQuickOrganizerWindow.cs`，共享写入逻辑位于 `ShaderVariantCollectionMergeWindow.cs`。
- **操作布局**：源集合 A、源集合 B、目标集合各自显示其持有的 Shader，三栏独立滚动；最终布局每行只显示一个 Shader 名称、变体数与操作控件，不显示资产路径。选择框、名称、数量、合入箭头和删除按钮使用固定列宽；目标栏保留空操作列以对齐。
- **操作语义**：A/B 行可勾选后批量处理，也可用 `→` 将单个 Shader 去重合并到目标；未选目标时会提示创建。目标栏可按行删除，三栏均有删除入口。批量“去重合并”保留目标其它内容；“覆盖所选 Shader”只替换对应 Shader 的变体，不替换其它 Shader。删除和覆盖提供确认，写前校验序列化结果并登记 Undo。
- **实现取舍报告**：工具复用现有 SVC 序列化/校验路径，避免通过 `ShaderVariant` 构造函数重建旧变体。切换集合后会在操作前刷新清单，避免旧选择作用到新目标；只用 B 作为来源也应允许合并。
- **会话报告验证**：Unity 2022.3.62f3 编辑器程序集编译和差异检查通过。没有在 Unity 窗口实测布局、菜单交互、删除/合并、Undo 或真实 SVC 回读。编译曾在项目 `Temp` 留下临时 DLL，清理受执行策略阻止；会话称该文件不在 Git 提交范围内，后续是否清理未确认。

## CORE 候选

- 无。菜单、路径、Unity 版本和具体实现均为 ProjectACGMain2 工具状态；可迁移交互方法留在对应 REFERENCE，正式 CORE 不变。

<!-- END automation:ta date:2026-11-26 layer:PROFILE -->
