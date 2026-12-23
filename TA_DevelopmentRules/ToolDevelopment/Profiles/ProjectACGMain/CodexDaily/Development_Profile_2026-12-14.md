<!-- BEGIN automation:ta date:2026-12-14 layer:PROFILE -->
# ProjectACGMain 资源生成工具记录｜2026-12-14

> 类型：PROFILE；项目为 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`。以下路径相对仓库；结果均为指定 sessions 的报告，本次未运行 Unity、读取源码或正式资源。

导航：[总览](../../../../Codex_Development_Digest_2026-12-14.md)、[方法参考](../../../references/CodexDaily/Development_Reference_2026-12-14.md)、[Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md)。Timeline 案例修改的是资产复制工具，因此落在 Tool；不重复创建 Timeline 开发记录。

## 1. CharacterPrefabBuilder 同步 BlendShape 默认值

来源：[01a27394-88a2-76a0-a05d-773494ce74c6](../../../../../VA_Worlk_memory/sessions/01a27394-88a2-76a0-a05d-773494ce74c6.md)，消息 2–14。

- **项目事实/现象**：100101 的源 FBX 导入预览权重为 0，但 `pre_hero_100101_QHigh.prefab` 脸部保存 `F_honglian = 100`。会话报告历史中 10 月 29 日已写入该值；这是当天诊断报告，非本次读取 Git 历史。另有看似 `1.90734` 的 UI 数字实际为 `0.000019073486`，不能与真正的 100 混淆。
- **根因**：`CharacterFbxPrefabBuilderWindow.cs` 的保留更新分支复用 `SkinnedMeshRenderer`，只替换 `sharedMesh`，未同步默认权重。Hero 启用 ShadowProxy 时，“重新生成”也可能走保留分支，按钮名不代表完整重建。场景名带星号，只能说明还有未保存场景修改，不能确认额外覆盖的内容。
- **项目约束或修正**：用户明确同步源 FBX 默认权重，零值覆盖零值，合法非零也保留。修改放入公共 Mesh 更新流程，覆盖首次生成、已有更新和 LOD；源目标可能同一 Renderer，在换 Mesh 前先读取权重。目标工具为 `Client/Assets/Editor/TA_Tools/Character/CharacterPrefabBuilder/CharacterFbxPrefabBuilderWindow.cs`。
- **验证证据**：报告工具程序集编译通过、临时 Unity 工程 404 条断言；100101 FBX 副本 64 个默认权重全为零，测试副本原非零值生成并保存后归零，首次/更新/重建和源非零保留通过。重复首次生成测试需要重新提供源 Mesh，已修正测试步骤。
- **未验证项/回退**：正式 Prefab 未重新生成，当前场景与实例覆盖未复验；消息未说明 BlendShape 重命名/重排的映射处理。生成前资源副本和原 FBX 是回退依据，不能声称用户场景已恢复。

## 2. 所有生成 Mesh 固定保留 UV0/UV1

同一[会话](../../../../../VA_Worlk_memory/sessions/01a27394-88a2-76a0-a05d-773494ce74c6.md)，消息 15–23。

- **项目事实/现象**：用户在得知高度渐变依赖后，明确选择所有生成 Mesh 删除 UV2～UV7；原来只有 UV0/UV1 或更少的保持默认。
- **根因/依赖**：角色 V2 的高度渐变读取 UV2，即第三套 UV/`Mesh.uv3`。当前 Hero 平滑法线存在顶点色 RGB，所以删除高 UV 不会删掉这部分描边数据，但会移除高度渐变数据。该结论只针对会话核查的 Hero 数据约定。
- **项目约束或修正**：同一生成器在 Mesh 处理最后清理 UV2～UV7，避免平滑法线或坐标重建后续又写回。UV0/UV1 的数据、维度保留，不补建缺失通道；源 FBX 不变。
- **验证证据**：报告编译通过、Unity 2095 条断言，包括 UV 数据/维度、通道移除、Read/Write 关闭、保存重导入、100101 副本 9 个 Mesh，以及连续更新后的 D3D11 蒙皮出图。此批与上一节 404 是不同轮次，不相加表述为同一个测试总数。
- **未验证项/回退**：正式资源未重生成、实际高度渐变与场景效果未验，无实际内存/GPU 收益。仓库总检查仍被既有文档、GUID、本地化等问题阻断；不以局部测试替代全仓通过。回退保留原输出 Mesh/Prefab 或从未修改的 FBX 按旧规则再生成。

## 3. 现有 Mesh 属性批处理工具入口

来源：[01a27484-e6df-75f0-b629-528a0126cea3](../../../../../VA_Worlk_memory/sessions/01a27484-e6df-75f0-b629-528a0126cea3.md)，消息 2–5。

- **项目事实/现象**：项目已有“Mesh 属性批处理”，无需为同一目的新增工具。源码位置报告为 `Client/Assets/GameScripts/Editor/MeshBatchProcessingWindow.cs`。
- **根因**：本节为工具查询，没有故障根因。
- **项目用法**：菜单 `TA_Tools → TA → Model → Mesh 属性批处理`；Project 右键 `TA_Tools → Mesh 属性批处理`。可选 Normal、Tangent、Color、UV0～UV7；支持多选模型/Mesh、递归目录、Prefab 或 Hierarchy 对象引用的 Mesh。选择目标→勾选通道→刷新目标预览→批量应用。仅删通道时 Read/Write 可保持原值。
- **验证证据**：会话报告只核对源码，没有执行删除或 Unity 内测试。
- **风险/回退**：UV3 是第四套 UV/`Mesh.uv4`；模型删除规则会随重导入持续生效，通过“清除模型通道删除规则并重新导入”恢复。独立 Mesh 原地修改、支持 Undo；共享 Mesh 的所有引用都受影响，先看目标预览。

## 4. Timeline 生成器误将 PNG 当 UTF-8 YAML

来源：[01a274c7-7746-7f52-93bf-2717e959d6b1](../../../../../VA_Worlk_memory/sessions/01a274c7-7746-7f52-93bf-2717e959d6b1.md)，消息 3–12；纯截图消息 2 未作为独立事实。

- **项目事实/现象**：101101 抽卡依赖目录含被引用的 PNG；生成器在预览阶段报编码错误，还没开始复制。
- **根因**：复制计划/执行把目录内所有文件当 UTF-8 Unity YAML，合法 PNG 的首字节 `0x89` 导致严格解码失败。
- **项目约束或修正**：`Client/Assets/Editor/TA_Tools/Animation/UltimateSkillCameraTimelineGenerator/AdmissionTimelineCopyService.cs` 改为只有文件头确认 Unity YAML 才严格解码并 GUID 重写，PNG/音频/模型等非 YAML 依赖通过 Unity 资源复制保持原始字节。引用它们的 `.mat`/Prefab YAML 仍重绑到新依赖。用户明确其他被引用依赖也要能生成，修复不是把 PNG 排除出复制。
- **验证证据**：报告新增“Prefab 真正引用目录内 PNG”的回归用例，更新工具说明，定向 `git diff --check` 通过。
- **未验证项/回退**：Unity 编辑器测试没有运行；当时多个 Unity 进程的工程占用无法确认，未并发操作资源。实际预览、复制、依赖重绑和生成后重导入尚缺运行结果。回退以该复制服务和相应新产物为界，保留原依赖。

## 5. 候选与原规则对应

源默认权重同步与 UV 输出契约属于本项目生成策略；不推广为所有工具的默认行为。已有规则可表达的兼容性、资源写入和验证要求分别引用 [Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-OPS-02`、`TOOL-VAL-02`。二进制/YAML 分类修复只有静态检查结果，保留为候选，等真实 Unity 生成验证后补证；本日报不改正式 CORE。
<!-- END automation:ta date:2026-12-14 -->
