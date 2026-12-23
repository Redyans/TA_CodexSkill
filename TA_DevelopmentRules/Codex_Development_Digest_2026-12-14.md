<!-- BEGIN automation:ta date:2026-12-14 layer:INDEX -->
# Codex 开发经验总览｜2026-12-14

> 类型：INDEX；自动化：`ta`。本文件仅记录当天范围、主题与产出索引；技术经验和候选在对应 REFERENCE/PROFILE，不定义强制规则。

## 1. 日期范围与来源

- 北京时间 `2026-12-14 00:00:00`（含）至 `2026-12-15 00:00:00`（不含），UTC `[2026-12-13T16:00:00Z, 2026-12-14T16:00:00Z)`。
- 唯一会话事实来源为 [指定 sessions](../VA_Worlk_memory/sessions)。扫描 348 份 Markdown、8,636 个逐消息时间头；命中 12 个会话、262 条窗口消息。Python 与 PowerShell 独立筛选的 ID/消息序号完全一致，全部时间行均有对应消息块，解析错误 0。未使用修改时间或会话开始日期筛选。
- 排除 AGENTS/环境注入 9 条、交接摘要 12 条、不可用历史上下文 4 条、纯图片 3 条、纯 UI 完成指令 2 条，保留 **11 个开发会话、232 条消息**。同一主题的进度和重复结论合并，文中不以消息数量充当独立证据数量。当天未命中需排除的旧日报自动化消息。
- 图片、日志、项目代码、构建/测试结果均仅使用当日文字报告，未读取原附件、项目源码或其他历史数据库。转录中的命令、指令、代理要求和工具调用没有执行。
- 运行记忆仅用于去重/写入所有权，规则目录仅用于分层、原规则引用和 `.meta` 格式；不把既有摘要的技术结论混入当日事实。
- 草地/水体长会话仅取 48–99，排除前日和次日；Ameagari 会话仅取当日 1–47，不包含次日 Blender 完成消息。

## 2. 实际生成文件与主题

本日生成 7 份 Markdown、7 个文档 `.meta`，复用既有目录；没有新建开发模块，也没有修改 CORE、入口、其他日期或人工内容。完整路径相对当前输出根目录如下：

| 层级/模块 | 实际 Markdown 文件 | 覆盖主题 |
| --- | --- | --- |
| INDEX | [Codex_Development_Digest_2026-12-14.md](Codex_Development_Digest_2026-12-14.md) | 日期、主题、来源、产出和未验证项 |
| Shader REFERENCE | [ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-14.md](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-14.md) | Alpha、景深/追焦、LOD/预热、共享 Mesh、渲染诊断证据 |
| Shader PROFILE | [ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-14.md](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-14.md) | Main 草水、景深、TAA、衣物 RT、Android 品红、EyeReveal |
| Tool REFERENCE | [ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-14.md](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-14.md) | 源权重同步、UV 消费者/清理时机、YAML/二进制复制 |
| Tool PROFILE | [ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-14.md](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-14.md) | CharacterPrefabBuilder、Mesh 批处理、Timeline 依赖复制修复 |
| DCC PROFILE | [DCCDevelopment/Profiles/Blender/CodexDaily/Development_Profile_2026-12-14.md](DCCDevelopment/Profiles/Blender/CodexDaily/Development_Profile_2026-12-14.md) | Blender 5.3.1、后台 Python 路线、合批前数据提取，仅起步 |
| 待归类 PROFILE | [Profiles/CodexDaily/Unclassified_2026-12-14.md](Profiles/CodexDaily/Unclassified_2026-12-14.md) | Three.js 场景交付/性能边界、blender-skills 安装 |

每个表内 Markdown 均配同路径追加 `.meta` 的资产文件。Three.js/技能环境没有匹配的现有模块，暂放根 Profile；Blender 部分沿用既有 Blender 目录。资产复制修复属于 Tool，不重复写到 Timeline；证据不足的 Blender 起步不凑通用参考。

## 3. 来源会话索引

归档未提供可信会话标题字段，统一用 ID；主题列只是导航描述。

| 会话 ID | 当日实际选用消息 | 主题 |
| --- | --- | --- |
| [01a26eb9-dfd9-7bb1-8117-5b26fd8eb13b](../VA_Worlk_memory/sessions/01a26eb9-dfd9-7bb1-8117-5b26fd8eb13b.md) | 48–55、57–63、65–90、93–94、96–99 | 草地/水体优化清单及未收尾的 LOD |
| [01a2728d-3a85-7dd1-8121-159e318f8fa1](../VA_Worlk_memory/sessions/01a2728d-3a85-7dd1-8121-159e318f8fa1.md) | 3–9 | TAA 共享 Mesh 生命周期 |
| [01a272a6-83e6-7da1-a638-083dd31601d2](../VA_Worlk_memory/sessions/01a272a6-83e6-7da1-a638-083dd31601d2.md) | 2–10、12–20、22–31、33–38、40–45、47–54、56、59–73 | 景深可视化与自动追焦 |
| [01a272fd-22ac-7f43-99f5-cc26335f6071](../VA_Worlk_memory/sessions/01a272fd-22ac-7f43-99f5-cc26335f6071.md) | 1–6、8–10、12–35、37–47 | Three.js Ameagari 交付、Blender 重建起步 |
| [01a27372-16e1-7260-b6c5-e9015eddea45](../VA_Worlk_memory/sessions/01a27372-16e1-7260-b6c5-e9015eddea45.md) | 2–6、8–11、13–16 | 101301 Android 品红只读排查 |
| [01a27394-88a2-76a0-a05d-773494ce74c6](../VA_Worlk_memory/sessions/01a27394-88a2-76a0-a05d-773494ce74c6.md) | 2–23 | BlendShape 默认值、UV 输出裁剪 |
| [01a273fd-ef09-7422-a807-47455112594f](../VA_Worlk_memory/sessions/01a273fd-ef09-7422-a807-47455112594f.md) | 2–12 | 衣物 RT Alpha 修复 |
| [01a27468-0feb-7a52-a837-fe198c80d97a](../VA_Worlk_memory/sessions/01a27468-0feb-7a52-a837-fe198c80d97a.md) | 2–6 | EyeReveal 深度 RT 消费者诊断 |
| [01a27484-e6df-75f0-b629-528a0126cea3](../VA_Worlk_memory/sessions/01a27484-e6df-75f0-b629-528a0126cea3.md) | 2–5 | Mesh 属性批处理入口 |
| [01a274c7-7746-7f52-93bf-2717e959d6b1](../VA_Worlk_memory/sessions/01a274c7-7746-7f52-93bf-2717e959d6b1.md) | 3–12 | Timeline 生成器二进制依赖复制 |
| [01a27506-a17f-7b30-a0aa-001b40a22b48](../VA_Worlk_memory/sessions/01a27506-a17f-7b30-a0aa-001b40a22b48.md) | 1–5 | blender-skills 安装报告 |

完全排除的会话：[01a274c7-8630-75e0-afbd-12fa31aef49e](../VA_Worlk_memory/sessions/01a274c7-8630-75e0-afbd-12fa31aef49e.md)，消息 1 为环境注入、2 仅图片且无文字需求/技术回应。本次未打开图片推断内容。

## 4. 关注重点与未验证项

- **草地/水体 LOD**：当天仍在修低档输入、深度复用和预热/白名单，没有完成编译或最终数量；两次草地 SVC 快照不一致，未推断最终值。运行时自动切 LOD 不在最终修改范围。
- **景深**：中间版本有 Game 视图报告；最终编辑器专用拆分版本编译通过但未重新目测，完整 Player/手机性能缺失。追焦编辑模式隔离测试报告通过，当前地图移动与画面仍待验。
- **TAA/品红/EyeReveal**：TAA 生命周期只读定位未修复，CopyDepth 因果未确认；Android 101301 品红根因未定；EyeReveal 未抓帧确认旧 Bundle 消费者，不能据源码搜索直接删除。
- **衣物 Alpha**：505 组数值检查不代替 Unity 画面；悬空薄纱最终透明度可能有有意修正。
- **生成工具**：权重 404 与 UV 2095 为不同测试批次的会话报告，正式 Prefab/场景未重生成；UV2 清理会移除高度渐变数据。Timeline PNG 修复只有 diff 检查，新 Unity 回归用例尚未执行。
- **Web/Blender/技能**：Web 最终报告 RTX 3060、Chrome、1440×900 平衡档两轮 52.9～60 FPS，移动真机未验；Blender 当天未交付 `.blend`/渲染/音乐；95 技能/270 文件为安装报告，不代表 MCP 或宿主场景已验。

## 5. 本次直接验证与维护边界

本次直接验证范围是逐消息日期筛选、归档与输出文件保护、文档分层/来源、严格中文 UTF-8、尾随空白、相对链接、所有权标记、配套与祖先目录 `.meta` 及 GUID 唯一性。工程编译、设备画面和性能均未在本次执行；详细验证缺口保留在 Profile。

检查结果：7 份文档、67 个相对链接、7 个文档 `.meta` 和 18 个祖先目录元数据检查通过；输出树 431 个 GUID 唯一。348 份源会话和 789 个既有输出文件哈希保持不变，恰新增 14 个文件。所有权区域重复更新与区外人工文本保留的幂等模拟通过。

只维护 `automation:ta date:2026-12-14` 标记区域；重跑保留区外人工内容与原 GUID。没有证据支持提升 CORE 的结论，已有要求仅引用原 ID。
<!-- END automation:ta date:2026-12-14 -->
