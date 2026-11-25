<!-- BEGIN automation:ta date:2026-11-24 layer:REFERENCE -->
# Unity 构建诊断、SVC 局部覆盖与 LFS 排查参考｜2026-11-24

> 类型：REFERENCE；适用范围：Unity/Jenkins 构建日志归因、SVC 按 Shader 范围覆盖和 Git LFS 下载中断后的低影响诊断。既有工具规则见 [ToolDevelopment](../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-OPS-02`、`TOOL-VAL-01`、`TOOL-VAL-02`；SVC 资产读取与写回细节见 [ShaderVariantCollection 合并工具参考](../shader-variant-collection-merge-tool.md)。项目事实见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-24.md) 和 [ProjectACGMain2 Profile](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-24.md)。

## 1. 适用场景

- Jenkins 报告缺少 Shader 变体日志，但 Unity 构建已在更早阶段失败。
- 用户只想替换一个 Shader 的 SVC 记录，目标中还包含其他 Shader。
- Git LFS smudge/fetch 报 EOF，工作区存在未提交改动或目标文件看似删除。

## 2. 前提与依赖

- 构建诊断要有同一轮日志的时间顺序、失败阶段和最早的 fatal/error；把 Unity 编译、HybridCLR 输出、Post Actions、Shader 报告分别看待。
- SVC 工具必须能识别目标 Shader 的稳定身份与记录集合；先明确是单 Shader 替换还是整个目标覆盖，并取得目标原有记录用于预览。
- LFS 诊断前读取当前分支、ahead/behind、冲突、索引状态和完整工作区改动；确认可用凭据的终端，但不要把凭据写入命令、报告或工作区。
- 静态日志解释或工具脚本导入都不等于构建、SVC 写回或远端对象下载已实测成功。

## 3. 实现或排查步骤

### 3.1 按构建时间顺序定位首个失败

1. 从失败任务的同一次日志中排序时间戳，找出 Unity/脚本编译最早的错误，再看后续构建命令是否因缺少输出文件而主动中止。
2. 区分源头错误与下游检查：例如 HybridCLR 检查不到必需 DLL，能确认该阶段因产物缺失终止；若日志没有更早的编译错误，根因仍未知。
3. 把 warning、Post Actions 告警和 Unity 失败状态分开。失败之后才打印的空报告目录告警，不能解释更早的脚本编译失败。
4. 授权、缓存、脚本编译和 Shader 编译可能是不同问题。一个环境告警仅在时间和调用链支持时才升级为根因。
5. 修复首个脚本/程序集错误后，再单独重跑 Shader 报告路径；需要完整重新编译时才启用工程提供的强制重建选项。

### 3.2 将 SVC 覆盖范围限制到选择项

1. 定义操作语义：选中“指定 Shader 的全部变体”时只删除并替换目标中该 Shader 的记录；选中“全部输入变体”时才替换整份目标。
2. 执行前预览受影响 Shader、目标原有记录数、将移除的记录数和输入写入数；确认对话框使用相同范围，避免按钮、说明和实际写入不一致。
3. 结果构造时先保留目标中不属于替换集合的 Shader，再合并输入中被选中的变体；按现有工具规范用 PassType 与完整关键词集合去重。
4. 写回后重读目标 SVC 与配套清单，比较非目标 Shader 的记录、计数和顺序；单 Shader 操作不得因目标整体 Clear 而丢失其他条目。
5. 保持“脚本能编译”“窗口能打开”和“实跑合并结果正确”三类证据分开；UI 逻辑改动需要覆盖一个 Shader、全部 Shader、空输入和目标中含未选 Shader 的用例。

### 3.3 低风险诊断 Git LFS EOF

1. 先保存 `git status`、分支 ahead/behind、索引指针与目标文件状态；如果改动很多或来源不明，不执行 pull、checkout、restore、reset。
2. 区分 EOF/连接中断与明确的授权或对象不存在响应；网络端口可连通不能证明 LFS 对象接口可用。
3. 若只需验证对象是否可取，优先用带有效凭据的终端执行单对象/目标范围 fetch 到 LFS 缓存，不更新工作区；并发和连接等待参数可按环境调整。
4. fetch 命令因凭据缺失而失败时，结论是“当前诊断环境没有可用凭据”，不是“对象仍不可下载”。实际恢复状态必须在可用凭据环境重新验证。

## 4. 风险与不适用边界

- 构建日志若缺少首个脚本编译错误，只能定位到失败阶段，不能推断是哪段源码造成缺产物。
- “报告为空”可能是缓存复用，也可能是构建提前失败；必须结合触发条件和日志顺序。
- SVC 局部覆盖只适合身份边界明确的输入；不能绕过 Shader 变体评审或把不兼容 Pass 合并到同一键。
- LFS 本地缓存下载不等于工作区文件已恢复；不要让重试命令覆盖其他本地编辑。
- 不复制终端输出中的鉴权信息，不把个人身份文件打包或写入诊断文档。

## 5. 验证与回退

- 构建修复后确认最早 fatal/error 消失、目标 DLL/程序集按预期生成，再分别检查 Shader 报告和 Player 产物。
- SVC 实跑后重新读取目标资产，确认目标 Shader 被替换、其他 Shader 完整保留、JSON 与 SVC 一致；异常时从版本管理恢复目标快照。
- LFS 诊断先确认对象已进入本地缓存，再按需恢复单一目标文件；恢复前后比较索引、工作区和文件指针，不对整个工作区执行恢复。
- 会话报告的静态/源码证据、Unity 实际运行证据和目标设备结果分别记录。

## 来源

- [01a20c1e-7e44-7bf1-8b4c-b93ee5503542](../../../../VA_Worlk_memory/sessions/01a20c1e-7e44-7bf1-8b4c-b93ee5503542.md)
- [01a20d71-8e64-7162-94b4-1b1e9a9d5205](../../../../VA_Worlk_memory/sessions/01a20d71-8e64-7162-94b4-1b1e9a9d5205.md)
- [01a20944-1e74-7712-9ebe-f18206670818](../../../../VA_Worlk_memory/sessions/01a20944-1e74-7712-9ebe-f18206670818.md)

<!-- END automation:ta date:2026-11-24 layer:REFERENCE -->
