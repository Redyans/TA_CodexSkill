<!-- BEGIN automation:ta date:2026-12-04 layer:PROFILE -->
# 2026-12-04 ProjectACGMain Prefab 光照导出经验

> 类型：PROFILE；项目：ProjectACGMain，根 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`；当日会话报告 Unity `2022.3.62f3`、Timeline `1.7.7`。目标时间范围为北京时间 2026-12-04。来源 [01a23b0b-bd36-7c41-befe-4b1cc48e16fa](../../../../../VA_Worlk_memory/sessions/01a23b0b-bd36-7c41-befe-4b1cc48e16fa.md) 消息 79–120，排除 101 交接摘要。

本次只读指定会话文字；编译、资源、运行测试结果均为原会话报告，没有读取工程、下载包、探针资产、测试日志或原图。工具路径/菜单不迁移到 Main2。通用方法见 [当天工具参考](../../../references/CodexDaily/Development_Reference_2026-12-04.md)；生命周期实现与 132 项播放检查集中记录在 [当天 Timeline Profile](../../../../TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-04.md)，避免重复叙述。

## 1. PrefabBaker Inspector：数量、映射与异常可见性

### 项目事实/现象

用户询问烘焙数据面板还能显示什么。旧面板按数组长度统计，空贴图也算一张；部分损坏数据整块隐藏。子级零光源不等于烘焙失败，外部场景灯也能参与（消息 79–87）。

### 根因

槽位数、有效资源数、局部保存索引和场景当前索引被混同；异常数据的展示条件不利于诊断。Prefab 资源与场景实例应用状态也需区分。

### 项目约束或修正

报告已增加非空贴图/有效和丢失 Renderer 统计；颜色/方向/Shadow Mask 按组展开尺寸、格式、Mipmap、路径和定位；Renderer 展示路径、保存/场景索引、UV 缩放偏移和一致性；异常包括缺颜色图、丢对象、索引越界、数组长度不一致。概览默认展开，详情折叠、长列表分页，损坏数据仍可查看。

来源场景、导出时间、引用/复制模式和内存估算曾被建议，但最终完成报告未确认这些新增字段已保存，不记为实现。旧资源缺失元信息应显示未记录；仅凭贴图不能判定 Bakery 来源。

### 验证证据

报告 Unity 2022.3.62f3 API 编译和代码检查通过；不等于实际宿主面板布局验收。

### 未验证项/回退

窄面板、折叠、分页、定位点击和实际渲染仍待复验。仅诊断展示不应改写烘焙数据；具体撤销/备份流程未在本段报告。

## 2. Reflection Probe：可选保存已有 Cubemap

### 项目事实/现象

当天起初工具只保存 Color/Directional/Shadow Mask、Renderer 索引和 UV；未主动提取反射 Cubemap，也未保存 Light Probe SH。`probeOcclusionLightIndex` 只是灯光烘焙输出索引，不是探针数据。用户要求优先补反射且有开关（消息 88–97）。

### 根因

普通 Prefab 可保存 Custom 探针及引用；Baked 结果由场景光照系统管理。在 Unity 2022.3 的隔离实测中，Baked 引用不能作为普通 Prefab 字段回写，需要转换保存方式。

### 项目约束或修正

“包含反射探针（Reflection Probe）”默认关闭。开启时收集目标层级已有 Baked/Custom 探针并保存为 `Custom＋Cubemap`，支持直接引用/复制，跳过 Realtime；源场景保留原模式。开关关闭不删除之前导出的反射。Inspector 增加模式、Cubemap、尺寸与路径。

使用前探针需已在目标 Prefab 保存并完成烘焙，最终入口为 `TA_Tools → Scene → 预制体光照导出工具`；较早回复中的 Window 入口已被当天后续移动替代。组件仍称 `PrefabBaker`。

### 验证证据

报告独立 Unity 工程 33 项断言通过：直接引用、复制 Cubemap、共享贴图去重、重复导出 GUID、跨场景实例化绑定，以及源探针模式、灯光强度 Override 和无关 Renderer 参数保留。此处不引入交接摘要中的额外内部字段/测试细目。

### 未验证项/回退

实际工程反射画面仍待验。工具关闭开关不是清理旧结果，若回退需显式恢复原 Prefab 探针引用/模式；未报告一键回退。该阶段“Light Probe 暂未包含”是阶段状态，最终已由后续功能取代。

## 3. Light Probe 参考方案与工具审查

### 项目事实/现象

用户提供按世界坐标匹配探针、恢复 SH 的文章摘录，并要求比较下载目录工具（消息 105–110）。摘录含克隆 `LightmapSettings.lightProbes` 后 `AssetDatabase.CreateAsset` 的示例；这里只作为分析资料，未执行或读取原文章/下载目录。

### 根因

导出原生探针对象是复制当前整套全局数据，不自动筛到 Prefab。27 个 float 是 RGB×9 SH 系数，不能据此推断 Mixed 遮蔽等全部信息已覆盖。只挂 `LightProbeGroup` 不会自动创建完整运行时烘焙布局。

### 项目约束或修正

| 工具（会话报告） | 能力/限制 | 借鉴范围 |
| --- | --- | --- |
| `PrefabLightmapping-master` | 唯一包含 Probe 脚本，但清空原系数，以环境/方向/点光估算；不保留原间接光和遮挡 | `bakedProbes` API 操作，不照搬重算逻辑 |
| `PrefabLightmapBaker-main` | 独立 ScriptableObject 存 Lightmap，无 Probe | 数据资源与重复导出 GUID |
| `TestingUnityLightmapLoadByCustom-main` | Renderer/Lightmap 恢复，无 Probe，直接覆盖全局表 | 数据/绑定分离，不能照搬全局覆盖 |
| `Unity-Lightmap-Prefab-Baker-1.1` | 当前工具基础，无 Probe | 生命周期恢复与贴图合并思路 |

会话还提到 `Client/Assets/Editor/FacialExpression/FacialExpressionPreviewEnvironmentExporter.cs` 已有整套探针快照，属于 Editor 预览，不能视作现成 Runtime 所有权管理。

### 验证证据

属于会话报告的四工具源码/API 比较，未实施阶段已经明确没有探针渲染验证。

### 未验证项/回退

固定布局下替换系数不需重建四面体；移动/新增布局需要另行解决。任意摆放、多份局部探针照亮角色不在下面两模式的支持范围。

## 4. Light Probe 最终实现：快照与匹配两模式

### 项目事实/现象

消息 111 明确要求完整实现；120 报告默认关闭的“包含光照探针”及两种用途已接入，纯 Probe Prefab 无 Lightmap Renderer 也可导出。

### 根因

需要协调源资产、全局原生探针表、多个 Prefab 和 Timeline 生命周期；仅写数组无法证明运行时系数生效。隔离测试发现在该 Unity 版本，给尚未成为全局当前表的副本写 `bakedProbes`，不会按预期生效。另据会话对 Bakery 源码的报告，`LightProbeGroup` 坐标与烘焙后探针坐标可能不同。

### 项目约束或修正

| 模式 | 保存及应用 | 冲突/恢复 |
| --- | --- | --- |
| 整套探针快照 | 原生位置、四面体和烘焙系数；加载替换全局表 | 同一数据可共用，不同快照不能同时启用；最后用户停用/销毁后恢复 |
| 匹配现有探针恢复系数 | Prefab 内 ProbeGroup 对应的烘焙世界位置和 27 SH 系数；运行时重新匹配目标既有布局 | 不新建布局；缺失、歧义或写入冲突拒绝；释放恢复先前状态 |

运行时克隆/管理工作数据，不直接改探针资源；调整为先接入运行时副本，再写系数，并保存原表当时系数用于退出恢复。用明显不同系数做验证，防止“写入成功”假象。

编辑器基于烘焙布局匹配，最终容差 `0.2 世界单位`，最近唯一候选，近似等距拒绝；这是 Bakery 位置量化相关项目值，不作通用默认。两模式都校验 Prefab 保持烘焙时世界位置、旋转、缩放；不会随移动重烘焙。

Inspector 显示状态/错误，提供重新应用和单独清除探针数据。Timeline 隐藏/重播/销毁释放管理状态。主要入口为 `Client/Assets/Plugins/PrefabBaker/Scripts/Editor/Window.cs`、`Scripts/PrefabLightProbeRegistry.cs` 与插件 `README.md`。

### 验证证据

会话报告 Unity 2022.3.62f3 / Timeline 1.7.7 独立测试：153 项 Editor 断言、55 项 Play Mode 断言，覆盖快照、系数写入、冲突拒绝、重复导出、释放恢复及 Timeline 显隐重播；diff 检查通过。早期原生数据回读异常经过后续修正，不继续列为“原因未明”。

33 项 Reflection、132 项早期 Timeline、153/55 项 Probe 属于不同阶段/套件，覆盖可能交叠，不累加成一个总体通过数量。本次没有原始日志或像素证据，所有数字均仅注明会话报告。

### 未验证项/回退

真实场景、材质、Player 包和探针光照最终画面未复验；不能由数据断言推导视觉一致。需要回退时先释放注册所有者、恢复原全局表，再处理 Prefab 数据清除/旧资源恢复；清除入口已报告，完整异常/进程中断回退覆盖未给出。

## 5. 候选与现有规则引用

[工具模块](../../../README_Tech_TAToolDevelopmentRules.md) `TOOL-CMP-01`、`TOOL-ARC-02`、`TOOL-UI-01`、`TOOL-VAL-02/03` 已表达兼容性、生命周期、可诊断和分层验证，不重复建规则。保留项目候选：原生探针写入次序、量化坐标唯一匹配、快照与系数写入的统一所有权；推广前需其他版本/烘焙器和实际渲染证据。正式 CORE 未修改。
<!-- END automation:ta date:2026-12-04 layer:PROFILE -->
