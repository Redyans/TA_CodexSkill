<!-- BEGIN automation:ta date:2026-11-24 layer:PROFILE -->
# ProjectACGMain2 SVC 工具范围与 Git LFS 诊断｜2026-11-24

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-24.md)、[ShaderVariantCollection 合并工具参考](../../../references/shader-variant-collection-merge-tool.md)。以下只依据目标时间窗内的会话报告。

## 1. 指定 Shader 覆盖目标范围

来源：[01a20d71-8e64-7162-94b4-1b1e9a9d5205](../../../../../VA_Worlk_memory/sessions/01a20d71-8e64-7162-94b4-1b1e9a9d5205.md)，北京时间 20:06–20:17。

- 工具：`Assets/Editor/TA_Tools/TA/ShaderVariantCollect/ShaderVariantCollectionMergeWindow.cs`。
- **原问题**：选择“指定 Shader 的全部变体”并执行“覆盖目标”时，之前会清空整份目标 SVC，其他 Shader 条目也会丢失。
- **修正报告**：指定 Shader 时只替换该 Shader 的变体并保留其他 Shader；选择“全部输入变体”时才整体替换。覆盖说明、确认框和“将移除”预览同步调整。
- **验证边界**：`git diff --check` 通过、Unity 已导入脚本；Client 编译被另两处 HotFix 错误阻断（`CharacterAnimationPlayableSession.cs:418`、`HallCharacterController.cs:227`）。没有在 Unity 工具窗口实际执行合并，因此目标 SVC 行为未验收。

## 2. Git LFS 下载中断

来源：[01a20944-1e74-7712-9ebe-f18206670818](../../../../../VA_Worlk_memory/sessions/01a20944-1e74-7712-9ebe-f18206670818.md)，北京时间 00:36–00:41。

- 请求对象 `Map_ACG_AIchat_Hall_LM0_final.hdr` 时 Git LFS smudge 收到 EOF，pull 未完成。日志未显示 401 或 404；端口可连通但不能证明对象接口稳定。
- 当时本地 `master` 落后 `origin/master` 79 个提交，工作区报告有 277 项改动、无未合并冲突。目标 HDR 显示为已删除，索引保留旧 pointer；会话建议暂停 pull/checkout/restore，以免覆盖现状。
- 独立终端的 fetch 诊断因缺少 UGit 凭据无法完成；命令只针对 LFS 缓存、未更新工作区。实际对象下载是否恢复仍未验证。

## CORE 候选

- 无。工具窗口行为、SVC 目标和本地 Git 状态均为 ProjectACGMain2 快照；功能验证与 LFS 下载闭环都未完成。

<!-- END automation:ta date:2026-11-24 layer:PROFILE -->
