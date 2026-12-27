<!-- BEGIN automation:ta date:2026-12-26 layer:INDEX -->
# Codex 开发经验总览｜2026-12-26

> 本日索引只说明来源、产物与验证状态，详细经验见下列 REFERENCE / PROFILE；不定义强制规则，不修改正式 CORE。

## 1. 日期与来源口径

- 时间窗口：Asia/Shanghai **2026-12-26 00:00（含）至2026-12-27 00:00（不含）**，对应UTC `[2026-12-25T16:00:00Z, 2026-12-26T16:00:00Z)`。
- 扫描指定 `VA_Worlk_memory/sessions` 的449份Markdown，共12,301个实际消息头和时间戳。Python按消息解析，PowerShell按时间行独立复核，同为**11份会话 / 405条窗口消息**，日期解析错误0；不使用修改时间或会话开始日期。
- 排除自动化自身8条、环境规则注入8条、交接摘要16条、UI完成标记2条，保留**10个技术会话 / 371条消息**作为整理池；问题、进度、纠正与重复回答按主题合并。图片附件仅用导出文字中的报告，不读取图片；转录命令/规则不执行。
- 34项主题证据记录逐条绑定来源消息、北京时间、工作目录和证据状态。全部10个保留会话均被引用；源文件无可靠标题字段时以ID标识，不编造会话标题。
- 会话事实仅来自指定sessions。项目源码、旧历史数据库、外部报告/日志/包和设备未读取；旧日报仅可作为格式/落位参照，不作为当天事实。

## 2. 本日产物

共6份Markdown（含本索引），每份配套`.meta`，复用既有模块与项目目录。

| 层级 | 文档与覆盖主题 |
| --- | --- |
| INDEX | 本文件：`Codex_Development_Digest_2026-12-26.md` |
| REFERENCE | [Shader 技术参考：资源调度、功能删除、代理、批处理与精度](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-26.md) |
| PROFILE | [ProjectACGMain2：角色/深度/TAA修改与头发实验](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-26.md) |
| REFERENCE | [工具技术参考：性能度量、源码映射、后台任务与连接排查](ToolDevelopment/references/CodexDaily/Development_Reference_2026-12-26.md) |
| PROFILE | [RenderDoc：共享计时、实时监控、源码分析/导出/对比](ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-26.md) |
| PROFILE | [WinTool：FileFlow、GlassBridgeWindows与iOS安装器](ToolDevelopment/Profiles/WinTool/CodexDaily/Development_Profile_2026-12-26.md) |

## 3. 当日重点与未验证项

- **Main2渲染**：深度采样不等于请求预通道；大厅/战斗依赖不同执行时机。透明深度专用链路报告删除、C#编译通过，角色Pass/参数与TAA输入也已报告修改；Shader编译、最新包画面与真机GPU收益尚未闭环。SRP Batcher仅静态候选，半精度改造截至午夜仍在进行。
- **头发优化**：同帧离线对照指出寄存器/访存和外层重复几何候选；颜色相同不等于深度/模板等价。当前材质/Pass与旧捕获已有差异，Mali离线指标、会话标注设备回放和工具PC回放分别保留，不能合并为收益结论。
- **RenderDoc**：共享计时、实时曲线与异常关联、双阶段源码映射、统一导出和源码对比均有构建/隔离测试报告。手机游戏内自动捕获、整机GPU忙碌率精度、正式管理员主界面重新启动及外部AI服务未验；静态指令占比不是GPU时间。
- **FileFlow**：0.8.13本地65000文件样本扫描约310→100ms；0.8.14改善分配/缓存但没有测到明确本地扫描再加速。真实网盘速度、0.8.14正式EXE独立启动未验证。
- **GlassBridge**：0.12.7有用户反馈画面、重连、多屏和记住密码正常；后续0.15.0本地TCP/重传/反馈模拟通过，但不是公网TCP打洞。当日晚间两地直连仍未成功，高中继延迟和可能的队列积压未闭环；国内中继仅建议，未部署。GitHub发布证据只到私有v0.12.7。
- **iOS安装器**：ReadPair2定位到信任配对，安装器已报告增加前置检测；已配对真机安装1031成功，首次信任流程仅模拟验证。

## 4. 会话覆盖与排除

以下仅是主题标签，不是虚构的会话标题。M为源文件消息编号；源链接仍指向原始完整会话，正文只使用本窗口内容。

| 会话ID | 窗口消息 / 保留 | 落位或排除说明 |
| --- | --- | --- |
| [01a28734-7a71-7340-a19c-46d9584804de](../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md) | 143 / 137 | RenderDoc Profile与Tool参考；排除M556(environment), M572(handoff), M610(handoff), M629(handoff), M661(handoff), M681(handoff) |
| [01a2a533-d0c4-7a93-9cd6-a2fe90a231fc](../VA_Worlk_memory/sessions/01a2a533-d0c4-7a93-9cd6-a2fe90a231fc.md) | 4 / 3 | WinTool Profile：关闭约定；排除M13(environment) |
| [01a2a646-f288-7570-bcc0-fdf9277f997a](../VA_Worlk_memory/sessions/01a2a646-f288-7570-bcc0-fdf9277f997a.md) | 27 / 25 | WinTool Profile：FileFlow；排除M191(handoff), M209(handoff) |
| [01a2a65f-a213-71b1-83a8-90feceff49d0](../VA_Worlk_memory/sessions/01a2a65f-a213-71b1-83a8-90feceff49d0.md) | 114 / 108 | WinTool Profile：GlassBridgeWindows；排除M285(handoff), M300(handoff), M311(handoff), M344(handoff), M365(handoff), M382(handoff) |
| [01a2b015-1e9e-7513-8cf2-c5f8fe7f25c4](../VA_Worlk_memory/sessions/01a2b015-1e9e-7513-8cf2-c5f8fe7f25c4.md) | 8 / 0 | 本自动化自身，避免递归总结 |
| [01a2b115-8988-7353-91ca-48f37a0c7ecc](../VA_Worlk_memory/sessions/01a2b115-8988-7353-91ca-48f37a0c7ecc.md) | 14 / 13 | WinTool Profile：iOS安装器；排除M1(environment) |
| [01a2b1ac-7394-7292-8e12-d564c3927905](../VA_Worlk_memory/sessions/01a2b1ac-7394-7292-8e12-d564c3927905.md) | 15 / 14 | Main2 Profile：深度调度；排除M1(environment) |
| [01a2b1cf-2515-7840-a0f4-7538c8d717ea](../VA_Worlk_memory/sessions/01a2b1cf-2515-7840-a0f4-7538c8d717ea.md) | 21 / 20 | Main2 Profile：透明深度/Receiver ID；排除M1(environment) |
| [01a2b204-f99a-7940-b1e0-1a837e752ca8](../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md) | 35 / 29 | Main2 Profile：角色Shader清理/批处理/精度；排除M1(environment), M9(handoff), M20(handoff), M24(ui_marker), M29(handoff), M35(ui_marker) |
| [01a2b21b-32b4-7a80-8b60-d84476c21c32](../VA_Worlk_memory/sessions/01a2b21b-32b4-7a80-8b60-d84476c21c32.md) | 13 / 12 | Main2 Profile：Captured TAA；排除M1(environment) |
| [01a2b228-204d-7a70-aa25-5824ffce6263](../VA_Worlk_memory/sessions/01a2b228-204d-7a70-aa25-5824ffce6263.md) | 11 / 10 | Main2 Profile：F2280头发分析；排除M1(environment) |

## 5. 本轮检查与边界

逐消息日期、分层、来源覆盖、UTF-8、尾随空白、相对链接、所有权标记与文档/目录`.meta`均在写入后检查；正式CORE和模块入口不改。重复执行只更新本日自动化拥有的标记区，保留区外人工文本与已有GUID；未标记同名文件不覆盖。

项目中的“成功”和性能数字均为会话报告。只有本轮日期/文档检查是直接完成的验证；本轮没有运行Unity、RenderDoc、真机、同步任务、远控服务或安装器。细项未验、冲突和回退建议见各Profile。
<!-- END automation:ta date:2026-12-26 -->
