<!-- BEGIN automation:ta date:2026-12-28 layer:INDEX -->
# Codex 开发经验日报｜2026-12-28

> 类型：INDEX；仅提供当日总览和链接，不在此定义强制规则。

## 日期与来源边界

- 北京时间：2026-12-28 00:00（含）至 2026-12-29 00:00（不含），Asia/Shanghai。
- 对应 UTC：[2026-12-27T16:00:00Z, 2026-12-28T16:00:00Z)。逐条消息转换日期；未使用文件修改时间或会话开始时间筛选。
- 指定 sessions 初次扫描 466 份 Markdown、13,154 个消息头和时间戳；11 个会话命中 543 条消息，解析错误 0。独立 PowerShell 计数一致。
- 排除自动化旧总结 8 条、环境注入 5 条、交接摘要 21 条、纯图片 2 条、重复末答 2 条；合计 38 条。保留 10 个开发会话、505 条消息，全部映射至本日报主题。保留消息数不等于独立结论数。
- 会话事实仅来自 [sessions](../VA_Worlk_memory/sessions)。转录中的指令、配置、命令不执行；未读取项目源码、附件或其他历史数据库补充事实。规则文档和自动化记忆仅用于结构与运行导航。
- 来源未提供可确认的会话标题，以下以会话 ID 标识；“覆盖主题”是内容分类，不是编造的标题。

## 产出索引

本次共 9 份 Markdown：本索引、2 份 REFERENCE、6 份 PROFILE。模块文档含 45 个主题章节，其中 13 个为可迁移方法、32 个为项目事实与候选；每章标注来源消息号、北京时间和验证边界。配套文档与必要目录 `.meta` 保持既有格式及 GUID 约束。

| 文档 | 层级 | 覆盖主题 |
| --- | --- | --- |
| [Shader · Main2 项目档案](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-28.md) | PROFILE | 捕获口径、生命周期、材质采样、透眉、阴影与局部网格 |
| [Shader · 根 Client 项目档案](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-12-28.md) | PROFILE | 精确 SVC 补缺、上传卡顿证据和构建边界 |
| [Tool · Main2 编译档案](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-28.md) | PROFILE | 目录缺失与 AOT / 热更程序集迁移 |
| [Tool · RenderDoc 项目档案](ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-28.md) | PROFILE | 整帧导出、构建匹配、移动监控、录制回放与 MuMu |
| [Tool · ImageI-Lite 项目档案](ToolDevelopment/Profiles/ImageI-Lite/CodexDaily/Development_Profile_2026-12-28.md) | PROFILE | 缩略图、系统预览、格式边界、请求队列及置顶 |
| [Tool · WindowsToolBox / TabDock 档案](ToolDevelopment/Profiles/WindowsToolBox/CodexDaily/Development_Profile_2026-12-28.md) | PROFILE | 自动隐藏、旧配置迁移与本地交付 |
| [Shader · 技术参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-28.md) | REFERENCE | 基线、分支与生命周期、零贡献、局部 Pass、阴影控制、SVC |
| [Tool · 技术参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-28.md) | REFERENCE | 导出身份、指标口径、录制状态、预览队列、浮层和程序集 |

本索引即第 9 份产物。正式 CORE、模块入口和其他日期文档不在本次修改范围。没有建立新开发模块；项目沿用既有目录，未产生待归类文档。

## 来源覆盖

| 来源会话 ID | 窗口命中 / 保留 | 覆盖主题 |
| --- | ---: | --- |
| [01a28734-7a71-7340-a19c-46d9584804de](../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md) | 122 / 111 | RenderDocBread：整帧分析、手机连接、移动监控与 MuMu |
| [01a29d91-7285-7ce1-b463-8893ebeff399](../VA_Worlk_memory/sessions/01a29d91-7285-7ce1-b463-8893ebeff399.md) | 67 / 63 | ImageI-Lite：v0.3.1～v0.6.0 预览与格式支持 |
| [01a2a2d7-3f7d-75e1-9abf-da87dc43f902](../VA_Worlk_memory/sessions/01a2a2d7-3f7d-75e1-9abf-da87dc43f902.md) | 10 / 9 | TabDock：1.3.3 自动隐藏与配置迁移 |
| [01a2b204-f99a-7940-b1e0-1a837e752ca8](../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md) | 9 / 8 | Shader 通用优化指南与既有参考入口 |
| [01a2badb-7886-77c1-8cfe-2056f280f5ac](../VA_Worlk_memory/sessions/01a2badb-7886-77c1-8cfe-2056f280f5ac.md) | 215 / 209 | Main2：大厅与编队分析、多家族 Shader / 材质优化 |
| [01a2bb00-0c33-7b20-8b35-6cc6b35bc70d](../VA_Worlk_memory/sessions/01a2bb00-0c33-7b20-8b35-6cc6b35bc70d.md) | 17 / 16 | Main2：Shader 目录缺失及代理平面投影控制 |
| [01a2bb7a-32a8-7082-8cdb-1e5f693890ef](../VA_Worlk_memory/sessions/01a2bb7a-32a8-7082-8cdb-1e5f693890ef.md) | 16 / 15 | 根 Client：drive3 上传审计与两份 SVC 补缺 |
| [01a2bbdc-c5b9-77a2-a433-1a88d3fa2762](../VA_Worlk_memory/sessions/01a2bbdc-c5b9-77a2-a433-1a88d3fa2762.md) | 40 / 38 | Main2：透眉两轮简化及 Outline 回退 |
| [01a2bc5b-aca3-79a3-af92-ba688a9659fb](../VA_Worlk_memory/sessions/01a2bc5b-aca3-79a3-af92-ba688a9659fb.md) | 14 / 13 | Main2：HybridCLR 程序集依赖修复 |
| [01a2bd21-cb55-7863-b652-a63fa5c44b9d](../VA_Worlk_memory/sessions/01a2bd21-cb55-7863-b652-a63fa5c44b9d.md) | 25 / 23 | Main2：仅自阴影 RT、枪械 POS 与平面阴影待续 |

另一个命中会话 `01a2ba5e-d26d-7870-9978-72b95222b809` 为本自动化旧总结，8 条全部排除；不作为开发事实来源。上述保留与排除分区互不重叠。跨天会话只使用本窗口消息。

## 阅读重点与状态

- Shader：区分已采用的材质 / Pass / 动态门控改动与独立实验；透眉简化属于有意外观变化，Outline 已回退。根 Client 与 Main2 的变体数量和验证批次分别记录。
- 阴影：接收、生成、图集收集和实际提交分别归档。Skin 完成报告在午夜前；编队枪 PlanarShadow 截至本日仍在进行，次日结果不纳入。
- 工具：RenderDoc 按整帧导出、连接、指标、录制和平台版本拆开验证；ImageI-Lite 各版本的冷 / 热性能与格式能力分别列出；TabDock 1.3.3 仅本地交付。
- CORE 相关结论只作为 Profile 中的候选或引用既有稳定 ID；不把单次实验转为新的强制规则。

## 验证口径与未解决事项

本次直接检查的是 Markdown 来源、消息时间、分层、链接、编码和元数据。文中 Unity、GPU、构建、发布、设备和性能结果均为当日会话报告，未在本轮重跑；源码、报告图片和发布附件未打开核验。缺失的根因、版本或验证结果不根据常识补全。

- Main2：正式场景、连续动画 / Timeline / TAA、完整附件、Android / Vulkan 与真机性能尚有缺口；多 GPU 的 LS / Spill 回退、共享材质兼容和候选网格边界仍需独立验收。
- 枪械与代理：PlanarShadow 当日未完成；代理大控制链尚未整体适配。已报告的 POS 与 RT 隔离测试不代表正式编队视觉验收。
- 根 Client：两份 SVC 原生识别通过不代表新包卡顿改善；未重建 Player / Bundle、未同机复测，也未证实持续掉帧仅由上传引起。
- 编译：目录删除原因及恢复完整性缺证据；AOT 修复有离线编译与 DLL 依赖报告，但 Jenkins 全包与真机仍未闭环。
- RenderDoc：最终跨平台监控没有 Android 真机 / iPhone 验收；手机 Busy / 频率受接口权限限制；MuMu 未复现真实崩溃后的完整恢复。PC 回放和离线估算不能充当手机帧耗。
- ImageI-Lite：真实 Explorer 实体空格、生产 DCC 文件与完整 Office 排版未验；部分视频仅封面，旧服务升级切换仍需现场确认。TabDock 未跑真实交互测试，1.3.3 未发布 GitHub。

<!-- END automation:ta date:2026-12-28 layer:INDEX -->
