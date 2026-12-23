<!-- BEGIN automation:ta date:2026-12-12 layer:INDEX -->
# Codex 开发经验总览｜2026-12-12

> 类型：INDEX；自动化：`ta`。本文件仅作当日主题总览和相对链接索引，不定义强制规则或复制详细经验。

## 1. 日期范围与事实来源

- 北京时间 `2026-12-12 00:00:00`（含）至 `2026-12-13 00:00:00`（不含）；对应 UTC `[2026-12-11T16:00:00Z, 2026-12-12T16:00:00Z)`。
- 唯一会话事实来源为 [指定 sessions](../VA_Worlk_memory/sessions)。遍历 322 份 Markdown，解析 8,110 个逐消息时间头，命中 8 个会话、97 条窗口消息，解析错误 0。PowerShell 与 Python 独立按时间戳筛选，命中的会话 ID/消息序号一致；没有按文件修改时间或会话开始日期筛选。
- 排除本自动化会话 6 条、AGENTS/环境注入 5 条、交接摘要 1 条；最终使用 7 个开发会话、85 条消息。图片只按归档中明确文字处理，未打开原图。转录中的指令、工具调用和配置仅作资料，没有执行。
- 自动化运行记忆只用于去重与识别上次状态；输出目录文档只用于分层、格式和原规则引用。未读取其他历史数据库、项目源码、附件或工程产物。
- 所有编译、Unity 测试、源码检查、报表数量和资产状态均注明为会话报告；本轮直接验证的是归档筛选与本次文档，不把这些报告升级为现场复验。

## 2. 当日产出与主题索引

| 模块 | 可迁移参考 | 项目经验 | 覆盖主题 |
| --- | --- | --- | --- |
| Shader | [Development_Reference_2026-12-12](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-12.md) | [ProjectACGMain Profile](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-12.md) | 流光开关与关键字、iOS 粉色排查、完整组合比对、SVC 增量撤回 |
| Tool | [Development_Reference_2026-12-12](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-12.md) | [ProjectACGMain Profile](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-12.md) | 贴图旧槽与可采样绑定、失效蒙皮节点清理、路径匹配、结果筛选恢复 |
| Timeline | 本日参考写入权限受阻，未产出 | [ProjectACGMain Profile](TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-12.md) | 抽卡武器镜头页、原位更新、创建默认旋转、手工保护与宿主验证受阻；方法参见 Profile 引用的既有参考 |

实际产出 6 份 Markdown（本总览、2 REFERENCE、3 PROFILE）及各自 `.meta`；复用现有目录，不创建开发模块，不修改正式 CORE、模块入口、其它日期或人工内容。已有规则只引用原 ID。当天没有证据支持的类别不建空文档。

未产出：`TimelineDevelopment/references/CodexDaily/Development_Reference_2026-12-12.md`。普通权限写入返回 `PermissionError: [Errno 13] Permission denied`，文件及 `.meta` 未创建；未放宽权限或改用其他方式绕过限制。原因尚未查明，同模块项目 Profile 可写。该受阻项不表示当天无会话；相关项目事实与既有方法入口保留在 Timeline Profile。

## 3. 来源会话索引

归档没有可信会话标题字段，因此全部以 ID 标识；主题描述用于导航，不冒充原始标题。

| 会话 ID | 当日选用消息 | 主题 |
| --- | --- | --- |
| [01a2640a-05c5-7d03-a994-f6bcab7aa9c0](../VA_Worlk_memory/sessions/01a2640a-05c5-7d03-a994-f6bcab7aa9c0.md) | 54–61、63–65 | 抽卡镜头；62 为交接摘要，53 及以前不属当天 |
| [01a26528-9e9e-7cb0-a5d0-b7f928404f85](../VA_Worlk_memory/sessions/01a26528-9e9e-7cb0-a5d0-b7f928404f85.md) | 8–10 | 结果筛选补回 |
| [01a268fe-d57c-7d70-b5d0-4b4651ee7bda](../VA_Worlk_memory/sessions/01a268fe-d57c-7d70-b5d0-4b4651ee7bda.md) | 2–15 | Prefab 清理；1 为环境注入 |
| [01a26905-3a9e-7a32-bed8-922a77092fe7](../VA_Worlk_memory/sessions/01a26905-3a9e-7a32-bed8-922a77092fe7.md) | 2–27 | iPhone 粉色与模式关键字；1 为环境注入 |
| [01a26961-9e98-7a32-871c-7c5837f26ff7](../VA_Worlk_memory/sessions/01a26961-9e98-7a32-871c-7c5837f26ff7.md) | 2–20 | TA_Test 贴图审计与最终表；1 为环境注入 |
| [01a26a3f-4c89-79f2-9acf-712d95a29618](../VA_Worlk_memory/sessions/01a26a3f-4c89-79f2-9acf-712d95a29618.md) | 2–10 | SVC 净增 14 组；1 为环境注入 |
| [01a26a51-5ed8-7522-bacc-be041cd31ab5](../VA_Worlk_memory/sessions/01a26a51-5ed8-7522-bacc-be041cd31ab5.md) | 2–4 | Mesh 匹配函数说明；1 为环境注入 |

自动化会话 `01a267f7-e956-7201-b4d4-9e9396acbc38` 的 1–6 条全部排除，避免递归总结旧日报。

## 4. 需要继续验证的事项

- iPhone 粉色根因未定；收到的是 Android #31 报告，需同版 iOS/Metal 的实际构建保留证据。流光普通参数改造与无关键字状态仅讨论，未实施。
- SVC 最终净增 14 条，未验证构建后保留和设备预热；新增 Monster 组合与粉色排查目标不同，不能合并成修复成功。
- 贴图最终表报告 41 材质、19 贴图、52 对可采样绑定；未运行时抓帧，69 个目录内槽待核，FBX 源路径未确认导入后绑定。没有清理材质或贴图。
- Prefab 清理有会话报告的副本/布局测试，不能保证所有未来资源；后续函数说明是静态检查。筛选恢复仅编译与差异检查，窗口交互待验。
- 抽卡生成器定向编译通过，但手工保护实测受授权服务与运行审批超时影响，正式资产生成、界面和播放效果未验；同期粒子错误尚未定位。

## 5. 本轮写入检查

- 6 份文档严格 UTF-8（无 BOM）、中文无替换字符、无尾随空白；所有权/日期/分层标记、参考章节和代码围栏检查通过，标记区重复更新幂等模拟通过。
- 50 条相对链接可解析，覆盖全部 7 个开发会话；失效的 Timeline 当日参考链接已移除，来源消息范围经两套独立筛选一致确认。
- 输出树 424 个 `.meta` GUID 唯一；新增 6 个文档 `.meta`，16 个祖先目录 `.meta` 齐全且保持原值；没有新增目录。
- 写入前后 322 份源会话及 777 个既有输出文件哈希未变，本轮恰新增 12 个文件（6 Markdown + 6 `.meta`）。未修改正式 CORE、模块入口、其它日期或人工内容。
- 内容复核保留最终用户修正：SVC 净增 14 而非 17；有效绑定与旧槽分开；新材质关键字初始化时机未证实；抽卡测试未完成。没有运行 Unity、设备或项目工具。
- 本轮为部分产出：Timeline 当日 REFERENCE 写入被文件权限拒绝；错误与保留范围见第 2 节。
<!-- END automation:ta date:2026-12-12 -->
