<!-- BEGIN automation:ta date:2026-11-23 layer:PROFILE -->
# ProjectACGMain2 Prefab 覆盖与材质 Overlay 记录｜2026-11-23

> 类型：PROFILE；项目标识：ProjectACGMain2；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用方法见 [Timeline REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-23.md)；规则入口见 [TimelineDevelopment](../../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-ARC-02`、`TML-VAL-01`。以下仅记录窗口内会话报告，本日报未读取项目源码或运行 Unity。

## 1. QHigh 在嵌套大招 Prefab 中消失

来源：[01a20691-7125-7e41-bfec-56ed8692c66d](../../../../../VA_Worlk_memory/sessions/01a20691-7125-7e41-bfec-56ed8692c66d.md)，北京时间 12:03–13:03。

- **项目现象/根因报告**：源 `cPre_hero_100301_battle.prefab` 仍有 `pre_hero_100301_QHigh`；大招宿主中嵌套的角色实例带有 `m_RemovedGameObjects` 覆盖，fileID `7193163194887401597` 对应该节点。
- **历史证据报告**：覆盖首次出现于提交 `3d47ffa5d241f19b3323d1372294359aab81bb79`；父版本没有此移除记录。工具代码当时与当前相同，按对话中的挂载位置和处理范围，没有证据证明截图中的 FX 保存按钮主动删除了角色 QHigh。
- **修复报告**：从 `tPre_100301_bigskill01.prefab` 移除该条实例覆盖，使实例重新继承源 battle 中的 QHigh 子树；13 个物体继续默认未激活，与源 Prefab 一致，没有强制打开。
- **验证边界**：会话报告只移除一行且其余资产内容哈希未变；源 battle 和 `.meta` 未改。未在 Unity 打开或播放目标 Timeline，`git diff --check` 看到的是文件原有尾随空格。
- **因果限制**：Git 可定位首次保存覆盖的提交，不能证明是手动删除、工具操作或有意清理。

## 2. CharacterMaterialSwap Overlay 空槽修复

来源：[01a20880-6fa1-7662-b01d-ff35784aa0ed](../../../../../VA_Worlk_memory/sessions/01a20880-6fa1-7662-b01d-ff35784aa0ed.md)，北京时间 13:03–23:59。

- **预期/实现区分**：`mode: 0` 为替换槽位；`mode: 1` 为追加绘制。追加模式保留源 Renderer 的 `sharedMaterials`，使用额外 Overlay 复用原 Mesh；不会把 0–5 个槽扩成 0–11，也不会重建一张 Mesh。
- **现象与根因报告**：Overlay 材质数组按 Mesh 子网格数创建，但只给当前选择槽赋 Clip 材质，其余槽为空。只选槽 4 时，其他空槽仍可能被绘制成缺失材质粉紫，覆盖原角色外观；早期测试只断言空槽为 null，没有验证渲染结果。
- **修复报告**：未选槽改用专用 `CharacterMaterialOverlayDiscard.shader`，该材质不写颜色和深度；选中槽使用 Clip 材质。兜底 Shader 无法加载时跳过创建 Overlay，避免生成空材质槽。
- **Mesh 限制**：会话指出目标 100901 FBX 的 `isReadable: 0`，不能假设可读回三角形并重建 Mesh；采用不绘制材质避免依赖该路径。
- **验证报告**：补充多子网格材质断言和 URP 像素渲染回归测试；`GameLogic.EditMode.Tests` 构建报告 0 错误，`git diff --check` 通过。
- **未验证项**：Unity EditMode 测试没有实际运行，Shader 导入和 100901 Timeline 画面未复验；仍需确认真实源材质数组、Overlay 生命周期与不同 Clip 状态。

## CORE 候选

- 无。`m_RemovedGameObjects`、素材路径、`mode` 枚举、Overlay Shader 和目标 FBX 可读性均为该项目/Profile 事实；通用排查模式见 Timeline REFERENCE。

<!-- END automation:ta date:2026-11-23 layer:PROFILE -->
