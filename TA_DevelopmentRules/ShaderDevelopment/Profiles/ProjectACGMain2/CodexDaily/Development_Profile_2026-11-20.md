<!-- BEGIN automation:ta date:2026-11-20 layer:PROFILE -->
# ProjectACGMain2 云组件迁入与打包依赖｜2026-11-20

> 类型：PROFILE；项目：ProjectACGMain2，工作目录来自 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用方法见 [云层参考](../../../references/CodexDaily/Development_Reference_2026-11-20.md)；模块规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md)，并按需引用 CMP-01、ORG-03、VAL-01～03。

## 1. 云体积脚本与 Shader 迁入

来源：[01a1f98a-9ef9-7a31-8b2a-7bb502e4124d](../../../../../VA_Worlk_memory/sessions/01a1f98a-9ef9-7a31-8b2a-7bb502e4124d.md)，北京时间 23:21–23:50。

- **项目事实/需求**：将 `Assets/TA_Test/LYJ/SeaCloud/Clouds/Scripts/CloudsVolume.cs` 与同目录的 `CloudsVolume.shader` 适配到工程，要求可进入 Player 包，并与现有 `Assets/GameScripts/AOT/GameArt/Clouds/CloudsVolume.cs` 区分。
- **修正报告**：新脚本命名为 `SeaCloudsVolume.cs`，放在 `Assets/GameScripts/AOT/GameArt/Clouds/`；Shader 使用独立名 `SeaCloudVolume.shader`，放在 `Assets/Shader/Scene/New/CloudSea/`。保留 GUID 与序列化字段；修复网格不可读时回退路径的 UV 空引用。
- **依赖闭包报告**：六个使用该 Shader 的材质和三张纹理迁至 `Assets/AssetRaw/Materials/CloudSea`。理由是 `Assets/TA_Test` 不在该项目 YooAsset Collector 收集范围，而 `AssetRaw/Materials` 递归收集材质并启用 Shader 自动收集。
- **验证报告**：移动前后九项资源 SHA-256/GUID 保持不变；测试场景引用解析；AOT 程序集含新类型；Unity 2022.3.62f3 Shader Navigator 诊断为 0；YooAsset 地址重名与 GUID 检查报告通过。
- **未验证项**：没有执行完整 YooAsset 包体、目标平台构建或正式场景渲染验收。隔离 Shader 编译和 AOT 产物不能替代包体闭环。

## 2. 保持旧组件边界

旧 `CloudsVolume.cs` 未重命名或覆盖，新类使用 `SeaCloudsVolume`，以免现有场景脚本 GUID、程序集归属和类型引用发生冲突。此命名与资源路径是该 checkout 的事实，迁到其他工程前需重新检查已有类型、Prefab GUID、AOT/HotFix 边界和资源收集规则。

## 3. 待验证项与回退

- 在目标构建环境生成 YooAsset 包，确认六个材质、三张纹理、Shader 与脚本均进入正确资源/程序集。
- 在正式场景检查网格旋转、透明排序、深度遮挡、缺失 UV 回退和材质切换。
- 回退时按原 GUID 与 SHA-256 清单恢复脚本、Shader、材质、贴图和 `.meta`，并确认旧 `CloudsVolume` 引用不变。
- 没有足够证据把该项目的收集路径或类型命名提升为跨项目规则。
<!-- END automation:ta date:2026-11-20 layer:PROFILE -->
