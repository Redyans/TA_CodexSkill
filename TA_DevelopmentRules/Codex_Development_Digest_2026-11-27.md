<!-- BEGIN automation:ta date:2026-11-27 layer:INDEX -->
# TA 开发经验日报｜2026-11-27

- **日期范围**：北京时间 2026-11-27 00:00（含）至 2026-11-28 00:00（不含）。
- **来源筛选**：扫描指定 `sessions` 目录 218 份 Markdown、5,281 条带时间戳消息；7 份文件含窗口消息，共 113 条。排除本自动化会话 11 条和 5 条仓库 `AGENTS.md` 指令注入后，6 个技术会话共 97 条窗口消息用于整理。逐条时间戳转换后筛选，解析错误 0；跨日会话只使用窗口内消息。
- **标题与事实边界**：来源文件没有可靠会话标题，按 ID 标识。项目路径、代码/资源状态、静态分析和编译结果均是会话报告；本日报只读取指定 sessions 与输出规则/参考文档，没有读取项目源码、材质、Prefab 或构建产物，也没有运行 Unity。
- **覆盖主题**：ProjectACGMain2 SVC 单行合并方向与固定行列对齐；BaseLit 变体/透明功能裁剪、材质使用清单及 PBR 调用链比较；ProjectACGMain 角色大招 BlendShape 曲线根路径修复和通用工具；ProjectACGMain2 100201 入场武器近零基础缩放与生成器修正；URP CopyDepth 与已销毁 Mesh 的未闭环报错分析。

## 产出

| 层级 | 文档 |
| --- | --- |
| ShaderDevelopment REFERENCE | [Shader 变体裁剪与 PBR 调用链核对](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-27.md) |
| ShaderDevelopment PROFILE | [ProjectACGMain2 BaseLit 变体与 PBR 核对](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-27.md) |
| ToolDevelopment REFERENCE | [TA 工具单项操作与动画曲线重映射](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-27.md) |
| ToolDevelopment PROFILE | [ProjectACGMain2 SVC 窗口修正](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-27.md) |
| ToolDevelopment PROFILE | [ProjectACGMain BlendShape 绑定修复工具](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-27.md) |
| AnimationDevelopment REFERENCE | [BlendShape 曲线 Animator 根路径核对](AnimationDevelopment/references/CodexDaily/Development_Reference_2026-11-27.md) |
| AnimationDevelopment PROFILE | [ProjectACGMain 100101 大招绑定路径记录](AnimationDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-27.md) |
| TimelineDevelopment REFERENCE | [Timeline Prefab 挂点缩放诊断](TimelineDevelopment/references/CodexDaily/Development_Reference_2026-11-27.md) |
| TimelineDevelopment PROFILE | [ProjectACGMain2 100201 入场武器缩放修正](TimelineDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-27.md) |

未修改 CORE、模块入口或其他日期文档。没有新增开发模块；Profile 的日期文档使用既有 CodexDaily 目录。

## 来源会话

- [01a21bbe-d5d6-7382-9cf7-9d2f35c77b29](../VA_Worlk_memory/sessions/01a21bbe-d5d6-7382-9cf7-9d2f35c77b29.md)：URP CopyDepth 与 Mesh 已销毁异常截图分析；根因未确认。
- [01a2177e-61d8-7523-bcfb-dcd9d9499d50](../VA_Worlk_memory/sessions/01a2177e-61d8-7523-bcfb-dcd9d9499d50.md)：跨日 SVC 对照窗口单行箭头行为和控件对齐修正；仅用 11 月 27 日消息。
- [01a21bd8-09b6-7b50-bde3-ae7ade6d5f06](../VA_Worlk_memory/sessions/01a21bd8-09b6-7b50-bde3-ae7ade6d5f06.md)：ProjectACGMain 100101 BlendShape 路径检查、Clip 修正和 TA_Tools 工具实现。
- [01a21c2b-42be-7511-8a6c-df52cca5b1f9](../VA_Worlk_memory/sessions/01a21c2b-42be-7511-8a6c-df52cca5b1f9.md)：ProjectACGMain2 100201 入场生成武器缩放诊断与修复。
- [01a21cf6-1d53-7e43-abcd-1346048ab44f](../VA_Worlk_memory/sessions/01a21cf6-1d53-7e43-abcd-1346048ab44f.md)：ProjectACGMain2 BaseLit 变体与 Alpha 功能裁剪、材质关键字核对。
- [01a21d4c-29cd-77d0-970a-abff59f31e09](../VA_Worlk_memory/sessions/01a21d4c-29cd-77d0-970a-abff59f31e09.md)：Main2 `BaseLitGlass` / `BattleSceneBaseLit` PBR 调用链对比。

## 未验证项

- `BaseLit` 改动未在 Unity 中重新导入编译或对代表材质验画面；目标 Player/Bundle 的变体包含与实际运行配置兼容性未验证。5 个仍带预乘状态的材质需要确认可接受的外观变化。
- SVC 窗口的方向按钮、对齐布局和真实 SVC 写入/回读/Undo 未在 Unity 界面验收。
- `bigskill01` BlendShape 路径静态检查通过，但目标高模激活状态、Animator/Timeline 实际播放和 128 条权重曲线均未在 Unity 实播确认。
- 100201 入场生成器与回归测试代码编译报告通过；回归测试是否实际运行、Unity 生成/覆盖/重生成行为及武器播放画面仍未验证。
- CopyDepth 的无效目标只是异常堆栈推断；`Mesh has been destroyed` 缺完整堆栈，两者是否相关以及实际根因未解决。

<!-- END automation:ta date:2026-11-27 layer:INDEX -->
