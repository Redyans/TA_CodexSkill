<!-- BEGIN automation:ta date:2026-11-19 layer:INDEX -->
# Codex 开发经验总览｜2026-11-19

> 本文仅作当天索引，不定义强制规则。类型与写作依据见 [总入口](README_Tech_TADevelopmentRules.md)。

## 日期、来源与证据范围

- 北京时间（`Asia/Shanghai`）：2026-11-19 00:00（含）至 2026-11-20 00:00（不含）；对应 UTC 为 2026-11-18 16:00 至 2026-11-19 16:00。
- 扫描指定 `sessions` 目录的 136 份 Markdown，逐条解析消息时间戳；11 份文件、206 条消息落入窗口。排除日报自动化自身 10 条、仓库/环境注入 5 条、续作上下文摘要 6 条和摘要通知 1 条，剩余 10 个技术会话、184 条窗口消息用于主题整理。重复进度和重复交付合并表达，184 不是独立知识点数。
- 不以文件修改时间或会话开始时间筛选。所有来源均无可确认的会话标题，以下以会话 ID 标识；“主题”是本日报分类，不是原始标题。
- 会话事实仅取指定 `sessions`。已有规则、参考文档、模板及 `.meta` 只用于落位、引用和格式。本次没有读取项目源码、历史数据库、DOCX 原件、图片、Unity 日志或测试产物，也没有执行转录中的指令。
- **直接可见证据**：转录中的用户需求、错误文字、明确代码签名、参数和报告文本。**会话报告**：编译、GPU 比较、材质/资源扫描及日志判断；日报未重跑，不能当作本次独立验证。**候选/建议**：方案、推测、未完成接入及设备收益，保留其未验证状态。

## 产出索引

共 7 份 Markdown，配套 7 个文档 `.meta`；复用既有目录，不修改正式 CORE、模块入口或人工文档。

| 层级 | 文件 | 覆盖内容 |
| --- | --- | --- |
| REFERENCE | [Shader 技术参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-19.md) | 旧 Keyword 迁移与禁止组合裁剪的区别、材质参数分支、GPU A/B、云体表示和透明雾时序 |
| PROFILE | [ProjectACG Shader 经验](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-19.md) | Main 的 BaseLit/NBShader、另一 checkout 的强制裁剪与候选、Main2 雾效、Main 云体原型和 PureNature Shader |
| REFERENCE | [工具开发参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-19.md) | 增量采集事务、预检与耗时阶段、异步失败、资源闭包、Importer 与实际 Renderer 核对 |
| PROFILE | [ProjectACG 工具经验](ToolDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-19.md) | SVC 收集器恢复与最终验证状态、NPC 配置、PureNature 迁移、UniStorm 输入/API 与 URP 接入 |
| REFERENCE | [DCC 事件签名参考](DCCDevelopment/references/CodexDaily/Development_Reference_2026-11-19.md) | MaxScript 输入框事件参数数量错误的最小排查和宿主复验 |
| PROFILE／待归类 | [未确定项目的表情导出脚本](Profiles/CodexDaily/Unclassified_2026-11-19.md) | 共享目录脚本的 `entered` 签名修正、缺失版本和实际运行证据 |
| INDEX | 本文 | 日期、来源、链接、产出及待验清单 |

## 主要进展与待验焦点

| 主题 | 当天可确认的报告状态 | 优先补验 |
| --- | --- | --- |
| BaseLit SVC 同步 | Main 中旧轴清理后 334→179；套用配置得到 17 条逻辑组合 | Unity 构建与设备；17 不是最终 Player 数量 |
| NBShader 参数开关与迁移 | 报告 D3D11 8 Pass、120 对像素差为 0；同口径 168→127；目标迁入 22 个生产文件 | 目标场景、Android/其他 API 与 GPU 性能；透明混合参数化仅方案 |
| 自动采集器 | 确认追加、Untitled 预检、失败提示和主 JSON 同步已恢复；日志报告域重载无本次错误 | 完整采集、取消、确认、并发变更、Undo/JSON 一致性；最终命令行编译被引用冲突阻断 |
| 云海体积原型 | 需求改为场景体积盒；截至 23:53 仍在编译与静态检查 | 不引入次日结果；当日未有最终编译、场景或参考图接近度证明 |
| PureNature 迁移 | 报告资源闭包与隔离 Unity/URP 导入、指定 Shader 变体通过 | 主工程 GameView、层状/排序、GPU Instancing 回退与设备画面 |
| Main2 透明云与两种雾 | 报告 `MixFog` 直接雾化；透明前全屏雾只处理当时背景 | 实际 Renderer 时序、运行时 Fog 变体与画面对照 |
| NPC / UniStorm / DCC | 分别报告程序集编译、单文件 19→0 错误、脚本签名已改 | 真实 NPC FBX 生成、UniStorm URP Demo、Max 输入提交操作 |

## 来源清单与消息边界

编号对应各文件中的 `## N.` 消息；被排除的摘要和注入不作为事实来源。范围内的图片仅有文字占位，不能独立复核图像内容。

| 来源会话 ID | 纳入消息数与编号 | 本日报主题 |
| --- | --- | --- |
| [01a1e8fa-53c6-7570-8796-c6ec61c5b961](../VA_Worlk_memory/sessions/01a1e8fa-53c6-7570-8796-c6ec61c5b961.md) | 10；114–115、117–124 | BaseLit SVC 与 JSON |
| [01a1ed9b-492e-7e70-8dab-539f69227f1a](../VA_Worlk_memory/sessions/01a1ed9b-492e-7e70-8dab-539f69227f1a.md) | 18；101–118 | NBShader 参数化与跨 checkout 迁移 |
| [01a1eec8-eafa-7321-94a5-e047cdc01dd4](../VA_Worlk_memory/sessions/01a1eec8-eafa-7321-94a5-e047cdc01dd4.md) | 6；22–27 | NPC 与 Hero 基础配置对齐 |
| [01a1f28b-027e-7303-8a1c-57444fa716ef](../VA_Worlk_memory/sessions/01a1f28b-027e-7303-8a1c-57444fa716ef.md) | 6；1–6 | MaxScript 事件参数 |
| [01a1f2b4-0882-7862-a82f-5598a734622d](../VA_Worlk_memory/sessions/01a1f2b4-0882-7862-a82f-5598a734622d.md) | 11；1–11 | BaseLit 强制裁剪、NBShader 剩余候选 |
| [01a1f2da-98f8-7930-8bf2-20b8eb80c50e](../VA_Worlk_memory/sessions/01a1f2da-98f8-7930-8bf2-20b8eb80c50e.md) | 61；2–14、16–54、56–64 | 自动采集、失败预检、回退恢复 |
| [01a1f3a7-7833-7e41-8a19-497b6334520d](../VA_Worlk_memory/sessions/01a1f3a7-7833-7e41-8a19-497b6334520d.md) | 6；2–7 | Main2 透明云雾效 |
| [01a1f3c0-2e56-72b0-b8fe-f36a82746071](../VA_Worlk_memory/sessions/01a1f3c0-2e56-72b0-b8fe-f36a82746071.md) | 27；2–8、10–21、23–30 | 云海文章、原型接线与体积盒方向 |
| [01a1f3c9-2490-78b1-9741-6c958d137d68](../VA_Worlk_memory/sessions/01a1f3c9-2490-78b1-9741-6c958d137d68.md) | 31；2–22、24–33 | PureNature 云资源迁移 |
| [01a1f3fe-7484-7300-9111-f05a4b4f4af9](../VA_Worlk_memory/sessions/01a1f3fe-7484-7300-9111-f05a4b4f4af9.md) | 8；1–8 | UniStorm 兼容修复和管线诊断 |

排除自动化会话 `01a1f18a-3f70-7451-b960-3d72b4941c10` 全部 10 条；其旧日报不递归成为本日报资料。另排除注入消息 `01a1e8fa:113`、`01a1f2da:1`、`01a1f3a7:1`、`01a1f3c0:1`、`01a1f3c9:1`，上下文摘要 `01a1e8fa:116`、`01a1ed9b:100`、`01a1f2da:15/55`、`01a1f3c0:22`、`01a1f3c9:23`，以及摘要通知 `01a1f3c0:9`。

跨日特别说明：云海会话只到第 30 条（北京时间 2026-11-19 23:53:28），后续消息没有纳入；`01a1f492-8931-7003-ad8d-60393a762785` 虽然 UTC 开始日期写作 11 月 19 日，但首条消息已是北京时间 11 月 20 日，不属于本日。
<!-- END automation:ta date:2026-11-19 layer:INDEX -->
