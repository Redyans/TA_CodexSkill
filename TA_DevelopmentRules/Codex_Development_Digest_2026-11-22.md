<!-- BEGIN automation:ta date:2026-11-22 layer:INDEX -->
# Codex 开发经验总览｜2026-11-22

> 本文只作当天索引，不定义强制规则。分层依据见 [TA 开发规则总入口](README_Tech_TADevelopmentRules.md)。

## 日期、来源与范围

- 北京时间（`Asia/Shanghai\）：2026-11-22 00:00（含）至 2026-11-23 00:00（不含）；对应 UTC 为 2026-11-21 16:00 至 2026-11-22 16:00。
- 扫描指定 `sessions` 目录的 172 份 Markdown；8 份文件含窗口内消息，共 342 条时间戳匹配消息。排除本自动化自身的 13 条和一份仅粘贴仓库规则的 4 条消息后，6 个技术会话共有 325 条窗口消息。
- 按每条消息时间戳转换到北京时间筛选；跨日会话只使用窗口内消息，不依据文件修改时间或会话起始日期。会话文件没有可确认标题，以下以 ID 标识。
- 对话是唯一事实来源。输出目录内规则、模块入口、日报和 `.meta` 仅用于分层与格式；本次未读取项目源码、项目日志或图片原件，也未重跑 Unity、Player、资源包或设备验证。
- 文中“通过/完成”均为会话报告；静态核对、编译、资源导入和运行画面分别记录，不相互替代。

## 产出索引

共 4 份 Markdown、4 个文档 `.meta`，另为新建的 `ShaderDevelopment/Profiles/Pura/CodexDaily` 添加 2 个目录 `.meta`。复用既有模块；未改 CORE、模块入口或非本自动化文档。

| 层级 | 文件 | 覆盖主题 |
| --- | --- | --- |
| REFERENCE | [URP 变体、RendererFeature 与雾效性能参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-22.md) | 参数分支与变体核对、URP 14 Renderer 接入、雾效静态预算、透明层与屏幕折射排查 |
| PROFILE | [ProjectACG NBShader 变体治理](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-22.md) | NBShader 计算/变体移除、Mask 参数化、SVC 快照差异、后续参数化评估 |
| PROFILE | [Pura URP 雾效、云层与折射](ShaderDevelopment/Profiles/Pura/CodexDaily/Development_Profile_2026-11-22.md) | URP 14 兼容、Renderer 配置、移动端雾效预算与优化、云层排序/光照、GrabPass 迁移状态 |

## 来源会话

- [01a1fdd6-f902-7963-81d6-aea3a02edf93](../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)：ProjectACG NBShader 变体治理与优化分析。
- [01a20212-c3dd-7e42-864c-2b844a0f75ba](../VA_Worlk_memory/sessions/01a20212-c3dd-7e42-864c-2b844a0f75ba.md)：Pura Haze/Pure Volumetric Fog 的 URP 14 兼容、移动配置和优化。
- [01a20299-e353-7f01-99df-364ad723b1c6](../VA_Worlk_memory/sessions/01a20299-e353-7f01-99df-364ad723b1c6.md)：Pura 高度源、Ray Marching 成本、优化与云形演变。
- [01a20395-4f62-7bd2-9859-3540958ae773](../VA_Worlk_memory/sessions/01a20395-4f62-7bd2-9859-3540958ae773.md)：Pura AERO 雾效 Renderer 接线。
- [01a203ae-acae-7e20-bf09-c46c6e2413a9](../VA_Worlk_memory/sessions/01a203ae-acae-7e20-bf09-c46c6e2413a9.md)：Pura 透明云层顺序与俯视光照。
- [01a203b4-3d82-7af3-a4aa-e1dc0e1b0e67](../VA_Worlk_memory/sessions/01a203b4-3d82-7af3-a4aa-e1dc0e1b0e67.md)：Pura 泳池水折射的 URP 迁移进度。

## 未验证项

- ProjectACG 的后续 SVC 数量在不同检查阶段分别报告为 334 与 349；没有同一基线的最终重建 SVC/Player 证据。参数化的运行时成本、所有 Pass 的编译和画面对比仍待目标平台验证。
- Pura 的移动端雾效尚无真机兼容性、GPU 帧时、温升或画面数据。AERO、云层和水折射没有完成最终 Game/Scene 视图验收；水折射会话在窗口结束时仍处于导入/日志核查阶段。
- 云层方向性光照在 23:49 后开始改动，窗口内未见最终编译或画面结果。透明实例批次的固定矩阵顺序也不能据此认定已获得可靠逐实例排序。

<!-- END automation:ta date:2026-11-22 layer:INDEX -->
