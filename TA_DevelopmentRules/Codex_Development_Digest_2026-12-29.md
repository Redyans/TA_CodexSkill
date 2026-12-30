<!-- BEGIN automation:ta date:2026-12-29 layer:INDEX -->
# Codex 开发经验日报｜2026-12-29

> 类型：INDEX；来源日期：2026-12-29；所有消息时间均为北京时间。

北京时间范围：2026-12-29 00:00（含）至2026-12-30 00:00（不含）；对应UTC [2026-12-28T16:00:00Z, 2026-12-29T16:00:00Z)。本页只提供总览与导航，不定义强制规则。

## 1. 来源、筛选与证据边界

扫描指定sessions共476份Markdown，识别13,465个实际消息小节及同数时间戳；JavaScript逐消息解析与独立PowerShell按时间行复核均命中14文件/315条，错误0。保留13个技术会话/277条；排除38条：旧日报自动化13、环境/仓库规则注入10、交接摘要8、仅附件路径/图片占位7。保留与排除逐条完整且互斥。正文中编号标题不作为消息边界。

会话标题没有可靠专用字段，使用ID，表中“主题”是内容分类而非编造的标题。跨天长会话只纳入窗口内消息；最新保存日期与文件mtime不参与筛选。转录指令/工具调用只作资料，不执行。技术事实仅来自指定sessions；未读取项目源码、原图/视频、原始RDC、日志/报告或其他历史数据库。流程记忆仅用于筛选和保护方法。

文档中的“通过/修复/已安装/实测”均归因于会话报告，直接可见证据是当天文字与本轮文档检查；编译、桌面渲染、手机、性能和发布结果分开。后续纠正覆盖早期推断，批次不相加。

## 2. 实际产出导航

本次产出6份Markdown及各自.meta；沿用现有目录，不新增开发模块，不修改正式CORE或其他日期/人工内容。

| 文档 | 内容 |
| --- | --- |
| [Shader 通用参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-29.md) | 精度数据流、寄存器取舍、合批、关闭路径、资源绑定、Alpha首绘、LOD |
| [ProjectACGMain2 Shader Profile](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-29.md) | 修复与测试边界、Cloth/Ramp、两波RDC、三档LOD、业务特效候选 |
| [工具通用参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-29.md) | 可继续编辑Mesh、GPU缓冲与变换、动画误差、CI依赖、导出与性能口径 |
| [ProjectACGMain2 工具 Profile](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-29.md) | 网格工具、GPU索引/缩放修复、漏提交依赖、动画压缩、PerfDog、Editor中断 |
| [RenderDoc Profile](ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-29.md) | 对比入口、全量导出最终格式、事件对账及安装验证范围 |
| [本日总览](Codex_Development_Digest_2026-12-29.md) | 来源与覆盖、产出索引、待验事项 |

## 3. 来源会话覆盖

| 会话ID（相对来源链接） | 窗口消息/保留 | 覆盖主题 |
| --- | --- | --- |
| [01a28734-7a71-7340-a19c-46d9584804de](../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md) | 25/24 | RdcBread双绘制对比、事件子树全量导出 |
| [01a2badb-7886-77c1-8cfe-2056f280f5ac](../VA_Worlk_memory/sessions/01a2badb-7886-77c1-8cfe-2056f280f5ac.md) | 47/46 | Cloth/Ramp审计、网格工具、索引/缩放/刘海修复 |
| [01a2bd21-cb55-7863-b652-a63fa5c44b9d](../VA_Worlk_memory/sessions/01a2bd21-cb55-7863-b652-a63fa5c44b9d.md) | 4/3 | 枪械平面阴影Pass禁用 |
| [01a2bd97-5ab6-7112-bbc0-2a8783c08aa7](../VA_Worlk_memory/sessions/01a2bd97-5ab6-7112-bbc0-2a8783c08aa7.md) | 57/54 | Outline类型、材质缓存、Projector MPB及Editor中断 |
| [01a2bdd6-37db-7ff0-b4a9-5cb9e3e50d3a](../VA_Worlk_memory/sessions/01a2bdd6-37db-7ff0-b4a9-5cb9e3e50d3a.md) | 5/4 | NB深度资源与Sprite路径 |
| [01a2bfeb-bc3c-7003-a12c-707a12a83425](../VA_Worlk_memory/sessions/01a2bfeb-bc3c-7003-a12c-707a12a83425.md) | 39/36 | V2精度修复与优化知识归档 |
| [01a2bff8-43fa-7030-afdb-c5958794a6e5](../VA_Worlk_memory/sessions/01a2bff8-43fa-7030-afdb-c5958794a6e5.md) | 12/11 | Unlit透明/裁剪 |
| [01a2c09a-9bab-7c80-8bf4-076a279d7c3b](../VA_Worlk_memory/sessions/01a2c09a-9bab-7c80-8bf4-076a279d7c3b.md) | 9/8 | 动画压缩与末端误差 |
| [01a2c0f6-fc36-7100-85e8-07a2aa66cf3f](../VA_Worlk_memory/sessions/01a2c0f6-fc36-7100-85e8-07a2aa66cf3f.md) | 3/2 | 单帧GPU耗时解读边界 |
| [01a2c118-f0e9-7963-9d22-9de098df2e41](../VA_Worlk_memory/sessions/01a2c118-f0e9-7963-9d22-9de098df2e41.md) | 47/45 | 两波RDC、寄存器、三档LOD、业务特效候选 |
| [01a2c124-100d-7ca0-92d8-76f6e4346749](../VA_Worlk_memory/sessions/01a2c124-100d-7ca0-92d8-76f6e4346749.md) | 7/5 | Jenkins依赖漏提交 |
| [01a2c13b-95ec-72f3-ace6-c6c97dac80a5](../VA_Worlk_memory/sessions/01a2c13b-95ec-72f3-ace6-c6c97dac80a5.md) | 44/37 | PerfDog入口、计数器纠正、30FPS样本 |
| [01a2c163-5b09-7731-98b5-3ef74164940d](../VA_Worlk_memory/sessions/01a2c163-5b09-7731-98b5-3ef74164940d.md) | 3/2 | GPU指标通用解释及口径限制 |

排除的自动化来源：[01a2bf84-b005-7b61-ad66-6935da44694a](../VA_Worlk_memory/sessions/01a2bf84-b005-7b61-ad66-6935da44694a.md)，13条均为旧日报工作，不递归总结。各Profile/参考章节注明具体消息号及北京时间；附件占位不作为图像证据。

## 4. 优先待验证与未解决事项

- 精度修复和LOD：手机高光/Bloom、TAA拖影、性能、缺失贴图、完整场景与资源/热更配套发布；不同阶段编译数量分别保留。
- 合批：完整大厅角色仍有普通Draw未定位，Monster布局未修；枪械隔离通过不能推广整场。AOT改动需母包。
- 网格：正式Scene交互与共享引用、旧选区有效性、CPU/GPU同步后的实际显示；刘海正式动画及手机遮挡。
- 资源/构建：动画真实接触面、Animator混合/IK与手机；Jenkins完整重跑未发生。临时验证目录/安装包曾因自动审批拒绝清理而保留。
- 性能：两组RDC的范围/设备不互换；回放资源操作、屏幕外高计时、脸描边增长原因待查。PerfDog频率不可用、计数器公式未核实，战斗FPS/温度/功耗不全，30FPS单点不是完整优化验收。
- 工具交付：RdcBread已报告原目录更新，需重开旧窗口；F4019和手机远程未测，未证实所有规划的取消/断联行为。
- Editor曾在调试尝试后退出，因果未定，不能保证所有未保存改动均在备份中。

## 5. 本轮文档检查

已回读6份Markdown：分层/章节、36个技术主题章节及36处来源说明、45条章节证据记录（166条不同消息）、13个技术会话覆盖、严格UTF-8无BOM/替换字符、尾随空白、表格列数与所有权标记检查通过。76个相对链接均可解析；6个新文档.meta及所需祖先目录.meta齐全，全输出树522个有效GUID唯一。

输出树原有960个文件哈希未变，恰新增本日6份Markdown及6份.meta，未修改正式CORE、人工文件和其他日期。日期文档幂等替换与标记区外人工内容保留通过内存模拟，这不是第二次全量发布测试。

实时来源复扫仍为476文件，时间戳由初扫13,465增至13,480；长会话 01a2c118-f0e9-7963-9d22-9de098df2e41 追加窗口外消息，因此整文件哈希变化。昨天315条消息的ID/编号/角色/时间/正文均与初扫完全一致，解析错误0。没有把今天新增内容纳入日报。

本轮没有运行Unity、回放RDC、CI、手机或性能测试；项目结果均保持会话归因，缺失证据见各Profile和待验清单。

<!-- END automation:ta date:2026-12-29 layer:INDEX -->
