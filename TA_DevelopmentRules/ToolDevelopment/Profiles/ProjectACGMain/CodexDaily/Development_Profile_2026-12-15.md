<!-- BEGIN automation:ta date:2026-12-15 layer:PROFILE -->
# ProjectACGMain 特效 Prefab 审计工具记录｜2026-12-15

> 类型：PROFILE；项目为会话中的 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`，Unity `2022.3.62f3`。工具状态取自当天消息；本次未读项目源码或测试工程。

导航：[总览](../../../../Codex_Development_Digest_2026-12-15.md)、[可迁移参考](../../../references/CodexDaily/Development_Reference_2026-12-15.md)、[Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 初版只读特效审计

来源：[会话](../../../../../VA_Worlk_memory/sessions/01a279d5-b6f6-76c1-b8e5-ccc21cb18972.md)。

- **项目事实/现象**：工具入口报告为 `TA_Tools → Effect → 特效检测`，支持拖入单个/多个 Prefab 或文件夹，输出 ParticleSystem 组件层数、`lv1～lv3` 分层、`Max Particles` 配置总和、按引用累计和按资源去重的网格顶点数，并可排序、展开节点、定位资源、提示缺失网格。
- **根因/约束**：`Max Particles` 是最大容量配置，不是播放时粒子数；网格顶点统计初版只统计网格资源本身，没有乘以粒子数。报告称 599 个特效 Prefab 中，349 个源文件存在超限，合计 2,968 处；这是配置审计，不是同屏峰值。
- **项目修正**：用户指定单个 ParticleSystem 的上限为 40，`>40` 才告警；会话报告 40/41 边界通过、可筛选超限项，并在一次扫描中输出 CSV。用户图中 `1107` 与 `369` 的解释为同一 369 顶点 Mesh 被引用三次：引用和 1,107，资源去重 369；`Max Particles` 总和 7,033 为各系统配置容量合计。
- **验证证据**：早期只读版本报告独立 Unity 工程 47 项断言通过，并抽查 3 个 Prefab；阈值扩展另报告 65 项断言通过及 599 Prefab 扫描。两轮测试范围不同，不相加为一个最终完整套件。
- **未验证项/回退**：主工程 Editor 窗口未人工复验；峰值存活粒子和实际 Draw Call 没有采样。只读版本无需资产回退。

## 2. 动态合批检查与 Prefab 修复扩展（未收尾）

- **项目事实/现象**：用户随后要求检查普通 Mesh 动态合批限制，并为 `Max Particles > 40` 增加单项/批量修复到 40；网格告警不提供自动改网格操作。会话报告所用项目 Unity 为 `2022.3.62f3`，战斗和大厅 URP 关闭普通 Mesh 动态合批并启用 SRP Batcher。
- **根因/约束**：会话引用 Unity 2022.3 普通动态合批限制为每个 Mesh 300 个顶点，且顶点属性总数不超过 900；所列口径为 Position/Normal/UV0 对应 300 顶点，Position/Normal/UV0/Color 对应 225，Position/Normal/UV0/UV1/Tangent 对应 180。此为会话中的版本资料转述，日报未重新查证。该限制不适用于所有粒子系统路径；粒子系统有独立动态几何处理。静态读取 Mesh 声明通道只能估算，无法得知运行时 Shader Variant 实际输入。会话建议仅对普通 `MeshRenderer` 告警，不把 ParticleSystem Mesh 或 SkinnedMeshRenderer 套用普通规则；粒子容量/顶点预算需要项目制作阈值。会话还建议单个特效网格控制在 200 顶点内作为项目预算候选，该数值未获确认。
- **项目修正/实现进度**：会话进度称增加了单项/批量修复、确认、修复摘要、筛选、备份与扫描结果重新检查的部分实现；修复目标为扫描时超限的系统，其他 Prefab 序列化内容需要保存前后校验。tooltip 已添加到部分汇总与明细字段。具体代码状态在最后消息中仍需再次编译和验证。
- **验证证据**：此前 47/65 项断言均先于最新网格检查及修复实现；后续版本没有完整编译/Unity 测试报告。会话结束前仍在确认普通 MeshRenderer 与粒子网格的动态合批判定，并指出本轮新改动未重新测试。
- **未验证项/回退**：当日结束时没有最新扩展的完成答复。嵌套 Prefab/Variant 保存保护、只改 `maxNumParticles`、依赖变化拒绝、备份恢复、本地化词条与 tooltip 完整性均待验证。不能将其记录为已交付。既有独立测试工程和结果 CSV 属会话产物，本次未读取。

## 3. 候选与已有规则

“只读扫描与明确修复分离”、估算值标记和单字段保存后复验可复用为工具设计经验，但项目阈值 `40`、动态合批启用状态与具体菜单只属于 Profile。资产安全与验证引用 `TOOL-CLS-01`、`TOOL-ARC-01`、`TOOL-CMP-01`、`TOOL-OPS-02`、`TOOL-VAL-02`，见[Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md)。
<!-- END automation:ta date:2026-12-15 -->
