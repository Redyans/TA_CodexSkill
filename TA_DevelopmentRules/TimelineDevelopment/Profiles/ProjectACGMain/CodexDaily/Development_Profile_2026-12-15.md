<!-- BEGIN automation:ta date:2026-12-15 layer:PROFILE -->
# ProjectACGMain TA 热更新架构记录｜2026-12-15

> 类型：PROFILE；对象为会话中的 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`。以下为会话报告的架构现状与建议；本次日报未读源码、未修改程序集，也未验证运行时热更。

导航：[总览](../../../../Codex_Development_Digest_2026-12-15.md)、[可迁移参考](../../../references/CodexDaily/Development_Reference_2026-12-15.md)、[Timeline CORE](../../../README_Tech_TimelineDevelopmentRules.md)。

## 1. 现有 `AOT/GameArt` 边界

来源：[会话](../../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)。

- **项目事实/现象**：目标目录为 `Assets/GameScripts/AOT/GameArt`。会话报告 HybridCLR/运行时热更程序集当前包含 `GameLogic.dll` 与 `GameProto.dll`；`AOT/GameArt` 修改需要基础包更新，已有热更 DLL 和资产参数仍可分别更新。AOT/HotFix 依赖方向意味着 AOT 不能直接引用热更程序集中的具体类型。
- **根因/约束**：Timeline `TrackAsset`/Clip/Mixer 类型和多个 Prefab/Timeline 资源绑定于现有 AOT 类型；表现组件也有 Editor、资源和渲染管线调用方。直接移动会触及程序集引用方向、反序列化和加载顺序。
- **项目修正建议**：方向为单独 `GameArt.dll`。会话统计 `GameArt` 共 160 个 C# 文件，其中初步建议分组如下：

| 模块 | 会话报告数量 | 方向/边界 |
| --- | ---: | --- |
| `TimelineTrack` | 83 | 优先评估热更；稳定轨道/Clip 资源契约需兼容 |
| `CharacterRender` | 4 | 可热更的策略与稳定渲染执行器分层 |
| `CharacterMainlight` | 3 | 目标选择/场景策略与底层回调分层 |
| `CharacterAttachPoint` | 2 | 可评估热更 |
| `CharacterFaceDirection` | 1 | 可评估热更 |
| `UniversalAttachPoint` | 1 | 可评估热更 |
| `Storyline` | 6 | 可评估热更 |
| `Clouds` | 2 | 可评估热更 |
| `SceneRealtimeShadowColor` | 1 | 可评估热更 |
| `Effect` | 47 | 逐项分类；RendererFeature 等底层渲染保留 AOT |
| `SkyClouds` | 3 | 先拆 Editor 代码后再评估 |
| `PlanarReflection` | 1 | 单独评估 |
| `PerObjectShadow` | 1 | 目前被 AOT 渲染管线直接调用，需先解除具体类型依赖 |
| `CapsuleShadowUE` | 1 | 目前被 AOT 渲染管线直接调用，需先解除具体类型依赖 |
| GameArt 根目录其他脚本 | 4 | 逐个判断依赖 |

- **根因补充**：会话报告 `PerObjectShadowPass` 直接访问 `PerObjectShadowProjector`，`CapsuleShadowUERendererFeature` 直接访问 `CapsuleShadowUECaster`。可评估由 AOT 定义接口与 Registry，Pass 面向接口消费；底层 RendererFeature/RenderPass 仍留在 AOT。
- **验证证据**：会话报告检查 HybridCLR 配置、资源引用和调用关系；没有实际创建 `GameArt.dll`、迁移脚本或做运行测试。清单数量与分类都未由本次独立复核。
- **未验证项/回退**：首批方案建议从 `TimelineTrack`、`CharacterRender`、`CharacterMainlight` 共 90 个脚本开始，但尚未确认这些文件逐项满足热更条件。需检查类型名/程序集迁移、旧客户端与新资源、Editor 和移动端 IL2CPP 性能。回退需保留旧 AOT 类型及资源版本映射，不能只把源码移回目录。

## 2. 职责拆分候选

- **项目事实/现象**：会话建议 AOT 保留稳定序列化类型、渲染执行器、Renderer/Camera 回调与高频参数写入；HotFix 承接场景/角色选择、控制策略、事件业务和可扩展表现；资源热更承接已经支持的数值配置。
- **根因/约束**：改已有材质/Clip 参数与新增 C# 类型或混合算法不是同一种热更能力。资源参数仅在旧客户端已有字段/执行逻辑且资源正确打包时可热更。
- **项目建议**：先迁移可变策略，建立 AOT 定义的稳定扩展协议；不建议直接移动整个 `GameArt` 目录。首次迁移仍需基础客户端包更新。
- **验证证据**：只读架构建议；没有用户确认方案，也未实现。
- **未验证项/回退**：程序集启动、资源旧版兼容、Timeline 反序列化、跨程序集回调生命周期和真机性能均待专门验证。

## 3. 候选与已有规则

`GameArt.dll`、接口/Registry 桥接及 90 脚本分批迁移均保留为项目架构候选，本日报不修改正式 CORE。Timeline 资源契约和职责边界引用 `TML-DOC-01`、`TML-CMP-01`、`TML-ARC-02`，见[Timeline CORE](../../../README_Tech_TimelineDevelopmentRules.md)。
<!-- END automation:ta date:2026-12-15 -->
