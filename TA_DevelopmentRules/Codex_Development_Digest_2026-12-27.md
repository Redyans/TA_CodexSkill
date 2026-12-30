<!-- BEGIN automation:ta date:2026-12-27 layer:INDEX -->
# Codex 开发经验总览｜2026-12-27

> 类型：INDEX；仅整理北京时间本日消息；只作日期、来源、产物与未验证项索引；不定义强制规则、不修改正式CORE。

## 1. 日期与来源

- Asia/Shanghai **2026-12-27 00:00（含）至2026-12-28 00:00（不含）**，UTC `[2026-12-26T16:00:00Z, 2026-12-27T16:00:00Z)`。
- 指定sessions初始快照454份Markdown、12,610个实际消息头和时间戳；逐消息命中11份会话/389条，解析错误0。按消息ISO时间转UTC+08筛选，不以文件修改时间或会话起始日期判断。
- 排除自动化8条、环境注入6条、交接摘要22条、UI状态5条、纯图片1条及重复末答1条，保留**10份技术会话/346条消息**作为整理池；重复提问与进度按主题合并。源头无可靠标题字段，均保留会话ID。
- 会话事实仅取指定sessions的窗口内消息；转录指令/配置/工具调用只作分析材料，不执行；未读取项目源码、原始报告/图片/日志/构建物或其他历史数据库作为事实。旧摘要与转录中的memory引用不作独立证据。
- 本轮直接可见证据是归档消息和文档校验；以下编译、像素、回放、发布成功均是**会话报告**，不代表本自动化重跑。候选与未验证项保留在Profile。

## 2. 本日产物

| 层级 | 文档 | 主要覆盖 |
| --- | --- | --- |
| REFERENCE | [Shader方法](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-27.md) | 精度链、活跃期、关键字/构建契约、代理接管、阴影与性能证据 |
| PROFILE | [ProjectACGMain2](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-27.md) | Chara优化与兼容修正、ShadowProxy、接收阴影、平面属性清理、F2280边界 |
| REFERENCE | [工具方法](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-27.md) | 编译依赖、GPU统计、导出验收、异步缓存、缩略图、便携发布 |
| PROFILE | [RenderDoc](ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-27.md) | 热点/跨RDC、TA模式、Bloom口径、按需性能与导出缺陷、草稿发布 |
| PROFILE | [WinTool](ToolDevelopment/Profiles/WinTool/CodexDaily/Development_Profile_2026-12-27.md) | FileFlow0.8.14及FolderFollow1.2.2发布和宿主缺口 |
| PROFILE | [ImageI-Lite](ToolDevelopment/Profiles/ImageI-Lite/CodexDaily/Development_Profile_2026-12-27.md) | 0.2.0主题与0.3.0缩略图队列、缓存、主题隔离、私有发布 |
| PROFILE | [WindowsToolBox / TabDock](ToolDevelopment/Profiles/WindowsToolBox/CodexDaily/Development_Profile_2026-12-27.md) | 1.3.2公开发布，未运行功能测试 |

共8份Markdown（含本索引）及配套.meta，沿用现有模块和项目目录；新增文件使用日期所有权标记。正式CORE、模块入口、其他日期及人工内容均不在修改范围。

## 3. 来源覆盖

| 会话ID（来源相对链接） | 保留消息数 | 对应主题 |
| --- | --- | --- |
| [01a28734-7a71-7340-a19c-46d9584804de](../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md) | 123 | RenderDoc工具分析/发布/计时/导出 |
| [01a29d91-7285-7ce1-b463-8893ebeff399](../VA_Worlk_memory/sessions/01a29d91-7285-7ce1-b463-8893ebeff399.md) | 31 | ImageI-Lite主题、缩略图与发布 |
| [01a2a2d7-3f7d-75e1-9abf-da87dc43f902](../VA_Worlk_memory/sessions/01a2a2d7-3f7d-75e1-9abf-da87dc43f902.md) | 6 | TabDock发布 |
| [01a2a646-f288-7570-bcc0-fdf9277f997a](../VA_Worlk_memory/sessions/01a2a646-f288-7570-bcc0-fdf9277f997a.md) | 7 | FileFlow发布 |
| [01a2a668-efdc-79a0-94a6-2036e5b2ef8a](../VA_Worlk_memory/sessions/01a2a668-efdc-79a0-94a6-2036e5b2ef8a.md) | 9 | FolderFollow发布 |
| [01a2b204-f99a-7940-b1e0-1a837e752ca8](../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md) | 57 | Chara精度/生命周期与平面属性清理 |
| [01a2b228-204d-7a70-aa25-5824ffce6263](../VA_Worlk_memory/sessions/01a2b228-204d-7a70-aa25-5824ffce6263.md) | 75 | 常态/特效变体、兼容性与Hair实验 |
| [01a2b58d-a45b-7ca3-982f-6cc3654e242a](../VA_Worlk_memory/sessions/01a2b58d-a45b-7ca3-982f-6cc3654e242a.md) | 16 | 代理运动矢量及描边候选 |
| [01a2b5d0-33eb-7171-826b-e0c8a20b5d9c](../VA_Worlk_memory/sessions/01a2b5d0-33eb-7171-826b-e0c8a20b5d9c.md) | 17 | 阴影接收恢复、代理平面门控 |
| [01a2b7b1-b77f-7152-a417-4d22a48cf11b](../VA_Worlk_memory/sessions/01a2b7b1-b77f-7152-a417-4d22a48cf11b.md) | 5 | F2280报告身份和热点边界 |

自动化自身 [01a2b535-afd2-7b02-831e-19b91fcccce1](../VA_Worlk_memory/sessions/01a2b535-afd2-7b02-831e-19b91fcccce1.md) 的8条消息全部排除，未递归总结上次日报。全部10份保留会话均在模块文档引用；逐主题绑定消息号、北京时间与工作目录，证据账本随本次自动化工作记录保存。

## 4. 重点未验证项

- Main2：各批隔离编译与合成画面报告通过，但不能合并成午夜最新工作树的真机验收；正式角色场景/移动GPU时间、9份头发材质高光变化、代理MotionVectors实际Draw和TAA拖影仍待确认。代理描边与平面门控修复仍是候选或未完成。
- RenderDoc：单Draw导出空Shader字段已在晚间报告修复；CBuffer运行时值仍缺，本机回放与Mali离线模型仍不代表手机。v1.46.151公开包保持草稿，浏览器自检失败，后续本地功能无GitHub同步完成证据；大型导出仍可能等待。
- 工具发布：ImageI-Lite大体积真实图集与完整Windows集成未验；FileFlow真实网盘链路未复验；FolderFollow经典文件框前台激活和3ds Max端到端未闭环；TabDock未运行拖动测试。
- 规则候选均留在Profile的约束/未验证区；可迁移方法引用既有CORE ID，不重复建立强制规则。

## 5. 校验口径

逐消息日期结果由Python解析与PowerShell时间行独立计数核对；写入后复扫目标消息，检查覆盖、分层、UTF-8、尾随空白、相对链接、日期所有权与.meta/GUID。以本次运行的最终校验记录为准；这些检查不替代项目/设备/服务实测。


本轮最终校验：Python与PowerShell均命中11会话/389消息；复扫454文件、12,610时间戳一致，389条目标消息和全部来源文件哈希未变。8份文档严格UTF-8无BOM/替换字符/尾随空白，70个相对链接有效，10份技术来源全覆盖；文档及祖先目录.meta齐全，输出树505个GUID唯一。923个既有输出文件哈希不变，恰新增16文件（8文档+8.meta）；日期标记区幂等与区外人工内容保留模拟通过。

<!-- END automation:ta date:2026-12-27 -->
