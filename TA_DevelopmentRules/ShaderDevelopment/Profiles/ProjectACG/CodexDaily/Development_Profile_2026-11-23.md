<!-- BEGIN automation:ta date:2026-11-23 layer:PROFILE -->
# ProjectACG NBShader 材质参数与 SVC 记录｜2026-11-23

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACG/Client`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-23.md)；规则入口见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CTL-02`、`VAL-03`。以下仅记录窗口内会话报告；本日报未重新读取项目源码、材质或构建日志。

## 1. `_VERTEX_OFFSET_MASKMAP` 改为材质参数

来源：[01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)，北京时间 00:04–11:30。

- **实现报告**：遮罩启用改由 `_VertexOffset_Mask_Toggle` 控制；仍受顶点偏移父开关和 FeatureLevel 参数掩码约束。关闭遮罩时不处理遮罩 UV、不读对应 Custom Data，也不采样遮罩贴图，顶点偏移主体逻辑保留。
- **源码状态报告**：活动 Shader pragma 和 FeatureLevel Pass 编译关键词清单移除 `_VERTEX_OFFSET_MASKMAP`；FeatureLevel 配置 ID 保留以驱动参数掩码；Inspector 不再写旧 Keyword。
- **材质状态报告**：扫描 1,828 个 NBShader 材质，9 个参数开关开启；其中 5 个还序列化旧 Keyword，另 4 个参数虽开启但顶点偏移父开关关闭，因此功能实际仍关闭。会话明确未修改材质资产。
- **SVC 状态报告**：主 SVC 共 349 条：PassType 13 有 322 条、8 有 25 条、14 有 2 条；旧 Keyword 出现在 8 条（13 有 4 条、8 有 4 条）。静态去掉该 Keyword 后仍为 349 个组合，没有因去重减少记录。
- **构建解释**：当前 Shader 活动声明不再产生带该 Keyword 的候选，因此旧记录不会作为相同 Keyword 组合原样进入构建；但此工程的 SVC 白名单按 PassType 与完整 Keyword 集合匹配，无精确项时存在 fallback，可能影响实际保留候选。会话建议重收 SVC 并检查 fallback 告警。

## 2. 验证与未验证项

- 会话报告通过代码静态检查和 `git diff --check`。
- 本次改动没有匹配的 Unity Shader Bridge 新结果；旧诊断属于先前请求，不能作为本次编译证据。
- 没有 Player 构建，未确认最终编译变体、构建告警或移动端动态分支性能。
- CORE 候选：无。Keyword、FeatureLevel、材质数量、SVC 计数和 fallback 都依赖本项目当前快照；跨项目方法见参考，不复制正式规则。

<!-- END automation:ta date:2026-11-23 layer:PROFILE -->
