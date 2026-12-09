<!-- BEGIN automation:ta date:2026-11-30 layer:PROFILE -->
# ProjectACGMain2 Timeline 内部引用与独立调色记录｜2026-11-30

> 类型：PROFILE；工程目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。只依据指定sessions当天消息，本次未读Prefab、Git或Unity日志。方法见 [Timeline方法参考](../../../references/CodexDaily/Development_Reference_2026-11-30.md)；规则引用 [Timeline模块入口](../../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-CMP-01`、`TML-ARC-03`、`TML-BLD-01`、`TML-VAL-01`。

## 1. 100901 大招Prefab嵌套Battle的旧节点引用

来源：[01a22b20-e402-77c2-aaa9-fbcdc37f562e](../../../../../VA_Worlk_memory/sessions/01a22b20-e402-77c2-aaa9-fbcdc37f562e.md)，消息2～35（14:26～15:36）。

**项目事实/现象**：目标为 `Assets/AssetRaw/character/hero/100901/timeline/tPre_100901_bigskill01.prefab`。用户反馈Hierarchy变为异常结构。会话检查称磁盘仍保留 `chara_group / camVirtual_group / camAni_group / fx_group`，截图的 `Weapon_AttachPoint / mesh_weapon_RPG_RL_QHigh_Ed / RPG_root` 对应RPG武器子层级，不能称Timeline整体被删除。

**根因（会话报告）**：11月28日15:43提交 `3f285a4d06` 重写 `100901/prefab/cPre_hero_100901_battle.prefab`，资源GUID未变但内部fileID大量变化；Timeline同次提交内容完全相同，仍指向旧对象。武器 `weapon_r` 旧ID `3207001149584264291` 变为 `7912146948765828026`，其旧父节点引用失效。

| 核对项 | 报告结果 | 含义 |
| --- | --- | --- |
| Timeline角色覆盖目标 | 修改前202有效，修改后200失效 | 仅修武器挂点不够 |
| Battle本地ID | 506→554，仅14个相同 | 内部身份大幅替换 |
| QHigh/QLow各自生成 | 原447个均保留，新增37 | 当前484个与生成提交一致 |
| QLow来源 | 提交说明复用高模，484个ID与QHigh相同且内容近似 | 该次结果，非永久稳定保证 |

**项目约束或修正建议**：Timeline的嵌套资源引用与覆盖目标使用GUID及本地对象ID；Unity不会按同名 `weapon_r` 自动重绑。需要完整迁移角色覆盖与武器父节点，保存并检查所有外部依赖。100901目录只确认这一Battle重写，不能扩展成所有角色Battle损坏。实际生成器更正为英雄生成编译器及 `BattleSharedRigAuthoring` 流程，详见 [Main2工具记录](../../../../ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)。

**验证证据与归因修正**：会话提供提交、ID集合计数与挂点编号，但没有把原Git输出附进转录；本日报视为具体静态调查报告。日志出现过合并冲突提示，不能证明为本次原因；提交标题提100301而实际改100901，也不足以判断误选、复制或输出路径错误。后续回答曾将英雄生成器作为确定操作来源，综合前后证据应收窄为“其删除旧Root的实现可解释ID变化，历史点击操作未证实”。Unity最终如何显示成截图根层级，未做导入对照复现。

**未验证项/回退**：当天只读分析，没有修复Timeline/Battle，也没有改生成器。待完成全200失效覆盖/挂点映射、Unity导入、动画播放及手工内容保留。回退需源Battle与消费者成套一致；不能无条件覆盖旧Prefab来消除当前用户改动。

## 2. 独立调色的七类Clip与曲线默认值

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息105～130（16:09～17:44）；主渲染契约见 [Main2 Shader与后处理记录](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)，Painter见 [Main2工具记录](../../../../ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)。

**项目事实/现象**：用户要求角色/场景七组调色、统一Post Exposure，既有Timeline必须消费新增参数。会话发现原曲线字段未初始化，直接套用到角色曲线可能空值或刚勾Override就变色。

**根因/修正**：补齐曲线默认值、Inspector/Timeline入口并核对角色编辑不污染场景；通过Unity原生成器生成七类Clip：Color Adjustments、White Balance、Shadows Midtones Highlights、Channel Mixer、Lift/Gamma/Gain、Split Toning、Color Curves。旧曝光保留兼容，新模式走Color Adjustments并共用Tonemapping；角色未覆盖字段继承场景。曲线沿用原生整条切换，不承诺连续曲线形状混合。

**验证证据**：17:37报告原生成器已生成七类Clip；17:39渲染测试通过、仍有浮点比较和反射调用的测试失败；17:42报告Timeline/Painter复验通过，17:44汇总47专项分批通过。转录未给出全部测试名称/资产，不推定已覆盖所有历史Timeline。原36项和后47项不可累加。

**未验证项/回退**：真实生产Timeline、复杂Volume叠加、移动设备画面和性能仍待验；旧Profile转换入口支持Undo，回退时同步字段语义/生成器/生成结果，不直接覆盖人工曲线。

## 3. 候选区

Prefab重生成后的外部 `GUID + fileID` 校验属于当前项目待实现候选；引用 `TML-CMP-01`、`TML-ARC-03`、`TML-VAL-01`，不新设CORE。七组参数映射与曲线类型边界由 `TML-DOC-02`、`TML-BLD-01` 表达；补充生产资产验证后再讨论规则演进。

<!-- END automation:ta date:2026-11-30 layer:PROFILE -->
