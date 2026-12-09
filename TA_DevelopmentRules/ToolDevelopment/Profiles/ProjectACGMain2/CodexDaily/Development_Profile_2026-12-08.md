<!-- BEGIN automation:ta date:2026-12-08 layer:PROFILE -->
# ProjectACGMain2 调色预设面板与跨工程复原材料｜2026-12-08

> 类型：PROFILE。目标 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。源码与测试结论均为指定会话报告，未在本轮重跑。导航：[总览](../../../../Codex_Development_Digest_2026-12-08.md)、[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-08.md)、[调色运行链路](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-08.md)。

## 1. 来源与范围

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息 641–730；四条交接摘要不采用。工具部分重点为 646–653、671–680、687–715、716–730。截止 23:51，最终文档整理与临时测试清理仍在进行；次日消息未纳入。

## 2. 场景组件与配置资产

- **项目事实/现象**：用户需要类似 `chara_renderSetting_Hall` 的场景组件：在 Inspector 中分开调场景与角色，配置保存为资产，不必手动烘焙。
- **根因/设计依据**：LUT 已有生成与缓存路径，面板应共用参数解析，而不是新建一套算法。预览与“烘焙当前相机”若读不同参数源会不一致。
- **项目约束或修正**：新增面板沿用“场景组件引用配置资产、Inspector 直接编辑”，两组页签、七项调色、色轮、八条曲线、Undo、双 LUT 烘焙。新配置早期默认两组覆盖独立；晚间新建项改为默认关闭，最终语义见第 4 节。
- **验证证据**：消息 652 报告 Runtime/Editor 编译及脚本重载；653 报告又修正“复制配置仍共用原 LUT”，要求刷新，说明该阶段视觉/交互未验。后来恢复后的 C# 与隔离相机结果见 Shader Profile。
- **未验证项/回退**：实际 Inspector 操作、生产场景和手机性能未验；保持配置资产身份、旧资源引用与可回退差异。

最终组件名为 `MaterialGradingSceneBinding`。用户 22:05 要求组件不要中文名；消息 715 报告菜单与 Hierarchy 入口改为：

```text
Rendering → Material Grading Scene Binding
```

面板参数说明保留中文。运行时文件位于 `Packages/com.unity.render-pipelines.universal@14.0.12/Runtime/ColorGrading/MaterialGradingSceneBinding.cs`。每场景挂一份，不需要每个角色挂。

## 3. 当日可复用的操作步骤

1. 在场景空物体添加 `MaterialGradingSceneBinding`，或使用对应 Hierarchy 创建入口。
2. 新建独立调色配置并保存为 `.asset`；确认使用的是新配置还是仍保留旧后处理策略的配置。
3. 按晚间确认的三种作用范围选择仅角色、仅场景、角色与场景分别调色；切组时显示各自保存值。
4. 选择 Realtime 进行实时调参，按需开启对应调色项；手动离线烘焙是可选操作。
5. 原 Volume 中自行管理公共 Tonemapping 和 Bloom；材质调色本身不要求相机后处理开启。
6. 保存配置与场景。若旧资产仍自动简化后处理，先评估面板迁移按钮带来的变化。

前期 `MaterialGroups`、`CharacterPreGrade` 模式说明是历史实现阶段，不把旧模式标签直接作为晚间最终 UI 的三种名称。最终内部枚举映射在当日有效正文中未完整列出。

## 4. 预设布局、复制粘贴与恢复

- **项目事实/现象**：用户要求类似现有 Render Setting 的配置面板，包含资产引用与预设操作；随后指出新建变灰、切组参数显示和默认开关问题。
- **根因**：复制配置时可能复用原 LUT；旧调色策略会自动跳过全屏调色，影响中性预设。外部预设在 Undo 后 Redo 出现问题，最终根因代码未列明。
- **项目约束或修正**：布局计划为“配置资产引用＋新建、定位、复制参数、粘贴参数”，下方调色页签。复制两组参数、覆盖勾选与曲线，保留目标配置自身资产、离线 LUT 和场景归属。各组保存独立开关与数值，禁用单项不丢值。组件英文名不变。
- **验证证据**：729 报告中性/禁用恢复及三种范围像素对照通过，但当时外部预设 Undo/Redo 尚有问题；730 报告该问题已修复，七项独立开关验证通过。阶段状态不能合并成一开始全部成功。
- **未验证项/回退**：没有当日完整交互验收清单、最终 UI 截图或清理完成消息；原附件未读取。场景仍用 `Assets/11.asset` 的旧策略，不能以新默认值推断该场景已迁移。

## 5. 移植文档、清单与恢复方法

- **项目事实/现象**：用户要求后续在其他工程完整复原。工具目录 `Assets/Editor/TA_Tools/Render/MaterialColorGrading/` 报告生成：
  - `TECHNICAL_IMPLEMENTATION_AND_PORTING.md`：算法、管线时序、Shader 接入、实时/离线 LUT、面板、生命周期、成本及分阶段复原。
  - `PORTING_SOURCE_MANIFEST.md`：116 个源码/资源文件，分类为完整迁移、管线合并、项目适配，附 GUID 与 SHA-256。
- **根因/依赖**：不能只复制 HLSL；角色参数扩展、Volume 快照、公共 Tone，以及 Odin、YooAsset 等项目依赖需要明确替换点。
- **项目约束或修正**：按干净 URP 工程从零复原的顺序组织；源码已接入、GPU 测试和待设备测试分别记录。19 点后模块缺失，从 stash 恢复运行时/工具，最新 Shader 按新共享结构合并。后续也报告更新清单，但当日没有再次列出最终文件数量。
- **验证证据**：13:18 报告 122 个本地链接与全部清单哈希通过，这是阶段性文档校验；21:48 报告恢复实现通过 C# 和相关自检。数字不代表跨工程移植成功，也不将阶段统计相加。
- **未验证项/回退**：本轮未打开上述工程文件、stash 或清单，不复述其中未出现在消息里的算法与代码。新工程移植、真实 Timeline、完整场景和手机均未验。全仓配置、GUID、本地化和权限问题属于会话报告的其他阻塞，未在本轮修复。

## 6. 候选与后续检查

关联 [Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-UI-02`、`TOOL-ARC-02`、`TOOL-VAL-01…03`，不重复定义规则。

- 中性预设创建、禁用恢复、复制参数与外部资产 Undo/Redo 作为同一验收矩阵的候选；本日有隔离像素与修复报告，仍缺主工程交互。
- 配置值复制与资产身份复制分离；此案例要求保留目标离线 LUT/场景归属，不能推广为所有工具的字段规则。
- 多 Unity 验证先匹配 checkout 与程序集；本日出现 Main 日志误指向 Main2 的情况。
- 移植清单按“文件可恢复”与“最新消费者已适配”分项验证；不将恢复旧文件视为行为恢复完成。
<!-- END automation:ta date:2026-12-08 -->
