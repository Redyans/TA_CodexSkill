<!-- BEGIN automation:ta date:2026-11-26 layer:REFERENCE -->
# Shader 阴影能力裁剪与变体核对参考｜2026-11-26

> 类型：REFERENCE；适用范围：裁剪 Shader 家族中的 Unity 阴影接收/投射实现，同时保留普通光照或项目自定义阴影。项目实际改动和验证状态见对应 Profile；本参考补充排查方法，不增加强制规则。
> 既有规则见 [ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`、`VAL-01`、`VAL-02`、`VAL-03`；变体白名单、全量剥除和构建安全边界见[现有参考](../../references/shader-variant-allowlist-stripping.md)与[构建安全参考](../../references/shader-variant-stripping-and-build-safety.md)。

## 1. 适用场景

- 用户要求关闭 Unity 阴影，但希望保留点光照明、方向光 ShadowCaster 或角色自定义阴影。
- 清理一组角色/场景 Shader 的阴影关键字与采样，需避免误删其他光照或自定义屏幕空间效果。
- 核对 `ShadowMap` 关键字、采样路径和 ShadowCaster 投射变体是否属于同一功能。

## 2. 前提与依赖

- 将阴影按职责拆开识别：表面接收主光阴影、附加灯阴影衰减、ShadowCaster 投射、点光/聚光的投射分支，以及项目自己的 PerObject、Capsule、平面或屏幕空间阴影。
- 收集目标 Shader、共享 HLSL、Pass、调用方及材质/运行时关键字路径；明确保留的直接光照和自定义阴影效果。
- 变体来源与 SVC/剥离器行为单独核对。已有 SVC 记录不等于 Shader 一定被打包，也不等于全量剥除名单不会清空它；参见上方变体构建参考。

## 3. 实现或排查步骤

1. 在目标范围中定位相关 `#pragma`、关键字宏、ShadowCoord、ShadowMap 采样、`shadowAttenuation`、Caster bias 和共享数据绑定，并逐项记录所属 Pass 与调用者。
2. 区分“接收阴影”和“投射阴影”。例如主光接收分支、附加灯照明、`_CASTING_PUNCTUAL_LIGHT_SHADOW` 顶点分支和方向光 ShadowCaster Pass 是不同职责；用户要求移除其中一项时不要按名称批量删除整类 Pass。
3. 删除确认不需要的采样/变体分支后，检查所有消费者和跨 Pass 声明；只清理已失去用途的数据字段，保留普通点光照明、非目标 ShadowCaster 和自定义阴影链路。
4. 对目标目录做残留扫描和差异复核：活跃 pragma/宏、阴影坐标生成、采样调用及共享绑定应与目标范围一致；源码注释或无关 Shader 命中需要人工判读。

## 4. 风险与不适用边界

- “关闭点光阴影”可能指附加光阴影接收，也可能指点光 ShadowCaster 投射；只删一端会留下另一端成本或改变画面，必须先冻结用户语义。
- 全局 Include 或多个 Shader 共用的阴影数据不能因单个部位需求而整体删除。角色自定义阴影也不一定复用 Unity ShadowMap 路径。
- 静态扫描只能证明文本结构变化，不能证明材质、运行时关键字、URP 光照或目标画面没有回归。

## 5. 验证与回退

- 静态检查后，在目标 Unity 版本重新导入/编译所有受影响 Shader；用代表性材质分别测试主光、点光、软阴影、方向光投射和保留的自定义阴影。
- 对照渲染前后材质状态与实际 Pass；若变体来源改变，按 `VAL-03` 核对 SVC 和目标 Player/Bundle 报告。
- 回退时恢复本次涉及的 Shader、HLSL 和绑定文件，不扩大恢复范围到整个家族；保留已确认不受影响的点光照明及项目自定义阴影。

## 来源

- [01a216f0-1cdc-76b3-bfe5-d48d95a2949a](../../../../VA_Worlk_memory/sessions/01a216f0-1cdc-76b3-bfe5-d48d95a2949a.md)
- [01a2136e-279b-7170-937c-a903577d1199](../../../../VA_Worlk_memory/sessions/01a2136e-279b-7170-937c-a903577d1199.md)

<!-- END automation:ta date:2026-11-26 layer:REFERENCE -->
