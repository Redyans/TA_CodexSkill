<!-- BEGIN automation:ta date:2026-11-27 layer:REFERENCE -->
# Timeline Prefab 生成时的挂点缩放诊断参考｜2026-11-27

> 类型：REFERENCE；适用范围：Timeline 生成器复制角色/武器 Prefab 后，Prop 或挂点跟随仍存在但对象不可见、缩放不随动画恢复。使用前须检查目标项目 Track、动画曲线、Prefab 默认值和 Unity 版本。
> 既有边界见 [TimelineDevelopment](../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-VAL-01`，以及[Timeline 资产生成与 Prefab 绑定参考](../../references/timeline-asset-generation-and-prefab-binding.md)。

## 1. 适用场景

- 删除生成目录后重新生成，Timeline 仍有 Prop Track 和挂点跟随 Clip，但武器仍不可见。
- 动画中存在挂点显隐/缩放关键帧，但生成的武器局部缩放接近零，动画播放回正常挂点尺度后对象仍看不见。
- 复制不同演出用途的 Prefab 时，需要判断目标实例的保存 Transform 是否应继承源实例值或重置为嵌套 Prefab 默认值。

## 2. 前提与依赖

- 同时查看源 Prefab、生成目标 Prefab、被引用的嵌套武器 Prefab 默认 Transform、Timeline Track/Clip/绑定和驱动挂点的动画曲线。
- 阅读挂点跟随的运行时公式和初始值来源。若 Behaviour 在实例化时捕获目标 `localScale` 为基准，再乘挂点 `lossyScale` 和配置倍率，异常基准值会贯穿整段播放。
- 区分对象的实际根、网格节点和补偿辅助节点；一个内部 `1e8` 缩放并不证明外层 `1e-8` 会对最终网格抵消。

## 3. 实现或排查步骤

1. 先验证 Timeline 的 Prop Track、Clip 类型、挂点 ID、外部动画引用和跟随轴仍存在，排除“轨道或动画引用丢失”。
2. 对照源/目标实例的序列化根 Transform 与嵌套 Prefab 默认值；确认动画关键帧是有效的显隐控制，还是只因基准缩放过小而无法恢复可见尺寸。
3. 追踪运行时首次绑定/实例化时捕获的基准位置、旋转和缩放，以及每帧挂点跟随使用的乘数；按实际公式判断坏值在哪一层进入。
4. 若确认是生成复制带入与目标用途不兼容的异常实例覆盖，只在目标生成流程校正该字段，并保留嵌套 Prefab 资源、原始 `.meta`、有效动画曲线和 Timeline 绑定。限定识别条件，避免重置所有合法的特殊缩放。
5. 为“目标不存在”和“目标已存在覆盖”两条生成路径分别增加回归覆盖；检查源文件未变化、目标只改了声明字段、常规非零缩放保持不变，且重建后结果幂等。

## 4. 风险与不适用边界

- 删除再生成只是重跑相同复制逻辑；如果两条分支都复制同一异常实例数据，重复生成不会修复根因。
- 不应因为某个辅助节点有逆比例，就假定缩放链对渲染网格有效；需要确认实际 Mesh Renderer 所在层级和辅助组件语义。
- 运行时全局钳制或统一覆盖局部缩放会影响合法的动画、挂点和特效资产。生成期修正也应只作用于有证据证明异常的目标字段。
- 编译和静态资产检查不能证明 Timeline 实际播放、挂点解析和视觉尺寸正确；旧预览可能还持有修复前状态。

## 5. 验证与回退

- 检查生成前后的 Prefab Transform、嵌套源引用、Timeline 挂点/曲线和 `.meta` GUID；分别测试首次生成、覆盖生成和重复生成。
- 编译后停止旧预览并重新打开生成 Prefab；在 Unity 中播放实际 Timeline，验证显隐关键帧、挂点跟随和武器可见性。
- 回退时恢复目标 Prefab 的改动和生成器中对应的窄范围修正；保留源 Prefab 与其它 Track/Prefab 用户数据。

## 来源

- [01a21c2b-42be-7511-8a6c-df52cca5b1f9](../../../../VA_Worlk_memory/sessions/01a21c2b-42be-7511-8a6c-df52cca5b1f9.md)

<!-- END automation:ta date:2026-11-27 layer:REFERENCE -->
