<!-- BEGIN automation:ta date:2026-12-10 layer:PROFILE -->
# ProjectACGMain2 材质调色工作流续建与验收边界｜2026-12-10

> 类型：PROFILE。目标为 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。本轮仅整理指定 sessions；没有访问当前源码、OpenSpec 工件、编译日志或 Android 构建。

导航：[总览](../../../../Codex_Development_Digest_2026-12-10.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-10.md)。

## 1. 来源

| 会话 ID | 当日消息 |
| --- | --- |
| [01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) | 807–835；Main2 调色工作流继续核查与实现 |
| [01a25ed2-069f-7ad1-be1e-9b7e417d1d8d](../../../../../VA_Worlk_memory/sessions/01a25ed2-069f-7ad1-be1e-9b7e417d1d8d.md) | 2–7；调色优化如何使用及其实际接入范围 |

## 2. 需求与功能边界

- 用户要求重新完整实现角色/场景调色需求，并明确不要保留材质调色的 YooAsset 构建预检；正常 YooAsset 构建与资源链路继续保留。
- LUT 命名需求为场景名加 `_hero_lut` / `_scene_lut`；会话报告称新建资源默认命名与保存目录已写入工作台和 README，并要求可通过 ObjectField 指定路径、默认从打开场景路径取得。用户同时提到 `Assets/AssetRaw/Settings/MaterialGradientColor`。当天文字未完整说明固定根目录与“当前场景路径默认值”的优先级；应在当前工程确认最终落盘规则。
- 功能范围包含场景组/角色组独立作用、实时 Profile 与离线 LUT 工作流、Shader 接入、按场景绑定和 Editor 工作台。新设置的默认模式据会话报告仍为 `LegacyPostProcess`，7 组调色参数默认关闭；这些默认值意味着新功能不会自动影响所有材质。
- `BakedLocked`、LUT 形状缓存、关闭输出组跳过计算等运行时快速路径被报告仍在；它们是内部自动路径，不是美术可见的独立按钮。

## 3. 当天实现进度与项目约束

- **YooAsset 构建检查**：会话报告从 `ReleaseTools` 的 Windows、Android、iOS 导出入口移除材质调色预检门禁，并删除 `YooAssetAddressDuplicateChecker` 及对应测试/`.meta`。YooAsset 正式 `BuildInternal` 资源构建保留。BuildCLI 文档、诊断和测试中还残留预检引用，待清理。
- **Shader 接入**：会话报告接入 URP Terrain、`BattleSceneBaseLit/PackedMaskPBR`、`TerrainCustomLit`、`BattleScene_Grass`，以及 Chara_V2 的 Cloth、Face、Hair、Skin、丝袜、眼睛/眉毛与 Outline 等主要可见 Pass。最后消息仍称覆盖不完整，需在当前工程按 Shader/Pass/LOD 查漏。
- **工作台**：当晚会话称实现了按场景命名/默认路径、单组或配对 LUT 烘焙及预览/对照/覆盖扫描等部分入口；最终记录同时明确当前只有单组/配对烘焙，尚无批量烘焙、EXR 导出和完整 Pass/LOD 扫描。不可把设计或代码进度描述成完整美术工作流。
- **运行时保护**：针对相机异步设置空配置可能阻断场景回退的问题，会话报告加入空值拒绝和资源句柄释放保护；需结合目标资源加载路径实测。
- **使用条件**：临时测试需创建 `Scene Color Grading Settings`，将模式从默认 `LegacyPostProcess` 切到 `MaterialGroups`，再添加 `Material Grading Scene Binding` 并指定设置资产。会话另指出当时多数自定义 Shader 尚无 `ApplyMaterialColorGrading` 调用，意味着只选已接入 Shader 验证，不能推断全项目生效。该条与后续“已接入部分场景/V2 Pass”的进度应按消息时点区分。

## 4. 验证证据

- 会话报告 URP Runtime 独立编译通过。
- 主 `Assembly-CSharp-Editor` 编译被既有剧情编辑器测试引用不存在的 `enableSpeakerNameColor`、`speakerNameColor` 字段阻断；报告称与本次调色和预检移除无关。
- 部分 Shader 接入只有静态代码核对；早前提及的菜单编译通过并不能代表最后一轮变更已再次编译。
- 本轮未复跑任何编译、菜单、场景、Timeline、YooAsset 构建或手机性能测试。

## 5. 未验证项、回退与候选

- **未验证**：当前 checkout 最终文件/差异、完整 Shader Pass 覆盖、场景和角色调色隔离、LUT 文件名/路径最终解析、缓存失效、单组失败回退、Timeline 动画、构建门禁残留和 Android GPU 成本。
- **回退边界**：调色功能默认保持 `LegacyPostProcess` 时应不改变旧场景行为；若新模式影响旧材质，先回退绑定/模式，再分开撤销 Shader 接入与运行时改动。移除的是材质调色预检门禁，不是正常 YooAsset 打包。
- **候选**：项目构建约束只在 ProjectACGMain2 Profile 记录；性能快速路径和 Reference 文档中的缓存失效检查可迁移。编译通过不升级为运行时或设备验收结论。
<!-- END automation:ta date:2026-12-10 -->
