<!-- BEGIN automation:ta date:2026-12-22 layer:INDEX -->
# TA 开发经验日报｜2026-12-22

统计范围：北京时间 2026-12-22 00:00（含）至 2026-12-23 00:00（不含）。指定 `sessions` 目录扫描 419 份 Markdown、10,471 条逐消息时间戳；解析错误 0。9 份会话文件共有 352 条窗口消息。排除 1 份本自动化会话和 1 份仅询问归档位置的会话后，7 份开发会话进入整理；事实只来自指定 `sessions`，未按文件修改时间或会话起始日期筛选。

## 当日主题与产出

| 主题 | 产出 | 重点 |
| --- | --- | --- |
| TA 热更与 Timeline | [Timeline 参考](TimelineDevelopment/references/CodexDaily/Development_Reference_2026-12-22.md)；[ProjectACGMain Profile](TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md) | GameArt 迁移按程序集、序列化 GUID、固定 Player 和逐批验收推进；局部证据存在，完整发布验收未完成。 |
| PerObjectShadow 与 URP 变体 | [Shader 参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-22.md)；[ProjectACGMain Shader Profile](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md) | Atlas 直采、Receiver ID、屏幕合成 RT、深度时序和热更画质配置的关系。 |
| RenderDoc / BreadFrames | [Tool 参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-22.md)；[RenderDoc Profile](ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-22.md) | 区分 Draw GPU 时间、回放等待和面板刷新；记录 MuMu/ADB 断线、静态分析和便携体积。 |
| Windows 原生工具 | [ImageI-Rust Profile](ToolDevelopment/Profiles/ImageI-Rust/CodexDaily/Development_Profile_2026-12-22.md)；[WindowsToolBox Profile](ToolDevelopment/Profiles/WindowsToolBox/CodexDaily/Development_Profile_2026-12-22.md) | 单 EXE 图像查看器的后台解码与大图优化需求；TabDock 原生窗口分组。 |
| Unity FBX Prefab 工具 | [ProjectACGMain Tool Profile](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md) | `MeshRenderer` 与 `SkinnedMeshRenderer` 类型转换触发原位更新保护。 |

## 产出文件

- `ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-22.md`
- `ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md`
- `TimelineDevelopment/references/CodexDaily/Development_Reference_2026-12-22.md`
- `TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md`
- `ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-22.md`
- `ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-22.md`
- `ToolDevelopment/Profiles/ImageI-Rust/CodexDaily/Development_Profile_2026-12-22.md`
- `ToolDevelopment/Profiles/WindowsToolBox/CodexDaily/Development_Profile_2026-12-22.md`
- `ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md`

## 未验证项

本次日报没有重新运行 Unity、RenderDoc、BreadFrames、Android/Windows Player、真机、MuMu、主工程 Prefab 生成或图像工具鼠标交互。会话中报告的编译、隔离工程、自动化测试、抓帧和性能数字均是“会话报告”，不是本日报复验。重点待验：GameArt 正式固定 Player/资源包热更；阴影直采的所有 Shader 变体与移动端成本；Low 管线重新打包后的变体数量；RenderDoc 回放优化在其他 RDC 的正确性；ImageI-Rust 的预加载、分块、差异分析；6002001 Prefab 在主工程中的实际渲染与挂点。

## 来源会话

- [01a279d2-978d-7062-9828-73766e90ec5f](../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
- [01a28734-7a71-7340-a19c-46d9584804de](../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)
- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a29c71-caec-7ba0-8ff3-cf69a6b9eb5e](../VA_Worlk_memory/sessions/01a29c71-caec-7ba0-8ff3-cf69a6b9eb5e.md)
- [01a29d0d-4484-7bd0-9ca0-976ec616d77d](../VA_Worlk_memory/sessions/01a29d0d-4484-7bd0-9ca0-976ec616d77d.md)
- [01a29d91-7285-7ce1-b463-8893ebeff399](../VA_Worlk_memory/sessions/01a29d91-7285-7ce1-b463-8893ebeff399.md)
- [01a29ded-599c-7620-b438-4d6a5cd15a25](../VA_Worlk_memory/sessions/01a29ded-599c-7620-b438-4d6a5cd15a25.md)
<!-- END automation:ta date:2026-12-22 layer:INDEX -->
