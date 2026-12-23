<!-- BEGIN automation:ta date:2026-12-10 layer:PROFILE -->
# ProjectACGMain 角色渲染、移动端特效与 Shader 工具记录｜2026-12-10

> 类型：PROFILE。对象为 ProjectACGMain Unity 客户端及其 UI 外包 MiniUnity 副本。以下按当天指定 sessions 整理；本轮未读取工程源码、原图、Bundle 或设备日志。

导航：[总览](../../../../Codex_Development_Digest_2026-12-10.md)、[Shader 诊断参考](../../../references/CodexDaily/Development_Reference_2026-12-10.md)、[Unity 工具参考](../../../../ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-10.md)。

## 1. 来源

| 会话 ID | 当日消息 |
| --- | --- |
| [01a254f8-bda2-7ce1-bd11-59d598bfd24d](../../../../../VA_Worlk_memory/sessions/01a254f8-bda2-7ce1-bd11-59d598bfd24d.md) | 16–44；角色去色/压暗及根节点控制组件 |
| [01a25b12-641c-7683-974e-83e2edbe27ad](../../../../../VA_Worlk_memory/sessions/01a25b12-641c-7683-974e-83e2edbe27ad.md) | 14–29；Android 特效贴图引用与变体讨论 |
| [01a25e0e-84c5-7232-a7ac-a5ef6a51afe8](../../../../../VA_Worlk_memory/sessions/01a25e0e-84c5-7232-a7ac-a5ef6a51afe8.md) | 2、6、8；MiniUnity 组件回迁兼容 |
| [01a25e2a-c3b4-7753-86ac-f3ead74cf722](../../../../../VA_Worlk_memory/sessions/01a25e2a-c3b4-7753-86ac-f3ead74cf722.md) | 2–8；共享角色阴影 Atlas 评估 |
| [01a25ed0-687c-7a50-a77d-f22a1efe46a9](../../../../../VA_Worlk_memory/sessions/01a25ed0-687c-7a50-a77d-f22a1efe46a9.md) | 2–8；NBShader 偏移速度与采样建议 |
| [01a25fd8-4dd8-7d13-be03-84f52d3ee460](../../../../../VA_Worlk_memory/sessions/01a25fd8-4dd8-7d13-be03-84f52d3ee460.md) | 2–22；怪物不可见和 Build1729 变体报告 |
| [01a25fda-73e5-79b0-b957-ccb2b1ba4fa5](../../../../../VA_Worlk_memory/sessions/01a25fda-73e5-79b0-b957-ccb2b1ba4fa5.md) | 2–12；`MaterialPropertyAgent` 整数属性读取 |

## 2. Chara_V2 灰度与压暗

- **项目事实/现象**：角色灰度先作用于各材质最终 RGB；用户随后要求变灰过程中同时变暗，并以参考动画追求更暗、低饱和、保留明暗细节且略带冷色倾向的灰色。参考图实际像素本轮不可用，色调只来自会话文字描述。
- **项目修正**：公共 HLSL 曾把全灰输出乘以 `0.7`；之后增加独立压暗强度滑块，让灰度进度与暗化可分开调。会话报告压暗强度 `0` 为只去色、`0.3` 约为此前 30% 压暗、`1` 在灰度到满值时压至黑色。Alpha、裁剪与背景不随该材质参数改变。
- **覆盖与接入报告**：早期会话报告 15 个相关 Shader/17 个输出点；加入滑块后报告为 12 个角色 Shader 声明且输出点均传入该强度参数。现有角色材质 Timeline 可驱动 Shader Float。最终覆盖数在不同消息阶段有差异，以会话后段的 12 个为准，仍应在当前工程复核。
- **角色根节点控制器**：用户要求脚本挂到角色 Prefab 整体控制两个参数。会话报告新增组件，遍历子 Renderer 与所有材质槽，可选择包含 inactive Renderer，只覆盖两个灰度 Float 并保留其他 MPB 数据；提供运行时设置和刷新入口，停用时尝试恢复原值。
- **验证证据**：静态检查报告 12 个相关 Shader 声明和调用点均接入，`git diff --check` 通过。Unity 编译未确认：当前 Unity 编辑器锁定了另一个工程，批处理无法启动。
- **未验证项/回退**：没有在角色场景中目测参考色调、压暗程度、Timeline 曲线或 MPB 与既有剧情控制并发；组件的恢复所有权也未在 Unity 验证。回退需按公共函数、各 Shader 属性/输出点和 Prefab 组件分别撤销，不回退其他角色 Shader 改动。

## 3. Android 特效贴图与变体诊断

- **Build1726-1 材质绑定事实**：会话报告源 `mat_fx_wss_glow_14` 的 `_BaseMap` 指向 `Eff_Glow_GL_05.png`，Prefab 的 `glow_an` 使用该材质；从手机 Build1726-1 缓存的 Android 材质 Bundle 解析到同名材质 `_BaseMap` PPtr 为空，设备 Frame Debugger 显示 `UnityWhite`，纹理对象本身存在且可解码。上游为何生成空引用没有查明。
- **项目约束或修正建议**：需用同一构建生成的 Manifest 与材质 Bundle 更新设备，并在设备 Frame Debugger 复查 `_BaseMap`；必要时清理对应 YooAsset `DefaultPackage` 缓存。仅重新导入源贴图不构成修复证据。
- **另一构建的变体判断**：用户后续提供的 Build18-1 截图/日志与 Build1726-1 可能不是同一包。会话称 `ShaderVariantsCollect` 中已有部分 `_PARCUSTOMDATA_ON`，且 NBShader 常规 Pass 与 `Universal2D` 的 pragma 状态不同；实际是否缺最终 Android 变体须按真实 Pass 和完整关键词验证。没有找到截图提及的完整日志，ADB 当时离线。
- **顶点流告警边界**：粒子/Trail 的 `TEXCOORD0.xy` 顶点流告警可令贴图采样异常，但不会直接清空材质 PPtr。应按 Shader 输入核对 Vertex Streams；应用流配置会改写 Renderer 设置，需先保存/检查差异。
- **未验证项**：没有重新构建和重新安装 Android 包，也没有同版本 Bundle PPtr、实际 Frame Debugger 或设备日志复测。因此不能把变体缺失与绑定丢失说成同一个根因。

## 4. Build1729 怪物本体不可见、描边仍在

- **项目事实/现象**：会话报告战斗逻辑进入 `Play`，怪物攻击与流程日志存在，敌方血条和技能特效可见，但模型本体难以辨认。说明怪物生成/战斗流程运行中，问题更靠近模型绘制链。
- **候选原因**：构建 1729 的变体报告称 `Monster_V2` Forward 从 320 项裁至 80 项，保留项全部带 `_CRYSTAL_ON`；项目中 13 个共享该 Shader、但材质未启用 `_CRYSTAL_ON` 的怪物材质可能缺对应主 Pass，而 Outline 仍有基础/描边变体，可形成“描边在、本体不见”的表现。
- **边界与反证**：报告引用的 `TaskLevel_2-5` 怪物材质据称启用了 `_CRYSTAL_ON`，且对应 Forward 组合存在。因此该缺口只能解释部分材质类型，不能据此认定当前战斗怪物的根因。最初截图 Frame Debugger 选到的是 `Gun_V2` 而非怪物本体。
- **验证与未验证项**：以上为会话对设备日志、Build1729 报告和材质的检查记录，本轮未重新读取材料。尚缺同一帧目标怪物的 Forward/Outline Draw、运行时关键词、Renderer 状态与相机遮罩。按 Shader 规则 [CMP-01](../../../README_Tech_URPShaderDevelopmentRules.md) 和 [VAL-03](../../../README_Tech_URPShaderDevelopmentRules.md) 分开核对，不把 SVC 命中当作设备绘制证明。

## 5. Remo 材质告警与 `MaterialPropertyAgent`

- **现象与原因判断**：远程检查材质时 `Material.GetInt` 读取 ShaderLab `Integer` 属性产生类型告警；会话初始怀疑 Remo 插件 DLL，随后找到项目 `MaterialPropertyAgent` 两个整数读取点。
- **修正报告**：两个 Int 读取调用改为 `GetInteger`；Inspector 的字符串重载与日志中的 `GetInt(String)` 对应。不要将 Shader 整数字段改成 Float，也不要删除材质序列化值。
- **验证边界**：仅报告 `git diff --check` 通过。Unity/设备未复测；Remo 自身 DLL 若仍有相同读取逻辑，不会被此改动修复。

## 6. 其他项目评估记录

- **NBShader UV 滚动**：材质偏移速度约 `-1.44` 时用户观察到马赛克，较慢时改善。会话解释为每帧 UV 位移增大导致时域采样不稳定，并建议先试 `-0.72`、`-0.36`、调整高频纹理或增加沿运动方向采样；后两者增加 Shader 采样成本。未修改或实测该材质。
- **角色阴影 Atlas 附件**：被评估的目录按会话描述只有 README、两个 C# 文件及 `.meta`，缺少接收 Shader 和 RendererData。报告方案为共享深度 Atlas，默认 `2048×2048`、16-bit、最多 8 slices，支持平行光/聚光、不支持点光；自动投影范围按相机可见角色的合并 Bounds。会话指出每帧仍需清理/重绘 slice，不能从 `Reusable` 名称推断缓存。
- **与现有路径比较**：Main 工程既有 PerObjectShadow 据会话报告可分别配环境投影与自阴影分辨率；Battle High 示例为 2048/512 且自阴影默认关闭。附件没有接收端完整链，不能判断替换效果、画面或性能胜负。接入前应在等价角色数量、镜头和设备上对比绘制次数、Atlas 显存、GPU 时间、移动稳定性和 Alpha Clip。
- **Profile 候选**：上述变体报告、包体绑定、场景配置、组件 GUID 和阴影配置均依赖工程/构建，留在此 Profile；没有新的证据足以升级为 CORE。
<!-- END automation:ta date:2026-12-10 -->
