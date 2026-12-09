<!-- BEGIN automation:ta date:2026-12-07 layer:PROFILE -->
# ProjectACGMain Shader LOD 与画质预览工具｜2026-12-07

> 类型：PROFILE。目标工程 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。来源：[01a24e82-3b0f-7081-b924-459dc7ec49d9](../../../../../VA_Worlk_memory/sessions/01a24e82-3b0f-7081-b924-459dc7ec49d9.md)，消息 2–24，11:18–12:18（北京时间）。消息 1 为环境规则注入，不作为经验来源。导航：[总览](../../../../Codex_Development_Digest_2026-12-07.md)、[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-07.md)、[同会话 Cloth 处理](../../../../ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-07.md)。

## 1. 项目事实/现象

用户需要在 `TA_Tools` 下独立预览多个 Shader 的现有 LOD，同时切换工程配置的高低画质。最终交互要求是“启用开关 + 档位即时切换”，不再点第二次应用按钮；关闭功能恢复原状态，无对应 LOD 的 Shader 保持默认。

会话初查没有找到专用 LOD 对比工具，但随后定位到工程已有质量管线切换窗口及场景类型/质量映射。已有 `GammaUIShaderLodController` 是固定初始化逻辑，调试器仅显示 `Shader.globalMaximumLOD`，ASE 的 ShaderLOD 设置也不是多目标场景预览器，不能混为同一功能。

## 2. 根因

- 工程的 Lobby/Battle 与 Low/Mid/High/Ultra 映射来自资源配置，和 Unity Quality Level 基线分层；只改一个全局 LOD 数字无法完成工程画质预览。
- 切 Unity Quality Level 会触发 NBShader2 Editor watcher 的同步确认弹窗。用户要求隐藏的提示来自该监听链，而不是普通窗口提示。
- “所有 Shader 统一设为同一个固定 LOD 值”不一定对应各 Shader 的相同层序；缺层时需要保留原状态。

以上定位来自会话中的源码核查报告，本日报未读实现。

## 3. 项目约束或修正

| 项目 | 当日最终实现报告 |
| --- | --- |
| 源码目录 | `Assets/Editor/TA_Tools/Render/ShaderLodQualityPreview/` |
| 窗口文件 | `ShaderLodQualityPreviewWindow.cs` |
| 最终菜单 | `TA_Tools → Render → Shader LOD & Quality Preview`；早期 `TEngine` 前缀已按要求移除 |
| 数据源 | `Assets/Resources/QualitySettings.asset` 的 Lobby/Battle × Low/Mid/High/Ultra，共 8 组映射 |
| Shader 输入 | 多选 Shader/材质/场景对象、ObjectField 文件夹递归扫描、手动 Shader 字段与空槽位 |
| 档位发现 | 从文本 `.shader` 自动读取 `LOD n`，各 Shader 按高到低顺序对应档位；缺对应层时恢复/保持原值 |
| 即时预览 | Shader 与工程画质两个独立开关；启用后改档位立即应用，不再额外点击启用/应用按钮 |
| 恢复 | 关闭相应开关或窗口恢复启用前状态；会话报告不主动写画质映射或 EditorPrefs |
| watcher 适配 | 工具切换/恢复前同步 NBShader2 watcher 当前档位记录，抑制该次同步弹窗；不执行其材质 Tier 批量改写 |
| 列表 UI | Shader 列表默认折叠，标题显示 Shader 数量 |

全局 Shader LOD 上限的调整在早期实现中为显式勾选项；后续回复没有提供全部 UI 字段最终源码，不推断其最终字段名或默认值。自动扫描不支持 Shader Graph 与内置 Shader。

## 4. 验证证据

- **直接文字证据**：用户持续确认菜单位置、多目标、即时切换、文件夹输入及默认折叠等交互要求。
- **会话静态报告**：示例 LOD 可读出 `200/100`、`300/100`；质量映射 8 组；新增 GUID 无重复；watcher 触发字段与抑制逻辑对应。
- **未取得编译成功**：早期 Editor `.csproj` 未包含新增脚本，命令行构建因缺 `project.assets.json` 停在还原阶段。后续只有静态检查，没有补充 Unity 成功证据。
- **本日报直接核验**：只核对指定 Markdown 消息与时间，未打开 Unity 或工具窗口。

## 5. 未验证项/回退与候选

待验：Unity 导入、菜单打开、多个 Shader 真正选中目标 SubShader、HDR/质量配置联动、watcher 弹窗抑制、不改写材质、独立关闭恢复、窗口关闭、Domain Reload 和 Play Mode 切换。编译缺依赖与没有实测是验证缺口，不能理解为“工具运行失败已确认”。

回退入口为各预览开关和窗口关闭；若恢复异常，按启用前快照核对局部/全局 LOD、URP 与 Quality Level。会话没有给出持久化快照格式或已验证异常恢复过程，不补写命令。

候选留在本 Profile：即时预览与自动恢复属于 `TOOL-UI-02` 的项目实现；NBShader2 watcher 抑制依赖当前工程字段，只能作为项目适配案例。相关稳定要求见 [工具模块](../../../README_Tech_TAToolDevelopmentRules.md)，本轮不修改 CORE。
<!-- END automation:ta date:2026-12-07 layer:PROFILE -->
