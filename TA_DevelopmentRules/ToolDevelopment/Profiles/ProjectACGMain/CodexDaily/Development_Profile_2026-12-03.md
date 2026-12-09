<!-- BEGIN automation:ta date:2026-12-03 layer:PROFILE -->
# ProjectACGMain Prefab 光照导出与预览工具记录｜2026-12-03

> 类型：PROFILE；工程：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`，会话报告 Unity 2022.3.62f3。主要来源：[01a23b0b-bd36-7c41-befe-4b1cc48e16fa](../../../../../VA_Worlk_memory/sessions/01a23b0b-bd36-7c41-befe-4b1cc48e16fa.md)，消息 2–78，16:35–22:15。事实仅来自目标日转录，未重新打开源码、压缩包、场景或烘焙器。源码归因和编译成功均为会话报告；没有工具原始输出可独立复核。导航：[当日总览](../../../../Codex_Development_Digest_2026-12-03.md)、[工具与光照导出参考](../../../references/CodexDaily/Development_Reference_2026-12-03.md)。

## 1. 最终定位与操作入口

**项目事实/现象**：旧 PrefabBaker 同时烘焙整场、复制贴图、写回 Prefab，用户已有外部烘焙结果，希望只保存到 Prefab。当天早期增加“双入口”后，用户继续要求删掉无关烘焙控件。

**根因**：重新烘焙和导出现有结果是不同操作。旧按钮调用 `Lightmapping.BakeAsync()`，不能代表调用 Bakery；对已完成的 Bakery 场景再次使用会改变当前烘焙结果。

**项目约束或修正**：截至 22:15，主窗口名为“预制体光照导出工具”。快速烘焙、图集尺寸、烘焙后清理、Light 类型设置、“重新烘焙并导出”及对应工具内烘焙代码已移除；批量“覆盖嵌套组件设置”也移除。保留导出现有光照、复制/直接引用、场景贴图预览、Prefab 组件的应用/清除/数据预览。早期 `Window → 预制体光照贴图烘焙器` 是重命名前入口，最终菜单完整字符串未在转录重新确认，使用时按最终窗口名定位。

最终使用流程由消息 63/69 的导出部分与消息 78 的删减结果合并：

1. 打开已经烘焙的场景，等光照存储初始化、Lightmap 加载完成，保存场景。
2. 目标 Prefab 资源根节点已具有英文 `PrefabBaker` 组件；若仅在场景实例添加，先将这个添加组件动作应用回资源。单一源 Prefab 在当前导出目标中只保留一个实例。
3. 打开导出窗口，选择“复制贴图”或“直接引用当前烘焙贴图（不复制）”。复制时用 `DefaultAsset` ObjectField 选择 Assets 内文件夹，或“使用当前烘焙目录”。
4. 点击“导出当前场景已烘焙光照到 Prefab”，检查目标 Prefab、Renderer 数量、贴图数量和路径，再确认导出。
5. 查看组件数据/贴图引用，将 Prefab 放到另一场景确认光照。该末步是待验收步骤，不是当天已执行结果。

**验证证据**：最终报告用 Unity 2022.3.62f3 编辑器 API 编译插件源码，0 错误。

**未验证项/回退**：最终布局、导出点击、跨场景实例化、真机/包体未执行。重烘焙流程已删除，不能再推荐旧按钮。回退应恢复整个插件代码与说明的对应版本，保留用户场景和原烘焙贴图；本轮没有可引用的回退提交号。

## 2. 数据结构、收集范围与运行时恢复

**项目事实/现象**：原版分别保存 Color/Directional/Shadow 数组，跳过可选通道空项，而运行时按 Color 下标访问另两组；有通道缺项就可能错位。原“已应用”判断不按完整贴图组匹配，还可能重复或误判。

**根因**：可选通道独立压缩丢掉关联关系；场景全局 Lightmap 表和 Prefab 局部索引没有可靠映射。原 Light 恢复还固定 `isBaked=true`，不足以表达实时/混合灯。

**项目约束或修正**：

- `Scripts/PrefabBaker.cs`、`Scripts/Utils.cs`、`Scripts/Editor/EditorUtils.cs` 改为 Color/Directional/Shadow Mask 成组存储和完整组合去重，保留场景已有 Lightmap，Renderer 保存局部记录索引与 scale/offset。
- 新数据保存 `LightmapsMode`，应用前检查已加载场景内各目标的模式。旧数组保留兼容读取；长度不匹配时拒绝继续套用，需重新捕获有效烘焙数据，旧数据无模式信息时不能声称已完成模式验证。
- 最终导出收集具有有效映射的禁用 Renderer、非激活子物体。早期只查活动根对象/活动层级的范围已被扩展，不能沿用旧限制描述最终实现。
- `Scripts/structs/LightInfo.cs` 保存当前 Unity API 实际提供的 `LightBakingOutput` 字段，旧数据兼容回退；会话没有列全字段表，不自行补全。早期编译发现该版 API 无 `isMixed` 字段，已修正。
- Bakery 场景初始化可能重建全局 Lightmap 索引；组件采用较晚执行顺序并在 `Start` 再应用一次。该做法降低初始化覆盖风险，但并未证明所有后续异步场景重建都安全。

**验证证据**：阶段报告 `PrefabBaker.dll` 更新成功、11 个 C# 文件 Roslyn 语法检查通过；随后使用工程 Unity 编译参数检查 Editor/Runtime 通过，有过时 API 警告。中文下拉修正还发现并去掉 Unity 2022.3 不支持的 `SeparateDirectional`。这些阶段结果不能相加为测试项数，也不代表实际烘焙/导出跑通。

**未验证项/回退**：缺可选通道中间空项、场景已有贴图合并、模式冲突、旧序列化数据、不同初始化顺序的实测。错误数据不应强行通过下标截断“修复”；保留原资源，回到已确认的数据捕获流程重新导出。

## 3. 安全写回、输出位置与贴图生命周期

**项目事实/现象**：复查发现旧 `UpdatePrefab` 解包并整体 Apply，可能把非光照 Override 写回；异常被空 `catch` 吞掉后仍保存。导出途中失败可能留下贴图或部分 Prefab。

**根因**：写回范围超过工具所有权，错误与成功状态没有可靠边界；输出身份依赖场景路径，未保存场景还可能发生身份碰撞。

**项目约束或修正**：

| 风险 | 最终报告的处理 | 仍有边界 |
| --- | --- | --- |
| 无关 Override 被应用 | 改逐字段 Apply，只写 PrefabBaker 数据与 Renderer lightmap 索引/缩放偏移；不再解包/整体 Apply | 用户未在 Unity 验证无关 Override 保留 |
| 失败伪成功 | 异常包含具体字段和目标；预检全部目标、展示计划和执行进度，报告已处理范围 | 不是事务级全批原子回滚；可能有孤立贴图 |
| 同源 Prefab 多实例 | 按源资源阻断重复目标 | 单份 Prefab 数据不能表达多个实例各自光照；扩展数据模型尚未实现 |
| 输出目录/源引用 | Assets 文件夹 ObjectField；可由目标 Renderer 对应贴图推导当前烘焙目录 | 无法选出合适目录时需手动指定 |
| Clear 影响全局 | 仅清组件数据及其 Renderer Lightmap 索引 | 不删除场景全局 Lightmap，也不恢复任意历史光照状态 |

复制模式把贴图保存成独立副本，更新既有输出资产；“使用当前烘焙目录”不等于覆盖源烘焙文件。直接引用模式不复制，要求所有被引用贴图都是持久化 Unity 资源，避免导出临时纹理；源图删除、替换、GUID 破坏或重新烘焙覆盖会影响 Prefab。会话笼统提醒“移动”风险，实际保留 `.meta` 的正常 Unity 移动是否影响引用未测试，不将其写成必然丢失。

**验证证据**：会话报告属性级 Apply API 类型检查和 Editor/Runtime 编译通过，未实际写回目标 Prefab。

**未验证项/回退**：资产保存中断、源图重烘焙、GUID 保持、重新导出幂等、无关 Override 和复制模式的完整回滚均待验；孤立贴图只报告不自动删除。备份源 Prefab 与贴图引用清单，按逐目标结果恢复；不把 Undo 描述为覆盖所有磁盘文件写入。关联 [工具模块 CORE](../../../README_Tech_TAToolDevelopmentRules.md) `TOOL-OPS-01/02` 与 [Prefab 模块快照与事务恢复参考](../../../references/prefab-module-snapshot-and-restore.md)。

## 4. Bakery 的支持范围与原生流程

来源：同一会话，消息 24–46、56–61。

**项目事实/现象**：最初只搜组件名称而称工程没有 Bakery 使用记录，随后纠正：最终统计报告为 26 个场景含 Bakery 输出/临时设置、46 处 `ftLightmapsStorage` 引用。中间“30 处”是检查中的口径，不作为最终统计。

**根因**：只搜组件显示名称漏掉场景序列化存储/设置。Bakery 可把基础数据映射到 Unity `LightmapSettings`，但还存在 RNM/SH、顶点流、特殊 ID 和独立重映射；能读到颜色图不等于数据完整。

**项目约束或修正**：PrefabBaker 导出只支持标准 Color、Directional、Shadow Mask 与 Renderer 映射；预检扩展到 Renderer 级及材质槽级 PropertyBlock，报告可识别 RNM/SH/顶点光照并拒绝。特殊 Bakery 模式继续走原生链，不复制其内部数据到三通道模型。普通标准模式也只具有编译/静态报告，未正式验收兼容。

Bakery 原生流程在会话中的说明：Prefab 资源根添加 `BakeryLightmappedPrefab`，启用 `Enable baking` / `Receive lightmaps`；保证是真正 Prefab 根实例并处理未应用的层级/组件修改；使用 `Bakery → Render lightmap…` 烘焙；完成后写回 `BakeryPrefabLightmapData` / `ftLightmapsStorage`，运行时并入贴图并恢复映射。贴图仍是独立资源。是否存在任何例外支持矩阵，转录未列全。

可借鉴方向是外层检查器：重复源 Prefab 检测、结构/路径预检、写回确认、存储结果验收、中文引导。放在 `Assets/Editor/TA_Tools/Scene/` 的 Bakery 检查器只是建议，没有实现报告。

**验证证据**：以上 Bakery 数据流和场景数量仅为会话静态检查报告；没有真正运行 Bakery 烘焙或跨场景恢复。

**未验证项/回退**：普通方向贴图、RNM/SH 拒绝、顶点光照、特殊索引、属性块检测遗漏以及 Bakery 重建索引后复套均待场景验证。不要在不支持模式下忽略错误继续导出。

## 5. 外部参考、目录与中文界面

**项目事实/现象**：工具位于 `Assets/Plugins/PrefabBaker/`，包含运行时组件、Editor 代码、许可证和 asmdef。用户只要求参数/界面中文，脚本、标识符、挂载组件名保留英文。

**根因**：整体迁到 `Assets/Editor` 会让恢复光照的运行时组件不进入 Player；“在工程里可编译”并不能证明构建后的依赖完整。UI 标签翻译也不要求重命名序列化字段。

**项目约束或修正**：保留第三方插件原目录和英文 `PrefabBaker`；界面/说明中文化。单独 Editor-only asmdef 引用 Runtime 的方向属于建议，当天没有完成拆分报告。

| 外部压缩包 | 会话报告的可借鉴点 | 不能直接迁用的边界 |
| --- | --- | --- |
| `Unity-Lightmap-Prefab-Baker-1.1.zip` | 五个核心脚本忽略空白后与现有插件相同 | 没有新修复；报告 GPL-3.0，与现有插件一致 |
| `PrefabLightmapping-master.zip` | 完整通道记录、Shader 重绑可选、Static Batching 的 UV 提醒 | 会改模式；Light Probe 示例简化且可能覆盖数据；未附正式 LICENSE |
| `TestingUnityLightmapLoadByCustom-main.zip` | 按 Renderer 记录映射、多场景样例 | 全量替换 Lightmap 表、简单哈希和空引用风险；报告 MIT |
| `PrefabLightmapBaker-main.zip` | Editor/Runtime asmdef 分层 | 收集到 ScriptableObject 但没有完整 Prefab 运行链；场景对象引用不能直接迁成 Prefab 数据；报告 MIT |

这些是会话对本地样例的比较，非本日报代码或许可复审。借鉴数据模型与验证思路不等于已授权复制第三方源码。Shader 重绑作为可选项，不是 Shader 丢失的通用修复。

**验证证据**：中文回读、C# 编译报告通过；窗口实际布局/交互未验。插件当日处于未跟踪状态，报告未暂存或提交；不把本日报视为代码已纳入仓库。

**未验证项/回退**：Player/资源包加载、许可证实际分发要求、Editor asmdef 拆分及 UI 布局仍缺证据；保留第三方边界与 `.meta`。

## 6. 转场技能安装与预览辅助

来源：[01a23b49-06cd-7713-acc4-afcb5cea94f1](../../../../../VA_Worlk_memory/sessions/01a23b49-06cd-7713-acc4-afcb5cea94f1.md)，消息 2–7、20–42。

**项目事实/现象**：会话报告将 `hhikr/endfield-ui-skill` 克隆到用户 `.agents/skills/endfield-ui`，再安装到 `.codex/skills/endfield-ui`，确认 `SKILL.md` 和资源目录。后续以该风格做 UI 转场原型。准确版本/提交号没有记录。

**根因**：仓库克隆位置和技能安装位置不同，文件存在不能独立证明当前会话已加载。网页示意也不等于引擎渲染。

**项目约束或修正**：原型为可播放/拖进度网页；工程工具增加编辑模式材质预览及 Play Mode 临时覆盖，退出清理，不保存场景。目标是 Main，不能为了当前可见 Main2 窗口而转移修改；详细材质、Shader 和 Gamma 边界见 [ProjectACGMain UI 转场记录](../../../../ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-03.md)。

**验证证据**：安装、预览页打开与资源引用均为会话报告；没有直接复核本机技能目录，也不在本日报重新安装或执行转录中的命令。

**未验证项/回退**：技能实际加载版本、Main 场景预览生命周期与用户未保存场景保护没有当日最终实测。候选留在 Profile，不把个别工具安装位置推广为所有环境的规定。

## 7. Profile 候选

可选通道完整记录、字段级写回、全过程预检与 Runtime/Editor 隔离由 [工具模块 CORE](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-ARC-02`、`TOOL-OPS-01/02`、`TOOL-VAL-01/02/03` 覆盖。本例候选是“标准外部光照捕获器”，现有编译证据不足以升 CORE；优先补真实导出、无关 Override 保留和跨场景恢复。
<!-- END automation:ta date:2026-12-03 layer:PROFILE -->
