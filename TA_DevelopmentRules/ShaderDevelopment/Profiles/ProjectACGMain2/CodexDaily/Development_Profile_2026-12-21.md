<!-- BEGIN automation:ta date:2026-12-21 layer:PROFILE -->
# ProjectACGMain2 Bloom 来源权重与 VFX MRT 方案｜2026-12-21

> 类型：PROFILE；对象为当天转录讨论的 ProjectACGMain2 定制 URP。当天为源码分析与设计讨论记录；日报没有重新检查源码、修改管线或进行设备测量。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-21.md)、[Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. 现有 Scene / Character / Effect Bloom 权重

来源：[Bloom 来源权重会话](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)。

- **项目现状报告**：一套 Bloom 金字塔在亮部提取后使用 Scene、Character、Effect 三组权重；三组共享 Threshold、Intensity、Scatter、Tint、模糊和金字塔。
- **来源分类**：Scene 是未被角色 Mask 覆盖、也未从特效捕获中扣除的剩余颜色。Character 依赖正常 Forward 同步写出的公共 MRT Mask。Effect 由 effectBloomLayerMask 选 Layer，并用支持的 Forward LightMode 绘制到 HDR 捕获图；分类依赖 Layer/Pass，不是 Shader 名称白名单。
- **启用条件报告**：Use Source Weights 开启但三组权重没有单独 Override 时，有效值都是 1；相等权重会跳过角色 Mask/特效捕获的额外路径。因此截图中的配置仍按普通 Bloom 工作，不产生该分离路径成本。
- **Effect 捕获成本报告**：当 Effect Weight 真正独立时，现有方案分配全分辨率 RGBA16F 特效图并重绘选中特效，再于 Bloom 提取时采样。粒子、透明过绘和高 MSAA 会增加带宽/绘制成本。会话没有目标设备 Profiler 数据，不给出毫秒值。

## 2. 用正式绘制 MRT 写 HDR 特效贡献：设计候选

用户询问能否让可控 VFX Shader 正式绘制时顺带输出 HDR 贡献，以带宽和 Shader 接入换掉重复绘制。当天给出方案讨论，未修改管线或 Shader。

- **所需数据**：只有 0–1 覆盖 Mask 不足以复现当前独立权重计算；需要特效独立 HDR RGB 贡献，才能把场景/角色底图与特效亮部拆开，避免透明或加色特效把背后的颜色一起按 Effect Weight 缩放。
- **建议附件**：保留相机颜色和角色 Mask，增加全分辨率 RGBA16F 特效 HDR 附件；正式 Forward 绘制时清黑并写入特效贡献，Bloom 直接消费，移除后处理阶段的第二次 DrawRenderers。
- **混合兼容**：Alpha、预乘 Alpha、加色、Alpha Clip、自定义混合、折射和模板遮挡的贡献公式需要逐类验证。只有所有目标 VFX Shader 和质量版本都正确输出，才有完整覆盖。
- **成本取舍**：MRT 方案能省重复顶点处理和透明重排，但不会移除 HDR 附件的清零、片元写入、MSAA 和带宽成本。独立附件会令主绘制最多绑定相机色、角色 Mask 和特效 HDR 三个颜色目标；打包进角色 Mask 会增大其格式和写带宽。
- **验证边界/回退**：这是候选方案，没有编译、画面、移动 GPU 性能或附件格式兼容证据。先保留现有 Layer 捕获作为基线；仅在目标机 Profiler 证明重复捕获是热点、且 VFX 接入清单完整时再评估替换。

<!-- END automation:ta date:2026-12-21 -->
