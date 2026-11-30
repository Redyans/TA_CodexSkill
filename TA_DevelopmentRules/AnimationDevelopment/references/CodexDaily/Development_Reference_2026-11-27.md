<!-- BEGIN automation:ta date:2026-11-27 layer:REFERENCE -->
# Unity BlendShape 曲线的 Animator 根路径核对与重映射参考｜2026-11-27

> 类型：REFERENCE；适用范围：Generic AnimationClip 中 `SkinnedMeshRenderer` 的 BlendShape 曲线未驱动预期网格，或需在不改变其它曲线的前提下迁移其绑定路径。使用前须按目标 Unity 版本、Animator 根、模型层级和 Timeline 绑定重新验证。
> 既有边界见 [AnimationDevelopment](../../README_Tech_TAAnimationDevelopmentRules.md) 的 `ANM-CORE-04`、`ANM-CORE-06`、`ANM-CORE-07`，以及 [Timeline BlendShape 绑定参考](../../../TimelineDevelopment/references/timeline-blendshape-track-authoring-and-runtime-binding.md)。

## 1. 适用场景

- Animation 窗口中能看到 BlendShape 曲线，但实际角色网格权重不变化。
- 同一个 Clip 用于不同角色层级，源曲线的相对路径与 Animator 根下目标 Renderer 路径不同。
- 需要修复一个 Renderer 的表情曲线，同时保留同路径的 Transform 或其他动画属性。

## 2. 前提与依赖

- 确认 Clip 是通过 Generic Transform 路径绑定，取得实际播放该 Clip 的 Animator 根和真实目标 `SkinnedMeshRenderer`。
- 对照 Clip 内 `blendShape.*` 的 `EditorCurveBinding.path` 与 Animator 根下层级路径；节点名称相同并不代表根相同。
- 若 Clip 由 Timeline 播放，确认 Animation Track 当前绑定对象；Timeline 改变 Animator Binding 只会改变相对路径的解析根，不会改写 Clip 中保存的字符串路径。
- 检查高低模、质量档启用状态及目标 Renderer 是否激活；静态路径匹配不能单独证明该网格参与实际播放。

## 3. 实现或排查步骤

1. 从 Clip 读取 BlendShape 浮点曲线绑定并保留原路径、属性名、曲线关键帧和数量；从真实 Animator 根枚举目标 Renderer 的相对路径。
2. 选择一对源/目标路径后，逐曲线核对名称和目标 Mesh 支持的 BlendShape；对没有目标或目标路径已有同名曲线的情况停止并列为冲突。
3. 只替换目标 `SkinnedMeshRenderer` 的 BlendShape 绑定路径，Transform、Root Motion、材质和其他浮点曲线保持原样；批量工具应允许人工选择 Clip、参考 Animator Prefab、源路径和目标路径。
4. 用重新读取后的绑定清单确认路径和曲线数量，再用 Unity 实际播放检查 Animator/Timeline 时间推进、目标 Renderer 激活状态和关键帧响应。
5. 保留未改 Clip 备份或版本控制差异；确认同一 Clip 的其它消费者也兼容新路径后再扩大应用范围。

## 4. 风险与不适用边界

- 在子模型 Prefab 上建立第二个 Animator，或把 Timeline 轨道改绑到另一个 Animator，只会改变绑定根；Clip 中的其他 Transform 曲线也会一并按新根解析，不能视作“只重定向 BlendShape”。
- 同一 Clip 可能还含 Position/Rotation 曲线；把整条路径重写或将整条 Track 改绑，可能同时改变网格 Transform。
- 一个 Clip 被多个层级或角色共用时，原地改写可能破坏其它消费者；先确认共享范围，必要时复制 Clip。
- 路径修改、静态编译或曲线计数通过都不能替代 Unity 运行时播放。目标对象关闭、Animator 未驱动该 Clip 或 Timeline 轨道时间不正确时，路径本身正确仍可能无画面效果。

## 5. 验证与回退

- 验证源/目标路径以同一 Animator 根为基准、目标 Renderer 与 Mesh 存在、BlendShape 名称有效、曲线数一致且仅指定绑定发生改变。
- 在 Unity 中启用目标 Renderer，分别用 Animator 与实际 Timeline 播放代表性 Clip；检查表情权重和关键帧时序，并确认其它 Transform 曲线未发生变化。
- 验证失败时恢复原始 Clip 或路径映射；不要通过重命名 Prefab 节点、重建 `.meta` 或盲目换 Animator 根掩盖绑定不匹配。

## 来源

- [01a21bd8-09b6-7b50-bde3-ae7ade6d5f06](../../../../VA_Worlk_memory/sessions/01a21bd8-09b6-7b50-bde3-ae7ade6d5f06.md)

<!-- END automation:ta date:2026-11-27 layer:REFERENCE -->
