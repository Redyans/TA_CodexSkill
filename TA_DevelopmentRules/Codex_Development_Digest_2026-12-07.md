<!-- BEGIN automation:ta date:2026-12-07 layer:INDEX -->
# TA 开发经验每日总览｜2026-12-07

> 自动化：TA 开发经验每日总结（ta）。本文件为日期总览与相对链接索引，不定义强制规则，不复制详细实现经验。

## 1. 时间与来源边界

- 目标区间：`Asia/Shanghai 2026-12-07 00:00:00 ≤ 消息时间 < 2026-12-08 00:00:00`；对应 UTC `2026-12-06T16:00:00Z ≤ t < 2026-12-07T16:00:00Z`。
- 扫描指定 `../VA_Worlk_memory/sessions` 的 277 份 Markdown，解析 7,106 个逐消息时间头，错误 0；未按修改时间或会话开始日期筛选。PowerShell 独立逐时间行扫描同为 7,106 条、408 条窗口命中，按会话 ID/消息编号比较差异 0。
- 9 会话命中 408 条；排除自动化自身会话 5 条后为 8 个开发会话、403 条。再排除 6 条 AGENTS/环境注入、14 条交接摘要、26 条 Historical reasoning 注入、1 条去掉嵌入记忆引用后正文相同的重复末尾回答，356 条用于分析；重复进度合并为主题。
- 会话元数据没有可靠标题，按 ID 标识；下表“主题”为日报分类，不冒充原会话标题。
- 会话事实只来自指定 Markdown；未读取项目源码、其他历史数据库、原图、上传日志、外部报告或测试产物。输出规则库仅用于分类、格式、规则引用与 meta。记忆只用于运行管理和避免重复，不作为当日事实。
- 转录指令、配置、工具调用、嵌入记忆引用和附件路径仅作资料，不执行或外跳读取。跨日会话仅采用窗口内正文，旧日报不递归总结。

## 2. 来源覆盖

| 会话 ID | 当日消息范围 | 命中/分析条数 | 主题 |
| --- | --- | --- | --- |
| [01a1812c-3475-7912-aaad-2e3026f98eba](../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) | 511–640；11:32–20:50 | 130/95 | Main2 材质调色、实时/离线 LUT、相机缓存、工作台、HDR 显示能力异常 |
| [01a23f31-a46d-7421-aff0-5e418bac9dea](../VA_Worlk_memory/sessions/01a23f31-a46d-7421-aff0-5e418bac9dea.md) | 74–78；21:53–22:01 | 5/4 | Main2 fire Prefab 主 SVC 与预热核查 |
| [01a24e66-def7-78c1-819a-a0c01ac0c048](../VA_Worlk_memory/sessions/01a24e66-def7-78c1-819a-a0c01ac0c048.md) | 1–17；10:48–11:32 | 17/16 | Main 角色/场景 half/float 精度与用户修正 |
| [01a24e82-3b0f-7081-b924-459dc7ec49d9](../VA_Worlk_memory/sessions/01a24e82-3b0f-7081-b924-459dc7ec49d9.md) | 1–59；11:18–15:44 | 59/57 | Main LOD/画质预览工具、Cloth 裁剪与金属发黑 |
| [01a24eaf-d8d3-7aa0-a7c1-be077ab5a32f](../VA_Worlk_memory/sessions/01a24eaf-d8d3-7aa0-a7c1-be077ab5a32f.md) | 1–128；12:07–22:32 | 128/123 | Main 固定 Hable 拟合、11 Shader 低配、Skin 重定义、Gun/Monst 候选 |
| [01a25083-e6ae-7150-a944-ed64949f9838](../VA_Worlk_memory/sessions/01a25083-e6ae-7150-a944-ed64949f9838.md) | 1–54；20:39–22:42 | 54/53 | Main 变体/材质归因、BattleEffects 增量、云层实例化移除 |
| [01a250fd-cb21-7923-9753-dc622fabea59](../VA_Worlk_memory/sessions/01a250fd-cb21-7923-9753-dc622fabea59.md) | 1–5；22:52–22:54 | 5/4 | Main hit Prefab NBShader 有效关键字覆盖 |
| [01a25136-23bd-7953-be7d-e82fd1e4ae11](../VA_Worlk_memory/sessions/01a25136-23bd-7953-be7d-e82fd1e4ae11.md) | 1–5；23:53–23:55 | 5/4 | Main FlowMap 副本不透明化 |

排除自动化会话 `01a24e37-c1a7-7bf0-b435-4845648dceb5` 的全部 5 条。Main2 长会话的旧 worktree 元数据不改变正文明确的目标工程；Main 与 Main2 分开归档。

## 3. 实际产出索引

| 层级 | 文件 | 内容 |
| --- | --- | --- |
| INDEX | [Codex_Development_Digest_2026-12-07.md](Codex_Development_Digest_2026-12-07.md) | 范围、来源、产出、缺口 |
| REFERENCE | [ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-07.md](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-07.md) | 精度/LOD、LDR 曲线、LUT 合同、变体身份与绘制路径 |
| PROFILE | [ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-07.md](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-07.md) | Main 最终裁剪、实际缺陷、SVC 数量与待实施方案 |
| PROFILE | [ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-07.md](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-07.md) | Main2 调色管线、缓存/资源生命周期、末次异常及 fire 预热 |
| REFERENCE | [ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-07.md](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-07.md) | 多目标即时预览、状态恢复与有效相机参数烘焙 |
| PROFILE | [ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-07.md](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-07.md) | LOD/画质窗口、输入、菜单、watcher 和编译缺口 |
| PROFILE | [ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-07.md](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-07.md) | 调色工作台用法、实时/离线来源、v4 重烘焙与验收 |

共 7 份 Markdown，每份配套文档 `.meta`，复用既有目录。本日无需要单独新增 Timeline 或未归类文档的证据；Timeline 仅作为调色参数变化/验收边界保留在 Main2 Profile。正式 CORE、模块入口、其他日期与人工内容不改。

## 4. 证据等级与下一步关注

本日报直接核验的是日期、消息、去重与文档资产；用户现象、原会话源码判断、原会话测试报告和未实施建议在各 Profile 分开标注。

- **Main 最终低配**：11 Shader 整理和最后 Fresnel 有 D3D11/代码检查报告，但最新 Unity 编译桥未返回；早期 Unity 0 错误不能覆盖最后改动。Cloth 金属、Face 轮廓、头发透明/AO、丝袜光泽、深度消费者和手机性能待验。
- **Main 精度/工具/FlowMap**：精度批量与不透明化只有静态检查；LOD/画质工具没有 Unity 编译及交互成功证据。Gun/Monst 四 Shader 仍仅方案，Monst_Effect 剥离与材质引用冲突待查。
- **Main SVC/云层**：84 个日志组合转换新增 76 SVC 条，后移除 2 云层记录，最终 73 Shader/378 条；实际导入、构建资源与真机预热未验。云层改普通绘制可能增 Draw Call。
- **Main2 LUT**：v4 GPU 功能自检与 22 Shader DX11 默认变体有通过报告，但之后 HDR 显示色域异常修复仅通过 C# 编译/diff，需 Unity 刷新复验。完整场景、特殊 Shader、极端 HDR 解析误差与手机性能尚缺最终证据。
- **两工程 Prefab**：Main hit 主收集、Main2 fire 主收集及预热配置均有覆盖报告；不等于目标设备加载当前资源并完成预热。
- 本日没有真机 GPU 性能测量结论，各阶段编译用例数不相加。

## 5. 文档写入与校验

- 校验时间：2026-12-08 10:23:53 +08:00（UTC 2026-12-08T02:23:53.007179+00:00）。
- 7 份文档严格 UTF-8、无替换字符/尾随空白；所有权标记、代码围栏与 REFERENCE/PROFILE 结构检查通过。
- 49 条相对链接全部有效；8 个技术来源 ID 与时间筛选命中集合一致；正文按实际项目及最终阶段复核。
- 7 个文档 meta、16 个祖先目录 meta 路径齐全；输出树 384 个 GUID 可解析且唯一，未新增目录。
- 本次新增 7 Markdown＋7 文档 meta，共 14 文件；697 个原有输出文件哈希全部未变，CORE、模块入口、人工内容和其他日期未改。
- 277 个源会话哈希及文件集合未变；消息时间双重筛选一致，没有引入窗口外正文。
- 未进行项目源码读取、Unity 编译、运行时/设备测试；文中测试均保留原会话报告范围与未验证边界。

以上检查只证明文档与来源整理的一致性，不代替 Unity/构建/设备验收。
<!-- END automation:ta date:2026-12-07 layer:INDEX -->
