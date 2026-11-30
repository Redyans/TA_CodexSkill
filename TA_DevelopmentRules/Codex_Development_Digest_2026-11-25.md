<!-- BEGIN automation:ta date:2026-11-25 layer:INDEX -->
# TA 开发经验日报｜2026-11-25

- **日期范围**：北京时间 2026-11-25 00:00（含）至 2026-11-26 00:00（不含）。
- **来源筛选**：扫描指定目录 205 份 Markdown；12 份含窗口消息，共 338 条带时间戳消息。排除本自动化会话 21 条后，11 个非自动化会话共 317 条；其中 10 个会话含开发内容，另 1 个仅查询既有 AlphaAce 经验文档，没有新增开发结论。时间戳解析错误为 0；只使用窗口内消息。
- **标题与事实边界**：会话文件没有可靠标题元数据，来源按 ID 标识。事实只来自指定 sessions 的窗口内消息；本轮未读取项目源码或构建日志，也未运行 Unity。编译、静态扫描和报告数字均标为会话报告，未在本轮复验。
- **覆盖主题**：角色 Shader LOD 与虚拟灯循环；SVC 预热过滤/排除配置和构建剔除边界；关键字规则改为 Shader 资源引用；场景雾效与 MaskMap 参数迁移；Shader 构建报告解读；Animation Window 骨骼搜索入口；枪械皮肤 FBX 路径解析；枪械渲染参数链路。

## 产出

| 层级 | 文档 |
| --- | --- |
| ShaderDevelopment REFERENCE | [功能状态迁移与变体证据](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-25.md) |
| ShaderDevelopment PROFILE | [ProjectACG Cloth LOD](ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-25.md)、[ProjectACGMain 构建报告](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-25.md)、[ProjectACGMain2 Shader 与灯光控制](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-25.md) |
| ToolDevelopment REFERENCE | [SVC 预热与资源路径解析](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-25.md) |
| ToolDevelopment PROFILE | [ProjectACG 骨骼搜索入口](ToolDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-25.md)、[ProjectACGMain2 SVC 与枪械 FBX 工具](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-25.md) |

没有修改正式 CORE、模块入口或其他日期文档。可迁移方法放入 REFERENCE；工程路径、配置、会话报告及未验证事项放入对应 Profile。

## 来源会话

- [01a2075a-7ca7-7b31-951e-668b64818320](../VA_Worlk_memory/sessions/01a2075a-7ca7-7b31-951e-668b64818320.md)：Animation Window 骨骼搜索入口与加载状态。
- [01a20c7d-9329-76b2-8555-e4bd0b49a9aa](../VA_Worlk_memory/sessions/01a20c7d-9329-76b2-8555-e4bd0b49a9aa.md)：ProjectACG 与 Main2 的 Cloth Shader LOD。
- [01a210ad-74d7-7a82-8ce3-f7c2d2db6f36](../VA_Worlk_memory/sessions/01a210ad-74d7-7a82-8ce3-f7c2d2db6f36.md)：Main2 战斗预热 SVC 合并、排除名单与预热语义。
- [01a21166-764f-7f43-bacd-6bbb6db3faa3](../VA_Worlk_memory/sessions/01a21166-764f-7f43-bacd-6bbb6db3faa3.md)：NBShader MaskMap 材质开关与参数化回归。
- [01a2119a-5d18-7522-b9f0-e44b27eeb6c7](../VA_Worlk_memory/sessions/01a2119a-5d18-7522-b9f0-e44b27eeb6c7.md)：Main2 Scene/New 雾效变体范围及遗漏复查。
- [01a211ab-2e91-7941-98f6-a0b7edb35e84](../VA_Worlk_memory/sessions/01a211ab-2e91-7941-98f6-a0b7edb35e84.md)：Main2 Shader 强制关键字/Pass 规则的资源引用改造与恢复。
- [01a2121d-0661-7f33-a2e3-338d6a8d35ae](../VA_Worlk_memory/sessions/01a2121d-0661-7f33-a2e3-338d6a8d35ae.md)：Main Shader 变体报告、SVC 与 ShadowCaster 配置。
- [01a2122a-6483-7fc0-9110-00f2310dc595](../VA_Worlk_memory/sessions/01a2122a-6483-7fc0-9110-00f2310dc595.md)：Main2 CharacterPrefabBuilder 枪械皮肤路径兼容。
- [01a21286-b684-7492-97b0-45120f886cde](../VA_Worlk_memory/sessions/01a21286-b684-7492-97b0-45120f886cde.md)：Main2 枪械 Shader 与渲染参数控制链路。
- [01a2136e-279b-7170-937c-a903577d1199](../VA_Worlk_memory/sessions/01a2136e-279b-7170-937c-a903577d1199.md)：窗口末尾的怪物厚度染色贴图控制请求；仅纳入 23:58 的请求，午夜后的实现消息不纳入。
- [01a210c4-42a5-7ad0-839a-ae85cc7d1332](../VA_Worlk_memory/sessions/01a210c4-42a5-7ad0-839a-ae85cc7d1332.md)：仅查询现有 AlphaAce 经验文档；没有新的开发结论，未纳入主题整理。

## 未验证项

- Cloth LOD、雾效、MaskMap 和枪械 Shader 均缺少本轮独立 Unity Shader 编译及场景画面验收；部分会话明确报告这些步骤未完成。
- SVC 工具虽报告 C# 编译和静态校验通过，仍未在 Unity 窗口内验收、实写 SVC/JSON 或验证目标 Player 构建；Jenkins #1624 早于新增 ShadowCaster 强制剔除配置，配置后的结果没有新构建证据。
- 骨骼搜索的目标 `ProjectACG` Editor 未确认加载新程序集，当前工程自己的 Console 编译状态未确认；枪械参数无画面变化的具体运行时原因也未收敛。
- 怪物厚度贴图控制在窗口内只有用户请求，没有窗口内实现或验证结果。

<!-- END automation:ta date:2026-11-25 layer:INDEX -->
