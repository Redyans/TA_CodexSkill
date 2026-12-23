<!-- BEGIN automation:ta date:2026-12-09 layer:PROFILE -->
# ProjectACGMain 移动端特效、SVC 与 Shader 诊断｜2026-12-09

> 类型：PROFILE。目标工程根 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。下列事实均为当日会话报告；本轮只读取指定会话文字，没有复查源码、图片、包体或设备。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-09.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)、[SVC 与资源交付参考](../../../../ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-09.md)。

## 1. 来源

| 会话 ID | 当日消息 |
| --- | --- |
| [01a25083-e6ae-7150-a944-ed64949f9838](../../../../../VA_Worlk_memory/sessions/01a25083-e6ae-7150-a944-ed64949f9838.md) | 59–81；GPU 日志组合与材质/SVC 审计 |
| [01a2598d-854e-74e1-9aaf-d20c752db756](../../../../../VA_Worlk_memory/sessions/01a2598d-854e-74e1-9aaf-d20c752db756.md) | 2–4；剥离白名单配置核对 |
| [01a259bf-dea8-7530-929c-e2826b36e1e6](../../../../../VA_Worlk_memory/sessions/01a259bf-dea8-7530-929c-e2826b36e1e6.md) | 2–21；Android 怪物特效 Shader 归因修正 |
| [01a25ad5-5d4f-7313-8ce1-4ca4eb0b3281](../../../../../VA_Worlk_memory/sessions/01a25ad5-5d4f-7313-8ce1-4ca4eb0b3281.md) | 2–5；场景 TMP Shader Gamma 路径 |
| [01a25afd-6175-79b3-8ab8-b3a3bdf2ec36](../../../../../VA_Worlk_memory/sessions/01a25afd-6175-79b3-8ab8-b3a3bdf2ec36.md) | 2–6；NBShader 属性告警 |
| [01a25b12-641c-7683-974e-83e2edbe27ad](../../../../../VA_Worlk_memory/sessions/01a25b12-641c-7683-974e-83e2edbe27ad.md) | 2–13；Build1726-1 特效包内贴图绑定 |
| [01a25b5c-54e7-79b2-a158-a830e98adc32](../../../../../VA_Worlk_memory/sessions/01a25b5c-54e7-79b2-a158-a830e98adc32.md) | 2–5；贴图模拟收集清单 |

## 2. GPU 日志与材质全量 SVC 审计口径

- **项目事实/现象**：一轮 GPU 日志对照按 `Shader + PassType + Keywords` 归一后得到 401 个唯一 SVC 键；报告 80 个仅 `BattleEffects` 缺、46 个两集合都缺。会话报告把 126 条加入 `BattleEffects`，唯一变体数由 414 增到 540；日志观测组合在该集合中不再缺。随后另有 117 个日志组合加入 SVC；初步 120 中的 3 个已由 `SRPDefaultUnlit` 对应 PassType 收录。该轮日志中 `VFX_Tc/ES_AdvancedParticle` 的 54 个观测组合在 SVC 中缺 0。
- **项目事实/现象**：另一轮全工程材质审计得到 `ES_AdvancedParticle`：2,056 个材质、551 组组合、SVC 覆盖 321、缺 230（涉及 350 个材质）；`Effects/NBShader`：2,822 个材质、410 组组合、覆盖 7、缺 403（涉及 2,797 个材质）。
- **边界**：以上输入集和时间点不同。GPU 日志覆盖、全工程材质序列化状态、某特效真实 Pass 组合不能混算；两类结果并不互相否定。后续该特效核查又确认其材质实际使用 `Effects/NBShader`，并未证明当时全工程所有 NBShader 组合都已加入。
- **验证证据**：会话报告逐 Pass 对照并检查新增键；仅有文本报告和清单更新声明，本轮未打开 JSON/SVC、未重新构建或检查设备包。
- **未验证项/回退**：Unity 重导入、Player/AssetBundle 最终保留与设备预热未验证。回退按操作前的 `BattleEffects.shadervariants`、SVC 和配套 JSON 快照处理，不据两个统计口径推断可安全删除条目。

同日白名单截图的静态核对报告称，三个 Shader 名称与 Shader 声明相同且对应 SVC 有条目；SVC 唯一白名单已启用。**这不证明全部运行时变体覆盖**，截图没有提供可在本文复核的 Shader 名称或实际构建结果。

## 3. `ePre_monster_2011001_skill01_fire` Android 表现差异

- **项目事实/现象**：最初根据 GPU 日志把目标特效关联到 `VFX_Tc/ES_AdvancedParticle`，用户指出材质 Inspector 显示 NBShader 后，会话回查确认 7 个子 Renderer 的材质都使用 `Effects/NBShader`；前面基于错误 Shader 名的结论被明确撤回。
- **当前证据与根因边界**：日志报告战斗预热完成 74 Shader/414 变体，目标特效资源可加载、7/7 Renderer 和粒子系统启用，但对象池/预加载未命中而运行时实例化。有效主 Pass 组合被报告为 `_FX_LIGHT_MODE_UNLIT`，部分另含 `_DISSOLVE`；这些组合当时在 `BattleEffects` 和剥离白名单中。设备图形 API 与 Shader 编译错误未从该日志确认，因此变体缺失不是已证实根因。
- **项目约束或修正**：先按真实 Prefab 的材质引用纠正 Shader，再分 Renderer 查差异。`wenli`、`path` 曾被列作待隔离子效果，不是确认根因。
- **验证证据**：日志和 Prefab/材质关系的核对属于会话报告；用户后续会话中的 Build1726-1 资产调查给出了另一条更直接的纹理绑定证据，详见下节。
- **未验证项/回退**：未采集目标运行的图形 API、Shader 编译日志或逐 Renderer A/B；不能仅凭对象池未命中断言冷编译导致持续异常。

## 4. `Eff_Glow_GL_05` 在 Build1726-1 的材质绑定

- **项目事实/现象**：Prefab 的 `glow_an` 子粒子使用 `mat_fx_wss_glow_14`，源材质 `_BaseMap` 指向 `Eff_Glow_GL_05.png`。会话报告从设备缓存的 Android Build1726-1 材质包解析出同一材质的 `_BaseMap` PPtr 为 `0/0`；设备抓帧显示 `_BaseMap = UnityWhite`。纹理对象本身在手机包资源中，报告尺寸 128×128、ASTC 6×6 且可解码。
- **根因**：报告据此确认“该 Build1726-1 材质包的纹理引用为空”，可解释透明遮罩消失、粒子矩形整块显示紫色。根因上游仍只定位到 Android 资源包生成或导入状态，构建为何清空 PPtr 未查明。
- **项目约束或修正**：保留源材质 GUID 和 `_BaseMap` 引用；建议强制重导入该材质/贴图、重建并更新 Android 资源及 Manifest，再用设备 Frame Debugger 确认纹理绑定。
- **验证证据**：会话报告包含设备抓帧、Build1726-1 缓存包材质 PPtr 和纹理解码结果；本轮没有访问原包或重现分析。
- **未验证项/回退**：修复未执行，重建后手机表现未验。另一个查询看到的 Windows `StandaloneWindows64` 模拟清单将该贴图列入 `battle` 标签和 `defaultpackage_assets_assetraw_effects_textures_gl_glow.bundle`；它只说明模拟收集归属。默认按下载资源处理，只有 Android `-EmbedAllResourcesInApk` 才可能把 Bundle 嵌入 APK。该模拟清单与 Build1726-1 不是同一构建证据，不能据此解释设备上的空 PPtr。

## 5. 场景 World Space TMP 与 NBShader 告警

- **项目事实/现象**：`GammaTMPMobileScene.shader` 被调整为参考 `GammaUIDefaultScene.shader`：关闭 Linear→sRGB 编码并将 Pass 名称设为 `SceneUI`。会话依据是该 World Space Canvas 由普通场景相机渲染到 Linear 目标、未经过 Gamma UI 合成；`git diff --check` 报告通过。
- **验证边界**：没有 Unity Shader 导入或场景画面验证；字色、描边和底纹仍需目标场景检查。
- **项目事实/现象**：Android 日志中 `CapyTools.RemoteEditor.Server` 调用 `Material.GetInt("_W9ParticleCustomDataFlag3")`，而目标 `Effects/NBShader` 没有对应 Float/Range 属性。Prefab 材质序列化了该名称。
- **原因判断**：调用栈指向 Remo 远程检查材质路径，较可能是工具读不存在的 Shader 属性，不等于 Shader 编译失败或游戏画面一定异常。
- **未验证项/回退**：未断开 Remo 复测，也未在设备重现。若保留该远程检查，应在读取前核对 `HasProperty` 或核对插件版本；不要仅凭告警批量删除材质序列化属性。

## 6. 候选与现有规则

- 候选：移动端异常必须把有效 Pass 变体、资源包内 PPtr、纹理本体和预热状态分层验证；当前属于诊断经验，不升级 CORE。参考 [移动端 Shader 诊断步骤](../../../references/CodexDaily/Development_Reference_2026-12-09.md) 与 [资源变体审计参考](../../../../ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-09.md)。
- SVC 覆盖沿用现有 Shader/Tool 模块规则，不在本文复制规则正文。
<!-- END automation:ta date:2026-12-09 -->
