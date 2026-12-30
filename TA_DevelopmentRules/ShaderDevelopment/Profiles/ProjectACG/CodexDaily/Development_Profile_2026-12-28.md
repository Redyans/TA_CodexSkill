<!-- BEGIN automation:ta date:2026-12-28 layer:PROFILE -->
# ProjectACG 根 Client 变体预热与卡顿审计｜2026-12-28

> 类型：PROFILE；归档日：2026-12-28（Asia/Shanghai）。

会话事实仅来自指定 sessions 的当日消息。以下编译、渲染、设备和发布结果均为会话报告，本轮未重跑项目、附件或工具。直接可见的证据是会话中的请求、文字结果和时间；提及的报告、图片与源码未在本轮打开。缺少现场证据的内容保留为候选。

按现有 `Profiles/ProjectACG` 目录归档，根 Client 不属于 Main 或 Main2。规则引用[Shader入口](../../../README_Tech_URPShaderDevelopmentRules.md)的 `CTL-02`、`VAL-03`。

## 1. drive3 上传记录：预热缺口与持续掉帧分开

**项目事实/现象**：来源工作目录为根 `D:/work2025U3D/Valkyria/ProjectACG/Client`。日志记录12月22日预热77 Shader/668变体/0.84秒；37上传条目去重35组合。打包前Git快照缺31，当前BattleEffects缺23；其中9已在构建集合，14两边都缺。

**根因**：精确命中需 Shader身份、PassType、完整关键字；同Shader其他组合不算命中。动态死亡、MRT、粒子大招等仅扫描常态材质易漏。已有Legacy VertexLit ShadowCaster/SHADOWS_DEPTH仍记录62ms，不能再算缺项，也不能单凭无时间戳TXT锁定它发生在预热后。

**项目约束或修正**：缺项包括ParticleUnlit/贴花8、角色武器死亡10、Monster水晶流光1、其他通用3、内置粒子ShadowCaster1。54ms贴花为 `_MASK_ON _POLAR_ON _UVANIM_DEFAULT`；43/42/30ms三组ParticleUnlit追到100401大招，完整组合分别为 `_DISSOLVE_ON _MASK_ON _NORMALMAP_OFF _SOFTPARTICLE_ON`、`_ALPHATEST_ON _DISSOLVE_ON _DISTORTION_ON _NORMALMAP_OFF _UVANIM_ON`、`_DISTORTION_ON _FLOW_ON _MASK_ON _NORMALMAP_OFF _SOFTPARTICLE_ON _UVANIM_ON`。

**验证证据**：会话报告Adreno830/Vulkan/High；37条累计334.22ms不能解释约11.5秒7.8FPS。日志还见特效/掩体池耗尽、血条未预加载、Wave_002准备失败、开发包严格池检查。截图02:45相对240秒限时约开战75秒，而两场日志只覆盖约26.75/37秒，无法精确对帧。

**未验证项/回退**：历史基线只是Git快照，未提取实际包体；池问题是独立调查线索，不写成已证实低帧根因。Vulkan顶点布局/附件格式/状态的首次管线开销只是解释候选。

来源：[01a2bb7a-32a8-7082-8cdb-1e5f693890ef](../../../../../VA_Worlk_memory/sessions/01a2bb7a-32a8-7082-8cdb-1e5f693890ef.md)，消息 4（15:13:28）、5（15:15:13）、6（15:17:02）、7（15:19:59）、8（15:21:36）、9（15:23:43），均为北京时间。

## 2. 两份 SVC 增量补齐与验证边界

**项目事实/现象**：用户授权同步补缺，包含14个两边均缺项中的35ms内置粒子ShadowCaster。

**根因**：运行时预热集合与构建集合用途不同，不能只补一边，也不能把构建集合未收录等同最终被剥离；会话指出严格白名单只管指定三Shader。

**项目约束或修正**：`Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants` 718+23=741；`Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants` 1647+14=1661。保留已有62ms阴影和所有原条目，不更新已有JSON清单。

**验证证据**：Unity2022.3.62f3隔离导入、原生Add/Contains通过，两份覆盖35/35唯一组合；零删除、零重复新增、diff通过。初轮许可证服务连接失败，经同临时工程重试后成功；实际写入与候选副本核对。

**未验证项/回退**：未重新构建Player/Bundle或真机复测，卡顿改善未知。全工程其他GUID变化未处理。回退只撤本次新增精确键，保留同期人工修改；不将Main2新增大厅719变体与本根工程741合并。

来源：[01a2bb7a-32a8-7082-8cdb-1e5f693890ef](../../../../../VA_Worlk_memory/sessions/01a2bb7a-32a8-7082-8cdb-1e5f693890ef.md)，消息 10（15:31:24）、11（15:31:37）、12（15:33:59）、13（15:44:12）、14（15:47:15）、15（15:56:01），均为北京时间。

<!-- END automation:ta date:2026-12-28 layer:PROFILE -->
