<!-- BEGIN automation:ta date:2026-11-26 layer:INDEX -->
# TA 开发经验日报｜2026-11-26

- **日期范围**：北京时间 2026-11-26 00:00（含）至 2026-11-27 00:00（不含）。
- **来源筛选**：扫描指定 `sessions` 目录 211 份 Markdown；6 份含窗口消息，共 80 条带时间戳消息。排除本自动化会话 13 条后，5 个非自动化会话共 67 条；其中 2 条是仓库规则注入，不作为开发事实，65 条用于主题分析。时间戳解析错误为 0；只使用窗口内消息。
- **标题与事实边界**：会话元数据没有可靠标题，来源按 ID 标识。项目实现、编译和静态核对结果均为会话报告，本轮没有读取项目源码、Prefab、Shader 或构建产物，也没有运行 Unity。
- **覆盖主题**：ProjectACGMain2 的 `Chara_V2` Unity 主光/点光阴影裁剪与厚度染色遮罩；全量剥除名单、SVC 白名单和实际构建包含关系；Memory Profiler 中 `<No Name>` Shader 归因；SVC 快速整理窗口的三集合对照与单 Shader 操作；ProjectACGMain 的 100201 入场 FX 嵌套 Prefab GUID 缺失诊断。

## 产出

| 层级 | 文档 |
| --- | --- |
| ShaderDevelopment REFERENCE | [阴影能力裁剪与变体核对](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-26.md) |
| ShaderDevelopment PROFILE | [ProjectACGMain2 阴影、剥除名单与 Shader 资源记录](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-26.md) |
| ToolDevelopment REFERENCE | [SVC 对照窗口与单 Shader 操作](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-26.md) |
| ToolDevelopment PROFILE | [ProjectACGMain2 SVC 快速整理工具](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-26.md) |
| TimelineDevelopment REFERENCE | [嵌套 Prefab 缺失引用排查](TimelineDevelopment/references/CodexDaily/Development_Reference_2026-11-26.md) |
| TimelineDevelopment PROFILE | [ProjectACGMain 100201 入场 FX 引用状态](TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-26.md) |

没有修改正式 CORE、模块入口或其他日期文档。模块 reference 记录可迁移的排查与交互方法；项目路径、资产状态和会话验证边界留在 Profile。

## 来源会话

- [01a2136e-279b-7170-937c-a903577d1199](../VA_Worlk_memory/sessions/01a2136e-279b-7170-937c-a903577d1199.md)：跨午夜窗口内的水晶厚度染色遮罩实现和验证边界。
- [01a21609-9564-7f40-9b04-b347fcd08bd9](../VA_Worlk_memory/sessions/01a21609-9564-7f40-9b04-b347fcd08bd9.md)：ProjectACGMain 的 100201 入场 FX 嵌套 Prefab 缺失引用分析。
- [01a216f0-1cdc-76b3-bfe5-d48d95a2949a](../VA_Worlk_memory/sessions/01a216f0-1cdc-76b3-bfe5-d48d95a2949a.md)：ProjectACGMain2 的 `Chara_V2` Unity 阴影实现/变体移除及保留范围。
- [01a2177e-61d8-7523-bcfb-dcd9d9499d50](../VA_Worlk_memory/sessions/01a2177e-61d8-7523-bcfb-dcd9d9499d50.md)：SVC 收集情况、全量剥除配置、Memory Profiler `<No Name>` 分析及快速整理工具交互。
- [01a217a3-23e9-76d2-b028-a9dc16313cd5](../VA_Worlk_memory/sessions/01a217a3-23e9-76d2-b028-a9dc16313cd5.md)：ProjectACGMain2 的 34 个 Shader 全量剥除名单配置和结果。

## 未验证项

- `Chara_V2` 的 Shader 会话只报告静态扫描和 `git diff --check`；Unity 导入编译、方向光/点光画面及自定义阴影回归未完成。厚度染色修改没有新的 Unity 编译日志或场景效果证据。
- 全量剥除名单和 SVC 优先/匹配关系来自会话内静态检查；没有目标平台 Player 构建、Shader 变体报告或 `unityshaders` Bundle 证据，不能据此断言具体包体结果。
- Memory Profiler 的 `<No Name>` 最可能对应 `M_ASE_Road.shader`，但截图未显示资源路径；运行时 28.1 MB 与磁盘 Shader 文件大小无关，直接身份仍未由截图确认。它与另一段截图中未能解析的 `<No Name>` 不应自动视作同一项。
- SVC 快速整理工具报告编辑器程序集编译通过，但没有在 Unity 窗口实测布局、执行删除/合并或回读真实 SVC。100201 子 Prefab 及原 `.meta` 尚未恢复，也没有 Unity 重载或 Timeline 播放验收。

<!-- END automation:ta date:2026-11-26 layer:INDEX -->
