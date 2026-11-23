<!-- BEGIN automation:ta date:2026-11-18 layer:PROFILE -->
# ProjectACG 非 Legacy 转场采样与菲涅尔问题 Profile｜2026-11-18

> 类型：PROFILE；项目：ProjectACG / ProjectACGMain；记录当天指定会话中的设备证据、脚本修正报告和验证边界；日报未重新读取项目源码或测试产物。
> 关联参考：[Unity Player 非 Legacy 动画采样与 Animator 宿主](../../../references/CodexDaily/Development_Reference_2026-11-18.md)；模块入口：[AnimationDevelopment](../../../README_Tech_TAAnimationDevelopmentRules.md)。

## 1. 项目事实与现象

- Android 溶解效果中的 fresnelIntensity 由 CharacterDissolveEffect 写入 _CharaEffectFresnelParams.z；对应 an_vfx_Trans_Dissove.anim 是非 Legacy，且含有强度曲线。
- 当天较早排查将旧 Android 清单/资源缺失列为怀疑方向；随后用户提供 Player 日志：SampleConfiguredPlayback 期间 Non-Legacy animations cannot be sampled outside the Editor without an Animator. 重复 715 次。该直接错误比资源清单旧更贴近曲线未应用现象；日志由用户提供，修正会话未独立重读。
- 会话报告五个采样入口（配置采样、配置播放、转场起止及推进）统一经过采样宿主方法；Player 播放非 Legacy 动画且同对象没有 Animator 时，添加无 Controller 的 Animator；已有 Animator 不改动。

## 2. 根因、修正与取舍

- **现象**：动画曲线无法在 Player 运行时采样，菲涅尔强度未按预期从动画写入。
- **根因证据**：用户提供的错误明确指出非 Legacy Clip 在 Editor 外采样要求 Animator；该错误出现次数报告为 715。更早的 Android 清单/DLL 时间差仍是另一条线索，但不应覆盖直接采样错误。
- **修正报告**：只修改 CharacterDissolveEffect.cs，保留动画资源、曲线与已有 Animator 配置；关于提交范围的答复也只包含该脚本。
- **风险边界**：未说明新增 Animator 在 RestoreEffect 后是否移除/复用；Animator 生命周期与材质参数恢复是不同责任。

## 3. 会话报告的验证证据

| 检查 | 会话报告 | 边界 |
| --- | --- | --- |
| 源码静态检查 | 目标脚本 git diff --check 与 HotFix 静态约束检查通过。 | 本日报未重新读取源码。 |
| C# 编译 | dotnet build 失败，缺少 .NET Framework 4.7.1 引用程序集（MSB3644）。 | 环境依赖缺失，不能据此判定源码编译成功或失败。 |
| Android 行为 | 用户提供设备日志作为采样错误证据。 | 修正后未构建/安装热更；错误消失和 1→0 曲线未在设备验证。 |

## 4. 未验证项与回退

- 满足编译依赖后重新构建 HotFix；在 Android Player 验证采样错误归零，检查 fresnelIntensity 起始/结束值及材质最终写入。
- 确认 Animator 在特效完成、对象回池和重复播放后的生命周期；既有 Animator 的 Controller 与状态不得被覆盖。
- 若曲线仍不生效，再核对动画 Binding、热更新程序集/资源清单版本与材质属性支持；不要只据先前文件时间差断定资源包是唯一根因。
- 需要回退时仅回退目标脚本修正；动画资源和 .meta 不属于会话报告的变更范围。

## 来源会话

- [01a1ea3a-4be0-74a3-a981-0f1fe3627403](../../../../../VA_Worlk_memory/sessions/01a1ea3a-4be0-74a3-a981-0f1fe3627403.md)
- [01a1ecb3-fc1b-7122-812b-8abd94ad97dd](../../../../../VA_Worlk_memory/sessions/01a1ecb3-fc1b-7122-812b-8abd94ad97dd.md)

<!-- END automation:ta date:2026-11-18 layer:PROFILE -->
