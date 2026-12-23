<!-- BEGIN automation:ta date:2026-12-09 layer:PROFILE -->
# ProjectACGMain A1C4 地标在 Timeline 后持续不可见｜2026-12-09

> 类型：PROFILE。目标对象 `mesh_Terrain_A1C4L1_A`；项目与场景路径见来源会话。以下为 ADB/源码检查的会话报告，本轮未连接设备或复读工程。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-09.md)。

## 1. 来源

[01a25abb-19ed-7e91-bb45-020bf004a95c](../../../../../VA_Worlk_memory/sessions/01a25abb-19ed-7e91-bb45-020bf004a95c.md)：消息 2–24；包含初始 ADB 检查、用户澄清“进场后一直看不到”以及最后“timeline后看不到”。

## 2. 项目事实与现象

- **项目事实/现象**：目标场景报告为 `Map_ACG_A1C4L1_zerg3D.unity`。目标对象和父级在场景序列化中 active，并挂 `UltimateTimeline.Scene` 可见性接收器；对象位于 `Scene3D` 层。场景没有 Occlusion Culling 数据，场景相机 LayerMask 包含目标层。会话称设备为 Adreno 830、GLES 3.2，Build1723 High；场景加载和地表资源包缓存有日志记录，没有相关 Terrain/Shader 加载错误。
- **候选隐藏路径**：两个不同大招 Timeline 都被报告含同频道 `Hide Scene Objects` 片段：`tl_100101_bigskill01` 约 2.82 秒、`tPre_100501_bigskill01` 约 2.5 秒；接收器/Track 在片段结束或停止时按源码路径清理覆盖。日志报告第二条片段曾启动。
- **修正判断**：Timeline 片段可解释片段时段内暂时隐藏，不能解释用户最终确认的“Timeline 后仍持续看不到”。因此该路径不足以锁定根因。
- **变体证据**：材质使用 `Valkyria/Scene/TerrainMeshBlend4`；会话称目标组合存在 High 集合，剥离配置不以 Android SVC 作为唯一白名单，且无 Shader 错误。现有证据不支持直接归因于 Shader 被剥离。

## 3. 当前排查边界

- **尚缺证据**：手机运行时目标 `MeshRenderer.enabled`、实际战斗相机 `cullingMask`、Timeline 覆盖栈清理结果、设备实际资源版本与当前工程的一致性均未从日志确认。
- **未验证项/回退**：没有改工程；ADB 无法直接从既有日志读回目标 Renderer 状态。后续需在同一设备/版本记录 Timeline 前、运行中、结束后的 Renderer 状态及相机掩码，并核对场景资源版本；未取得这些状态前保持根因未定。
- **候选区**：项目排查经验是“静态 active、层可见和 SVC 命中不能证明运行时对象可见”；这是此案例中的待验证方向，不升级 CORE。
<!-- END automation:ta date:2026-12-09 -->
