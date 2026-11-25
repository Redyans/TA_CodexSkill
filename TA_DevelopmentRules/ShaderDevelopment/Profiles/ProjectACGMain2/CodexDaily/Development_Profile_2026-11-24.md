<!-- BEGIN automation:ta date:2026-11-24 layer:PROFILE -->
# ProjectACGMain2 NBShader 同步与 BaseLit 比对记录｜2026-11-24

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。源码变更背景见 [ProjectACG Shader Profile](../../ProjectACG/CodexDaily/Development_Profile_2026-11-24.md)；通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-24.md)。本日报只读会话消息，未重新检查目标工程资产。

## 1. NBShader 跨工程同步

来源：[01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)，北京时间 19:04–20:27。

- **同步报告**：复制 20 个 NBShaders2 包源码文件；目标包与源工程一致，原有 `.meta` GUID 保持不变。同步 35 个材质文件，保留 Ramp 参数值并清理旧 `_COLOR_RAMP` keyword。
- 更新目标主 SVC 与 JSON 清单，仅改变 NBShader 项；NBShader 区块从 503 条降至 484 条，目标 SVC 总计 2,027 条。全工程扫描报告 1,976 个 NBShader 材质均无旧 Ramp keyword，SVC 也无该旧记录；`git diff --check` 通过。
- 用户询问保留材质中的旧 `_COLOR_RAMP` 是否影响效果。会话答复称没有活动 pragma 时，序列化旧 keyword 不会产生该编译变体；但运行时应用 Tier 会主动清理参数化特征的旧 keyword。当前同步结果已清理，不应将“历史材质可暂留”误写成“本次目标保留”。
- **独立一致性比对**：会话报告两边 `BattleSceneBaseLit.shader` 的 SHA-256 显示相同（文本显示为 `EF0F0C5C...BE796B70F`）、大小同为 13,356 字节，`.meta` GUID 同为 `2e3f5a2d54b44621a0c2d338c22148d4`；两边 Git 均无该文件未提交改动。此为会话报告，日报未自行哈希复验。
- **未验证**：Main2 Unity Editor 当时未运行，未做目标工程 Shader 编译、Player 构建或运行时验证。

## CORE 候选

- 无。该同步对象、材质数、SVC 计数和 GUID 比对均只描述 Main2 当前快照；通用迁移方法见参考文档。

<!-- END automation:ta date:2026-11-24 layer:PROFILE -->
