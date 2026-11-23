<!-- BEGIN automation:ta date:2026-11-21 layer:INDEX -->
# Codex 开发经验总览｜2026-11-21

> 本文只作当天索引，不定义强制规则。分层依据见 [TA 开发规则总入口](README_Tech_TADevelopmentRules.md)。

## 日期、来源与范围

- 北京时间（`Asia/Shanghai`）：2026-11-21 00:00（含）至 2026-11-22 00:00（不含）；对应 UTC 为 2026-11-20 16:00 至 2026-11-21 16:00。
- 扫描指定 `sessions` 目录的 163 份 Markdown；8 份文件有窗口消息，共 297 条时间戳匹配消息。排除本自动化自身 22 条后，7 个技术会话共 275 条匹配消息；其中 4 条仓库规则注入不作为开发事实，271 条消息（含进度消息）进入主题分析。
- 按每条消息时间戳换算北京时间筛选，不使用文件修改时间或会话开始日期。跨日会话只总结窗口内消息。源文件未提供可确认的独立标题，故以会话 ID 标识。
- 事实只来自指定 `sessions`。输出目录内既有规则、Profile、日报和 `.meta` 只用于确定分层、格式与链接约定；本次未读取项目源码、图片原件或构建日志，也未重跑 Unity、Player、资源包或设备验证。
- 文中的成功结果均标为“会话报告”；未复验状态单独列出。静态检查、隔离 harness、Shader 编译与实际场景/设备验收不互相替代。

## 产出索引

共 7 份 Markdown、7 个文档 `.meta` 和 4 个新目录 `.meta`。新增的 `ProjectACGMain` Profile 目录用于保留会话中明确不同的 checkout 边界；未修改 CORE、模块入口或既有人工文档。

| 层级 | 文件 | 覆盖主题 |
| --- | --- | --- |
| REFERENCE | [URP 云层、Shader 变体与跨引擎迁移参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-21.md) | 云层透明排序与成本分析、变体核对、标准雾/自定义高度雾接入、跨引擎资产重建验证 |
| PROFILE | [ProjectACGMain Shader 与云效果](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-21.md) | AnimatedClouds 复迁、CloudsPlane 预设/雾效/暗部与性能状态、Gamma TMP Pass 修正 |
| PROFILE | [ProjectACG Shader 变体分析](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-21.md) | NBShader 收集数据冲突、PassType 含义、关键字盘点与材质依赖边界 |
| PROFILE | [ProjectACGMain2 体积云](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-21.md) | Volume UV 旋转、自阴影开关、Ray Marching 静态成本估算 |
| REFERENCE | [Unity 批处理计划与陈旧 Prefab 子项排查参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-21.md) | 零可执行计划的分类诊断、源 FBX 与生成 Prefab 子项对照 |
| PROFILE | [ProjectACGMain 资产生成工具](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-21.md) | AnimationExporter 空计划提示、100601 Prefab 生成器空 Mesh 清理修正 |

## 当天结论与未验证项

| 主题 | 会话结论 | 未验证边界 |
| --- | --- | --- |
| CloudsPlane 云海 | 8 套预设曾在 Unity 2022.3.62f3 / URP 14 / RTX 3060 隔离项目逐套截图；6 套后续新预设和暗部参数没有完成场景画面复验。标准 Linear Fog 的编译与强度 A/B 有隔离项目报告。 | 俯视/平视正式场景、目标设备帧耗、最新 6 套材质、后续删改后的 Shader 编译与显示仍待验。 |
| Main2 体积云 | World/Volume 坐标模式、场景控制器绑定与默认关闭的自阴影开关有静态改动报告；Ray Marching 采样预算为代码级估算。 | Volume 旋转、自阴影变体、完整 YooAsset/Player 构建和设备 GPU 时间未验。 |
| NBShader | 127 条收集记录与 424 条冲突侧记录不能作为最终 Player 变体数；材质扫描给出可移除候选和需保留路径。 | 收集合并冲突未解决；没有构建变体统计、运行时捕获或材质 A/B。 |
| 工具与 UI Shader | TMP LOD 100 增加带 Guard 的 UniversalForward Pass；100601 Prefab 工具隔离验证报告 8 项通过；动画导出窗口的 0 计划是执行前置检查结果。 | TMP Android 资源包/实机未验；100601 尚未重新生成 Prefab，完整编译待 Unity 完成；动画源目录与命名问题未在目标工程复现。 |
| 跨引擎资产迁移 | AnimatedClouds 会话报告 UE 导出 0 错误，隔离 Unity harness 编译并生成 32 材质和 16 Prefab。 | 迁移 Shader 是按导出参数重建，不是一比一节点图；正式 GameView、设备和 harness 清理未完成。 |

## 来源会话

| 会话 ID | 北京时间窗口 | 主题 |
| --- | --- | --- |
| [01a1ede0-d35d-7793-bfa7-df195aaf8145](../VA_Worlk_memory/sessions/01a1ede0-d35d-7793-bfa7-df195aaf8145.md) | 00:53–01:53 | ProjectACGMain AnimatedClouds 资产重新迁移 |
| [01a1f88b-63bc-7302-8a4a-ddcc6e9d9603](../VA_Worlk_memory/sessions/01a1f88b-63bc-7302-8a4a-ddcc6e9d9603.md) | 00:03–20:59 | ProjectACGMain 云海 Shader、预设、雾效与过绘优化 |
| [01a1f98a-9ef9-7a31-8b2a-7bb502e4124d](../VA_Worlk_memory/sessions/01a1f98a-9ef9-7a31-8b2a-7bb502e4124d.md) | 00:05–13:19 | ProjectACGMain2 体积云 UV 旋转、自阴影与成本分析 |
| [01a1fcd8-7c9f-7eb3-949d-b47cf1b121ba](../VA_Worlk_memory/sessions/01a1fcd8-7c9f-7eb3-949d-b47cf1b121ba.md) | 14:43–14:47 | ProjectACGMain AnimationExporter 空计划提示分析 |
| [01a1fd08-20e3-7ef1-9393-86e979b99fd4](../VA_Worlk_memory/sessions/01a1fd08-20e3-7ef1-9393-86e979b99fd4.md) | 15:35–16:53 | ProjectACGMain Gamma TMP Android Pass 问题 |
| [01a1fdd6-f902-7963-81d6-aea3a02edf93](../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md) | 19:24–23:08 | ProjectACG NBShader 变体与材质覆盖分析 |
| [01a1fea7-7513-7610-9f5d-53193ec31a5c](../VA_Worlk_memory/sessions/01a1fea7-7513-7610-9f5d-53193ec31a5c.md) | 23:09–23:25 | ProjectACGMain 角色 FBX Prefab 生成器清理问题 |

<!-- END automation:ta date:2026-11-21 layer:INDEX -->
