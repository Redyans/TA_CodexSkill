<!-- BEGIN automation:ta date:2026-12-02 layer:INDEX -->
# TA 开发经验日报｜2026-12-02

- **日期范围**：Asia/Shanghai，北京时间 2026-12-02 00:00（含）至 2026-12-03 00:00（不含）。
- **来源筛选**：遍历指定 sessions 目录 256 份 Markdown、6,149 条带时间戳消息；7 份文件命中 236 条。逐条转换到北京时间，解析错误 0。排除本自动化自身的 6 条后，6 个任务会话共 230 条窗口消息；内嵌仓库规则和环境注入仅用于过滤，不作为开发事实。跨日 Main2 会话只纳入 12 月 2 日 11:44–23:53 消息。标题没有可靠元数据，按会话 ID 标识。
- **覆盖主题**：URP 角色后处理公共 Mask/MRT 与可选 Stencil 方案；Gamma UI Shader 的 Pass/相机/颜色空间边界；Android Shader 变体日志口径；World Space Canvas 的安卓显示诊断；Windows 脚本启动器、PortableApps 菜单及 APK 安装器排查。
- **证据边界**：Unity、D3D11、编译、源码和构建数字均是会话中报告的结果；本次只检查指定会话与规则输出，没有读取项目源码、日志、截图或构建产物，也没有运行 Unity、Android 或安装器。静态扫描和隔离测试不等同于目标场景或设备验收。

## 产出索引

| 层级 | 实际日期文档 | 内容范围 |
| --- | --- | --- |
| Shader REFERENCE | [渲染分类与构建证据方法参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-12-02.md) | World Space UI 与后处理、MRT/Stencil 分类、Shader 变体记录统计 |
| Shader PROFILE | [ProjectACGMain 渲染与变体记录](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-02.md) | UberPost 剥离模拟、Android 图形 API 变体口径、BattleBlockItem 显示诊断 |
| Shader PROFILE | [ProjectACGMain2 Gamma UI 与角色 Mask 记录](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-02.md) | GammaDefaultScene、后处理深度问题、公共 Mask 行为与 Stencil 待办 |
| 待归类 PROFILE | [外部工具封装与安卓安装器记录](Profiles/CodexDaily/Unclassified_2026-12-02.md) | Win11Debloat 启动器/PortableApps 元数据、ADB 与模拟器安装流程；模块待归类 |

共 5 份 Markdown（含本索引）及 5 份文档 .meta；另为已有但缺失元数据的 Profiles 目录补充 1 个 .meta。复用现有目录，不新增开发模块、不修改正式 CORE、模块入口、其他日期文档或项目源码。

## 来源会话与未验证项

| 会话 ID | 纳入范围/主题 |
| --- | --- |
| [01a1812c-3475-7912-aaad-2e3026f98eba](../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) | 消息 166–309，11:44–23:53；Main2 角色/场景调色遮罩、重复遮罩优化、公共 MRT 接入、禁用重绘回退、半透明语义及 Stencil 可切换方案。 |
| [01a234d9-f8a7-7ee1-a0fd-a147d7951981](../VA_Worlk_memory/sessions/01a234d9-f8a7-7ee1-a0fd-a147d7951981.md) | 消息 2–22，11:43–14:50；Main2 Gamma UI Shader LOD、场景血条颜色与后处理隔离、HUD 投影和遮挡射线建议。 |
| [01a235d8-437c-7c11-9d61-999cea257cfa](../VA_Worlk_memory/sessions/01a235d8-437c-7c11-9d61-999cea257cfa.md) | 消息 1–24，16:21–16:59；Main Android UberPost 构建日志与变体剥离分析。 |
| [01a236a4-246a-7252-8e59-347cd3d28584](../VA_Worlk_memory/sessions/01a236a4-246a-7252-8e59-347cd3d28584.md) | 消息 1–12，20:04–20:20；Main BattleBlockItem 的 World Space Canvas、Shader 与相机路径分析。 |
| [01a236bf-f2cc-75f1-a2e5-9b51d30b24cb](../VA_Worlk_memory/sessions/01a236bf-f2cc-75f1-a2e5-9b51d30b24cb.md) | 消息 1–15，20:34–21:12；Win11Debloat EXE 外壳及 PortableApps 显示名称问题。 |
| [01a236e8-246a-7d90-accf-e5386b1b3023](../VA_Worlk_memory/sessions/01a236e8-246a-7d90-accf-e5386b1b3023.md) | 消息 1–13，21:18–21:23；APK Installer 的 ADB、设备连接、WSA 筛选和 PC 模拟器使用建议。 |

仍需关注：Main2 MRT/公共 Mask 改动尚无当日有效 Unity 编译、Frame Debugger、正式场景或手机验收；新请求的 Stencil Binary 切换路径只完成兼容性调查，消息结束时尚未开始实现。ProjectACGMain 的变体数量来自日志与配置模拟，剥离后的正式 Player/Bundle 未回读；BattleBlockItem 安卓不显示的根因仍未确定。PortableApps 重启后的名称显示、启动器运行及 APK 在模拟器中的安装/运行也未得到后续确认。
<!-- END automation:ta date:2026-12-02 layer:INDEX -->
