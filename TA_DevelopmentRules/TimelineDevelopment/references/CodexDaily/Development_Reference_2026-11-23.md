<!-- BEGIN automation:ta date:2026-11-23 layer:REFERENCE -->
# Timeline 嵌套 Prefab 与 Overlay 材质槽参考｜2026-11-23

> 类型：REFERENCE；适用范围：Timeline 宿主 Prefab 的嵌套对象移除覆盖、材质 Clip 的替换/追加绘制和多子网格验证；使用前提：核对目标 Unity 版本、Clip 序列化数据、Renderer 实现及 Mesh 可读性。
> 既有规则见 [TimelineDevelopment](../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-CMP-01`、`TML-ARC-02`、`TML-VAL-01`。本参考不新增强制规则；项目细节见 [ProjectACGMain2 Profile](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-23.md)。

## 1. 适用场景

- Timeline Prefab 中嵌套的源 Prefab 子物体消失，需要判断源资源被改还是实例覆盖。
- 材质 Clip 显示指定材质，但 Renderer 源槽位仍是原材质。
- 追加绘制单个 SubMesh 后，未选中的区域变粉紫或像丢失材质。
- 修复方案可能要复制/改写 Mesh，而输入 FBX 或运行 Mesh 可能不可读。

## 2. 前提与依赖

- 同时取得源 Prefab、嵌套实例宿主 Prefab、Timeline Clip 资产及相关提交前后版本；只看当前 Inspector 无法区分源结构和实例覆盖。
- 检查 `m_RemovedGameObjects`、`m_AddedGameObjects`、fileID、GUID 和对象层级；名称仅用于辅助定位。
- 材质 Clip 需确认 `mode`、Renderer 绑定、材质索引、SubMesh 数量、源 `sharedMaterials` 与 Overlay 实例的材质数组。
- 确认 Mesh 是否允许读取三角形。若 FBX `isReadable` 关闭，不能预设 `GetTriangles/SetTriangles` 可用于重建网格。

## 3. 实现或排查步骤

### 3.1 追踪嵌套 Prefab 的对象消失

1. 在源 Prefab 中按 fileID 找到目标对象，确认对象仍存在、默认激活状态和子树。
2. 在宿主 Prefab 的嵌套实例覆盖中定位相同 fileID；确认是否有 `m_RemovedGameObjects` 条目。
3. 对照版本历史找到该覆盖首次出现的提交，同时检查父版本的源对象和宿主实例结构。能定位资源状态变更，不足以单独证明当时的用户意图或具体工具点击。
4. 若目标确实应重新继承源对象，只移除对应实例移除覆盖；不要强制激活源对象，也不要重写整个 Prefab YAML。
5. 比较修改前后目标资产哈希/文本，确认仅移除了目标覆盖；在 Unity 中打开宿主并确认层级继承和默认激活状态。

### 3.2 解释 Clip 替换与追加绘制的区别

- 替换槽位模式会在 Clip 生效期改写指定 Renderer 槽位，Clip 退出后按实现恢复基线。
- 追加绘制模式保留源 Renderer 材质，并建立额外 Overlay 绘制；观察源 Renderer 的 Inspector 仍显示旧材质可以是预期行为。
- 追加绘制不会把原 Mesh 槽位扩成更多槽，也不要求重新生成 Mesh；Overlay 通常复用源 Mesh，但必须确认它只绘制选中的 SubMesh。
- 若 Overlay 复制完整 Mesh 且未选槽留空，Unity 可能将空材质槽显示为粉紫或缺失材质。用专用不绘制材质补齐这些槽，或采用经验证的子网格过滤；不能把空槽当作可靠跳过机制。
- 若不绘制 Shader/材质资源缺失，应跳过创建 Overlay 并给出诊断，避免残留可绘制的空槽。

### 3.3 构造 Overlay 回归验证

1. 用至少两个 SubMesh 的 Mesh，分别覆盖替换/追加模式、选中首槽/中间槽/末槽和多个槽。
2. 检查源 Renderer 的 Mesh、材质数组及属性不被追加模式修改；Overlay 使用预期 Mesh 和目标材质，未选子网格不写颜色、不写深度。
3. 覆盖缺失 Shader、无效索引、Renderer/材质为空、Clip Seek/Stop/重放、销毁清理和多 Clip 重叠。
4. 对不可读 Mesh 运行同一测试；优先验证不绘制材质或其他不要求读回三角形的实现，不以可读测试 Mesh 推断真实 FBX 行为。
5. 分开报告测试代码编译、测试实际运行、目标 Timeline 画面和设备运行；它们不是同一验证层。

## 4. 风险与不适用边界

- `m_RemovedGameObjects` 证明宿主实例保存了移除覆盖，不证明是谁、何时以何种 UI 操作创建该覆盖。
- 用名称恢复对象可能命中同名节点；使用 fileID/GUID 并限制到正确嵌套实例。
- 追加绘制会覆盖显示结果，即使源材质仍存在；修复空槽不等于解决叠加材质本身的颜色/Alpha 设计。
- 零颜色/不写深度的 Shader 要核对 Blend、ColorMask、ZWrite、ZTest 和所有渲染 Pass；一个 Pass 不写颜色不代表其他 Pass 不会画。
- 静态 YAML、测试程序集编译或像素测试代码存在，均不能替代 Unity 中实际 EditMode 运行和目标场景复验。

## 5. 验证与回退

- Prefab 修复后比较源对象与实例层级，确认只移除目标覆盖，其他 Prefab override 和 dirty 内容保持不变。
- Overlay 修复后实际运行代表性 Timeline，检查首帧、过程、Seek、Stop、重播、未选槽、正常源材质和缺失 Shader 回退。
- 保存修改前目标 Prefab、Clip 和脚本快照；若出现空槽、粉紫、源材质变化或残留 Overlay，恢复目标资产并保留诊断。
- 对需要升级为通用规则的经验，先积累多个项目证据；本参考目前记录的是可迁移排查和实现模式，不定义新的 MUST。

## 来源

- [01a20691-7125-7e41-bfec-56ed8692c66d](../../../../VA_Worlk_memory/sessions/01a20691-7125-7e41-bfec-56ed8692c66d.md)
- [01a20880-6fa1-7662-b01d-ff35784aa0ed](../../../../VA_Worlk_memory/sessions/01a20880-6fa1-7662-b01d-ff35784aa0ed.md)

<!-- END automation:ta date:2026-11-23 layer:REFERENCE -->
