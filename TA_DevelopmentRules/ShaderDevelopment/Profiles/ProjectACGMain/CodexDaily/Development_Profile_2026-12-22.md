<!-- BEGIN automation:ta date:2026-12-22 layer:PROFILE -->
# ProjectACGMain 阴影与 URP 变体日报 Profile｜2026-12-22

> 类型：PROFILE；项目事实来自当天会话，本日报未重新检查工程源码或运行画面。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-22.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-22.md)、[Shader 入口](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. PerObjectShadow 现象与方案

会话报告仅环境投影时使用 `PerObjectShadowVolume_EnvAll`，它与 `PerObjectShadowVolume_Env` 共用顶点/片元函数，主要差别是是否传入 Receiver ID；战斗阴影慢一帧与 `AfterOpaques` 下地面先绘制、阴影后合成有关。改到预通道后可消除上一帧风险，但可能引入整场景 DepthOnly。`_CharacterPostProcessMask` 只能区分类别，不能替代每个角色的 Receiver ID。

用户随后授权环境投影和角色自阴影都直采各自 Atlas。会话报告新增 `PerObjectShadowDirectSampling.hlsl`、`PerObjectShadowDirectBindingPass.cs` 草稿，尝试发布每相机 Atlas/矩阵/PCF/强度/ID，并把 Atlas 数据压成每切片四个 `float4`。批量调用点脚本曾误改一批原本干净的 Shader，已定位并准备恢复后精确重做。

**状态**：当天没有完成全消费者迁移、完整 Unity 编译、Shader 变体编译、A/B 画面或 Android 性能验收；不能记录为已交付的画面等价实现。

## 2. Draw 与 Receiver ID 成本

会话按截图报告 4 个角色投射器各有阴影深度、Receiver ID 和 Cube 绘制，共约 12 个 Draw；Cube 几何很小，Receiver ID 代理模型面数是主要几何成本。报告区分 QHigh 与 QLow 阴影代理，不能从截图直接推断正式战斗 Prefab 面数；数字未由本日报复抓帧。

## 3. 构建变体与 Low Bootstrap

Build 1774 报告中 `BaseLit`/`BaseLitGlass` Forward 变体被剔除为 0。会话建议增加独立 `URP-Bootstrap-Low`，关闭主光 Cast Shadows、将 Additional Lights 设为 `Disabled`，只把 Quality 的 Low 档指向它，Middle/High/Ultra 继续使用原 `URP-Bootstrap`。运行时热更的 `Assets/AssetRaw/Settings/URP-Lobby-Low.asset` 不能代替构建收集输入，直接引用会破坏资源隔离。

会话只完成静态配置核对，尚未重新构建 Shader 包、确认变体数量、包体变化或设备 Forward 绘制恢复。编辑器手动切 Low 时场景光照变暗是该低档资产的预期表现。

## 4. 候选与回退

候选：仅在环境投影关闭自阴影的明确路径去掉 Receiver ID；将 Atlas 直采做成独立变体并保留旧屏幕合成路径用于 A/B。回退恢复同一版本的 `PerObjectScreenSpaceShadowsPass`、屏幕阴影纹理、Receiver ID 绘制和原 RendererData，不使用半成品直采草稿。

## 5. 来源

- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a29c71-caec-7ba0-8ff3-cf69a6b9eb5e](../../../../../VA_Worlk_memory/sessions/01a29c71-caec-7ba0-8ff3-cf69a6b9eb5e.md)
<!-- END automation:ta date:2026-12-22 layer:PROFILE -->
