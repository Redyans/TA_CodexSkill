<!-- BEGIN automation:ta date:2026-11-26 layer:REFERENCE -->
# Timeline 嵌套 Prefab 缺失引用排查参考｜2026-11-26

> 类型：REFERENCE；适用范围：Timeline 主 Prefab 或 FX Prefab 中的嵌套 Prefab 显示为 `Missing Prefab`，需要区分引用丢失、依赖未同步和本地重新序列化。项目事实见对应 Profile；本参考记录可迁移排查方法，不新增强制规则。
> 既有边界见 [TimelineDevelopment](../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-VAL-01`，以及[Timeline 资产生成与 Prefab 绑定参考](../../references/timeline-asset-generation-and-prefab-binding.md)。

## 1. 适用场景

- Timeline 引用的 FX 或角色 Prefab 在 Inspector/Hierarchy 中出现 `Missing Prefab`。
- 父 Prefab 文本仍保存 `m_SourcePrefab`，但当前工程打不开子 Prefab。
- 打开/保存后工作区新增了 Missing 名称节点，需判断是原始依赖缺失还是 Unity 重新序列化的结果。

## 2. 前提与依赖

- 先保护父 Prefab 的未提交改动，记录当前分支和工作区状态；不要先刷新、保存、恢复或重建 `.meta`。
- 以序列化引用的 GUID 为资产身份。文件名相似或 Hierarchy 显示名不能替代 GUID 对应关系。
- 只检查明确目标的当前 checkout、对应 Git 历史和用户指定资源来源；当前分支缺少依赖不等于资源在所有分支或外部包中都不存在。

## 3. 实现或排查步骤

1. 在父 Prefab 中提取每个 `m_SourcePrefab` GUID，并在当前工程定位对应 `.meta`；记录缺失数量和完整路径，不只看 Inspector 标签。
2. 分别检查当前 Git tree 与引入引用的提交：确认提交是否新增/改写了嵌套 `PrefabInstance`，以及同一提交是否包含这些 GUID 的 Prefab 和原 `.meta`。
3. 将“引用目标当前不可解析”与“资源被删除”区分开；若当前提交没有依赖，优先核对正确分支、完整资源提交或外部资源包来源。不要根据一次缺失推断全局删除原因。
4. 比较父 Prefab 的本地 diff，识别 Unity 是否把 stripped prefab instance 改写成 Missing 节点。保留现有 diff，先从正确来源恢复子 Prefab 与原 `.meta`，然后让 Unity 重新解析。
5. 恢复后逐个检查 GUID 解析、Prefab 重开、Timeline FX 绑定和目标播放；确认内容正确后再决定如何处理之前由 Unity 生成的本地序列化差异。

## 4. 风险与不适用边界

- 手动改名 Missing 节点不会恢复组件和层级内容；为子 Prefab 重新生成 `.meta` 会得到新 GUID，不能满足父 Prefab 原有引用。
- Git 提交没带依赖只能证明当前仓库/提交缺少对应对象，不能排除依赖在其它分支、未提交资源或外部包中。
- 直接覆盖有本地改动的父 Prefab 可能丢失唯一序列化线索；恢复资源前先保留工作区文件或版本快照。

## 5. 验证与回退

- 验证当前 Git tree 中 GUID 到 `.meta` 的映射、引入引用的提交文件清单、恢复后重新导入的 Prefab 解析状态，以及 Timeline 播放时实际 FX 引用。
- 若恢复来源或 GUID 不确定，停止写入并保留父 Prefab；不要用新 GUID、手工节点重建或清理本地 diff 掩盖原始引用。
- 恢复无效时，回到保存的父 Prefab 与工作区快照，再继续追查正确依赖来源。

## 来源

- [01a21609-9564-7f40-9b04-b347fcd08bd9](../../../../VA_Worlk_memory/sessions/01a21609-9564-7f40-9b04-b347fcd08bd9.md)

<!-- END automation:ta date:2026-11-26 layer:REFERENCE -->
