<!-- BEGIN automation:ta date:2026-12-11 layer:PROFILE -->
# ProjectACGMain 低配颜色、变体裁剪与角色控制｜2026-12-11

> 类型：PROFILE；目标为 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。下列源码分析、构建数字和验证均为当日会话报告。本轮只核对指定 sessions 的文字，没有读取工程、原始日志、压缩包、附件或设备。

导航：[总览](../../../../Codex_Development_Digest_2026-12-11.md)、[技术参考](../../../references/CodexDaily/Development_Reference_2026-12-11.md)。已有规则引用 [Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`VAL-02`、`VAL-03`，不新增正式 CORE。

## 1. 来源与窗口

| 来源会话 | 当日消息 | 内容 |
| --- | --- | --- |
| [01a24eaf-d8d3-7aa0-a7c1-be077ab5a32f](../../../../../VA_Worlk_memory/sessions/01a24eaf-d8d3-7aa0-a7c1-be077ab5a32f.md) | 130–135；129 为环境注入 | 低配 Tonemapping 移除 |
| [01a254f8-bda2-7ce1-bd11-59d598bfd24d](../../../../../VA_Worlk_memory/sessions/01a254f8-bda2-7ce1-bd11-59d598bfd24d.md) | 41–44 | 灰度控制组件交付 |
| [01a26336-3bd6-7150-bd35-86f41aa568eb](../../../../../VA_Worlk_memory/sessions/01a26336-3bd6-7150-bd35-86f41aa568eb.md) | 2–7；1 为环境注入 | Build 1730 与 BattleEffects 精确组合查询 |
| [01a263bb-be35-7290-8c46-72f8406f9cc2](../../../../../VA_Worlk_memory/sessions/01a263bb-be35-7290-8c46-72f8406f9cc2.md) | 2–5；1 为环境注入 | Build 1731 模型不显示 |
| [01a26480-55e3-7bb3-8a8b-2ab4da3b7f09](../../../../../VA_Worlk_memory/sessions/01a26480-55e3-7bb3-8a8b-2ab4da3b7f09.md) | 2–6；1 为环境注入 | NBShader 参数语义与未回答项 |

全部按北京时间 2026-12-11 筛选；灰度组件 41–44 对应 UTC 12 月 10 日 16:00 之后，属于本日。

## 2. 低配 Tonemapping：完成范围限定为 Chara_V2 的 11 个 Shader

- **项目事实/现象**：用户提出“所有 Shader 的低配不要再做 Tonemapping”；会话实际交付范围为 `Assets/Shader/Character/Chara_V2` 下 11 个角色 Shader。
- **根因/需求性质**：这是主动取消低配颜色拟合的视觉需求，并非会话已证明的编译故障。
- **项目约束或修正**：移除低配 Tonemapping 调用、相关 include 和旧注释，更新 LOD 注释；保留低配其他裁剪、Fresnel、灰度、变红、溶解与高配输出。
- **验证证据**：会话报告 228 个 D3D11 编译用例通过；56 个颜色变体对比确认高配未变，低配差异仅移除拟合；Unity 编译桥检查 11 个 Shader，0 错误、31 条警告。没有原始测试产物随本轮重新验证。
- **未验证项/回退**：场景视觉未复验；关闭 HDR 后亮度大于 1 的值写入 LDR 目标会受格式限制。没有其他 Shader 家族的完成证据，不能表述为全工程移除。回退需恢复该组调用及 include，具体提交号未提供。

## 3. CharacterGrayscaleController：按材质槽保留 MPB

- **项目事实/现象**：新增 `Assets/GameScripts/AOT/GameArt/CharacterRender/CharacterGrayscaleController.cs`，供挂到角色 Prefab 根节点；已有剧情灰度 MPB 处理，需要避免覆盖其他参数。
- **根因**：共享 MPB 容纳多种效果，整块替换或未区分材质槽会影响已有控制。会话说明核对了所有权，但没有并发写入的运行时结果。
- **项目约束或修正**：组件聚合子 Renderer，可包含 inactive 节点，遍历每个材质槽，只覆盖两个灰度 Float；Inspector 提供“灰度进度”“灰度压暗强度”。接口为 `SetValues(grayscale, darkenStrength)`、两个单项 setter 及 `RefreshRenderers()`；提供刷新 Renderer 菜单，停用时恢复原值。
- **验证证据**：会话仅报告静态材质槽、MPB、GUID 和空白检查通过。批处理因工程已在另一个 Unity 实例打开而不能确认编译。
- **未验证项/回退**：未挂到具体 Prefab；剧情同时控制、不同材质槽、停用恢复和动态增删 Renderer 尚未实测。不要关闭用户 Editor 来规避占用；可在目标 Editor 导入后验证。版本回退/移除组件前仍需确认恢复行为。

## 4. Build 1730：精确组合、超集与最终保留不能混同

查询目标为 `EVALUATE_SH_VERTEX FOG_LINEAR _CRYSTAL_ON`。

| 查询位置 | 会话报告的结果 | 含义 |
| --- | --- | --- |
| Build 1730 剔除日志 | 没有仅这三个 Keyword 的完整相等记录；672 条记录包含三者并带额外 Keyword | 不能将“同时包含”算作精确命中 |
| 剔除示例 | `3DScene_StoneV2_Lite` / `ForwardLit`，额外带 `_REFLECTION_PROBE_BOX_PROJECTION`，原文第 44835 行标记 `ShaderForcedKeywordStrip` | 这是已剔除候选的例子 |
| `ShaderVariantBuild.txt` | 无同时包含查询三者的最终保留记录 | 不支持“已保留”结论 |
| Main 的 `BattleEffects.shadervariants` 与配套 JSON | 无精确组合；最接近条目为 `EVALUATE_SH_VERTEX FOG_LINEAR _ADDITIONAL_LIGHTS _CRYSTAL_ON` | 多出的 `_ADDITIONAL_LIGHTS` 使其成为另一组合 |

本次会话仅查询，没有补集合或修改裁剪。日志文件未在日报中重新读取。以上数字属于 Build 1730，不套用到下一节的 Build 1731。

## 5. Build 1731：石材 Shader 的主颜色变体被强制裁掉

- **项目事实/现象**：用户报告 `mat_A2C2_DaoAc`、`mat_A2C2_DaoAb` 关联模型不显示。会话报告手机与压缩包均为 Build 1731，手机运行 Vulkan、High；两材质共用 `Valkyria/Scene/3DScene_StoneV2_Lite`，DaoAb 继承 DaoAa 属性。`pre_A2C2_DaoAb` 实际绑定的是 `mat_A2C2_DaoAc`，不能按同名推断绑定。
- **根因**：会话报告 `ForwardLit` 为 `2688 → 0`，2688 条均因 `ShaderForcedKeywordStrip` 剔除且带 `_REFLECTION_PROBE_BOX_PROJECTION`；该 Keyword 位于这个 Shader 的强制裁剪规则。`DepthOnly` 还保留 2 个变体，不能提供表面颜色绘制。
- **项目约束或修正建议**：核对 `Assets/TEngine/Editor/ShaderStripping/ShaderStrippingProfile.asset` 中该 Shader 的强制规则，保留实际需要的 Box Projection 组合，再重新构建 Shader 资源包。单纯增加 SVC 条目不能绕过这个强制裁剪。
- **验证证据**：原会话给出了同 Build 身份、保留数量与剔除原因的分析报告；本轮直接可见的仅为这些文字及示例，不是重新执行 ADB 或读取构建产物。
- **未验证项/回退**：当日仅排查、未修改工程；规则修正、重建结果、手机恢复显示均未完成。具体修复范围与回退版本缺失，留待后续实现确认。

## 6. NBShader 开关解释与缺失答案

- **项目事实/现象**：用户询问 `_DissolveAffectMask_Toggle: 0`。会话将其解释为“溶解不受主遮罩影响”开关，0 表示关闭。
- **根因/条件**：仅当主遮罩与溶解均启用时生效；关闭会让主遮罩裁切溶解后的结果，开启会用主遮罩在溶解区域混合显示溶解前表面。
- **项目约束或修正**：这是语义说明，没有改材质或 Shader。会话定位到 `Packages/com.xuanxuan.nb.fx/NBShaders2/Shader/HLSL/NBShaderForwardPass.hlsl` 的分支。
- **验证证据**：仅有会话报告的代码分析，没有画面对照。
- **未验证项/回退**：同会话还询问 `_NBShaderParameterTierMask`、`_NBShaderParameterTierMask1`、`_NBShaderParameterTierMask2`，但当天无完成解释；不能只凭命名补全分量含义。

## 7. 候选与下一步

变体精确匹配、最终构建保留与视觉分层验证已由 `VAL-03`、`VAL-02` 表达，不重复定义规则。MPB 与剧情控制并发恢复、强制裁剪修改后的设备闭环仍为项目候选；当前证据不足以升级 CORE。优先处理 Build 1731 的主颜色 Pass 缺失，再验证灰度控制组件与低配亮部变化。
<!-- END automation:ta date:2026-12-11 -->
