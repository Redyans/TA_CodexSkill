<!-- BEGIN automation:ta date:2026-12-09 layer:PROFILE -->
# ProjectACGMain2 材质调色运行时优化｜2026-12-09

> 类型：PROFILE。工作区：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。本 Profile 仅记录会话内 Main2 的实现和验证报告；本轮没有读取源码、测试产物或 Android 包。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-09.md)、[LUT 快速路径参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)。

## 1. 来源

[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)：消息 761–806 覆盖构建报错、用户约束、源码核查、优化实现和编译结果；这些消息均落在本日报告窗口内。

## 2. 性能优化与构建边界

- **项目事实/现象**：用户报告材质调色资源预检导致 `BuildFailedException`，并要求调色功能不能阻止构建。随后检查发现此前所称的第 1、2、3、5 项优化没有完整保留在当时源码中；仅编译成功并不足以证明运行时优化已完成。
- **项目约束或修正**：后续报告称优化已落地：未启用输出组提前跳过签名和 LUT 处理，但保留角色从场景组继承输入；Profile 与 LUT 形状增加缓存，并由参数、曲线引用/编辑变化失效；`BakedLocked` 跳过实时 Profile 解析与形状签名，仍允许曝光、强度和角色预调色控制；离线 LUT 只检查 RGBAHalf 采样及线性过滤，实时生成/过渡另外检查 Render 与 Builder 能力，某组生成失败不连带关闭有效离线 LUT。
- **构建修正**：材质调色资源预检从自动构建回调移除，改为手动菜单；预检失败仅告警并继续，YooAsset 原有强制资源校验维持。用户明确要求的“该功能不阻断构建”是此项目行为边界。
- **验证证据**：最终消息报告 Core Runtime、URP Runtime、URP Editor、调色验证程序集与 `TEngine.Editor` 均编译 0 错误。更早消息还报告构建预检程序集和 `git diff --check` 通过。上述均为会话报告，本轮未独立复验。
- **未验证项/回退**：最终报告明确未运行 Unity 菜单 `TA_Tools → Render → 验证材质调色性能优化`，没有隔离 GPU 输出、完整场景/Timeline 回归或 Android 真机验收。需要在 Main2 当前工程和目标设备重新验证；不能把程序集编译当成画面、缓存失效或移动端兼容证据。回退按各组调度、缓存失效、构建预检的独立差异处理，不恢复会阻断构建的回调。

## 3. 规则候选与边界

候选：预检工具不应在缺少明确构建契约时意外阻断发布；但该决定依赖用户要求和项目构建策略，留在此项目 Profile，不进入 CORE。优化思路参见 [可迁移参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)，并沿用既有 Shader CORE 的行为保真与分层验证条款。
<!-- END automation:ta date:2026-12-09 -->
