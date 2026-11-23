<!-- BEGIN automation:ta date:2026-11-18 layer:REFERENCE -->
# Unity 对象池状态恢复与资源命名适配参考｜2026-11-18

> 类型：REFERENCE；适用范围：池化复用的 GameObject/Renderer 状态和 FBX→Prefab 资产生成工具；使用前提：按目标项目状态所有权、源资源命名和序列化契约重新核对。
> 模块入口：[ToolDevelopment](../../README_Tech_TAToolDevelopmentRules.md)；项目现况见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-18.md)。

## 1. 适用场景

- 一个系统临时隐藏 Renderer，另一个系统通过对象池复用同一角色，出现武器显示但角色本体不可见。
- 资产生成器需要支持新资源类别，但部位名来自 FBX 内部 Mesh，不能按类别模板硬编码。

## 2. 前提与依赖

- 列举对象生命周期内由 Timeline、预览、LOD、动画或游戏逻辑写入的状态；确定每个状态的写入者、恢复者和对象池边界。
- 区分源资产标识（FBX 名、内部 Mesh 名、描边后缀）和目标规范（Prefab 名、类别前缀、品质段）。
- 命名解析基于可观察源名称/结构，并检查同名输出及 Unity 序列化引用。

## 3. 实现或排查步骤

1. 角色消失时分别确认角色 Prefab、SkinnedMeshRenderer、武器挂点/Renderer 和资源加载结果；不要因画面只剩枪就直接归因资源缺失。
2. 对照隐藏路径与复用路径，检查 Renderer.enabled 之外是否还有 Renderer.forceRenderingOff 等独立可见性状态；检查 Timeline/预览退出时是否恢复。
3. 明确状态写入者和恢复者。可在释放回池或从池取出时恢复池化对象合同内的状态，并增加“临时隐藏→回池→再取出”的回归测试。
4. 对 FBX 生成分别解析源文件类别、内部 Mesh 部位名和可选特征后缀；只规范目标类别前缀和品质段。用多部位、带/不带描边、无品质名样例断言路径、Mesh 与 Prefab 命名。
5. 分别报告静态构建、测试程序集编译、Unity EditMode 与设备行为；测试程序集编译不等于测试执行。

## 4. 风险与不适用边界

- 对象池处强行重置所有 Renderer 状态可能覆盖合法业务隐藏状态；应定义池化合同，避免恢复不属于该池的状态。
- 只恢复最先发现的字段可能遗漏其他系统写入状态；围绕临时状态所有权建表。
- 固定使用 _body 等部位名会破坏多 Mesh 源 FBX 的命名契约。
- 特征后缀推导必须区分源 Mesh 名规则和输出规则；缺少源信息时应报错或保留原名，不能猜测。

## 5. 验证与回退

- 对象池执行隐藏、释放、重新取出、再渲染的 PlayMode/设备回归；确认角色本体和独立武器均符合预期。
- 对命名转换执行解析测试和真实 FBX 生成；比较源 Mesh 列表、导出 Mesh、Prefab 组件及引用。
- 若恢复逻辑破坏业务隐藏，按明确 owner 收窄重置范围并回退归一化；若命名不符预期，保留源 FBX 与生成结果进行对照后再改规则。

## 来源与证据边界

- [角色池隐藏状态恢复](../../../../VA_Worlk_memory/sessions/01a1edf0-8bc9-7c43-9580-deedc0fda053.md)
- [NPC FBX→Prefab 配置](../../../../VA_Worlk_memory/sessions/01a1eec8-eafa-7321-94a5-e047cdc01dd4.md)

以上由 ProjectACG 单项目案例归纳；状态名、工具入口和验证条件需在目标项目重新确认。
<!-- END automation:ta date:2026-11-18 layer:REFERENCE -->
