<!-- BEGIN automation:ta date:2026-12-08 layer:PROFILE -->
# ProjectACGMain SVC 覆盖工具、恢复与贴图预设｜2026-12-08

> 类型：PROFILE。目标 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`，不得混用 Main2。本文的源码、资源统计与 Unity 测试均为会话报告，本轮只核对指定 sessions 文字。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-08.md)、[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-08.md)、[实际变体与 Shader 记录](../../../../ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-08.md)。

## 1. 来源

| 会话 ID | 当日消息 | 内容 |
| --- | --- | --- |
| [01a250fd-cb21-7923-9753-dc622fabea59](../../../../../VA_Worlk_memory/sessions/01a250fd-cb21-7923-9753-dc622fabea59.md) | 6–62 | 扫描/合并工具、UI 修正、日志对照及增量写入 |
| [01a255d6-27d2-7913-a82c-a8aac964e514](../../../../../VA_Worlk_memory/sessions/01a255d6-27d2-7913-a82c-a8aac964e514.md) | 2–17 | 工具缺失检索与恢复 |
| [01a253ae-f22c-7d50-aaa4-6398d19e1d53](../../../../../VA_Worlk_memory/sessions/01a253ae-f22c-7d50-aaa4-6398d19e1d53.md) | 2–24 | monster PC 压缩、快照、范围修正、恢复 |

后两份消息 1 为仓库指令，未纳入事实。覆盖工具会话的题名有另一会话消息 10 佐证，为“检查命中特效材质变体是否收录到SVC”。

## 2. SVC 资源变体覆盖检查：最终功能

- **项目事实/现象**：用户需要从 Prefab、材质或文件夹批量核对 BattleEffects / ShaderVariantsCollect，直接补入缺失组合。最终入口为 `TA_Tools → TA → SVC 资源变体覆盖检查`，Project 右键也有入口；已知脚本包括 `ShaderVariantCoverageWindow.cs`、`ShaderVariantCoverageScanner.cs`，有效消息未提供完整脚本目录。
- **根因/需求**：按 Shader 名字查询不足以判断实际使用的 Pass/关键词组合；一次有雾命中也不覆盖无雾。
- **项目约束或实现**：多个 ObjectField、批量拖入、文件夹递归、材质去重；多个 SVC 逐项核对，一键加入裁剪、战斗预热和 Graphics Settings 预加载集合。支持可选 Shader 筛选、搜索、状态/集合筛选、定位、CSV 导出；全局词可手填或读取当前编辑器状态。
- **验证证据**：初版 15 条隔离断言，修复扫描后 23 条，合并版 37 条；后期恢复重新报告 37 条通过。它们是不同阶段的计数，不合计为 112 条独立测试。
- **未验证项/回退**：主工程窗口布局、点击交互尚需刷新后复验。集合命中不代表包中保留或设备预热。恢复/回退按原 GUID 和最后版本差异进行，工具测试不修改实际两份 SVC。

最终界面采用左右输入、首次加载默认集合、高级项默认折叠、检查后收起输入并突出问题项；中文标题/进度/CSV。用户要求隐藏“此 Pass 不使用的材质关键词”和“来源输入路径”；这属于显示裁剪，不是取消内部有效词过滤。

## 3. 扫描误报与 Pass 兼容修复

- **项目事实/现象**：原工具把仅由 Mesh 引用带入的 FBX 原始材质列为使用材质；无 `RenderPipeline` 标签的 `UniversalForward` 被显示为无法判定。
- **根因**：按整个 FBX 展开依赖导致过度收集；Unity 返回的 `LightMode` 被规范化为大写，按源码大小写比较会误判；PassType 映射缺少无标签 URP 分支。
- **项目约束或修正**：沿具体对象材质引用扫描，保留真正使用的内嵌材质；补大小写与无标签识别。案例 `ePre_gacha_ring_B` 只借用 `sanxi` 网格，实际两份外部材质，不能带入 `standardSurface1`。不要求修改原 Shader 标签迎合工具。
- **验证证据**：23 条隔离断言报告覆盖仅网格引用不误收、实际 FBX 材质仍收、无标签 `UniversalForward` 正确命中。两份 `mat_gacha_ring_B` 的无雾主 Pass `_ALPHAPREMULTIPLY_ON _FX_LIGHT_MODE_UNLIT` 在两集合都有。
- **未验证项/回退**：图片仅有文字转录，本轮没有打开原截图；其他 Unity API/Shader 特殊 Pass 映射需目标项目验证。

“未收录”是明确集合缺少完整键；“无法判定”是工具不能建立可靠键，不能把两者混为缺失并直接写入。

## 4. 增量合并与最后 UI 约定

- **项目事实/现象**：用户依次要求批量合并、单行合并、写后刷新，并最终要求取消弹窗。
- **根因/约束**：早期只有列表顶部入口，单行缺失结果不便处理；同一个组合可能只缺在部分集合。
- **项目修正**：最后版本点击“合并”直接去重追加；默认写入当前行集合，也可在主窗口指定目标。批量按钮处理当前筛选缺失项；写后重新检查并保持未收录筛选，已补齐行消失，其他仍缺集合的行保留。无法判定和禁用 Pass 不写入，原有条目保留，同步已有 JSON。
- **验证证据**：37 条隔离断言包括勾选合并、去重、原条目保留、JSON 同步、保存重载和重新命中；材质在预览后改变或 JSON 只读时，报告在写入前阻止。取消弹窗后的交互最初只做编译，恢复时报告最终代码对应历史版本并重跑隔离测试。
- **未验证项/回退**：无弹窗是本项目明确授权的交互，不能覆盖全局资产操作规范。工具没有替用户批量补齐日志里全部缺口；实际 SVC 增量详见 Shader Profile。

工具隔离工程早期被 Unity 许可证通信阻断，启动后又缺 YooAsset 构建依赖；补齐后报告通过。本轮未重启 Unity 或检查许可证。

## 5. 工具丢失与恢复

- **项目事实/现象**：晚间在当前 Main 未找到专用工具；先找到的是 `TA_Tools → Common → 批量资源设置` 的“检测材质变体”和 `TEngine → TA_Tools → Material → Material Parameter Compare`。前者是 Material Variant/父材质关系，后者比较两个材质参数，均不是 SVC 覆盖工具。
- **根因**：专用脚本当前缺失，Git 可见历史也未查到；消失原因未确定。不能由“当前没找到”推导“从未实现”。
- **项目约束或修正**：用户要求恢复后，从当时测试工程备份和修改记录恢复最后版本，包括中文 SVC 名称、Shader 筛选、无弹窗直接合并、刷新隐藏已补齐项；还原原 `.meta` GUID。
- **验证证据**：消息 15–17 报告编译、87 个中文文案键、原 GUID 及 37 项 Unity 隔离测试通过，工具源码逐项对上历史最终版本。
- **未验证项/回退**：主工程窗口操作仍待验证，实际 SVC 未因恢复测试改变；本自动化没有访问备份或其他历史库，只引用这段有效消息。

## 6. monster 打包贴图的 PC 预设与快照

### 6.1 现象与根因

来源消息 2–5：目标 `Assets/AssetRaw/character/monster/2015006/tex/tex_boss_2015006_st1_body_n.tga` 落到 BC5。会话报告 `Monst_V2` 使用 RG 为法线 XY、B 为 Effect 遮罩、A 为晶体遮罩；BC5 只保留 RG，BC7 可保留 RGBA。

规则链为“自动导入处理器 → `TextureImportManualSettings` → 贴图 meta”。入口 `Tools → TA → Texture Import Rules → Open Project Settings`。当时角色预设已有 `tex_boss_*_*_n` 的 BC7，但生效快照缺少相关目录/文件规则，回退到通用判断：NormalMap 类型或 `_n` 后缀默认 BC5。

单贴图 Inspector 改格式可能重导入后被覆盖。现有 Boss 预设还设 1024 并启用 Mipmap，与用户目标 4096 不同。消息建议此 RGBA 数据纹理应为 Default、关闭 sRGB、保留源 Alpha；用户已有 Normal map 类型修改被保留，未擅自改回，最终通道效果仍待重导入检查。

### 6.2 修改、范围收敛和最终恢复

- **项目约束或修正**：只改角色预设 monster 的 PC/Standalone，目标 BC7、4096、Best；初轮还明确 Mitchell，并修改 11 条规则、补通配以避免回退。通用格式判断不改。
- **阶段事实**：检查 173 张贴图，初轮更新 128，45 已符合。Unity 自动重导入随后让 13 张按既有规则连带修改 Mipmap 与移动端；用户明确只改 PC，消息 16 报告这些连带项已恢复。旧移动端规则仍在，未来全量导入仍会执行。
- **回退检查**：14:25 报告修改不在，目标回到 BC5/4096，通配及快照规则缺失，15 张 monster 贴图为 BC5，磁盘与当前 Git 一致；不能判断是撤销、切分支或其他操作。
- **最终状态**：14:37 按再次恢复指令只修改两个规则资产，恢复 BC7/4096/Best 并同步快照，未批量改贴图 meta。不能将早期 128 张已更新当作最终存量贴图验收。
- **验证证据**：初轮报告规则/快照哈希/GUID/差异检查，最终仅静态检查通过；恢复后尚未重导入。
- **未验证项/回退**：最终存量贴图实际压缩、法线/遮罩、导入 Hook 的非 PC 连带变化需再验；回退只处理最终两个配置文件的对应增量，保留人工类型设置。

最终需要提交的规则文件：

```text
Assets/Editor/TA_Tools/Common/TextureImportPresets/CharacterTextureImportPreset.asset
ProjectSettings/TextureImportManualSettings.asset
```

按最终回复，此次提交这两个文件即可。早期“同时提交贴图 meta”的条件适用于实际批量应用仍保留时，不能照搬到最后只恢复规则的状态；原始 TGA 和通用 C# 不在本次提交范围。

## 7. 候选与验证边界

| 候选 | 证据/边界 | 关联现有规则 |
| --- | --- | --- |
| Mesh 依赖与实际材质使用分开收集 | FBX 误收修复和 23 条阶段测试；需特殊组件补例 | `TOOL-ARC-01`、`TOOL-VAL-02` |
| 覆盖未知态不参与自动写入 | Pass 映射失败曾造成误读；版本差异仍需核查 | `TOOL-OPS-01` |
| 预设同步后核对非目标平台字段 | 13 张自动导入连带变化；最终未重导入 | `TOOL-ARC-03`、`TOOL-CMP-01` |
| 恢复按最后一次范围和交互版本 | 工具已恢复，贴图仅两配置恢复；不推断缺失原因 | `TOOL-CMP-01`、`TOOL-VAL-01` |

规则来源：[Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md)。全部候选留在 Profile，不改正式 CORE。
<!-- END automation:ta date:2026-12-08 -->
