<!-- BEGIN automation:ta date:2026-11-20 layer:PROFILE -->
# ProjectACG ShadowProxy 网格异常｜2026-11-20

> 类型：PROFILE；项目：ProjectACG Main，Unity 客户端位于 `Client`。通用定位方法见 [BindPose 诊断 REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-20.md)；既有 ToolDevelopment 规则见 [模块入口](../../../README_Tech_TAToolDevelopmentRules.md) 的 TOOL-VAL-01～03、TOOL-EVO-01。

## 1. 100601 face 网格数据不匹配

来源：[01a1f95e-70ce-7931-a79f-6cbdd85de5b3](../../../../../VA_Worlk_memory/sessions/01a1f95e-70ce-7931-a79f-6cbdd85de5b3.md)，北京时间 22:31–22:37。

- **项目事实/现象**：ShadowProxy 构建器在合并蒙皮网格时因 Renderer bones 与 Mesh bindposes 数量不一致而中止。转录中可见当前 `100601` QHigh Prefab 的 face Renderer 有 6 根骨骼，对应序列化 face Mesh 的 `m_BindPose` 为空（0 项）。
- **工具约束**：`CharacterPrefabShadowProxyMeshBuilder` 在合并前检查两者长度一致；这是它主动拒绝不完整网格数据，不是无声地生成错误 ShadowProxy。
- **可能根因**：会话报告 QHigh FBX 更换了 LFS 对象，face Mesh 子网格由一项变多项并重导出；原 Mesh 曾有 6 个 BindPose。新的 FBX 导入或后续 Mesh 生成可能丢失蒙皮/BindPose。FBX `.meta` 本次变化被报告为动画曲线压缩设置，单凭该改动不能解释 BindPose 数量。
- **验证证据**：Prefab 与 Mesh 序列化数据及生成器失败分支在会话中被直接比较；但日报没有访问工程文件或运行 Unity。
- **未验证项/回退**：没有检查当前 FBX 导入后的 face Mesh，也没有重导入、修复或重建 ShadowProxy；因此“FBX 导入导致丢失”仍是待证假设。应保留现有 FBX、Mesh、Prefab 改动，先查导入结果，再按缺失首次出现阶段修复。当天没有修改工具或资产。
<!-- END automation:ta date:2026-11-20 layer:PROFILE -->
