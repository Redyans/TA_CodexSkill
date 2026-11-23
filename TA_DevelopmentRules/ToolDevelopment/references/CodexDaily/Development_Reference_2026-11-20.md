<!-- BEGIN automation:ta date:2026-11-20 layer:REFERENCE -->
# Skinned Mesh BindPose 数据诊断参考｜2026-11-20

> 类型：REFERENCE；适用范围：Unity 蒙皮网格生成、Prefab 工具和 ShadowProxy 合并报错；使用前提：确认目标 Unity 版本、导入资产和工具使用的数据契约。
> 工具规则见 [ToolDevelopment](../../README_Tech_TAToolDevelopmentRules.md) 的 TOOL-VAL-01～03、TOOL-EVO-01；本参考是排查方法，不新增 MUST/SHOULD 规则。项目实例见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-20.md)。

## 1. 适用场景

- ShadowProxy、网格合批或骨骼网格转换器提示骨骼数与 BindPose 数不匹配。
- Prefab 仍引用骨骼数组，但生成/导入的 Mesh 数据出现空 BindPose。
- FBX 更新后，Prefab、导出 Mesh 与源导入结果可能不一致。

## 2. 前提与依赖

- 明确报错检查的是哪个 Renderer、哪个 Mesh 及哪个生成步骤；不要根据截图推断整套角色都损坏。
- 分开检查 `SkinnedMeshRenderer.bones`、`Mesh.bindposes`、Prefab/Mesh 引用 GUID、FBX 导入结果和工具生成的序列化 Mesh。
- FBX `.meta` 的动画压缩改动与网格蒙皮/BindPose 改动是不同数据；需要对照具体导入结果，不凭同一提交或同一文件夹认定因果。
- 只有在确认网格本来不需要蒙皮后，才讨论从 ShadowProxy 或生成流程中排除它。

## 3. 实现或排查步骤

1. 从异常栈定位工具的失败分支和它比较的两个数组/数据源。
2. 在实际 Prefab 中找到该 Renderer 与 Mesh GUID，读取骨骼数量、Mesh 子网格结构和 BindPose 数量。
3. 对照同一角色当前 FBX 导入后的 Mesh；确认异常在 FBX 导入、Mesh 导出/生成还是 Prefab 绑定阶段首次出现。
4. 若 FBX 已无 BindPose，先修复/重导入源蒙皮或 FBX 导出设置；若 FBX 正确而生成 Mesh 缺数据，再排查网格生成器。不要只在工具里跳过校验以让任务继续。
5. 保存原资产与引用状态，修正源数据后重建 Mesh/Prefab，再运行最小生成用例和角色动画/阴影回归。

## 4. 风险与不适用边界

- 一个 Mesh 的空 BindPose 不足以证明整个 FBX 或角色都错误；需检查实际消费者与源数据。
- 排除网格可能让 ShadowProxy 构建“通过”，但也可能静默丢掉脸部、装备或阴影几何。
- 子网格数量变化、LFS 对象更替与 BindPose 丢失可以共现，但共现本身不是根因证明。
- 本日项目案例仅静态定位到数据不一致，源 FBX 导入结果未检查，因此本方法用于定位，不代表已确认某种导入器缺陷。

## 5. 验证与回退

- 修复后确认每个受处理的 SkinnedMeshRenderer 骨骼数组与 Mesh BindPose 数据满足目标工具契约。
- 检查生成 Proxy 的网格、骨骼、顶点权重、材质引用和目标动画/阴影画面。
- 记录 Unity 导入器设置、源 FBX 版本、生成输出及工具版本；用备份或版本控制恢复修改前 FBX、Mesh 与 Prefab。
- 静态序列化检查不能替代 Unity 中重新导入、生成和运行角色的验证。

## 来源

- [01a1f95e-70ce-7931-a79f-6cbdd85de5b3](../../../../VA_Worlk_memory/sessions/01a1f95e-70ce-7931-a79f-6cbdd85de5b3.md)：ProjectACG Main 的 100601 face 网格和 ShadowProxy 报错。
<!-- END automation:ta date:2026-11-20 layer:REFERENCE -->
