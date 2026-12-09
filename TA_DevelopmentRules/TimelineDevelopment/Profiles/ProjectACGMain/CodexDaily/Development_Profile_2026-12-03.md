<!-- BEGIN automation:ta date:2026-12-03 layer:PROFILE -->
# ProjectACGMain BOSS 大招 Timeline 生成记录｜2026-12-03

> 类型：PROFILE；工程：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。来源：[01a23aa5-a157-72e2-9e1b-7cd44099877e](../../../../../VA_Worlk_memory/sessions/01a23aa5-a157-72e2-9e1b-7cd44099877e.md)，消息 2–38，14:44–17:49。仅采用当日转录，源码、资产保存策略与编译判断均为会话报告。本日报未运行生成器或读取工程资源。导航：[当日总览](../../../../Codex_Development_Digest_2026-12-03.md)、[Timeline 生成与资产保留参考](../../../references/CodexDaily/Development_Reference_2026-12-03.md)。

## 1. BOSS 模式的最终资源合同

**项目事实/现象**：用户要求增加 BOSS 大招模式，包含动作、镜头、场景、特效，不需要道具和音效；镜头是 Prefab 自带实体 Camera。初版还隐藏了动作模型 Prefab 配置，用户要求开放。

**根因**：复用角色模式时，不能仅隐藏不需要的 UI，同时又隐藏必要绑定入口；模式边界需贯穿默认资源解析、生成和校验。

**项目约束或修正**：工具位于 `Assets/Editor/TA_Tools/Animation/UltimateSkillCameraTimelineGenerator/`，主要文件为 `UltimateSkillCameraTimelineGeneratorWindow.cs`、`.Presentation.cs`、`.Existing.cs`、`.Validation.cs`。最终约定：

| 项目 | 最终约定 |
| --- | --- |
| 来源 | `Assets/AssetRaw/character/monster/<编号>`；动作与生成镜头动画使用 `anim_clip` 根目录 |
| 镜头 | Prefab 自带实体 Camera，非新增虚拟相机模式 |
| 动作模型 | `cPre_monster_<编号>_shoot_timeline.prefab`；嵌套 `pre_monster_<编号>_QHigh.prefab` |
| 生成入口 | BOSS 页“生成 / 更新 BOSS Shoot Timeline Prefab”；生成后自动选为动作模型，已有资源优先选用 |
| 绑定字段 | 开放“BOSS动作模型 Prefab”和“BOSS动作绑定节点”；相对路径或 `.` 指定，留空按编号找 QHigh |
| 主 Timeline | `tl_<编号>_<技能名>`，最终不带 `monster` |
| 主 Timeline Prefab | `tPre_<编号>_<技能名>`，根节点 Layer 为 `Timeline`，保存后校验 |
| 默认特效名称 | 跟随技能名；人工改名的项保留 |

早期主资源 `monster_` 命名已经被后续需求替代；Shoot 动作模型仍保留 `cPre_monster_...`，两类资源不能一起去掉前缀。

**验证证据**：会话报告生成/绑定逻辑已接入，定向 `git diff --check` 通过。

**未验证项/回退**：Unity 窗口输入、真实资源生成、实体 Camera 播放与动作绑定未实测。回退需同时恢复窗口/生成/校验/命名逻辑，保留既有资源和 GUID；不将尚未运行的默认解析作为所有怪物均可用的保证。

## 2. 重复生成与人工内容保留

**项目事实/现象**：用户要求重复生成原位覆盖并保留轨道、Prefab 内美术单独配置。初版 BOSS 仍出现空 `Prop Track`；旧 Shoot 更新会还原嵌套实例。

**根因**：`BuildPropTracks()` 在 SingleTrack 模式空配置仍建轨，校验也无条件期待 Prop；`CharacterTimelinePrefabUtility.CreateOrUpdate` 的旧路径会对匹配嵌套 QHigh 执行 `RevertPrefabInstance`，除有限 TRS/Animator 保留外会抹掉其他 override。实体 Camera 分支也曾删除 `Ultimate_Camera` 上手工 Shot。

**项目约束或修正**：

- BOSS 清理已知工具管理的 Prop、Prop Animation、Sound 轨道，并不再生成；对应期望轨道校验和隐藏旧配置输入同时跳过。不是只把控件藏起来。
- 仅工具管理轨道的 Clip 按当前配置刷新；自定义根轨道、Camera Group 子轨道、手工 Shot、轨道级设置按报告保留。不能写成所有工具轨道 Clip 都保持不变。
- 同一份 QHigh 资源重生成时，保留嵌套模型全部现有 override，包括新增子节点/变换；外层美术内容也保留。改用另一份 QHigh 时走模型替换，不承诺自动迁移全部旧内容。
- 主资源原位更新并保留 GUID；旧 `monster` 主资源生成时迁移到最终命名。如果新旧主 Prefab 同时存在且当前选中旧资源，则停止并提示冲突，避免覆盖。
- 默认特效行跟随技能名；人工命名不跟随。此区分依赖工具识别默认状态，实际测试尚未运行。

**验证证据**：报告增加 BOSS 无 Prop 与嵌套 override/GUID 的回归测试，以及命名/默认特效联动测试；只见测试已添加与静态检查通过，没有 EditMode 执行通过结果。测试断言曾少右括号，报告已修正。`2015009` 资源未在该轮直接改写。

**未验证项/回退**：重生成两次、人工轨道/节点/override 保留、同名冲突、改换 QHigh、持久绑定和 Camera 播放仍需 Unity 验收。备份资源与 `.meta` 后按单个生成结果比对；旧名迁移应保 GUID，不能用删旧建新代替。既有要求见 [Timeline 重复生成与手工内容保护参考](../../../references/timeline-regeneration-preservation-and-tail-camera.md) 和 [工具模块 CORE](../../../../ToolDevelopment/README_Tech_TAToolDevelopmentRules.md) `TOOL-CMP-01/TOOL-OPS-02`，本例不另造强制规则。

## 3. 跨 Editor 程序集的 CS0122

**项目事实/现象**：用户直接提供 `UltimateSkillCameraTimelineGeneratorWindow.cs(915,25): error CS0122: 'CharacterPrefabGuidPreservation' is inaccessible due to its protection level`。

**根因**：生成器跨 Editor 程序集直接调用内部 GUID 保存类；把调用代码写对不代表目标类型可见。

**项目约束或修正**：最终通过已公开的 `CharacterTimelinePrefabUtility` 封装保存入口，再在内部调用 GUID 保护逻辑；`CharacterPrefabGuidPreservation` 保持内部可见性。该 Utility 位于 `Assets/Editor/TA_Tools/Character/CharacterPrefabBuilder/CharacterFbxPrefabBuilderWindow.cs`。此前 enum/result/utility 的公开化用于工具间复用，不等于需要公开全部底层实现。

**验证证据**：最后报告调用点已更新、`git diff --check` 通过；当前 Unity 编译产物尚未更新，不能确认 CS0122 在真实编辑器重编译后消失。独立 Editor 构建先前因缺 `Client/Temp/obj/Assembly-CSharp-Editor/project.assets.json`（NETSDK1004）未完成；这与源代码编译通过是不同状态。

**未验证项/回退**：新接口与调用端一起进入 Unity 编译，执行生成并确认 GUID 保护实际生效。已有 Unity 实例占用工程时，会话没有启动第二个批处理实例；未用陈旧产物冒充最新验证。工程 harness 另报告既存文档断链和 `.meta` GUID 漂移，没有全通过。

## 4. Profile 候选

- 模式范围同步到 UI、执行和校验，证据为 BOSS 空 Prop/隐藏旧配置事故；由 [工具模块 CORE](../../../../ToolDevelopment/README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-OPS-01` 表达，不添加平行 CORE。
- 重生成保护分为主轨道、工具 Clip、外层 Prefab、嵌套 override、资源 GUID 和持久绑定，不以“原位更新”代替逐项保证。尚缺真实生成结果，留 Profile 候选。
- 跨程序集以窄公开接口复用保存契约；用户编译错误是直接证据，最终修复只有静态报告，待 Unity 编译和资源验证闭环。关联 [Timeline 模块 CORE](../../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-VAL-01`。
<!-- END automation:ta date:2026-12-03 layer:PROFILE -->
