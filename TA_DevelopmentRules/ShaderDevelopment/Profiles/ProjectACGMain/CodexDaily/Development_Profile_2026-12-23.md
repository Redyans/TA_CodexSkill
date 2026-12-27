<!-- BEGIN automation:ta date:2026-12-23 layer:PROFILE -->
# ProjectACGMain RenderFeature、阴影与 SVC Profile｜2026-12-23

> 类型：PROFILE；工程路径、文件状态和数值均为当天会话报告，本日报没有读取项目源码或重跑 Unity。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-23.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-23.md)、[Shader 入口](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. AOT RenderFeature 目录整理

工程工作目录报告为 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`，分支为 `feature/TA_AOTtoHotFix`，且已有大量迁移改动。会话提出把 AOT 渲染入口整理到 `Client/Assets/Shader/RenderFeature`，但截至最后一次进度仍在核对 `.asmref` 与程序集归属，没有文件移动或代码修改结果。

会话识别的迁移候选为 `BlurOutlineRendererFeature.cs`、`RadialBlurRendererFeature.cs` 和 `RadialBlurPass.cs`，计划放入对应 `BlurOutline/`、`RadialBlur/` 目录。`CharacterDistortedOutlineRuntime.cs`、`DistortionEffectState.cs` 被直接 Feature 消费，属于共享运行时状态，不能只按文件名一并移动。描边 Feature 报告被 4 份 `RendererData` 通过 GUID 引用，因此迁移必须保留脚本 `.meta` 并核对程序集/序列化引用。是否通过 `.asmref` 维持 AOT 身份尚未确认。

**状态：**目录归档仍未完成；未报告 Unity 编译、AOT 热更构建或场景回归结果。

## 2. PerObjectShadow 第一阶段优化

会话报告只改了以下三个文件：

- `Client/Assets/Shader/RenderFeature/PerObjectShadowV2/HLSL/PerObjectShadowDirectSampling.hlsl`
- `Client/Assets/Shader/RenderFeature/PerObjectShadowV2/Script/PerObjectShadowDirectBindingPass.cs`
- `Client/Assets/Shader/RenderFeature/PerObjectShadowV2/README_Tech_PerObjectShadowV2.md`

实现与检查报告：

- 移动设备上把 PCF 质量上限设为 Medium；编辑器运行 Android/iOS 目标时，`Application.isMobilePlatform` 可能代表宿主平台，设备实际限制仍待验证。
- 环境投影循环在 R、G 通道都达到剩余投影无法继续降低的下界时提前退出；角色与枪械分别计算当前有效投影最大强度，空列表下界为 1。
- Random Disk 局部累加改为 `half`；Tent 保留 `real`，避免剔除无效采样后的较小权重下溢并改变归一化。
- 会话报告 C# 使用 Unity 生成参数及 Unity 2022.3.62f3 Roslyn 编译成功，30 万组随机投影强度/阴影值与完整 `min` 结果一致。

**未验证：**Shader Navigator 桥接两次超时后撤回请求；17 个相关 Shader 的 Unity 实际编译、真机视觉及 GPU 性能没有结果。`half` 精度也不能保证像素完全一致。

## 3. Shader Variant Collection 补齐

会话按附件日志报告修改两份集合：

| 集合 | 当日改动 | 会话报告的当前规模 |
| --- | --- | --- |
| `Client/Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants` | 新增 53 条；3 条 Lemon 的 `PassType` 从 13 修正到 14 | 82 个 Shader、718 条变体 |
| `Client/Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants` | 新增 34 条 | 308 个 Shader、1636 条变体 |

报告称附件有 89 条日志，去重后 65 组；两份集合都覆盖 65/65。日志中的 MRT 29 组去重后是 27 个唯一键，Hair 的两组各重复一次。临时校验脚本称没有待补条目，目标文件 `git diff --check` 通过。

JSON manifest 在修改前已与 YAML 集合不一致，未改写；同步需要 Unity Editor 原生提取流程。未验证 Unity 导入、Player/Bundle 构建和设备表现。两份 SVC 的补齐也不等于所有 Shader 严格保留，当前严格裁剪只治理配置中的三个 Shader。

## 4. 候选与回退

- `.asmref` 保留 AOT 身份是待验证方案，不是已确认实现。
- PCF Medium 限制与 Random Disk `half` 是性能/画质取舍，需在目标设备用固定场景 A/B。
- SVC 数量是集合内容报告，不等于最终构建保留数量；完成原生提取与构建复核前保持候选状态。
- PerObjectShadow 回退需恢复同版本的 HLSL、C# 绑定与说明；RenderFeature 迁移回退需同时恢复路径、程序集边界和 GUID 引用。

未修改正式 CORE。

## 5. 来源

- [01a279d2-978d-7062-9828-73766e90ec5f](../../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a2a225-4335-7823-aca9-f2ad58dbf199](../../../../../VA_Worlk_memory/sessions/01a2a225-4335-7823-aca9-f2ad58dbf199.md)
<!-- END automation:ta date:2026-12-23 layer:PROFILE -->