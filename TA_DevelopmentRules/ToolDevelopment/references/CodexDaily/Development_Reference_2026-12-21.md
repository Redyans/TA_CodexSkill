<!-- BEGIN automation:ta date:2026-12-21 layer:REFERENCE -->
# GPU Shader 指标来源与瓶颈判读参考｜2026-12-21

> 类型：REFERENCE；适用范围：从图形抓帧或 Shader 源码生成性能分析报告。迁移到其他 GPU、编译器和工程前，重新核对输入格式与目标架构。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-21.md)、[RenderDoc / BreadFrames Profile](../../Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-21.md)、[ToolDevelopment 模块入口](../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 适用场景

需要把抓帧事件耗时、Shader 指令或厂商离线编译器指标放在同一份报告中，并避免把静态 Shader 数字误说成真机的单阶段耗时。

## 2. 前提与依赖

先确认目标 GPU 厂商、架构、驱动、RenderDoc 捕获 API、Shader 阶段、入口和实际变体。离线编译器的 GPU 目标必须和报告明确对应；抓帧中出现的 Shader 变体不等于工程全部变体。

## 3. 实现或排查步骤

1. 以 RDC 中的 Draw/Dispatch 事件、Shader 阶段、入口和变体签名为采集单元。记录 Shader 哈希、Pass/阶段、关键词、后端和调用事件，避免只按 Shader 名称把不同变体合并。
2. 将设备回放计时作为整次 Draw/Dispatch 的 GPU 时间。它包含多个 Shader 阶段及固定功能、访存等工作；可以按事件关联 Shader 做热点排序，但不能据此宣称得到该 Shader 单独或 VS/FS 各自的毫秒数。
3. 对导出的 Shader 代码或字节码运行匹配目标 GPU 的离线编译器。报告厂商、核心型号、编译器版本、输入阶段和变体。Mali Offline Compiler 的周期、寄存器、占用率等是指定 Mali 核心的静态估算；Radeon GPU Analyzer 的 ISA 和资源统计是所选 AMD 目标的静态编译结果。
4. 对比修改前后结果时按 GPU 目标、后端、LOD、Pass、阶段、入口和完整关键词签名配对。未配对、编译失败或分析失败项目单独报告，不能以零值代替。
5. UI 与 Markdown 同时注明时间数据来源。若显示算术、Load/Store、纹理采样、插值等分项及瓶颈颜色，也注明它们来自哪个离线编译器、单位和聚合路径；分项周期可能并行，不应简单相加解释为总耗时。

## 4. 风险与不适用边界

- 电脑回放、手机远程回放和手机游戏原生运行不是同一环境。远程回放计时来自所选手机 GPU 的回放，但与游戏实时运行仍可能因回放驱动、工作负载和运行状态不同而有偏差。
- Mali 数据不能代表 Adreno 或 AMD；RGA 的 AMD ISA 不能代表 Adreno/Mali。以 Sony Adreno RDC 运行 MOC/RGA，只说明 Shader 被送去目标 Mali/AMD 架构作静态分析。
- SPIR-V/GLSL 操作数统计不等于厂商原生机器指令数。指令数、周期估算、GPU 占用与 DrawCall 毫秒不可混用。
- 只有被捕获并成功解码、编译的变体进入结果；不能将其描述为整个 Unity Shader 或 Player 的完整变体空间。
- 报告配对只能说明选定指标的差异，不足以单独证明画质保真或设备性能收益。

## 5. 验证与回退

用同一 RDC、Draw/Dispatch、Shader 哈希、阶段和目标核心重复分析，核对错误数、变体数、原始厂商报告以及 Markdown/HTML 数值一致。至少区分合成 Shader 测试、真实 RDC 回放、目标 GPU 静态编译和目标手机实时场景验收。接入结果异常时，先关闭厂商分析器或恢复原始捕获报告路径；保留失败状态与原始输入，避免静默替换估算值。

来源：[BreadFrames / RenderDoc 会话](../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)。当天答复报告了设备回放与静态编译的多项结果；此处没有重新运行分析器。
<!-- END automation:ta date:2026-12-21 -->
