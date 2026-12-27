<!-- BEGIN automation:ta date:2026-12-22 layer:PROFILE -->
# ProjectACGMain CharacterPrefabBuilder 6002001 Profile｜2026-12-22

> 类型：PROFILE；目标资源为 `Assets/AssetRaw/character/npc/6002001/model/mesh_npc_6002001.fbx`。本日报不改主工程资源。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-22.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-22.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 现象与根因

旧 Prefab 的五个部件是 `MeshFilter + MeshRenderer`，新版 FBX 对应部件变成 `SkinnedMeshRenderer`；Unity 添加蒙皮渲染器会自动移除旧 `MeshRenderer`，原位更新保护将合法类型转换误判为丢失组件。此前归因到 ShadowProxy 销毁后字典查找是错误归因。

## 2. 修正与证据

会话报告生成工具已支持 `MeshRenderer` 与 `SkinnedMeshRenderer` 双向转换，保留材质、手工组件和可迁移引用；隔离工程生成成功，39 项回归测试通过，22,953 顶点与源 FBX 一致，阴影代理 77 根骨骼验证通过，原 Prefab GUID 保持不变。主工程目标 Prefab 未被日报覆盖。

## 3. 未验证与回退

主工程编译恢复后可右键 FBX 执行“Prefab生成 → 更新已有Prefab”，但主工程实际画面、挂点位置和完整重复生成/反向转换仍需复验。隔离成功不能替代主工程验证；回退保留原 Prefab、FBX、Mesh 和 `.meta`，先在副本验证后保存正式资源。

## 4. 来源

- [01a29ded-599c-7620-b438-4d6a5cd15a25](../../../../../VA_Worlk_memory/sessions/01a29ded-599c-7620-b438-4d6a5cd15a25.md)
<!-- END automation:ta date:2026-12-22 layer:PROFILE -->
