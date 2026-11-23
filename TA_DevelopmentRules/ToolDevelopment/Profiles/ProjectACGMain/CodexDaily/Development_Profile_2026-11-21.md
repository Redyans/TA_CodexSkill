<!-- BEGIN automation:ta date:2026-11-21 layer:PROFILE -->
# ProjectACGMain 资产生成工具记录｜2026-11-21

> 类型：PROFILE；项目标识：ProjectACGMain；会话工作目录为 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`。通用方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-21.md)；工具规则见 [ToolDevelopment](../../../README_Tech_TAToolDevelopmentRules.md) 的 TOOL-OPS-02、TOOL-VAL-01～03、TOOL-EVO-01。以下仅记录会话事实与验证边界。

## 1. AnimationExporter 预览计划为空

来源：[01a1fcd8-7c9f-7eb3-949d-b47cf1b121ba](../../../../../VA_Worlk_memory/sessions/01a1fcd8-7c9f-7eb3-949d-b47cf1b121ba.md)，北京时间 14:43–14:47。

- **现象**：动画批量导出窗口提示生成/导出计划为 0。
- **工具行为报告**：代码在“可执行计划数为 0”时直接提示并停止，因此该对话将弹窗解释为导出前计划检查结果，不是已经开始写出后失败。
- **可能原因**：默认源目录为 `Assets/AssetRaw/character/hero/1001/ani`，截图看起来指向 `1000/ani`；当时会话检查的工作区里两者均不存在。另一个可能是源 FBX 命名为 `ani_ai_...`，而默认规则命中 `meshAi`、`meshA`、`meshB` 或通用 `meshXX`；若扫描到的文件均未命中，计划同样为空。
- **排查方法**：按预览摘要分别查看“源目录不存在/没有扫描到 FBX”与“未命中规则/冲突”，再核对当前 Unity 打开的工程和实际资源目录。
- **验证边界**：当时没有可访问的截图目录，未能确认实际 FBX 导入状态；只做静态逻辑分析，没有修改工具或在 Unity 复现。上述原因是候选，不是确认根因。

## 2. 100601 FBX Prefab 旧节点与空 Mesh

来源：[01a1fea7-7513-7610-9f5d-53193ec31a5c](../../../../../VA_Worlk_memory/sessions/01a1fea7-7513-7610-9f5d-53193ec31a5c.md)，北京时间 23:09–23:25。

- **项目事实/现象**：重新生成 `Assets/AssetRaw/character/hero/100601/model/mesh_100601_QHigh.fbx` 时，旧 Prefab 仍保留新源中不存在的 Eyeblend/Eyebrow SkinnedMeshRenderer 节点，出现 Mesh 空引用。
- **根因报告**：生成器遇到蒙皮节点 Mesh 缺失后，后续代码仍读取不存在/不适用的 MeshFilter；同时旧节点清理不完整。另有 `eyeshadow` 节点被误判成阴影代理的分类错误。
- **修正报告**：修改 `CharacterFbxPrefabBuilderWindow.cs` 的空 Mesh 处理和旧节点清理，并修正 eyeshadow 分类。
- **验证报告**：Unity 隔离验证 8 项通过，包含 100601 实际资源副本。
- **未验证项**：会话结束时仍在等待 Unity 编译完成；目标 100601 Prefab 尚未再次自动生成，实际显示未复验。空 Mesh 修复不能替代重生成后的资产与场景检查。

## 3. CORE 候选与待验证

- **CORE 候选**：无。两个结果分别依赖 ProjectACGMain 的 AnimationExporter 默认路径/命名规则和 100601 Prefab 生成器实现，只保留在 Profile；通用诊断步骤见 Tool REFERENCE。
- **后续验证**：确认 AnimationExporter 目标目录和命名规则后重跑预览；等待 Unity 编译完成后重新生成 100601 Prefab，检查 Mesh 引用、旧节点清理、手工内容和场景显示。

<!-- END automation:ta date:2026-11-21 layer:PROFILE -->
