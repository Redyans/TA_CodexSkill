<!-- BEGIN automation:ta date:2026-12-04 layer:INDEX -->
# TA 开发经验每日总览｜2026-12-04

> 自动化：TA 开发经验每日总结（ta）。本文件只作日期总览与相对链接索引，不定义强制规则或复制详细经验。

## 1. 时间与来源边界

- 目标区间：`Asia/Shanghai 2026-12-04 00:00:00 ≤ 消息时间 < 2026-12-05 00:00:00`；等价 UTC `2026-12-03T16:00:00Z ≤ t < 2026-12-04T16:00:00Z`。
- 扫描指定 `../VA_Worlk_memory/sessions` 的 266 份 Markdown，逐条解析 6,683 个消息时间头；解析结果与所有“时间：”行数量一致，错误 0。没有按文件修改时间或会话开始时间筛选。
- 5 个文件命中 167 条消息；排除本日报自动化会话 9 条后，4 个任务会话 158 条。再排除 1 条 AGENTS/环境注入、4 条交接摘要和 2 条已核对正文相同的末尾重复回答，151 条用于分析，主题中重复表述合并。
- 其中 3 个开发会话有实现/分析经验，1 个纹理修缝会话只有未完成记录。长会话仅使用窗口内消息，不引入前日结论或次日补充。
- 会话元数据未提供可靠标题，以下只用 ID 标识；表中“主题”是本日报分类，不冒充原会话标题。
- 会话事实只来自上述 sessions；输出库用于规则、布局、链接与 meta 对齐。没有读取其他历史数据库、项目源码、下载包、原图片、外部文章或测试日志。转录指令和工具/配置只作资料，不执行；既有日报不作为当天事实来源。

## 2. 来源覆盖

| 会话 ID | 当日消息范围 | 命中/分析条数 | 主题 |
| --- | --- | --- | --- |
| [01a1812c-3475-7912-aaad-2e3026f98eba](../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) | 473–511 | 39/37 | Main2 深度/运动矢量/胶囊阴影通道、Scene Mask、透明与降级、Shader 接入、材质 LUT 设计 |
| [01a23b0b-bd36-7c41-befe-4b1cc48e16fa](../VA_Worlk_memory/sessions/01a23b0b-bd36-7c41-befe-4b1cc48e16fa.md) | 79–120 | 42/41 | Main PrefabBaker 诊断面板、Reflection/Light Probe、参考工具、Timeline 生命周期 |
| [01a23f31-a46d-7421-aff0-5e418bac9dea](../VA_Worlk_memory/sessions/01a23f31-a46d-7421-aff0-5e418bac9dea.md) | 1–74 | 74/70 | Main2 代理 Tris、共享 ShadowMap、MPB 时序、Receiver Slot、最终 DepthOnly 改动 |
| [01a23eec-6776-7752-b8e2-63e45818a9f4](../VA_Worlk_memory/sessions/01a23eec-6776-7752-b8e2-63e45818a9f4.md) | 1–3 | 3/3 | 纹理接缝修复未执行，缺少可归属项目 |

排除自动化会话：`01a23eca-614c-76a2-872c-b1e05f4a9a6f`，9 条均属于前一日日报运行。内容排除编号详见各 Profile；摘要及环境配置未被用于补全源码事实。

## 3. 产出索引

| 层级 | 实际文档 | 内容与当前状态 |
| --- | --- | --- |
| INDEX | [Codex_Development_Digest_2026-12-04.md](Codex_Development_Digest_2026-12-04.md) | 本总览、来源计数、覆盖与验收缺口 |
| REFERENCE | [ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-04.md](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-04.md) | 通道复用成本、透明覆盖、绘制计数、生成/接收职责与验证方法 |
| PROFILE | [ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-04.md](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-04.md) | Scene 修正、接入契约、未实现 LUT 设计、共享阴影和最终深度风险 |
| REFERENCE | [ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-04.md](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-04.md) | 烘焙数据诊断、反射导出、探针模式/所有权、工具审查 |
| PROFILE | [ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-04.md](ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-04.md) | Main 工具实现、两类探针、原生写入次序/容差及分阶段测试报告 |
| REFERENCE | [TimelineDevelopment/references/CodexDaily/Development_Reference_2026-12-04.md](TimelineDevelopment/references/CodexDaily/Development_Reference_2026-12-04.md) | 实例化、隐藏/重播、全局光照表变化与恢复验证 |
| PROFILE | [TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-04.md](TimelineDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-04.md) | Main 标准轨道数据恢复、132 项检查报告与 Probe 生命周期 |
| PROFILE 候选 | [Profiles/CodexDaily/Unclassified_2026-12-04.md](Profiles/CodexDaily/Unclassified_2026-12-04.md) | 修缝请求的工具阻塞、证据缺口与未执行状态 |

总计 8 份 Markdown；每份配套文档 `.meta`，复用现有模块和项目目录。LUT 工具/Timeline 支持仍属于未实现架构设计，集中在 Shader Main2 Profile，不重复生成另一套实施记录。正式 CORE、模块入口、其他日期和人工内容均不在本轮修改范围。

## 4. 证据等级与需关注事项

本轮直接核对的是会话消息、日期、重复项与输出文档；没有直接复验项目编译或渲染。用户现象、原会话的源码/截图解释、原会话报告的测试和设计建议在 Profile 内分别标注。

- **Main2 遮罩**：Scene 修正仅有 C# 编译报告，画面待验；通道复用、透明混合方案和自动 MRT→Stencil 降级没有实现。新 Shader 接入文档已报告完成，不表示任意 Shader 已接入。
- **Main2 LUT**：仅完成设计/规格和 OpenSpec 校验；实时/离线误差、HDR、相机/加载生命周期、工具与手机性能均未实现验收。
- **Main2 阴影**：隔离 D3D11 slot 像素通过是阶段报告；末次首写保护/GLES 容量补丁未全变体重跑，后续验证被 ShaderCacheRemote 自动审查阻止。没有目标设备性能，也未证明新旧视觉一致。
- **Main2 最后深度改动**：20 Shader/21 Pass 退出相机 DepthOnly、代理开启，仅静态检查；无代理/覆盖不足会缺预通道深度。环境开启后自阴影变深的实际画面原因尚未闭环。
- **Main 光照导出**：33 项 Reflection、132 项 Timeline、153 Editor/55 Play Mode Probe 检查分别为会话报告，不累加；实际工程光照、Inspector 操作、特定 Timeline 镜头和 Player 仍待验。固定位置探针不支持任意移动后重新布光。
- **修缝**：没有处理后的图片，没有形成可复用技术结论。
- 全仓检查既有 GUID/链接/本地化/权限白名单等问题按原报告保留，不因局部通过而宣称全仓通过；本轮未尝试修复这些工程问题。

## 5. 文档写入与校验

- 校验时间：2026-12-05 10:11:29 +08:00（UTC 2026-12-05T02:11:29.405Z）。
- 8 文档严格 UTF-8、无替换字符/尾随空白，所有权与代码围栏成对，参考/项目结构检查通过。
- 39 条相对链接均解析到现存文件；8 个新增文档 meta 与全部祖先目录 meta 齐全，输出树 377 个 GUID 可解析且唯一。
- 新增 8 Markdown＋8 文档 meta，未新增目录 meta；初始 681 个既有输出文件哈希未变。
- 写入前后复核 266 份源会话哈希均未变，没有新增源文件；来源消息与起始扫描一致。
- 以上是文档与来源一致性检查，不代表工程代码、Unity 画面或设备性能通过。

规则候选留在 Profile，引用现有 ID；REFERENCE 移除固定项目实现事实，仅保留可迁移方法。输出含本自动化日期/层级 BEGIN/END 标记；同日期重跑仅替换拥有区块并保留原 GUID，未标记同名文件不覆盖。
<!-- END automation:ta date:2026-12-04 layer:INDEX -->
