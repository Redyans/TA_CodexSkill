<!-- BEGIN automation:ta date:2026-11-25 layer:PROFILE -->
# ProjectACG Cloth Shader LOD 记录｜2026-11-25

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACG/Client`。可迁移的 LOD 方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-25.md)；既有行为保真与验证要求见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`VAL-03`。以下状态来自会话消息，本日报未重新读取 Shader 或运行 Unity。

## Cloth `Chara_Cloth_V2` 两档实现

来源：[01a20c7d-9329-76b2-8555-e4bd0b49a9aa](../../../../../VA_Worlk_memory/sessions/01a20c7d-9329-76b2-8555-e4bd0b49a9aa.md)，北京时间 19:37–20:54；之后 Main2 的移植讨论在对应 Profile 记录。

- **目标与结果报告**：`Assets/Shader/Character/Chara_V2/Chara_Cloth_V2.shader` 使用完整 `LOD 300` 与低档 `LOD 100`。低档只保留 Forward、MotionVectors、DepthOnly；移除各向异性高光、MatCap、描边相关 Pass、平面阴影、PerObject Shadow、URP 主光阴影、胶囊阴影和最终颜色渐变，普通光照计算保留。
- **运行时接入报告**：新增 `CharacterShaderLodController`，Editor 上限设为 300、Player 为 100，并接入 QualityModule；YooAsset `RuntimeShaders` 收集组增加该 Shader。该控制器和收集配置只对应本 Profile 工程，不能直接推断为 Main2 的最终状态。
- **验证报告**：静态结构及功能裁剪断言、`git diff --check` 通过。Unity Shader 编译、目标场景画面对比和设备测试均未完成；日志中的同名错误来自嵌套副本路径，不能作为本 Shader 的编译结果。

## CORE 候选

- 无。两档 Pass、具体裁剪项、控制器质量档和 YooAsset 收集配置均依赖当前工程；低档效果也尚无 Unity 画面验证。跨项目使用前按 Shader REFERENCE 重新检查目标材质、Pass 和控制入口。

<!-- END automation:ta date:2026-11-25 layer:PROFILE -->
