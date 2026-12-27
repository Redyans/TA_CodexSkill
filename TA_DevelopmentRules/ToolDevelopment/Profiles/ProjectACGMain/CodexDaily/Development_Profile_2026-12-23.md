<!-- BEGIN automation:ta date:2026-12-23 layer:PROFILE -->
# ProjectACGMain 资产工具、程序集与 Jenkins Profile｜2026-12-23

> 类型：PROFILE；工程与构建事实均为会话报告，本日报未打开项目源码、Jenkins 或 Unity。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-23.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-23.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. CharacterPrefabBuilder：6002001 原位更新

会话报告源 FBX 的 5 个部件由 `MeshRenderer` 变为 `SkinnedMeshRenderer`，Unity 移除旧组件后触发原位更新保护；早先“销毁对象后按 InstanceID 查字典”的推断被后续隔离测试结果纠正。

会话报告已修改 `Client/Assets/Editor/TA_Tools/Character/CharacterPrefabBuilder/CharacterPrefabInPlacePreservation.cs`，支持渲染组件双向转换，并保留材质、手工组件和可迁移引用。隔离 Unity 工程报告 39 项测试通过、22,953 个顶点与源 FBX 一致、阴影代理 77 根骨骼通过、Prefab GUID 不变。工作区原有 FBX 等资源没有覆盖。

**未验证：**主工程内更新 Prefab 后的实际画面和挂点位置仍需复验；隔离工程成功不能替代主工程验证。

## 2. TA 效果工具程序集引用

针对两条 `CS0246`，会话报告在 `Client/Assets/Editor/TA_Tools/Effect/TA_Tools.Effect.Editor.asmdef` 添加了 `GameArt` 引用。JSON、GUID、依赖方向及 `git diff --check` 检查通过。

**未验证：**Unity 实际重编没有确认。修复依赖工作区中已有但未跟踪的 `GameArt.asmdef`；会话没有修改该文件或其他迁移内容。

## 3. Jenkins #1781 Android 构建与发布

会话报告 HybridCLR/GameArt、Unity Android 构建、APK 生成归档和资源上传均成功；失败发生在最后的内网 CDN 版本索引更新：

`H:\ProjectACGResourceServer\ProjectACG\Android\develop\versions.json`

错误为 `CDN release failed: [WinError 5] Access is denied`。当时机器没有 `H:` 盘，无法确认文件占用、只读属性或 Jenkins 账号权限中的具体原因。会话建议保留已归档 APK 与 `release.zip`，由服务端权限/占用处理后重新发布，无需重跑完整构建或改 GameArt 代码。具体链接和包内容未在本日报复验。

**未验证：**内网热更及真机更新流程没有验收。

## 4. 候选与边界

Prefab 组件转换和程序集引用都依赖当前 ProjectACGMain 的资产/asmdef 结构，不能提升为跨项目规则。Jenkins 的 `Access denied` 只定位到版本索引替换阶段，不能据此断定权限或占用根因。Unity 与真机未验证项按 [TOOL-VAL-01/02/03](../../../README_Tech_TAToolDevelopmentRules.md) 继续核查。

## 5. 来源

- [01a29ded-599c-7620-b438-4d6a5cd15a25](../../../../../VA_Worlk_memory/sessions/01a29ded-599c-7620-b438-4d6a5cd15a25.md)
- [01a2a0d6-75fa-7123-b648-7a3ec1c5591b](../../../../../VA_Worlk_memory/sessions/01a2a0d6-75fa-7123-b648-7a3ec1c5591b.md)
- [01a2a0fd-daab-7093-a8cc-d33a6d668619](../../../../../VA_Worlk_memory/sessions/01a2a0fd-daab-7093-a8cc-d33a6d668619.md)
<!-- END automation:ta date:2026-12-23 layer:PROFILE -->