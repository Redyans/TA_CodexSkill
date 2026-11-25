<!-- BEGIN automation:ta date:2026-11-24 layer:PROFILE -->
# Pura OverCloud URP 14 接入记录｜2026-11-24

> 类型：PROFILE；项目标识：Pura；会话报告版本：Unity `2022.3.62f3` / URP `14.0.12`。通用移植方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-24.md)；规则入口见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ARC-03`、`VAL-01`～`VAL-03`。以下只记录目标时间窗内会话报告。

## 1. OverCloud 插件 URP 接入

来源：[01a208fa-16be-7340-a02a-4fbfafe03125](../../../../../VA_Worlk_memory/sessions/01a208fa-16be-7340-a02a-4fbfafe03125.md)，北京时间 00:06–00:31。

- **接入报告**：新增 `OverCloudURPRendererFeature`，请求相机颜色和深度，在透明物体绘制前执行云层合成；已挂到 High Fidelity、Balanced、Performant 三档 Renderer。
- Built-in 路径继续保留；URP 下 `OverCloudCamera.cs` 与 `OverCloudLight.cs` 跳过旧管线事件注册。
- **编译/配置证据**：会话报告 C# 编译 0 错误，三个 Renderer 资产的 Feature 引用映射一致。
- **明确不支持**：URP 雨水深度遮罩；Deferred GBuffer 湿润效果与云 AO；级联阴影参与散射；经 `LightEvent` 注入的表面云影。
- **未验证项**：没有在 Unity 场景运行画面；Shader 导入也没有由当前 Editor 验证。目标场景 `OverCloudDemo.unity` 的 Game View/Scene View 复核仍待完成，所以该结果只说明代码和 Renderer 配置已接入，不代表视觉验收。

## CORE 候选

- 无。Renderer 名称、管线版本、插件类和支持特性均为 Pura 项目事实；画面与 Shader 导入未验证。

<!-- END automation:ta date:2026-11-24 layer:PROFILE -->
