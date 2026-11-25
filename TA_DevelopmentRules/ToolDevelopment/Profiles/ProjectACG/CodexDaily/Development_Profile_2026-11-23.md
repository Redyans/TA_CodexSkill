<!-- BEGIN automation:ta date:2026-11-23 layer:PROFILE -->
# ProjectACG 特效 Shader 清单与删除审计｜2026-11-23

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACG/Client`。通用审计方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-23.md)；工具规则见 [ToolDevelopment](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-ARC-01`、`TOOL-VAL-02`。以下仅依据窗口内会话报告，本日报未读取项目源码或工作簿。

## 1. Shader 使用清单

来源：[01a2064f-091e-76a0-a4e2-fcd6e8bbcbf5](../../../../../VA_Worlk_memory/sessions/01a2064f-091e-76a0-a4e2-fcd6e8bbcbf5.md) 与 [01a206a6-4a8c-7ab0-80f4-e09e64e48f8e](../../../../../VA_Worlk_memory/sessions/01a206a6-4a8c-7ab0-80f4-e09e64e48f8e.md)，北京时间 10:53–16:01。

- **范围**：扫描 `Assets/AssetRaw/Effects` 和 `Assets/AssetRaw/VFX` 中 755 个 Prefab，追踪材质到 Shader GUID，并递归检查嵌套 Prefab。会话中报告存在同名 Shader 但 GUID 不一致的示例，故名称命中未当作有效引用。
- **清单结果**：最终报告 `ES_AdvancedParticle` 命中 447 个 Prefab 和 1,467 个材质；`M_ASE_Lit` 没有命中。早期曾报告 2,038 个材质引用，后续清理 552 个错误材质名后，最终唯一材质数为 1,467；二者统计口径不同，不应混为唯一资产数。
- **分类/运行证据**：后续工作簿报告模块分类为战斗 347、UI 65、场景 18、角色展示 9、Timeline 待确认 8；164 个对象有当前配置或已核实的代码加载入口。设备日志报告 94 条记录中有 5 个效果曾创建实例；这只证明该构建中的创建事件，不表示当前仍可见或覆盖全部流程。
- **工作簿范围**：最终 12 个 Sheet，包含 Prefab、材质、模块、动态加载配置、引用证据、设备日志、场景引用、Timeline 引用、资源直接引用、删除审核和外部材质引用。会话报告对工作簿进行了回读校验及行数核对。

## 2. 删除审核、覆盖缺口与边界

来源：[01a206a6-4a8c-7ab0-80f4-e09e64e48f8e](../../../../../VA_Worlk_memory/sessions/01a206a6-4a8c-7ab0-80f4-e09e64e48f8e.md)，北京时间 12:24–16:01。

- **引用结果**：报告 116 条 Scene 关系、78 条外部 Timeline 关系及 9 条自身 Timeline 挂载、417 条资源直接引用；另有 224 个共享材质被目标 Prefab 以外资源引用，共 516 条外部材质关系。
- **删除判定**：447 个 Prefab 中 188 个有明确引用/运行记录，63 个有引用线索待核实，196 个本次静态扫描零命中候选，0 个批准直接删除。没有删除任何资产。
- **不能保证安全删除的原因**：
  - Unity 导入数据库依赖和序列化对象全面扫描未执行；报告提到存在二进制 `.asset` 和无法按文本完整解释的序列化。
  - 本地源 `tbskill.json` 只有 20 行，而 Client 的 `tbskill.bytes` 有 421 行且 Schema 不同，无法证明本地源是权威版本。
  - 当前源码、部署 Manifest、热更 DLL/配置和设备 build 1597 未证明属于同一版本；字符串/GUID 预扫也不等于完整二进制语义解码。
- **材料边界**：224 个外部引用材质不能随 Prefab 一并删除；日志未命中不代表未使用，静态零命中只能作为候选。

## CORE 候选与后续验证

- CORE 候选：无。资源范围、配置快照、二进制格式和设备证据都依赖 ProjectACG 当前工程。
- 若要批准删除，需补 Unity 导入依赖/序列化对象扫描、权威配置闭环和部署版本对齐，再对候选执行构建与目标流程验证。

<!-- END automation:ta date:2026-11-23 layer:PROFILE -->
