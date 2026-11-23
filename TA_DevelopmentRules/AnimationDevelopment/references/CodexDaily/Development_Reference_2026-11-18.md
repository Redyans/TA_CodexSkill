<!-- BEGIN automation:ta date:2026-11-18 layer:REFERENCE -->
# Unity Player 非 Legacy 动画采样参考｜2026-11-18

> 类型：REFERENCE；适用范围：Unity Player 中通过 AnimationClip.SampleAnimation 手动采样非 Legacy 动画；使用前提：以目标 Unity 版本、绑定对象、动画曲线和运行环境重新验证。
> 模块入口：[AnimationDevelopment](../../README_Tech_TAAnimationDevelopmentRules.md)；项目现况见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-18.md)。

## 1. 适用场景

- 动画在 Editor 可由 SampleAnimation 驱动，但 Player 日志提示非 Legacy 动画不能在没有 Animator 时采样。
- 一个脚本通过手动设置时间采样动画，以驱动同一对象上的组件或自定义参数。

## 2. 前提与依赖

- 确认目标 AnimationClip 的 Legacy 状态和实际曲线 Binding；曲线目标组件必须位于采样对象可解析的层级/对象上。
- 确认错误来自 Player 日志，而不是仅依据 Editor 播放差异推测。
- 本案例报告了 Unity 错误：Non-Legacy animations cannot be sampled outside the Editor without an Animator.；通用行为应按目标 Unity 版本复核。

## 3. 实现或排查步骤

1. 沿调用链找到所有 AnimationClip.SampleAnimation 入口，核对 Animator、Legacy 状态、Binding path 与被驱动组件。
2. 若 Player 需要 Animator 作为非 Legacy 采样宿主，优先复用目标对象已有 Animator；不要覆盖 Controller、Avatar、Update Mode 或其他配置。
3. 没有 Animator 时，可评估在目标对象添加无 Controller 的 Animator，并把手动采样入口收敛到同一个宿主适配函数。该做法来自单个项目修正报告，尚未由本参考独立验证。
4. 静态检查确认所有采样调用都走统一宿主逻辑；在 Player 观察原错误是否消失，再确认曲线值和最终消费者确实变化。
5. 检查清理流程：新增 Animator 是否要在效果恢复/对象回池时移除或复用。不要把组件仍存在等同于动画状态恢复正确。

## 4. 风险与不适用边界

- 不要把 Legacy 转换作为默认修复；它会改变资源导入/动画使用契约，且当前案例没有进行该迁移。
- 新增 Animator 可能影响对象后续动画系统，也可能在效果结束后残留；既有 Animator 应保留原配置。
- 编译或静态通过不能证明 Player 的动画曲线、材质参数和设备行为正确。

## 5. 验证与回退

- 在目标 Player 重现原路径，确认错误不再出现，并验证起始、中间、结束采样值；同时确认角色原 Animator 未被接管。
- 设备热更/包体必须包含已更新脚本与匹配资源，再做真机复测。
- 若 Animator 宿主方案影响其他动画，回退适配并评估专用宿主对象或 AnimationClipPlayable 路径；替代路线需单独验证。

## 来源与证据边界

- [01a1ecb3-fc1b-7122-812b-8abd94ad97dd](../../../../VA_Worlk_memory/sessions/01a1ecb3-fc1b-7122-812b-8abd94ad97dd.md)：用户报告设备错误 715 次；脚本补丁报告添加无 Controller Animator 宿主。设备复测未完成。

<!-- END automation:ta date:2026-11-18 layer:REFERENCE -->
