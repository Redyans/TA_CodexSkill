<!-- BEGIN automation:ta date:2026-12-25 layer:PROFILE -->
# RenderDoc / BreadFrames 开发记录｜2026-12-25

> 类型：PROFILE。来源仅为指定会话导出；编译、测试、安装目录检查和 RDC 操作均为会话报告，本自动化未重新运行。源码根报告为 `G:\renderdocChange`，当前聊天工作目录 `G:\WinTool` 不能代替源码根。

来源：[01a28734-7a71-7340-a19c-46d9584804de](../../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)，窗口 M468–546 / 11:26–23:59；M468 环境规则及 M474、M546 交接摘要不作新增技术证据。可迁移方法见 [工具参考](../../../references/CodexDaily/Development_Reference_2026-12-25.md)。

## 1. Android GPU Layer 配置失败与会话失效分开处理

### 项目事实/现象

M471 报告设备为小米 `25010PN30G`、Android 16/API36，应用可调试，但 ADB 为 shell、`ro.debuggable=0`。`enable_gpu_debug_layers`、目标包、Layer 包、Vulkan/GLES Layer 与 verified 全为 0，随后出现 `Failed to inject using JDWP` 和 `Debug layer configuration failed`。

另一个问题是事件树已有 GPU 计时，Bread AI 却只取得单个事件；日志为 `The frozen capture session changed before the Bread tool started`（M486、488）。这不是 Shader 编译错误，也不是手机必然不支持计时。

### 根因

前者会话定位在 GPU Layer 设置写入/读回阶段，并建议小米开发者选项中检查 USB 调试（安全设置）与授权；没有设置调整后成功复测证据，不能把安全开关缺失作为已独立验证的唯一原因。后者为查询前 Replay 会话已经替换，防止旧 RDC 的 EID/耗时被套到新捕获。

### 项目约束或修正

GPU Layer 配置与 JDWP 回退分别留日志。AI 查询保持当前 RDC、回放设备及会话稳定；切换后重新采集，不放宽会话校验。GPU Duration 对整个 Draw/Dispatch 有效，父节点是聚合值，不能直接用来归因单独片元阶段。

### 验证证据与未验证项/回退

M483 给出 BreadFrames 操作路径：刷新设备 → 选择手机回放 → 更新选中行 → 确认设备型号 → 勾选 GPU 计时 → 开始分析。仅输入 `.shader` 无法生成 GPU Duration。M489–490 提出的远程断连、捕获关闭与 HTTP400 调查，在窗口后续没有完整根因闭环，不能称已修复。

## 2. 静态报告可读性与耗时筛选

### 项目事实/现象

用户无法理解短指纹。M476 说明它是编译 SPIR-V 产物 SHA-256 前 12 位：`ec53a9af2732` 对应示例编译编号 1、vert、Unnamed Pass 0；`3ee2c7655676` 对应编号 7、vert、PlanarShadow。编号为报告内部编号，静态占比是指令数量比例，不是 GPU ms。

### 根因与项目修正

报告只强调机器关联键，缺少人可读上下文。M480 报告三个表均增加来源文件、LOD、`Pass / Kernel`、阶段、入口和指纹；同产物多个 Pass 用 `/` 合并。改动为 `frame_analysis` 脚本，无需因此重编 C++；旧报告需要重新生成，正在运行的工具需重新载入脚本。

M499 完成 Development 构建：事件列表 `Duration`、`GPU(ms)`、`GPU(%)` 点击升降序；Shader 表支持耗时、占比和指令数排序；视图为全部、Shader、渲染模块/Pass。模块包含 Draw/Dispatch/Clear/Copy/Resolve/Mipmap/Present/Render Pass/加速结构，支持 `ms>0.5`、`percent>=10`、`gpu%<1`。缺失计时显示“—”，父子聚合提示重叠。新模块字符串误走通用格式化模板导致首次链接失败，改为直接 `rdcstr` 转换后继续构建（M496）。

### 验证证据

报告脚本测试 53 项通过（M480）；Development 编译 0 警告/0 错误，翻译完整性检查通过（M499）。此阶段尚无真实 RDC 界面交互验收。GPU ms 的 VS/PS 关联仍重叠，不是阶段独占计时。

### 未验证项/回退

脚本已报告同步到便携 `frame_analysis`，本自动化未打开旧/新 HTML。出现错名或重复统计时，可回退脚本与 UI 二进制并重新生成报告，不改原始抓帧。

## 3. 真实 Shader 名称多选、去重与 UI 修正

### 项目事实/现象

用户希望直接选择 `Chara_Cloth_V2` 等名称并查看合计。初版已有排序/分类，但后来报告菜单复杂、文本重叠及点击闪退（M526、530）。

### 根因

M528 的大厅 RDC 有 141 个 Shader 资源，但可读名称在关联 OpenGL Program 上；直接读 Shader 只得到 `Shader 1517` 这类编号。旧菜单逐事件切换回放开销不必要，现有索引已覆盖 149 个绘制/派发。布局重叠被观察到，闪退唯一根因没有复现确认。

### 项目约束或修正

名称索引绑定当前捕获，列表只显示短名并合并同名；支持搜索、多选、分类、排序。多选保留使用任一选中名称的事件，GPU 合计按 EID 去重；事件树保留 Pass 层级。移除打开菜单时逐事件回放扫描，筛选保持当前回放位置；统计放底部而非挤入每个名称。

### 验证证据

M532–534 报告大厅 RDC 副本：Hair 6 draw、Brow 4 draw，联合为 10；连续开关/清除 15 轮未闪退、回放位置不变。125% 缩放无重叠，150% 检查在 M533 仍表述为接下来进行，不能据此宣布两档均已验收。M534 报告新版已替换，原始 RDC 与副本哈希一致。

### 未验证项/回退

原闪退根因仍未定。只在该 RDC 的测试不能证明所有 API、捕获、语言与 DPI。短名可读性不替代内部资源身份；故障时恢复旧程序和索引策略，保留原快照。

## 4. Release 交付与组件兼容

### 项目事实/现象

用户指定替换 `G:/Connect/Working-Software/PortableApps/PortableApps/RenderDocBread-1.46.151-151c-MuMu-Snapshots`，要求保留快照。标准 Development EXE 被占用，先使用独立候选目录（M513–515）。

### 根因与修正

- 直接运行仓库便携构建脚本会改写另一份 EID 基线；改走隔离 Release 构建（M516）。
- Release 缺少 Breakpad 三个库，补建后核心完成优化链接（M517–518）。
- 捕获修复位于 `BreadCapture.dll`，只换 UI 不足；主程序及两个 DLL 一并构建（M519–521）。
- 旧版两个文件与另一目录硬链接，采用独立文件替换，避免联动修改副本。
- 新 DLL 标识与现有四个 Android 助手包不一致，按原助手版本重建；17 个 Shader 语言服务文件报告校验通过（M522–523）。

### 验证证据

M525：Release 成功、6 组共 51 项断言通过，程序文件合计减少约 97 MB。旧程序备份在 `G:/renderdocChange/output/local-updates/shader-filter-20261225-1823/previous`。快照核对为目录及可读取文件大小、修改时间一致，不等于全部快照内容哈希验证。正式版当时因管理员权限限制未启动或连手机复测；晚间 M534 是后续独立的 UI 副本测试证据。

### 未验证项/回退

设备助手兼容、连接手机和全部捕获路径没有发布后闭环；按备份恢复成套二进制，避免 UI/注入/助手混版。未经本轮读取的安装包不作为当前有效交付链接。

## 5. 午夜前尚未完成：共享计时、统计和 Nsight

M539 说明 `GPU(ms)` 与 `GPU Duration` 同源于 `GPUCounter::EventGPUDuration`，示例 1.867 ms 与 1888.256 μs 是两次独立采集，约 1.14% 波动，不是两类耗时。

M542 实际大厅回放只提供 GPU 时间，没有 VS/PS Invocations 等管线统计；报告原因包括 GLES 回放缺少统计扩展，并检测到 NVIDIA Nsight Perf SDK 缺失。它们是不同支持条件，接入 NVIDIA SDK 不能被视为手机计数器必然恢复。

用户 M543 要求统一 ms、两窗口共享采集、接入 SDK、增加顶点/三角形/Draw Call 统计。M545（23:55）仅报告当前两窗口各自采集，计划按当前 RDC 共享并保留手动重采；提交顶点数与真实执行次数分开，不可靠三角形数显示“—”。截至午夜没有后续构建、发布和端到端验收消息；不纳入次日完成结果。

## 6. 规则候选

计时会话身份、事件并集去重、缺失值及控制面名称分层均保留项目经验。发布闭包与验证层级引用 `TOOL-CMP-01`、`TOOL-VAL-01`～`03`；不新增同义 CORE，正式 CORE 未修改。

[本日总览](../../../../Codex_Development_Digest_2026-12-25.md)
<!-- END automation:ta date:2026-12-25 layer:PROFILE -->
