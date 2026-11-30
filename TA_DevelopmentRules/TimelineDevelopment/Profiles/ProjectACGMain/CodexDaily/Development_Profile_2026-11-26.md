<!-- BEGIN automation:ta date:2026-11-26 layer:PROFILE -->
# ProjectACGMain 100201 入场 FX 嵌套 Prefab 引用状态｜2026-11-26

> 类型：PROFILE；项目标识：ProjectACGMain；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。通用排查见 [Timeline REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-26.md)；Timeline 资产/绑定边界见[既有生成与 Prefab 绑定参考](../../../references/timeline-asset-generation-and-prefab-binding.md)及 `TML-DOC-01`、`TML-VAL-01`。以下事实为窗口内会话对当前 checkout 和 Git 历史的报告；本日报未重新读取工程资产或历史。

## 1. 现象与分析

来源：[01a21609-9564-7f40-9b04-b347fcd08bd9](../../../../../VA_Worlk_memory/sessions/01a21609-9564-7f40-9b04-b347fcd08bd9.md)，北京时间 12:08–12:15。

- **现象**：`Assets/AssetRaw/character/hero/100201/timeline/admission_timeline/fx/tPre_fx_100201_admission_playing.prefab` 打开后出现 `Missing Prefab`；父资源为同目录上级的 `tPre_100201_admission_playing.prefab`。
- **当前 checkout 状态（会话报告）**：FX Prefab 保留多个 `m_SourcePrefab` GUID，但其中 7 个在当时的 `Assets` 和当前 Git 版本中没有对应资源/`.meta`。当前父级引用没有被证明在所有分支或外部资源来源中都不存在。
- **证据缺项**：窗口文本没有保留这 7 个 GUID 的具体值，也未记录 Unity 版本；修复前需回到原 Prefab 序列化与目标工程确认，不能只凭本文定位资源。
- **最可能根因（会话分析）**：提交 `7f70a9d824`（“100201 入场更新 timeline”）把原有完整节点序列化改为新的嵌套 `PrefabInstance` 引用，修改了 9 个入场 Timeline 相关文件，却没有在该提交中带入这些 GUID 对应的子 Prefab。提交前曾可见 `play_dg`、`play_zidan`、`play_tuowei` 等节点内容。
- **本地变化**：会话观察到 FX Prefab 有约 490 行新增、306 行删除，部分 stripped 节点被 Unity 改写为名称含 `Missing Prefab with guid` 的普通对象。该本地修改与缺失引用状态相符；会话没有恢复或改写它。

## 2. 项目修正与验证边界

- **建议步骤**：先保留当前 FX Prefab 的工作区改动，再从正确分支、完整提交或外部资源来源找回 7 个子 Prefab 及原始 `.meta`，以原 GUID 重新解析。单纯重导入、手动改节点名或新建 `.meta` 都不能补回原引用。
- **证据边界**：对 7 个 GUID 的缺失、提交文件范围和本地 diff 是会话中的只读仓库核对结论；资源是否存在于其它分支/资源包尚未确认。没有在 Unity 重开 Prefab、修复引用或播放 Timeline。
- **未验证/回退**：依赖恢复与 Timeline FX 播放仍未完成。处理前保留父/FX Prefab 的原始工作区状态；找到正确依赖后再重载验证，来源不确定时停止改写并保持本地 diff。

## CORE 候选

- 无。此处依赖 ProjectACGMain 的具体路径、提交 `7f70a9d824`、Prefab GUID 和工作区状态；通用 GUID/依赖排查步骤保留在 REFERENCE。

<!-- END automation:ta date:2026-11-26 layer:PROFILE -->
