<!-- BEGIN automation:ta date:2026-12-21 layer:PROFILE -->
# RenderDoc Bread / BreadFrames 分析功能 Profile｜2026-12-21

> 类型：PROFILE；对象为当天转录提到的 RenderDoc Bread / BreadFrames 本地工具。功能、路径和验证状态来自当天对话，本次日报未检查工具仓库或便携目录。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-21.md)、[GPU Shader 指标来源参考](../../../references/CodexDaily/Development_Reference_2026-12-21.md)、[ToolDevelopment 模块入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. RDC 回放、GPU 时间与报告

来源：[BreadFrames 会话](../../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)。

- **项目事实/现象**：会话报告 RdcBread 主界面新增 RDC 拖入、多文件/粘贴、重复项处理、项目窗口多帧分析和事件耗时显示；报告同时生成 report.md、index.html、results.json 与按帧拆分的数据。应用包名可用于目录归类，缺失时回退到 RDC 名称。工具路径和 GPU 型号放进设置页，可保存并在重启后恢复。
- **根因/取舍**：要将抓帧回放的事件 GPU 时间与 MOC/RGA 指标并列查看，但两者来源不同。回放时间属于 Draw/Dispatch 整体；厂商周期、ISA、寄存器和 FP16 比例属于离线编译器结果。
- **项目验证证据**：助手回复报告 Integrated 版 RdcBread 已编译；48 项自动化测试通过，Sony RDC 的本机回放 67/67 个事件计时成功。另一条设备回放报告称 Sony 远程回放 269 个绘制事件取得 GPU 计时；MOC 分析 52 个 Shader 成功、RGA 成功 51 个，1 个 Shader 因重复精度声明失败。这些是会话报告，不代表日报复跑。
- **计时示例与边界**：会话报告 EID 488 在本机回放为 0.651264 ms；Sony 远程回放为 1.61151 ms、占比 6.26%。本机回放时间属于电脑 GPU，远程回放时间来自 Sony 手机回放。后者仍不是游戏实时场景的完全等价测量；Shader 级归集也不能拆成单独 VS/FS 毫秒。
- **未验证项/回退**：本次没有运行 Integrated 版或复测报告一致性。保留原 RDC 与结果 JSON；离线分析失败时应报告失败项，不把失败当作零周期或零指令。

## 2. Mali 与 AMD 分析器接入

- **Mali Offline Compiler**：会话后段报告 MOC 2026.7 已加入个人便携候选版，可自动发现路径并读取 26 种 Mali GPU 型号；Sony RDC 上针对 Mali-G78 的一轮分析报告 62 个 Shader 成功并生成 84 条变体记录。之后另一轮 Sony 回放报告有 52 个 Shader 的 MOC 分析记录。MOC 指标是目标 Mali 的静态估算，不能代表 Sony Adreno 的原生 ISA 或毫秒耗时。
- **Radeon GPU Analyzer**：会话报告 RGA 2.15.1.16 放入本地便携目录，使用合成 SPIR-V 对 gfx1100 验证生成 6 条 ISA 指令及资源数据；对 Sony RDC 的另一轮报告有 51 个成功、1 个失败。RGA 结果属于 AMD 目标静态编译，Sony Adreno 回放不改变这个目标含义。
- **许可边界**：转录先记录 Arm 再分发许可未核实，之后报告了个人便携目录中的 MOC 文件。个人副本状态与对外分发权限不是同一结论；当天没有最终许可核查证据。

## 3. Unity Shader 源码离线分析仍在继续

来源：[Unity Shader 离线分析进度](../../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)。

- **目标**：用户要求将 Unity .shader/.compute 直接拖入 RdcBread，解析 LOD、Pass、Keywords 和阶段，调用 Unity 编译，再接入 Mali/RGA；支持批量、修改前后对比和 Markdown 报告。
- **已报告的进展**：Unity 2022.3.62f3 的 API 探针能编译 Android Vulkan/GLES3 变体；助手随后报告实际编译出 Android VS/FS/CS，并报告 Chara_Brow_V2.shader 在 LOD 300/100 各有两个 Pass 的编译结果。比较处理顺序调整到指令和厂商分析之后。
- **未完成或证据不足**：会话最后的进度仍在处理 SRP 包/include 解析、编译阶段拆分、对比配对和报告完整调用链；.compute 的压缩 Vulkan SPIR-V/SMOL-V 解码及逐 kernel 分析仍列为未完成。未见当天完整的批量成功矩阵、前后版本差异报告和最终 Markdown 文件验收。先前报告的 URP include 缺失与之后单个 Shader 编译成功并不等于所有依赖解析已解决。
- **验证边界**：小型测试 Shader 编译、单个项目 Shader 编译、UI/adapter 单元测试、完整多文件端到端处理是不同证据。把每个 Pass/变体/阶段的编译失败保留在报告中，避免静默漏项；最终需另验 .compute、Vulkan/GLES3、批量、对比配对和 Markdown 输出。

<!-- END automation:ta date:2026-12-21 -->
