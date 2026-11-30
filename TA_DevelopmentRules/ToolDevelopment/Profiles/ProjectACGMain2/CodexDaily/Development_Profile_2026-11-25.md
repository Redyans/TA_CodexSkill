<!-- BEGIN automation:ta date:2026-11-25 layer:PROFILE -->
# ProjectACGMain2 SVC 与枪械 FBX 工具记录｜2026-11-25

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-25.md)；已有工具规则见 [ToolDevelopment](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-ARC-01`、`TOOL-VAL-01`、`TOOL-VAL-02`。会话中的代码与构建检查没有在本日报重跑。

## 1. 战斗预热 SVC 合并与配置排除

来源：[01a210ad-74d7-7a82-8ce3-f7c2d2db6f36](../../../../../VA_Worlk_memory/sessions/01a210ad-74d7-7a82-8ce3-f7c2d2db6f36.md)，北京时间 11:13–15:53。

- **工具目标**：将 `Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants` 合并到 `Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants`。会话报告合并窗口支持多 Shader 包含/排除、范围并集/覆盖、单条变体处理、从目标移除 Shader、剔除预览和目标清理。
- **配置排除**：新增 Editor-only `ScriptableObject` 配置和空名单资产。战斗预热预设会加载它；加入 Shader 资源引用后，工具既跳过来源变体，也清理目标中该 Shader 的旧记录，两个写入模式均生效。名单为空时保持既有行为；本次名单为空，没有指定要排除的 Shader。预览区分来源跳过项和目标移除项。
- **Pass 映射边界**：配置规则按 `PassName` 执行，而 SVC 只记录 `PassType` 和关键词。`Meta` 有专项映射；不能把通用 SRP PassType 13/14 当成 GBuffer 批量删除。其他无法判定的 Pass 和依赖构建上下文的局部组合保守保留并提示。
- **静态预热结论**：会话报告运行时代码加载 `BattleEffects` 并调用 `WarmUpProgressively(16)`，进度总数读集合 `variantCount`。20 条集合记录不会因其中 5 条被构建剥除而自动变为 15 条；被剥除变体不会重新进入 Player，也不能计为有效预热。可能的查找/遍历耗时没有测量。`<no keywords>` 仍是一条有效变体，不是空集合。
- **收集与删除边界**：自动采集报告扫描 YooAsset Package、指定场景和补充材质根目录，并追加到主 SVC；不是运行时绘制采样。来源过滤不会清理并集目标里的旧项，因此要排除整个 Shader 必须让名单同时清理目标。主 SVC 精确白名单中的旧条目如何影响最终包，仍需目标构建报告验证。
- **会话报告验证**：`Assembly-CSharp-Editor.csproj` 编译通过，0 错误、477 条工程警告（没有与基线比较）；`git diff --check`、OpenSpec、配置资产 GUID 和空名单检查通过。未在 Unity 窗口验收、未实写 SVC/JSON、未跑 Player 构建。会话明确本次没有修改 `BattleEffects` 或来源 SVC；该目标此前已有工作区差异。

## 2. 枪械皮肤 FBX 路径解析

来源：[01a2122a-6483-7fc0-9110-00f2310dc595](../../../../../VA_Worlk_memory/sessions/01a2122a-6483-7fc0-9110-00f2310dc595.md)，北京时间 18:05–18:37。

- **现象**：输入 `weapon/Vector_SMG/cus/model/mesh_Vocter_SMG_cus_QHigh.fbx` 时，错误同时涉及 `Vocter` 拼写和生成器把 `cus` 子目录解析为对象编号。
- **修正报告**：路径解析改为从 `weapon/<weaponId>/<subresource>/model` 的上级读取枪械 ID，保留子目录作为 Mesh/Prefab 输出位置，并从 FBX 名称读取皮肤 ID。角色套装旧路径规则保持不变。
- **测试报告**：覆盖基础枪械、`cus` 皮肤、`UR` 目录与文件名变体不一致及枪械编号拼错仍失败；Editor 与测试程序集编译通过，0 警告、0 错误。Unity EditMode 因多个 Unity 进程运行而未执行。
- 原 FBX 未修改，名字仍是 `mesh_Vocter_SMG_cus_QHigh.fbx`；按会话的编号校验，仍需改为 `mesh_Vector_SMG_cus_QHigh.fbx`。全仓 `git diff --check` 报告的四个无关 VFX `.meta` 尾随空格不属于本改动。

## 未验证项

- SVC 工具仍需在 Unity 内验收资产导入、预览、实际写回和 JSON 刷新；静态编译不证明配置资产加载或写回行为。
- 构建端是否按规则排除变体、最终预热耗时和目标设备行为没有 Player/设备证据。
- FBX 路径解析虽有测试程序集编译报告，EditMode 和真实 FBX 生成仍未运行。

## CORE 候选

- 无。SVC 路径、Profile、工具入口和武器目录契约依赖 ProjectACGMain2；跨项目实施边界见对应 REFERENCE 和既有 ToolDevelopment 规则。

<!-- END automation:ta date:2026-11-25 layer:PROFILE -->
