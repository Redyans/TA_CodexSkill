<!-- BEGIN automation:ta date:2026-11-28 layer:INDEX -->
# TA 开发经验日报｜2026-11-28

- **日期范围**：北京时间 2026-11-28 00:00（含）至 2026-11-29 00:00（不含）。
- **来源筛选**：扫描指定 `sessions` 目录 233 份 Markdown、1,956 个实际消息小节；14 份文件含窗口消息，共 114 条。逐条将 UTC 时间戳转换为北京时间，解析错误 0；排除本自动化会话 2 条和 11 条纯仓库规则/环境注入后，13 个技术会话共 101 条消息用于整理。跨日会话只使用窗口内消息。
- **标题与事实边界**：来源没有可靠的独立会话标题，按会话 ID 标识。项目路径、代码/材质/构建报告、设备状态和修改结果均是会话中报告的事实；本日报只读取指定 `sessions`、输出规则和既有日报模板，没有读取项目源码、构建压缩包或 Unity 工程，也没有重新运行 Unity。
- **覆盖主题**：ProjectACGMain2 Shader 变体阶段限定、BaseLit/Chara_V2/ES_AdvancedParticle 变体治理、Billboard 自发光与 Planet 移动端过曝排查、URP UberPost 与 `_DEATH_ON` 构建证据、Shader 变体日志追踪器、MuMu/Memory Profiler 连接、iOS 崩溃日志获取，以及 PSD 贴图进入 AB 和手机纹理设置。

## 产出

| 层级 | 文档 |
| --- | --- |
| ShaderDevelopment REFERENCE | [Shader 变体阶段限定、效果保真与构建证据参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-28.md) |
| ShaderDevelopment PROFILE | [ProjectACGMain2 Shader 变体与移动端材质排查记录](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-28.md) |
| ToolDevelopment REFERENCE | [Unity/移动构建与调试工具链参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-28.md) |
| ToolDevelopment PROFILE | [ProjectACGMain2 变体日志、设备连接与贴图导入记录](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-28.md) |

只新增本日报所属的 4 份 Markdown 及配套 `.meta`，未修改 CORE、模块入口、其他日期文档或项目源码；没有新建开发模块。

## 来源会话

- [01a22002-4212-7c61-a86a-3cf0dc021043](../VA_Worlk_memory/sessions/01a22002-4212-7c61-a86a-3cf0dc021043.md)：MuMu ADB 与 Unity Memory Profiler 目标识别、Development Build 前提和主线程忙碌提示。
- [01a22015-97c1-7f81-8b07-34e56db01239](../VA_Worlk_memory/sessions/01a22015-97c1-7f81-8b07-34e56db01239.md)：BaseLit 光照/实例化变体、Shadowmask 与方向性 Lightmap；HairV2、FaceV2 和 Outline 关键字核对。
- [01a22064-1dd9-75c1-8ea6-4bd97a546fbe](../VA_Worlk_memory/sessions/01a22064-1dd9-75c1-8ea6-4bd97a546fbe.md)：`ES_AdvancedParticle` 变体清理、ASE 代码分层、曲面细分与阴影残留移除。
- [01a220da-5f1b-7a52-affe-f9cd72f9ab5f](../VA_Worlk_memory/sessions/01a220da-5f1b-7a52-affe-f9cd72f9ab5f.md)：Billboard 自发光、阶段限定 pragma、AlphaTest 与 HairV2 材质关键字核对。
- [01a220fa-8178-7b31-bba1-bb0eae90ef50](../VA_Worlk_memory/sessions/01a220fa-8178-7b31-bba1-bb0eae90ef50.md)：`shader_feature_fragment` 与 `shader_feature_local_fragment` 的作用域差异。
- [01a2211a-e1b6-7681-a70a-a2f216f30c92](../VA_Worlk_memory/sessions/01a2211a-e1b6-7681-a70a-a2f216f30c92.md)：Chara_V2 普通 GPU Instancing 清理、DOTS 保留和 BaseLit 附加灯/死亡变体核查。
- [01a22128-9716-7c50-874e-830a5934e58f](../VA_Worlk_memory/sessions/01a22128-9716-7c50-874e-830a5934e58f.md)：未发布 iOS 游戏的 `.ips` 崩溃日志获取、dSYM 和 Windows/Mac 边界。
- [01a22192-b429-7d80-b8c6-d82e054ff545](../VA_Worlk_memory/sessions/01a22192-b429-7d80-b8c6-d82e054ff545.md)：URP 14 UberPost 变体含义、收集组合和角色 `_DEATH_ON` 构建证据。
- [01a22194-7288-7bf1-8045-47cdcdee362d](../VA_Worlk_memory/sessions/01a22194-7288-7bf1-8045-47cdcdee362d.md)：报告 947 中 `_DEATH_ON` 保留/剔除记录统计及去重口径。
- [01a2219f-1665-7ea3-845c-613d86d14977](../VA_Worlk_memory/sessions/01a2219f-1665-7ea3-845c-613d86d14977.md)：指定 Shader 变体日志追踪器的菜单、筛选和输出文件。
- [01a22200-a854-7530-a8e8-4bd7661ac394](../VA_Worlk_memory/sessions/01a22200-a854-7530-a8e8-4bd7661ac394.md)：`ES_AdvancedParticle` 构建报告的 322 个唯一组合与 27 组本地关键字。
- [01a2221b-85f7-7e61-bf4b-60ed91e24087](../VA_Worlk_memory/sessions/01a2221b-85f7-7e61-bf4b-60ed91e24087.md)：Pixel 10 Android 16 上 Planet 画面发白的设备取证与材质/Shader 过曝候选。
- [01a22225-e986-7b70-8831-6de71586f512](../VA_Worlk_memory/sessions/01a22225-e986-7b70-8831-6de71586f512.md)：PSD 贴图导入、Android/iPhone ASTC 设置和 AB 名称状态。

## 未验证项

- BaseLit、Chara_V2、HairV2、FaceV2 和 `ES_AdvancedParticle` 的变体或源码改动没有完成目标 Unity 编译、代表材质画面对比、Player/Bundle 变体回读和设备性能验证；普通 GPU Instancing 删除后也未做场景回归。
- `ES_AdvancedParticle` 的 322 组合来自报告，Forward/DepthOnly 的实际编译程序与最终包体大小未重新测量；仍需确认运行时动态关键字、Alpha Clip 和深度表现。
- UberPost 的两份日志未记录该 Shader；9 条 `ShaderVariantsCollect.json` 记录不能代替最终包体确认。角色 `_DEATH_ON` 报告未标明目标平台，记录数也包含跨 Pass/阶段重复。
- Billboard 自发光仅完成源码和材质静态分析，未在 Unity 场景复现；磁盘材质与截图中的 Shader/开关状态不一致，需先确认实际资产。
- Planet 发白结论是设备截图、材质参数和 Shader 调用链支持的高概率候选；未确认图形 API、实时灯光、后处理或正确参考画面，也未上机复测建议的 Fresnel/环境光参数。
- MuMu 已能通过 `127.0.0.1:7555` 被 ADB 识别，但没有完成 Memory Profiler 快照采集；Unity 主线程忙碌提示是否最终完成未知。PSD 的 `assetBundleName` 为空，实际 AB 构建流程是否收录仍未确认。iOS 崩溃流程未用真实 `.ips`/dSYM 验证。

<!-- END automation:ta date:2026-11-28 layer:INDEX -->
