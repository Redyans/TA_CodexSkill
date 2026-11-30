<!-- BEGIN automation:ta date:2026-11-27 layer:PROFILE -->
# ProjectACGMain 100101 大招 BlendShape 绑定路径记录｜2026-11-27

> 类型：PROFILE；项目标识：ProjectACGMain；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。通用根路径和曲线隔离方法见 [Animation REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-27.md)；对应编辑器工具状态见 [Tool Profile](../../../../ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-27.md)。项目事实来自当天会话报告；本次日报未重新读取工程资产。

## 1. 现象、根因与改动

来源：[01a21bd8-09b6-7b50-bde3-ae7ade6d5f06](../../../../../VA_Worlk_memory/sessions/01a21bd8-09b6-7b50-bde3-ae7ade6d5f06.md)，北京时间 15:11–16:10。

- **现象**：`Assets/AssetRaw/character/hero/100101/anim_clip/action/ani_a_hero_100101_bigskill01.anim` 中有脸部 BlendShape 曲线，但角色战斗 Prefab 上的 `mesh_hero_100101_face_QHigh_Ed` 不生效。
- **会话报告的绑定差异**：Clip 原路径为 `mesh_hero_100101_face_QHigh_Ed`；实际网格位于战斗 Prefab 的 `MeshAll/pre_hero_100101_QHigh/mesh_hero_100101_face_QHigh_Ed` 下，Animator 在角色战斗根节点上。Generic 曲线按 Animator 根解析相对路径，因此原短路径在实际层级中找不到目标 Renderer。会话报告 Clip 含 128 条该目标的 BlendShape 绑定。
- 用户最初提供的 Animation 窗口截图后续被指出选中的是 `ani_a_hero_100101_idle`，不是大招 Clip；大招文件本身仍单独检查出上述路径问题。Timeline `Assets/AssetRaw/character/hero/100101/timeline/tl_100101_bigskill01.playable` 引用了该大招 Clip。
- 用户确认修改 Clip 后，会话报告将 128 条 BlendShape 路径改为 `MeshAll/pre_hero_100101_QHigh/mesh_hero_100101_face_QHigh_Ed`，未改 Prefab 层级，也未改该节点的 Position/Rotation 曲线和其他绑定。
- **项目约束**：战斗 Prefab 中目标高模节点当时是非激活状态；即使绑定路径正确，Unity 实播仍需确认该节点在大招期间启用。Timeline 改绑 Animator 只能改变根路径基准，不会单独改写 BlendShape 曲线；同一 Clip 的其它曲线也会随根变化。

## 2. 验证证据与未验证项

- 会话报告静态核对了曲线数和路径；`git diff --check` 通过。之后新增的通用工具程序集编译检查也报告通过。
- 未在 Unity 中启用目标高模并播放 bigskill01，没有直接确认运行时 BlendShape 权重或 Timeline 时间响应。
- 工具窗口未在 Unity 界面实测；详细输入/目标根要求见对应 Tool Profile。

## CORE 候选

- 无。动画、Prefab、层级路径及质量节点均属 ProjectACGMain 资产事实；通用绑定要求已由 `ANM-CORE-04` 表达，本日报只引用并记录案例。

<!-- END automation:ta date:2026-11-27 layer:PROFILE -->
