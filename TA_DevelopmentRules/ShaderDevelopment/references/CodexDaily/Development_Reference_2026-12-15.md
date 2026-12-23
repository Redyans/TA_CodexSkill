<!-- BEGIN automation:ta date:2026-12-15 layer:REFERENCE -->
# LOD、变体与渲染阶段参考｜2026-12-15

> 类型：REFERENCE；适用范围：URP Shader LOD/变体管理及后处理时序评估。迁移前按目标工程、Unity/URP 版本和平台复核；本页总结可复用的分析与验证方法，不定义强制规则。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-15.md)、[ProjectACGMain 证据](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-15.md)。行为保真、Pass 和变体验证引用[Shader CORE](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-03`、`ARC-04`、`VAL-02`、`VAL-03`。

## 1. 适用场景

在同一 Shader 中维护高低质量 LOD、预热集合和构建清单，或需要让某类绘制跳过景深但继续参与后续 Bloom/调色时使用。前一类关注“最终选择哪档、实际编译什么”；后一类关注“目标事件位于哪些后处理之间”，不能只看 Render Objects 的名称。

## 2. 前提与依赖

先列出每档功能、材质与 Pass 契约、`maximumLOD` 写入者、所有 SVC/JSON 集合的职责，以及 Renderer Feature 的 Render Event。区分预热集合与精确构建白名单。对后处理插入方案，读取目标 URP 实际执行顺序、当前颜色/深度附件、MSAA 与相机路径；确认用户需要跳过或参与的每一个效果。

## 3. 实现或排查步骤

### 3.1 分档恢复光照功能

当低档裁掉高成本效果但高档也意外失去原有表现时，从版本历史定位精确实现，限定改动到目标 LOD/Pass；不要用“看起来接近”的简化公式代替旧 BRDF。修复时要在目标高质量 LOD 恢复原有 BRDF 路径，同时保持低档功能边界；若未增加新变体，不应无依据扩充预热集合。实际选档仍由运行时 `maximumLOD` 决定。

### 3.2 让预热集合与清单按完整变体签名对齐

把 Shader、Pass 类型和完整 Keyword 集合归一化为签名，再逐项比较 SVC 与 JSON；核对前后声明总数、重复项和目标外条目。变体删减要同步检查 Shader 代码、SVC 和清单，但不要顺手改运行时画质选择。静态签名一致只能证明清单一致，不证明目标平台编译、保留或运行时选档正确。

### 3.3 将清晰绘制放在目标后处理阶段

`AfterRenderingPostProcessing` 在 DOF 之后绘制，因此对象可保持清晰；但对象不会参与此前的 DOF，也不会参与后续 Bloom、Tonemapping、Color Grading。若需求是“跳过 DOF、继续参与 Bloom/调色”，需在目标管线确实存在的 DOF 之后、Bloom/最终合成之前增加绘制点，并明确颜色目标、场景深度保留、透明队列、Layer 与深度状态。自定义 `PostProcessPass` 插入是管线修改，先用单一机位和代表特效验证，再决定是否推广。

## 4. 风险与不适用边界

- LOD 源码声明不会自动改变运行时 LOD；SVC 预热不等于构建白名单，清单计数也不能代替签名核对。
- 低档移除的 Shadow、ShadowMask、AO 或反射可能属于有意画质差异。恢复高档功能时不要无意恢复低档计算或扩大变体。
- 自定义后处理阶段会影响渲染目标切换、深度保留和 MSAA；移动端带宽/最终 Blit 代价没有静态通用结论。
- 绘制在后处理之后时颜色域、HDR 高亮和发光外观可能与场景不同。无实测不能断言自定义插入比 Render Objects 更快。

## 5. 验证与回退

分开验证：各 LOD 与 Pass 编译、对应材质/场景画面、真实 `maximumLOD` 选择、SVC/JSON 签名、目标 Player/平台保留；后处理方案还需验证景深后清晰度、深度遮挡、Bloom/调色、MSAA、无 DOF 分支及移动端 Frame Debugger/Profiler。用同输入保留原实现作为 A/B；回退时只恢复目标 LOD 或新增绘制入口，避免回退无关清单。

来源：[草地/水体会话](../../../../VA_Worlk_memory/sessions/01a26eb9-dfd9-7bb1-8117-5b26fd8eb13b.md)、[抽卡渲染时序会话](../../../../VA_Worlk_memory/sessions/01a27992-692b-7a83-b0a3-724192f1b187.md)。高光编译为会话报告；后处理插入和性能比较仅为源码分析/设计建议，未实现或真机测量。
<!-- END automation:ta date:2026-12-15 -->
