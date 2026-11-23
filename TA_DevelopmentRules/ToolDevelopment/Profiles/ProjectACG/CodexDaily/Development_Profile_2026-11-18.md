<!-- BEGIN automation:ta date:2026-11-18 layer:PROFILE -->
# ProjectACG 角色池、NPC Prefab 与云资源工具 Profile｜2026-11-18

> 类型：PROFILE；项目：ProjectACG / ProjectACGMain；记录当天会话报告中的工具实现、问题和验证状态；日报未重新读取项目源码或运行 Unity。
> 关联参考：[Unity 对象池状态恢复与资源命名适配](../../../references/CodexDaily/Development_Reference_2026-11-18.md)；模块入口：[ToolDevelopment](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 项目事实与现象

### 1.1 编队角色只显示枪械

- ADB 设备截图复现两个编队槽位只显示枪械；日志显示角色 Prefab 已加载，武器成功挂到 weapon_r。三个本地角色 Prefab 均报告存在启用的 SkinnedMeshRenderer，未见禁用节点或 LODGroup。
- 详情预览 Timeline 可把 Renderer.forceRenderingOff 设为 true 隐藏旧角色；对象池旧逻辑只恢复 Renderer.enabled。两套状态相互独立，模型再次由编队复用时可能仍被强制隐藏，而独立武器继续绘制。
- 会话报告修改 OutGameCharacterPool.cs 保存/恢复 forceRenderingOff，并在 OutGameCharacterPoolReuseTests.cs 增加详情角色释放后由编队复用的回归用例。

### 1.2 NPC FBX→Prefab 工具

- 约定：FBX mesh_6001001，Prefab pre_npc_6001001；无 QHigh/QLow。用户明确，输出 Mesh 部位名来自 FBX 内部 Mesh 名，不固定为 _body；类型前缀换为 npc，源 Mesh 有描边时才保留可选 _Ed。
- 会话报告在 CharacterFbxPrefabBuilderWindow.cs 增加无品质文件名/路径识别与 Mesh 命名转换、NPC 单步默认配置重置、工具窗口和配置 Inspector 重置接入；新增 PrefabBuildPipeline_npc.asset 及说明/测试。
- NPC 默认流程为单步、无品质与 LOD；隐藏仅适用于 QHigh/QLow 的代理更新和 Timeline 入口。

### 1.3 AnimatedClouds Unity 资源生成器

- 会话报告 UE 导出资源、Shader/HLSL 和 Editor 生成器已放入 ProjectACG；生成器计划创建 32 个材质与 16 个样例 Prefab。
- Unity 已开目标工程时 BatchMode 被 HandleProjectAlreadyOpenInAnotherInstance 阻止；后续界面操作因用户键盘 Escape 停止。未确认材质和 Prefab 实际生成。

### 1.4 本机 ADB 工具

- 单独会话报告本机 Unity Android SDK platform-tools/adb.exe 可从 PATH 调用，版本 Android Debug Bridge 1.0.41、build 32.0.0-8006631。这是当天主机环境观察，不保证其他机器或后续环境相同。

## 2. 根因、修正与取舍

- 编队现象更符合角色池遗漏 forceRenderingOff 恢复，而不是武器挂点或模型资源未加载；设备未逐实例记录该 Flag，因此仍是高吻合推断。
- NPC 配置改用 NPC 类别，但 Mesh 部位名保留源 FBX 信息，避免模板把不同源 Mesh 统一成 _body。
- AnimatedClouds 的源码/资源接入不等于 Unity 生成资产已完成；目标工程单实例限制需要通过现有 Editor 入口处理，不能据代码已落盘报告 Prefab 已生成。

## 3. 会话报告的验证证据

| 检查 | 会话报告 | 边界 |
| --- | --- | --- |
| 角色池修复 | git diff --check；打开的 Unity 已重新编译 GameLogic.dll 和 PlayMode 测试程序集，新增用例编译产物存在。 | PlayMode 未执行，未安装/复测设备，也未直接读到隐藏 Flag。 |
| NPC 工具 | Editor 与 Editor.Tests 目标程序集构建通过，0 错误；git diff --check 通过。 | EditMode 未运行；没有 6001001 FBX，未实际生成 Prefab。 |
| AnimatedClouds | 会话报告 AOT 编译产物更新且无云脚本错误。 | 生成器未完成；另有无关测试字段编译错误；无交界或设备验收。 |
| ADB | adb --version 报告正常。 | 仅当前 Windows 环境；不是项目构建/运行验证。 |

## 4. 未验证项与回退

- 角色池先运行新增 PlayMode 用例，再在相同角色槽位重新打开编队，确认 forceRenderingOff 被恢复；若业务隐藏被破坏，按隐藏 owner 收窄对象池状态重置。
- NPC 工具需在真实多 Mesh NPC FBX 上生成并检查部位名、_Ed 判定、Prefab 名、配置字段和引用；EditMode 未执行。
- 云资源生成器需在已打开的正确 ProjectACG Unity 中运行，确认材质/Prefab 数量、贴图导入设置和 Shader 编译，再看交界淡化与透明排序。
- 若任务迁移到另一主机，重新检测 ADB 路径和版本；不要把当前环境状态视作项目依赖。

## 来源会话

- [01a1edf0-8bc9-7c43-9580-deedc0fda053](../../../../../VA_Worlk_memory/sessions/01a1edf0-8bc9-7c43-9580-deedc0fda053.md)
- [01a1eec8-eafa-7321-94a5-e047cdc01dd4](../../../../../VA_Worlk_memory/sessions/01a1eec8-eafa-7321-94a5-e047cdc01dd4.md)
- [01a1ede0-d35d-7793-bfa7-df195aaf8145](../../../../../VA_Worlk_memory/sessions/01a1ede0-d35d-7793-bfa7-df195aaf8145.md)
- [01a1ecc6-a069-71d0-802c-e6e9246c99ba](../../../../../VA_Worlk_memory/sessions/01a1ecc6-a069-71d0-802c-e6e9246c99ba.md)

<!-- END automation:ta date:2026-11-18 layer:PROFILE -->
