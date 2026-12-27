<!-- BEGIN automation:ta date:2026-12-22 layer:REFERENCE -->
# Timeline 热更迁移与资产保真参考｜2026-12-22

> 类型：REFERENCE；适用场景：将 Unity Timeline/Playable 逻辑拆到可热更程序集，同时保持已有资产序列化和播放行为。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-22.md)、[ProjectACGMain Profile](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md)、[Timeline 入口](../../README_Tech_TimelineDevelopmentRules.md)。

## 1. 适用场景

Timeline 轨道需要热更 Bug、参数或新增 Track/Clip，且已有 `.playable`、Prefab、Profile 和绑定不能丢失时，按“程序集准备 → 类型/字段契约 → 资产读取 → 固定 Player 验收”推进。

## 2. 前提与依赖

盘点 Track、Clip、Mixer、Binding、Profile、Prefab、动画和直接消费者；记录脚本 GUID、类型名、字段名、默认值、枚举值、本地对象 ID、片段时间和停止/恢复语义。明确 AOT 稳定契约与 HotFix 实现，禁止 AOT 直接引用热更类型。

## 3. 实现或排查步骤

1. 建立显式初始化入口，确保程序集、AOT 元数据和资源加载顺序在依赖资源反序列化前完成；构建检查验证 DLL 存在、非空、程序集身份和 AOT 元数据。
2. 迁移 Track/Clip 时保留 `.meta`、GUID、序列化字段、默认值、算法和停止时机；晚加载只增加显式初始化，不改资源契约。
3. 按完整依赖闭包迁移：角色渲染/主光要拆 Editor API 和稳定接口；阴影、Distortion、BlurOutline 要同时审计 Feature、Pass、Utils、数据提供者和 Editor 适配器。
4. 每批先基线，再搬源码/`.meta`，检查资源哈希、Prefab 覆盖、Timeline 绑定、动画曲线和对象 ID；无法解释的差异立即停止。
5. 先用隔离 Unity 验证旧资产、曲线前跳/回跳、Seek/Stop、Layer 混合、默认字段和新轨道，再用固定 IL2CPP Player、真实资源包和设备验证热更生命周期。
6. 保留同一 Base 的旧 DLL/资源作为成套回退，不混用不同构建时间的 DLL 和资源包。

## 4. 风险与验证

Editor/源码编译不能证明固定 Player 热更、Obfuscation、资源包、真机性能或画面等价。直接新增 `ScriptPlayable<新类型>` 可能扩大原生成员依赖，可用稳定工厂降低依赖，但必须由真实 PlayerBuildContract 验证。程序集迁移不要顺手扩展成渲染逻辑重写。

## 5. 来源

- [01a279d2-978d-7062-9828-73766e90ec5f](../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
<!-- END automation:ta date:2026-12-22 layer:REFERENCE -->
