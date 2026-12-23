<!-- BEGIN automation:ta date:2026-12-15 layer:REFERENCE -->
# TA 表现逻辑热更新边界参考｜2026-12-15

> 类型：REFERENCE；适用范围：Unity HybridCLR 或类似 AOT + 热更程序集的表现层架构评估。方案有效性取决于目标工程的加载顺序、序列化契约和平台支持；本页给出可迁移的分析方法，不形成新的强制规则。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-15.md)、[ProjectACGMain 证据](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-15.md)。Timeline 资产契约、职责与资源验证参照[Timeline CORE](../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-CMP-01`、`TML-ARC-02`。

## 1. 适用场景

当 Timeline 轨道、角色渲染控制或灯光策略经常更新，但这些类型目前位于不能热更的 AOT 程序集时，用于评估迁移边界。目标不是把目录整体搬家，而是区分稳定的序列化/渲染接口与易变的表现策略。

## 2. 前提与依赖

确认客户端实际加载的热更 DLL、HybridCLR 配置、AOT/HotFix 引用方向、所有 Prefab/Scene/Timeline 资源引用和加载时机。把每类功能拆为类型定义、序列化字段、渲染执行、业务选择策略、资源参数和 Editor 工具；逐项记录调用者、消费者、程序集依赖、性能热点及回退版本。

## 3. 实现或排查步骤

1. 先画出真实调用图：谁在何时加载类型，资源是否必须在热更 DLL 加载前反序列化，哪个 AOT Pass/RendererFeature 直接引用具体组件。
2. 将稳定底层能力与易变决策拆开：Renderer 缓存、相机回调、MaterialPropertyBlock 写入、稳定参数结构可保留在 AOT；具体场景选灯、角色选择、事件处理和表现策略可评估放入热更层。
3. Timeline 类型迁移要保留旧资产能识别的序列化身份或提供兼容迁移。一个过渡方向是在 AOT 定义稳定接口/事件与数据结构，由热更程序集注册实现；AOT 不能静态引用尚未加载的热更具体类型。
4. 对底层渲染组件先检查反向依赖。若 AOT RendererFeature/Pass 直接遍历某个 AOT MonoBehaviour 实例，先把消费者改为面向 AOT 接口/Registry，再让热更组件实现/注册；否则直接移动会切断调用链。
5. 分阶段迁移，从用户明确关注的功能切片开始；每阶段单独构建基础包、加载新 DLL 与资源并验证旧资源可用，再决定是否扩大到其他表现模块。

## 4. 风险与不适用边界

- HybridCLR 是否支持某种类型只是平台能力的一部分；项目的 DLL 白名单、预热、资源加载时序和跨程序集注册才决定实际可否热更。
- 热更解释执行可能增加逐帧 Mixer、Renderer 遍历或材质参数写入成本；启动时间、内存和真机性能需测量。
- 迁移 `TrackAsset`、`PlayableAsset` 或 `MonoBehaviour` 会触及现存 Prefab/Timeline 的程序集类型身份；保留 `.meta` 不能自动解决程序集变更兼容。
- 目录中也可能包含 RendererFeature、RenderPass 或底层回调，不适合不分类直接迁移。
- 独立 `表现程序集` 只是候选架构，未证明所有 TA 功能均能热更，也不能替代旧客户端/新资源兼容测试。

## 5. 验证与回退

先用最小样本核对程序集加载顺序、旧 Prefab/Timeline 反序列化、Clip 数据和绑定；再覆盖播放/暂停/Seek/Stop、场景切换、缺失 DLL 与资源版本回退。对移动端热点用相同场景比较 AOT 与热更运行的 CPU、内存、启动时间和错误日志。失败时保留旧 AOT 类型/资源兼容路径，按迁移批次回退，不删除原序列化类型直到旧资产验证完成。

来源：[ProjectACGMain 架构分析](../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)。该会话只读分析，没有执行程序集迁移或热更运行测试。
<!-- END automation:ta date:2026-12-15 -->
