<!-- BEGIN automation:ta date:2026-11-28 layer:PROFILE -->
# ProjectACGMain2 变体日志、设备连接与贴图导入记录｜2026-11-28

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`；会话报告使用 Unity `2022.3.62f3` 的编辑器路径。可迁移的工具流程见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-28.md)；Shader 变体含义见 [Shader REFERENCE](../../../../ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-28.md)。以下设备、菜单、配置资产和贴图状态只来自当天会话报告，本次日报未打开 Unity 或重读项目源码。

## 1. MuMu 与 Memory Profiler

来源：[01a22002-4212-7c61-a86a-3cf0dc021043](../../../../../VA_Worlk_memory/sessions/01a22002-4212-7c61-a86a-3cf0dc021043.md)，北京时间 10:35–11:24。

- 会话报告第一次看到的设备序列号为 `56261FDCR0037L`、型号 `Pixel 10`；随后 ADB 列表一度为空，执行 Unity embedded ADB 的 `adb connect 127.0.0.1:7555` 后恢复为 `127.0.0.1:7555 device model:PJJ110`。
- Memory Profiler 中应从 `Local → Devices` 选择设备；`10.0.33.46` 是 Direct Connection 地址，不能当成已经通过 ADB 连接的 MuMu 设备。
- 目标设备需要安装并运行带 `Development Build` 的 Android Unity 包。仅 ADB 在线而游戏未启动时，菜单可能仍只显示 Editor。
- 读取约 6 分钟时会话检查到 Unity 进程约占 4.1 GB、仍响应但 CPU 变化很小；报告把它归为大型 Memory Profiler 快照处理或可能卡住的候选，建议先短暂观察、必要时按一次 `Esc`，没有结束进程。没有完成快照采集或确认最终根因。

## 2. Shader 变体日志追踪器

来源：[01a2219f-1665-7ea3-845c-613d86d14977](../../../../../VA_Worlk_memory/sessions/01a2219f-1665-7ea3-845c-613d86d14977.md)，北京时间 18:07–18:08。

- 配置资产报告为 `Assets/Editor/TA_Tools/TA/ShaderVariantCollect/ShaderVariantLogTrackerConfig.asset`；入口为 `TA_Tools → TA → Shader变体日志追踪器`。
- 使用方式：启用追踪器，将 Shader 对象加入列表或输入名称（示例 `Effects/NBShader`），只保留目标项，勾选独立 txt 输出后构建。当前配置报告为已开启追踪和文件输出，共 15 个 Shader，包含 `Effects/NBShader`、`Valkyria/Scene/BaseLit`。
- 名称筛选是包含匹配、不区分大小写；输出目录报告为 `Client/Logs/ShaderVariantReports/`，其中 `ShaderVariantBuild.txt` 记录保留变体/Pass/关键字/数量，`ShaderVariantStripping.txt` 记录剔除原因。
- Jenkins/batchmode 需要设置环境变量 `SHADER_VARIANT_LOG_TRACKER=1` 并同步配置资产；只有真正触发编译回调才会产生日志，命中缓存可能没有新记录。当天没有执行构建。

## 3. PSD 贴图与 AB 状态

来源：[01a22225-e986-7b70-8831-6de71586f512](../../../../../VA_Worlk_memory/sessions/01a22225-e986-7b70-8831-6de71586f512.md)，北京时间 20:34–20:35。

- 目标资源为 `tex_MSE_planet_human_d.psd`。会话报告称其按普通 `TextureImporter` 导入，Android 和 iPhone 的最大尺寸均为 `1024`，格式为 ASTC 6x6；手机加载的是 Unity 导入后的纹理数据，不需要解析 PSD。
- 该资源 `.meta` 的 `assetBundleName` 报告为空；因此不能从这一个字段确认它已直接分配到 AB。是否被 AB 或其他资源系统收录仍要看项目构建流程、收录清单和材质引用。
- 没有重新运行 AB 构建、检查包体清单或在手机加载该纹理；当前只确认导入设置和手机格式具备条件。

## 4. 与 Shader 报告工具的项目边界

- 角色 `_DEATH_ON` 和 `ES_AdvancedParticle` 的具体报告数字、Shader 路径与变体清单归入 [Shader Profile](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-28.md)，本工具 Profile 只记录如何获取日志和判断证据层级。
- MuMu 设备连接、Memory Profiler 快照、Shader 日志触发、AB 收录和手机纹理显示分别属于设备、编辑器、构建和资源系统；一个环节通过不能替代其他环节的验收。

## CORE 候选

- 无。Unity 菜单、配置资产、设备端口、包路径、纹理格式和当前 Shader 列表都是 ProjectACGMain2 的项目事实；跨项目方法仅留在 Tool REFERENCE。

## 未验证项与回退

- 需要在该 checkout 中重新打开 Unity，验证 `127.0.0.1:7555` 的设备出现在 Memory Profiler、Development Build 可附加、快照能完成并可读取；如再次卡住，应保留 Editor.log 和快照上下文。
- 需要用同一构建编号确认日志追踪器真正产生 Build/Stripping 文件，并区分缓存命中、收集记录和最终包体。
- 需要运行 AB 构建，检查 `tex_MSE_planet_human_d.psd` 的实际包名、依赖和手机材质加载；回退时只恢复该资源的导入/收录设置，不删除 PSD 源文件。

<!-- END automation:ta date:2026-11-28 layer:PROFILE -->
