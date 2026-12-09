<!-- BEGIN automation:ta date:2026-12-02 layer:PROFILE -->
# ProjectACGMain 渲染与变体记录｜2026-12-02

> 类型：PROFILE；项目目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。以下事实来自指定 sessions 的 12 月 2 日消息；日报未检查项目源码、日志或构建产物。可迁移方法见[渲染分类与构建证据方法参考](../../../references/CodexDaily/Development_Reference_2026-12-02.md)；相关规则见 [Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-03`、`VAL-01`、`VAL-02`、`VAL-03`。

## 1. UberPost Android 变体日志与剥离模拟

来源：[01a235d8-437c-7c11-9d61-999cea257cfa](../../../../../VA_Worlk_memory/sessions/01a235d8-437c-7c11-9d61-999cea257cfa.md)，消息 1–24，16:21–16:59。

**项目事实/现象**：会话分析 Android 构建 `#1678` 的日志，报告 `UberPost` 有 1,152 条编译记录，去重后为 576 种关键字组合，每种出现两次。工程 Android 图形 API 设置同时列有 Vulkan 和 OpenGLES3；会话据此将重复记录解释为 API 编译差异，但日志没有给每条重复记录直接标明 API，仍需按构建日志进一步确认。日志还将 `ES_AdvancedParticle` 列入追踪名单，却没有该 Shader 的最终编译/剥离明细。

**根因/分析**：当前关心的功能组合包括无 Tonemapping、`_TONEMAP_ACES`、`_TONEMAP_CUSTOM`、Bloom 关闭与 `_BLOOM_LQ`。用户说明目标运行策略始终启用自定义 Tonemapping 和 Bloom。将 `_TONEMAP_CUSTOM` 或 `_BLOOM_LQ` 直接加入“命中即剔除”的黑名单会删掉目标功能需要的组合；应区分必须包含条件与禁止状态。

**项目约束或修正**：会话先按日志模拟加入 `_FILM_GRAIN`、`_DITHERING` 剔除，报告从 1,152 条记录降到 288 条；随后将 `_TONEMAP_ACES` 加入 UberPost 专用剔除配置，模拟从 288 降到 192 条记录、96 种不同组合。另有 SVC 白名单统计：`ES_AdvancedParticle` 有 322 种允许组合，但这不是该次 APK 的实际编译数量。规则修改和数量均是会话报告；日报未读取目标资产或重跑构建。

**验证证据**：会话使用所提供的构建日志及本地剥离配置做记录级模拟，未报告新的 Android Player/Bundle 构建，也未提供剥离后设备回读。现有项目变体裁剪和日志准入方法另见[变体裁剪与构建安全参考](../../../references/shader-variant-stripping-and-build-safety.md)。

**未验证项/回退**：还需确认运行时是否存在临时关闭 `_TONEMAP_CUSTOM`/`_BLOOM_LQ` 的路径，按 Pass 与 Vulkan/OpenGLES3 拆分记录，并重新构建回读最终结果。会话提到角色预览中的 ACES 路径可能受影响，应在启用该配置的平台和材质上复验；若出现缺失效果，回退专用剥离项并重建。尚无实测节省包体或运行时内存数据。

## 2. BattleBlockItem 安卓不显示诊断

来源：[01a236a4-246a-7252-8e59-347cd3d28584](../../../../../VA_Worlk_memory/sessions/01a236a4-246a-7252-8e59-347cd3d28584.md)，消息 1–12，20:04–20:20。

**项目事实/现象**：用户报告 `BattleBlockItem` 在安卓手机上不显示。会话对照截图与项目代码后报告：对象使用 World Space Canvas，由战斗相机投影；运行时将 Canvas `worldCamera` 绑定至当前战斗相机，层级归到 `Default`。独立 Gamma UI Renderer Feature 只筛 `UICamera` 和 UI 专用 Layer，因此该资源经战斗相机常规场景路径绘制。实际材质 Shader 是 `Valkyria/UI/GammaDefaultScene`，其场景 Pass 为 `UniversalForward`；材质名 `GammaUIDefault` 不等于 Shader 名。

**根因/项目约束或修正**：静态配置没有证明 Shader 是根因，也没有证明手机包内变体完整。World Space Canvas 的位置、朝向、深度遮挡、相机视锥、Layer、Canvas/子节点激活状态和运行时绑定均可能导致不可见。按会话的静态检查，当前不应将“没有走 UIRender”单独视为故障原因。

**验证证据**：相机/Canvas/Layer/Shader 与 Shader 清单均是会话报告的源码或资源检查；没有安卓设备运行、Frame Debugger/RenderDoc 抓帧或 APK 变体回读。

**未验证项/回退**：手机上先确认目标 Canvas 是否实际提交 Draw。无 Draw 时查激活状态、相机绑定、Layer 与视锥；有 Draw 但被挡时查世界位置、朝向与深度；有 Draw 但材质异常时再查 APK Shader 变体及纹理资源。当前根因未定，暂不依据静态清单更换 Shader 或改渲染相机。
<!-- END automation:ta date:2026-12-02 layer:PROFILE -->
