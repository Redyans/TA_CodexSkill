<!-- BEGIN automation:ta date:2026-11-25 layer:PROFILE -->
# ProjectACGMain2 Shader 与枪械控制记录｜2026-11-25

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。可迁移的状态迁移与变体核验见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-25.md)；工程规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`CTL-02`、`VAL-03`。下列实现、扫描和编译结果均为会话报告，本日报没有重新读取项目文件或运行 Unity。

## 1. `Chara_Cloth_V2` LOD 与调试窗口

来源：[01a20c7d-9329-76b2-8555-e4bd0b49a9aa](../../../../../VA_Worlk_memory/sessions/01a20c7d-9329-76b2-8555-e4bd0b49a9aa.md)，北京时间 21:03–22:40。

- 用户要求将另一工作区实现移入 Main2，并最终限定为 Shader 完整实现及 Editor 调试工具；运行时控制器和 Bundle 收集变更不属于最终 Main2 改动范围。Main2 原有四个 Shader/HLSL 未提交文件改动需保留。
- 会话报告 Main2 Shader 为 `LOD 300` 完整档和 `LOD 100` 低档。低档移除各向异性与 MatCap 高光、URP 主光阴影、胶囊阴影、PerObject 阴影、描边/平面阴影、最终颜色渐变和循环虚拟灯；保留 Toon 光照、普通 Rim、URP 附加灯及非循环全局背光。高档有 6 个 Pass、低档 3 个 Pass。
- 新增 `Tools > Debug > Chara Cloth Shader LOD` Editor 窗口，切换 `LOD 300`、`LOD 100` 或 Shader 默认值。它修改已加载的共享 Shader 实例，会影响所有使用该 Shader 的材质。源工作区会话提醒 QualityModule 可能在 Play Mode 初始化时重置上限为 300；Main2 是否有相同重置路径没有确认，Main2 本次没有保留新的运行时控制器。
- Main2 原有的各向异性 `saturate(layeredSpecular)` 改动和未提交 Bindings/HLSL 工作区内容被报告为保留，没有被覆盖。
- **会话报告验证**：静态结构/功能断言及 `Assembly-CSharp-Editor.csproj` 编译通过，0 错误、0 警告。Unity Shader 编译和场景 A/B 画面对比未验证。

## 2. MaskMap 参数化后的粒子材质

来源：[01a21166-764f-7f43-bacd-6bbb6db3faa3](../../../../../VA_Worlk_memory/sessions/01a21166-764f-7f43-bacd-6bbb6db3faa3.md)，北京时间 14:31–14:59。

- **现象与根因报告**：`E_Death_Character_Particle_1.prefab` 中 `lizi_Add_2` 显示为黑色不透明矩形。贴图为无 Alpha 的 RGB，红通道承载遮罩。旧材质仍有 `_MASKMAP_ON`，但 `5aa526a` 后 Shader 改为检查 `_Mask_Toggle` 和 `_NBShaderParameterTierMask.y`；继承的 `_Mask_Toggle=0` 使遮罩被跳过。
- **修正报告**：将 `mat_fx_wss_particle_11.mat` 的 `_Mask_Toggle` 从 0 改为 1；保留参数化实现，不重新添加 `_MASKMAP_ON` 变体。会话扫描 2,030 个 NBShader 材质，没有发现其他确认存在同类关闭问题的材质。
- **验证边界**：`git diff --check` 通过；粒子特效没有在 Unity 中播放复验，扫描结论和材质修正均未在本日报重跑。

## 3. Scene/New 雾效收窄与遗漏

来源：[01a2119a-5d18-7522-b9f0-e44b27eeb6c7](../../../../../VA_Worlk_memory/sessions/01a2119a-5d18-7522-b9f0-e44b27eeb6c7.md)，北京时间 15:30–16:04。

- **首次修改报告**：对 `Assets/Shader/Scene/New` 中 29 个 Shader 的 32 条 Fog pragma 声明改为无雾或 `FOG_LINEAR`，并从 `BattleScene_Convert2D.shader` 移除显式 EXP/EXP2 判断。目录静态检查和 `git diff --check` 报告通过；Unity 编译桥被既有 Editor C# 错误阻塞。
- **复查更正**：`LambertOutline.shader` 仍有 `#pragma multi_compile_fog`，所以首次“目录内无该声明”的结论错误。另有 `BakedShaderLighting.hlsl` 按 `_TABakeReferenceFogParams` 计算 Linear/EXP/EXP2，`BakeShaderService.cs` 会从场景 `RenderSettings.fogMode` 写入该参数；只改 pragma 没有覆盖这条路径。
- **依赖影响报告**：`A1BOSS` 与 `Demo_Scene` 使用 EXP 场景雾；会话报告前者引用 `BaseLit`、草、`TerrainMeshBlend6`、`UnlitDecal`，后者引用 `CustomSkybox`。切换为 Linear 或接受失去原 EXP 效果需要由项目决定。SVC 中仍有 `BattleScene_Grass`、`TerrainMeshBlend6`、`UnlitDecal` 的 EXP 记录，且 `BattleScene_Grass` 在 SVC 白名单中；不应全局删除其他 Shader 的 EXP 条目。另有两个 EXP 场景在该次静态检查中没有发现对 Scene/New Shader 的引用。`BattleScene_Convert2D` 的 `MixFog` 在复查时为注释状态。
- **未验证**：Unity Shader 编译、场景画面和目标设备未通过；当前信息来自会话里的静态检查报告。

## 4. 强制 Shader 关键字与 Pass 配置身份

来源：[01a211ab-2e91-7941-98f6-a0b7edb35e84](../../../../../VA_Worlk_memory/sessions/01a211ab-2e91-7941-98f6-a0b7edb35e84.md)，北京时间 15:46–18:26。

- **需求与行为**：每条强制关键字规则可引用多个 Shader 资源并共用一个关键词列表；任一关键词命中即按现有语义剔除。构建回调和 SVC 预览/清理改用 Shader 资源身份。缓存指纹报告使用 GUID 与 local file ID。
- **序列化迁移报告**：Profile 中 BaseLit 规则从 `ShaderName` 改为资源引用，原有 8 个关键词保留；Pass 规则也可引用多个 Shader 和一组 `PassNames`。Pass 名称只在实际构建回调中可见，不从 SVC `PassType` 猜测。
- **状态变化**：会话先报告实现完成，后续检查时发现字符串字段和旧 Profile 又出现；期间原因没有证据。之后会话报告已恢复资源引用实现，并扩展到 Pass 规则。不能把中间缺失归因到特定拉取或人员操作。
- **验证报告**：OpenSpec、静态引用、GUID、`git diff --check`、`TEngine.Editor` 与 `Assembly-CSharp-Editor` 定向编译通过；Unity 导入报告完成。Player/AssetBundle 构建未执行，多个目标 Shader 实际命中及同名 Shader 隔离效果仍未由构建日志证明；OpenSpec 尚有任务未完成。

## 5. `Gun_V2` 与角色渲染控制器

来源：[01a21286-b684-7492-97b0-45120f886cde](../../../../../VA_Worlk_memory/sessions/01a21286-b684-7492-97b0-45120f886cde.md)，北京时间 19:47–22:23。

- **实现报告**：新增 `Gun` 灯光接收掩码；`Gun_V2` 接入虚拟普通灯和虚拟 Rim 灯。Profile/Controller/Inspector 增加独立枪械主光、额外灯、间接光、描边、Rim 和渐变设置，并加入应用、保存、复制、重置路径。后续按最新 Shader 修复 `_RimMaskRootPosition` 未声明问题。
- **会话报告验证**：`AOT.csproj` 与 `Assembly-CSharp-Editor.csproj` 定向编译无错误，目标文件 `git diff --check` 通过。Unity Shader 编译与画面验收未完成；灯械 Rim 形状/颜色及阴影相关值仍共享角色设置。
- **无画面变化问题未收敛**：静态代码链路显示 Controller 写入枪械全局参数，Shader 读取对应值；这些全局参数不会改 `.mat` 属性，也不会反映在材质预览球。可能的检查点包括 Renderer 实际材质是否为 `Gun_V2`、预览隔离是否跳过 `ApplyNow`、其他 Controller 是否覆盖全局参数，以及 Hall Profile 是否保存 `_gun*` 字段。会话没有运行时证据确认具体原因。

## 6. 窗口结束时的未处理请求

来源：[01a2136e-279b-7170-937c-a903577d1199](../../../../../VA_Worlk_memory/sessions/01a2136e-279b-7170-937c-a903577d1199.md)，北京时间 23:58。

- 窗口内只有为 `Monst_V2.shader` 的厚度染色增加贴图控制这一请求，没有窗口内实现、根因或验证结果。该会话的后续答复时间为次日 00:00 之后，已排除在本日日报之外。

## CORE 候选

- 无。参数值、Shader 名、材质、Scene 路径、剥离 Profile 和控制器状态均依赖 ProjectACGMain2；多个修改仍缺 Unity/构建/画面证据。可复用的检查方法见 Shader REFERENCE 和既有 `CMP-01`、`CTL-02`、`VAL-03`。

<!-- END automation:ta date:2026-11-25 layer:PROFILE -->
