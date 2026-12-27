<!-- BEGIN automation:ta date:2026-12-23 layer:REFERENCE -->
# RendererFeature 迁移与逐物体阴影优化参考｜2026-12-23

> 类型：REFERENCE；适用场景：整理 URP RendererFeature/RenderPass 代码边界，或优化逐物体阴影采样循环。使用前按目标工程、URP 版本、程序集与平台重新验证。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-23.md)、[ProjectACGMain Profile](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-23.md)、[Shader 入口](../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. 适用场景

当 RendererFeature 脚本位于业务程序集目录、希望集中维护渲染入口，或逐物体阴影循环造成移动端寄存器/采样压力时，可使用本参考拆解迁移影响面和优化证明。

## 2. 前提与依赖

- 迁移前列出 `ScriptableRendererFeature`、`ScriptableRenderPass`、共享运行时状态、调用者、`RendererData` 序列化引用及 `.meta` GUID。
- 检查 `.asmdef` 默认归属、目标程序集、可能的 `.asmref` 与依赖方向。路径变化可能改变程序集归属，文件能导入不代表 AOT/热更边界正确。
- 优化前确认投影合并运算、通道语义、剩余项可达到的上下界、空列表行为、质量参数和目标平台。

## 3. 实现或排查步骤

1. 先把纯 Feature/Pass 入口与被 Shader/其他 Feature 直接消费的共享状态分开。只迁移职责确属渲染入口的文件；共享状态和契约保留在其所有者程序集，或通过明确接口被两边引用。
2. 移动 Unity 资产时保留 `.meta` GUID，并逐项回查 `RendererData` 引用。若要保持原程序集身份，先证明 `.asmref` 的目标、编译与 AOT 行为符合预期，再调整目录。
3. 对 `min` 等单调合并循环，只有当剩余投影不可能继续改善相关通道时才可提前结束；每个独立接收者/通道计算界限，空集合用与原算法等价的单位元。用完整算法作基线进行数值对照。
4. 精度按中间运算和归一化敏感度选择。会话案例只把 Random Disk 局部累加改为 `half`，Tent 权重累计保留 `real`，因为剔除无效采样后较小有效权重可能在 `half` 下溢。
5. 移动质量限制必须确认运行环境判定。Unity Editor 中 `Application.isMobilePlatform` 可能反映宿主平台；编辑器设置或 C# 编译不能替代 Android/iOS 设备运行确认。

## 4. 风险与不适用边界

`half` 可能产生像素差异；CPU 随机数值对照只能验证所覆盖的数学输入，不能证明 HLSL 编译、GPU 精度或场景视觉等价。移动端 PCF 上限和循环提前退出可能改变画面/耗时分布，须在目标设备测量。移动脚本目录可能造成程序集归属变化；不能为了文件夹整齐移动共享状态、契约或配置所引用脚本。

## 5. 验证与回退

验证时用原完整算法作为数值基线，覆盖空集合、边界输入、独立通道与归一化；在目标工程完成 C# 和 Shader 编译，并比较固定场景图像与目标设备 GPU 时间。迁移时记录旧路径、GUID 与引用，在 Unity 内核对 RendererData、程序集和 Frame Debugger。未解释的差异出现时恢复旧路径与完整算法。

已有通用约束见 [ARC-03/04](../../README_Tech_URPShaderDevelopmentRules.md)、[WRK-04](../../README_Tech_URPShaderDevelopmentRules.md) 与 [VAL-02](../../README_Tech_URPShaderDevelopmentRules.md)；本参考不增设 CORE 规则。

## 6. 来源

- [01a279d2-978d-7062-9828-73766e90ec5f](../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
<!-- END automation:ta date:2026-12-23 layer:REFERENCE -->