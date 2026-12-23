<!-- BEGIN automation:ta date:2026-12-21 layer:INDEX -->
# TA 开发经验日报｜2026-12-21

统计范围：北京时间 2026-12-21 00:00（含）至 2026-12-22 00:00（不含）。指定会话目录扫描 406 份 Markdown、9,954 条逐消息时间戳；无解析错误。7 份会话文件共有 201 条窗口消息。整理时合并重复答复与进度消息，忽略转录中的仓库环境粘贴、交接摘要和无关注入文本；未按文件修改时间或会话起始日筛选。

## 当日主题与产出

| 主题 | 产出 | 重点 |
| --- | --- | --- |
| GPU Shader 分析 | [通用参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-21.md)；[RenderDoc / BreadFrames Profile](ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-21.md) | 分开标注手机 RDC 回放计时、DrawCall 归属和 MOC/RGA 静态分析；BreadFrames 的 Unity Shader 源码离线分析仍在实现。 |
| ProjectACGMain Shader 与阴影 | [Profile](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-21.md) | 双档场景 Shader LOD 对齐、PerObjectShadow 精度及 Receiver ID 路径、怪物场景调色遮罩与重复 UberPost 对象分析。 |
| ProjectACGMain2 Bloom | [Profile](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-21.md) | 当前三类 Bloom 权重的启用条件与成本；VFX MRT HDR 贡献仅为设计方案，未在当天会话中落地。 |

## 未验证项

本次只按会话文字整理，没有重新读取项目源码、运行 Unity/Frame Debugger、设备或 BreadFrames。Profile 内把会话报告的编译、测试、回放和报告结果与未验证建议分开注明。Main 遮罩与地面穿插的视觉根因未定；Shadow 画面与真机成本未复验；Main2 的 VFX MRT 设计未实现；BreadFrames 新增的 Unity Shader 批量编译、变体配对、VS/FS/CS 拆分与报告端到端链路仍处于继续实现状态。

## 来源会话

- [01a1812c-3475-7912-aaad-2e3026f98eba](../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)
- [01a28357-8196-76a3-8048-8c4300cf54ef](../VA_Worlk_memory/sessions/01a28357-8196-76a3-8048-8c4300cf54ef.md)
- [01a28734-7a71-7340-a19c-46d9584804de](../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)
- [01a28746-4a47-7203-8165-8ce930c75810](../VA_Worlk_memory/sessions/01a28746-4a47-7203-8165-8ce930c75810.md)
- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a29798-a2ac-7302-803a-cc0d80be3099](../VA_Worlk_memory/sessions/01a29798-a2ac-7302-803a-cc0d80be3099.md)
- [01a297cf-1066-7081-8006-d07bbee77ea2](../VA_Worlk_memory/sessions/01a297cf-1066-7081-8006-d07bbee77ea2.md)
<!-- END automation:ta date:2026-12-21 -->
