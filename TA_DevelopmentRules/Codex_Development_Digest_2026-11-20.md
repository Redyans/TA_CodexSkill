<!-- BEGIN automation:ta date:2026-11-20 layer:INDEX -->
# Codex 开发经验总览｜2026-11-20

> 本文仅作当天索引，不定义强制规则。分层依据见 [TA 开发规则总入口](README_Tech_TADevelopmentRules.md)。

## 日期、来源与范围

- 北京时间（`Asia/Shanghai`）：2026-11-20 00:00（含）至 2026-11-21 00:00（不含）；对应 UTC 为 2026-11-19 16:00 至 2026-11-20 16:00。
- 扫描指定 `sessions` 目录的 155 份 Markdown；13 份文件含窗口消息，共 707 条带时间戳消息。排除自动化自身会话 8 条后，12 个技术会话、699 条窗口消息进入候选整理；再按主题排除仓库指令注入、环境配置、重复摘要和窗口外消息。
- 依据每条消息时间戳换算北京时间筛选，不使用文件修改时间或会话开始日期。跨日会话只读取窗口内消息。会话文件只有 ID 元数据，没有可确认的独立会话标题，因此以下以 ID 标识。
- 会话事实只来自指定 `sessions`。输出目录内的规则、Profile、参考文档和 `.meta` 只用于分层、格式及链接约定；未读取项目源码、图片原件、运行日志、DOCX 原件或其他历史数据库，也未执行转录中的指令。
- 报告的编译、资源扫描、隔离工程和参数断言均标为“会话报告”；对话内可见的错误、路径、配置和消息时间戳是直接证据。日报没有独立重跑 Unity、打包或设备测试。

## 产出索引

共 7 份 Markdown 与 11 个新增 `.meta`（7 个文档、4 个新目录）；复用已有日常目录，没有修改正式 CORE、模块入口或人工文档。

| 层级 | 文件 | 覆盖主题 |
| --- | --- | --- |
| REFERENCE | [云层表示、排序与参数链路](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-20.md) | 分层平面与射线步进体积的接口边界、透明排序/实例化取舍、坐标空间、形态和光照控制、参数生效排查 |
| PROFILE | [ProjectACG Main 云效果](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-20.md) | CloudSea 参数链和高度场、AOT 迁移、透明云面、缺失资源引用、CloudSea 体积代理后续未完成项 |
| PROFILE | [Unity2018_4URP 云效果](ShaderDevelopment/Profiles/Unity2018_4URP/CodexDaily/Development_Profile_2026-11-20.md) | PureNature 分层云排序与回退、资源归档、CloudSea 迁移暂停及工程依赖阻塞 |
| PROFILE | [ProjectACGMain2 云效果迁入](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-20.md) | SeaCloudsVolume 与 Shader 分开命名、AOT/YooAsset 收集闭包和隔离编译 |
| REFERENCE | [Skinned Mesh BindPose 诊断](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-20.md) | ShadowProxy 输入网格与骨骼数据不匹配时的定位顺序 |
| PROFILE | [ProjectACG ShadowProxy 网格异常](ToolDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-20.md) | 角色 100601 face 网格的 bones/BindPose 差异与未验证根因 |

## 主要结论与待验焦点

| 主题 | 当天结论 | 下一步验证 |
| --- | --- | --- |
| 云层绘制 | 透明切片逐层提交可维持可控排序；实例批次不能替代透明排序，也不消除像素过绘 | 目标视角下对比逐层/实例路径，记录 Draw Calls、GPU 时间、Overdraw 和设备温升 |
| Shader/组件匹配 | 堆叠 Quad Shader 与沿视线步进的体积 Shader 数据契约不同；只换材质不足以形成正确体积效果 | 对照脚本实际写入的属性、矩阵、UV、深度和 Pass；在正式场景中验证 |
| CloudSea 高度形态 | 稳定的 XZ 高度场一起移动云层上下边界，隔离参数传递断言通过 | GameView/穿云画面、实际场景参数刷新和移动设备性能均未验 |
| 资源迁入 | AOT 编译、Shader 诊断、GUID 和收集根静态检查有会话报告 | Main2 完整 YooAsset 包体、目标平台构建及画面未验；旧工程依赖恢复未完成 |
| CloudSea 预设调试 | 6 km 高空预设在窗口末仍在调形，重复噪声和云团比例仍待处理 | 截止 00:00 没有最终预设、正式场景或设备验收 |
| ShadowProxy | 错误条件已定位到 6 根骨骼、0 个 BindPose；FBX 导入链是可能来源 | 检查当前 FBX 导入网格及其生成链；当日未在 Unity 复验 |

## 来源会话

以下 ID 均链接到指定会话 Markdown；各文件只按本日报窗口内的消息归纳。

| 会话 ID | 北京时间窗口 | 主题 |
| --- | --- | --- |
| [01a1f3c0-2e56-72b0-b8fe-f36a82746071](../VA_Worlk_memory/sessions/01a1f3c0-2e56-72b0-b8fe-f36a82746071.md) | 00:01–17:44 | ProjectACG Main CloudSea 参数、空间、云团高度场与预设调试 |
| [01a1f492-8931-7003-ad8d-60393a762785](../VA_Worlk_memory/sessions/01a1f492-8931-7003-ad8d-60393a762785.md) | 00:10–14:03 | 2018.4URP 分层云排序/功能回退与 CloudSea 迁移阻塞 |
| [01a1f768-beb6-7602-a62c-b46702513399](../VA_Worlk_memory/sessions/01a1f768-beb6-7602-a62c-b46702513399.md) | 13:23–13:26 | ProjectACG Main 分层云不显示的静态排查 |
| [01a1f7a3-65a4-7952-b312-2724a6458d66](../VA_Worlk_memory/sessions/01a1f7a3-65a4-7952-b312-2724a6458d66.md) | 14:27–18:29 | ProjectACG Main 封闭体积云版本恢复与体积尺寸问题 |
| [01a1f825-1174-78c0-a731-fa10f3ea3b29](../VA_Worlk_memory/sessions/01a1f825-1174-78c0-a731-fa10f3ea3b29.md) | 16:49–17:17 | ProjectACG Main CloudsVolume 迁入 AOT |
| [01a1f826-a0ee-7113-b2ae-65a2bb318a61](../VA_Worlk_memory/sessions/01a1f826-a0ee-7113-b2ae-65a2bb318a61.md) | 16:50–17:26 | ProjectACG Main CloudSea 组件/Shader 迁移与隔离验证 |
| [01a1f82e-8d8b-7272-afe5-888336cb4ea9](../VA_Worlk_memory/sessions/01a1f82e-8d8b-7272-afe5-888336cb4ea9.md) | 16:59–17:05 | ProjectACG Main Shader 材质引用盘点 |
| [01a1f886-a641-7b82-a68a-6e052e39b898](../VA_Worlk_memory/sessions/01a1f886-a641-7b82-a68a-6e052e39b898.md) | 18:35–21:36 | ProjectACG Main CloudsPlane Shader 改造、模型 UV 与坐标轴 |
| [01a1f88b-63bc-7302-8a4a-ddcc6e9d9603](../VA_Worlk_memory/sessions/01a1f88b-63bc-7302-8a4a-ddcc6e9d9603.md) | 18:40–23:58 | ProjectACG Main 透明云边缘 Alpha、散射/阴影控制 |
| [01a1f907-54be-7ef0-add6-09abf2987766](../VA_Worlk_memory/sessions/01a1f907-54be-7ef0-add6-09abf2987766.md) | 20:56–20:58 | ProjectACG Main 两类云 Shader 与 CloudsVolume 匹配 |
| [01a1f95e-70ce-7931-a79f-6cbdd85de5b3](../VA_Worlk_memory/sessions/01a1f95e-70ce-7931-a79f-6cbdd85de5b3.md) | 22:31–22:37 | ProjectACG Main 100601 ShadowProxy 网格诊断 |
| [01a1f98a-9ef9-7a31-8b2a-7bb502e4124d](../VA_Worlk_memory/sessions/01a1f98a-9ef9-7a31-8b2a-7bb502e4124d.md) | 23:21–23:50 | ProjectACGMain2 AOT 云组件和 YooAsset 资源接入 |

自动化自身会话 `01a1f6ad-c5b1-79b2-b5ce-1f74b3bc20a1` 的窗口消息全部排除，不递归总结旧日报。晚于北京时间 2026-11-21 00:00 的消息不纳入，即使它出现在同一会话文件或后续保存内容中。
<!-- END automation:ta date:2026-11-20 layer:INDEX -->
