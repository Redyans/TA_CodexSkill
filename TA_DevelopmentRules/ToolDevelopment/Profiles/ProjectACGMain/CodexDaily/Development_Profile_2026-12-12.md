<!-- BEGIN automation:ta date:2026-12-12 layer:PROFILE -->
# ProjectACGMain 贴图绑定审计、Prefab 清理与筛选恢复｜2026-12-12

> 类型：PROFILE；工程：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。测试与源码结论均为当天会话报告；本轮不读取源码、Excel、Prefab 或图片原件，不执行清理。

导航：[总览](../../../../Codex_Development_Digest_2026-12-12.md)、[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-12.md)、[抽卡镜头生成](../../../../TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-12.md)。规则沿用 [Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-ARC-01`、`TOOL-OPS-02`、`TOOL-UI-01`、`TOOL-VAL-02`。

## 1. 来源

| 来源会话 ID | 当日消息 | 主题 |
| --- | --- | --- |
| [01a26961-9e98-7a32-871c-7c5837f26ff7](../../../../../VA_Worlk_memory/sessions/01a26961-9e98-7a32-871c-7c5837f26ff7.md) | 2–20 | TA_Test 贴图引用、旧槽与最终有效绑定表 |
| [01a268fe-d57c-7d70-b5d0-4b4651ee7bda](../../../../../VA_Worlk_memory/sessions/01a268fe-d57c-7d70-b5d0-4b4651ee7bda.md) | 2–15 | 失效蒙皮节点残留根因、清理与跨资源布局推广 |
| [01a26a51-5ed8-7522-bacc-be041cd31ab5](../../../../../VA_Worlk_memory/sessions/01a26a51-5ed8-7522-bacc-be041cd31ab5.md) | 2–4 | 路径解析与 Mesh 节点匹配函数说明 |
| [01a26528-9e9e-7cb0-a5d0-b7f928404f85](../../../../../VA_Worlk_memory/sessions/01a26528-9e9e-7cb0-a5d0-b7f928404f85.md) | 8–10，仅当天部分 | 结果筛选被要求补回 |

前三个会话第 1 条均为环境注入并排除；原会话没有可信标题，按 ID 标识。直接可见的依据是用户纠正、统计表、操作说明和验证报告文本。

## 2. TA_Test 审计：最终交付按当前 Shader 可采样绑定统计

- **项目事实/现象**：最初要求列出 `Assets/TA_Test` 贴图被目录外资源引用的详情，随后用户指出 Inspector 实际使用的贴图与报告不一致，最终要求表格只列仍真正绑定该目录贴图的材质。
- **根因**：初版按 `.mat` 中保存的 GUID 统计，未区分当前 Shader 已不声明的历史贴图槽、功能已关闭的绑定与当前有效采样条件。保存的引用不能直接解释为实际使用。
- **项目修正**：逐一对照材质 Shader、属性声明、采样代码、开关与贴图 GUID；旧槽、关闭功能及待核项与可采样项分开；最终只保留目录外有效绑定材质。既有报表被修正，不是删除或清理材质。

### 2.1 两个定位根因的实例

| 材质 | 当前使用槽与贴图 | 残留旧槽与 TA_Test 贴图 |
| --- | --- | --- |
| `mat_monster_2012004_body_QHigh` | `_CrystalMatCapMap` → `Assets/AssetRaw/character/common/tex/tex_common_matcap_01.png` | `_MatCapMap` → `Matcap0326.png` |
| `mat_hero_100701_face_QHigh` | FaceMask 对应 `_MaskTex` → `tex_hero_common_face_mix.tga` | `_CustomMaskTex` → `T_CustomMask.png` |

两个实例均被移出有效采样清单。不能把 Inspector 标签 FaceMask 与旧字段 `_CustomMaskTex` 视为同一槽。

### 2.2 统计口径与交付版本

| 范围/口径 | 会话报告的数量 | 使用边界 |
| --- | --- | --- |
| 目录内纹理清单 | 680 个有 GUID 的 Unity 贴图；另有 3 个无 `.meta` 的隐藏 PNG | 无 GUID 项单列，不强行匹配 |
| 初版目录外直接引用 | 29 张贴图、204 个资源、253 条关系 | 包含后来发现的旧槽，不能作为最终有效使用数字 |
| FBX 源路径 | 29 个目录外 FBX 记录 `tex_hero_100401_face_QHigh_d.tga` | 文件内源路径，不等同 Unity 导入后绑定，未复验 |
| 全量材质旧槽复查 | 扫描 8,778 个材质；目录外 132 个材质、142 个旧槽、7 张贴图 | 旧槽与有效绑定集合可重叠 |
| 目录内旧槽/待核 | 1,037 个旧槽；另有 69 个槽因 Shader 无法解析而待核 | 无法解析不能归为无引用或可删除 |
| 最终目录外可采样绑定 | 41 个材质、19 张贴图、52 对绑定 | 仅当前保存设置与 Shader 采样条件，不是运行时绘制证明 |

旧槽明细：

| 旧槽 | TA_Test 贴图 | 槽数 |
| --- | --- | ---: |
| `_CustomMaskTex` | `T_CustomMask.png` | 61 |
| `_MatCapMap` | `Matcap0326.png` | 58 |
| `_ShiftTex` | `T_actor_common_hairst_01_ST.png` | 13 |
| `_CrystalParallaxMap` | `Crystals_Common_Depth_0l1.png` | 3 |
| `_CrystalMatCapMap` | `Sapphire-10.png` | 3 |
| `_CrystalTangentSpaceMap` | `T_Cracks.PNG` | 3 |
| `_MonstEffectLongLatMap` | `me.png` | 1 |

会话产物位于工程根 `ProjectACG/outputs/`。初版 `TA_Test_贴图引用明细_20261212.xlsx`、复核版 `TA_Test_贴图引用复核_20261212.xlsx`、旧槽全量版 `TA_Test_贴图旧槽全量复查_20261212.xlsx` 分别用于不同口径；最终用户要求的文件为 `TA_Test_有效绑定材质.xlsx`，单张表，每行列材质名、贴图名、对应 Shader 槽和双方完整路径。本轮仅记录这些产物名称，不访问或重新生成 Excel。

### 2.3 旧槽材质与有效绑定的交集

132 个目录外旧槽材质中，5 个同时存在当前有效绑定：

| 材质 | 可采样的 TA_Test 贴图 |
| --- | --- |
| `mat_boss_2015002_body01_QHigh` | `Sapphire-8.png` |
| `mat_boss_2015002_body02_QHigh` | `Sapphire-8.png` |
| `mat_boss_2015009_body01_QHigh` | `Ruby-6.png` |
| `mat_boss_2015006_st2_body_QHigh` | `Sapphire-2.png` |
| `mat_shuijingceshiA` | `Crystals_Common_Depth_0l1.png`、`Sapphire-10.png`、`T_Cracks.PNG` |

其余 127 个在当时保存设置下未查到可采样的 TA_Test 贴图；上述 5 个已经包含在最终 41 个中，不能相加。不能因为一个材质有旧槽，就排除它的全部有效槽。

- **验证证据**：会话报告已按 Shader 声明、采样代码、开关及 GUID 复核，最终表与复核阶段均为 41/19/52；表中旧槽数量可算术核对为 142。没有本轮读取工作簿的直接证据。
- **未验证项/回退**：未做运行时抓帧，动态材质改写和具体某帧的绘制未证实；二进制光照数据的核对只出现计划，没有独立完成明细。没有清理材质或删除贴图，不得据此下达删除结论。若后续更新报表，保留口径和待核项；资产清理与回退需另行设计。

## 3. Prefab 失效蒙皮节点：从个例识别推广到生成器规则

### 3.1 残留根因与项目修改

- **项目事实/现象**：`pre_monster_2012005_QHigh` 中残留 `mesh_2011005_body_QHigh_Ed`，QLow 同类问题。旧节点仍引用另一个怪物 `2011005/mesh/` 的 Mesh，但材质 Missing、Root Bone 和骨骼引用断开；当前 FBX 对应的 `mesh_2012005_body_QHigh_Ed` 引用正常。
- **根因**：怪物“一键生成全部”默认增量更新。旧清理覆盖源 FBX 记录里消失的节点、当前角色 Mesh 目录中的旧网格及 Mesh 引用丢失节点；该残留不在当前源节点记录中，外部 Mesh 又有效，所以被当作额外节点保留。重新生成分支也会把它复制回来。会话称提交 `a3743d4462` 曾删除残留，`bad3ad0901` 回滚后恢复；本轮未读取 Git 历史。
- **项目修正**：修改 `Assets/Editor/TA_Tools/Character/CharacterPrefabBuilder/CharacterFbxPrefabBuilderWindow.cs`，增量更新和重新生成都使用保守清理判断；保留外部 Mesh 资产本身。最终推广到英雄、怪物、Boss、NPC、武器皮肤、道具及公共模型布局，不按 `2011005` ID 硬编码。
- **最终条件边界**：源 FBX 已没有该节点；节点符合生成命名/路径匹配；`rootBone` 为空，骨骼数组有条目且全部引用丢失；Prefab 内其他组件没有序列化引用该节点。手工挂点和仍被 `LODGroup` 使用的节点保留。不能缩减为“材质 Missing 就删”或“名字像旧资源就删”。

### 3.2 路径解析和匹配方法

后续说明会话报告：`TryParseModelAssetPath` 仍识别 `model` 下 `.fbx`，公共路径逻辑也供 `mesh` 下 `.mesh` 使用；新增 `IsGeneratedMeshForNode` 结合路径和命名判断 Mesh 与节点对应。例如 `mesh_body` 可对应 `mesh_<角色类型>_body_Ed.mesh`，比较忽略大小写并兼容生成器增加的 `_Ed`。这是项目命名合同，只是多条件判断的一部分，不能独立授权删除。

### 3.3 验证记录和未验证范围

| 证据阶段 | 会话报告 | 能支持的结论 |
| --- | --- | --- |
| 最初分析 | 只读核对资源、代码、提交 | 当时未修改或生成 |
| 首次修复 | 工具程序集编译；Unity 副本验证 QHigh/QLow × 增量/重建四组，通过；当前模型和 `Monst_AttachPoint` 保留 | 这些副本流程报告通过，当时正式 Prefab 留待下一次生成 |
| 后续状态核对 | 当日 20:17 报告磁盘两个正式 Prefab 已无残留，代码未暂存/提交 | 是当时磁盘状态报告；未说明具体由谁、何时生成 |
| 最终推广 | 20:44 报告 Unity 验证高低配两种方式及另外六类资源布局；未提交 | 测试资产明细、覆盖断言与日志未附，不能推导所有未来资源都安全 |
| 独立函数说明 | 20:54 报告核对源码，未在 Unity 运行 | 只证明该说明的静态核查范围，不覆盖或否认前一会话的测试报告 |

- **未验证项/回退**：其它生产资产的完整骨骼、LOD、序列化引用和重开持久化未逐项给证据；只有生成器可识别的命名/路径适用。删除清理的 Undo/自动备份实现没有记录，不能承诺自动恢复；需用修改前 Prefab 和代码版本回退，Mesh 源资源不应随节点清理删除。
- **候选**：跨布局清理需组合生成身份、源模型缺席、蒙皮失效、引用保护；证据为上述个例与会话测试报告，适用边界是该生成器合同，保留在 Profile，不升级 CORE。

## 4. UnityAssetChecker：筛选功能补回

- **项目事实/现象**：当天用户称功能“好像回退了”，明确要求加回来。没有提供造成回退的提交或根因证据。
- **项目修正**：结果面板顶部恢复规则、错误级别、关键词过滤及一键重置；切换条件使用已有结果，不重新执行资源检查。
- **修改位置**：`Assets/Editor/TA_Tools/Character/UnityAssetChecker/Editor/AssetCheckerWindow.GUI.cs` 与 `AssetCheckerWindow.cs`。
- **验证证据**：会话报告 Unity `2022.3.62f3` 程序集编译和 `git diff --check` 通过。
- **未验证项/回退**：未在 Unity 窗口实测交互，没有空结果、条件组合或重开状态验证。回退仅针对本次窗口差异，不涉及资源自动修复；未实际执行回退。

## 5. 规则候选与验证重点

引用已有 `TOOL-ARC-01` 的数据/显示分层、`TOOL-CMP-01` 的资产兼容和 `TOOL-VAL-02` 的宿主/资产验证。旧槽与有效绑定并存、失效生成节点的多条件判定作为项目候选保留。下一步分别关注运行时实际采样、更多真实 Prefab 的引用保护，以及恢复后筛选窗口的交互；不以报表和编译代替这些验收。
<!-- END automation:ta date:2026-12-12 -->
