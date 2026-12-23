<!-- BEGIN automation:ta date:2026-12-11 layer:PROFILE -->
# ProjectACGMain2 调色面板、配置命名与离线 LUT 烘焙｜2026-12-11

> 类型：PROFILE；目标 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。来源仅为指定 sessions 的当日消息；本轮不操作 Unity、不读取图片或工程。实现与测试结论均按会话报告标注。

导航：[总览](../../../../Codex_Development_Digest_2026-12-11.md)、[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-11.md)、[运行时及公共 HLSL 合同](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-11.md)。

## 1. 来源和最终需求

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，本日 836–885；排除 838/850/862 交接摘要、845 纯图片及 885 重复尾答。实际开发目标以当日消息明确的 Main2 为准，不能采用文件头 C 盘工作目录。

最终需求为每场景一份 `MaterialGradingSceneBinding`，组件名字保持英文，Inspector 可有中文说明；面板固定材质分组调色，只留三种生效范围。早期中文组件名、默认保存在场景旁、角色 LUT 使用 `_hero_lut`、三种调色执行模式等均已被当日后续要求修正，不作为最终操作说明。

## 2. Inspector 缺入口与模块不可见

- **项目事实/现象**：用户只能看到 `Settings`、`Priority`，没有承诺的创建配置与实时参数入口。
- **根因**：会话报告组件当时缺自定义 Inspector，默认值与工作流也未接齐；后来单个下拉隐藏七类模块，使完整能力难以发现。
- **项目约束或修正**：新增 `MaterialGradingSceneBindingEditor.cs`，结合 `MaterialGradingGroupEditor.cs` 展示“配置文件”区、配置 ObjectField、新建/定位/复制/粘贴、场景/角色页签和七个可展开调色模块。每项独立开关，关闭时仍能编辑并保存参数；角色参数可覆盖或继承。
- **状态与保存**：会话报告新配置两组来源为 `Realtime`，模块默认全关，两组各自保存开关。七类实时组件随 `VolumeProfile` 子资源保存；它保存参数，不是烘焙 LUT，也不用额外挂到 Global Volume。
- **复制边界**：复制两组参数、独立开关和作用范围，保留目标配置的来源策略与 LUT 引用；早期实现只在 Material Groups 模式启用，后续常用面板已固定该模式。会话还报告修正补齐组件后缓存不刷新及切换配置按钮短暂指向旧配置的问题。
- **验证证据**：856 时只完成静态检查，Unity 构建资产缺失/引用循环尚阻塞；870/881 后续报告运行时、Editor 和测试程序集编译通过。
- **未验证项/回退**：主 Editor 创建、编辑、重开、复制粘贴与实时画面未完成验收。不要把“字段齐全”当作渲染消费者已经实测；旧设置迁移与精确回退版本在文字中未完整提供。

## 3. 参数不生效：启用状态、保存值和范围要分开排查

- **项目事实/现象**：用户调试后看不见变化。
- **会话报告的诊断**：Color Adjustments 右侧启用未勾选，曝光 `3.49` 不会生效；参数左侧覆盖勾选不是效果启用。配置实际 LUT 尺寸为 `23`，面板却显示 `16³`；LogC 下限 `3.66` 大于上限 `3.16`。当时后两项任意无效都会跳过整套材质调色。
- **最终修正**：LUT 尺寸跟随当前 URP 设置，默认 `32³`；LogC 固定 `0～1`，会话报告旧配置错误值不再影响生成。此前“手动选择有效尺寸”的建议已被更完整的工具修正接续。
- **验证证据**：870 报告相关程序集编译通过；不包含实际 GPU 生成验证。
- **未验证项/回退**：截图本身本轮未读；`size` 越界错误的完整堆栈与所有根因缺失，不能编造异常触发链。应在目标 Editor 复现旧资产、验证真实保存值与效果变化后再确认修复闭环。

## 4. 配置与 LUT 最终命名、目录和绑定流程

统一默认目录：`Assets/AssetRaw/Settings/MaterialGradientColor`。

| 产物 | 最终默认名称 | 成功后的动作 |
| --- | --- | --- |
| 独立调色配置 | `<当前打开场景名>_SCG.asset` | 自动绑定场景组件 |
| 场景离线 LUT | `<当前打开场景名>_scene_lut.asset` | 绑定场景离线 LUT |
| 角色离线 LUT | `<当前打开场景名>_chara_lut.asset` | 绑定角色离线 LUT |

- **项目事实/根因**：原先能读取离线 LUT，但缺少把实时参数烘焙保存的 Editor 入口；用户要求默认路径、固定后缀、重名提示与生成后绑定。
- **实现方式**：在当前页签调整实时参数，使用对应场景/角色烘焙按钮；重复生成弹出“覆盖／新增／取消”，成功后自动绑定并切为 `Baked Preferred`。ObjectField 可指定已有 LUT。
- **相关位置**：会话定位 `Packages/com.unity.render-pipelines.universal@14.0.12/Editor/MaterialGradingLutBakeUtility.cs` 和同包 `MaterialGradingSceneBindingEditor.cs`；这里只记录定位，不复制功能 README 或访问源码。
- **烘焙参考相机**：读取该相机的 Volume/Tonemapping 设置以选择与实时一致的调色工作空间，例如 ACES；不是截取画面，也不把最终 Tonemapping 烘进 LUT。优先显式指向实际输出相机；会话称留空时查找绑定场景的主相机/游戏相机，找不到才中性。
- **验证证据**：861 时 runtime C# 通过但 Editor 受引用循环阻塞；870/881 后期报告 runtime、Editor、测试程序集可编译。
- **未验证项/回退**：实际 GPU 烘焙、弹窗三个分支、失败不留半成品、覆盖时引用/GUID 保持、新增时去重、保存重载与实时/离线画面对照仍缺 Unity 内完成证据。失败残留处理是进度中的目标，不能当成已通过验证。回退保留原配置/LUT 的版本与引用，具体实现提交未提供。

## 5. 模式简化后的操作边界

用户最终只需要“仅角色／仅场景／角色与场景分别调色”。881 明确报告移除调色模式下拉框，实时编辑、烘焙与自动绑定保留。此前菜单文字中的 `/` 会被 Unity 识别为子菜单分隔符，也是界面误解的来源；该模式菜单现已移除。

`Realtime`、`Baked Preferred`、`Baked Locked` 是 LUT 来源策略，仍存在，不属于被删的两种调色执行模式。性能、曝光锁定、模块全关及 HLSL 接入详见关联 Shader Profile，避免混写成三个新调色模式。

## 6. 候选与下一步

引用 [Tool CORE](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-UI-01`、`TOOL-OPS-01`、`TOOL-VAL-02`；默认全关、保留目标 LUT 引用和固定目录是本项目合同，未升级 CORE。下一步是 Main2 Unity 刷新后验证新建配置、旧非法设置、烘焙与切换来源，再验证画面和移动端性能。
<!-- END automation:ta date:2026-12-11 -->
