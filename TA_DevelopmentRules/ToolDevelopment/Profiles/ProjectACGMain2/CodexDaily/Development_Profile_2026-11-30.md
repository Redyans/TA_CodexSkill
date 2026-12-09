<!-- BEGIN automation:ta date:2026-11-30 layer:PROFILE -->
# ProjectACGMain2 场景工具、Prefab 生成与恢复记录｜2026-11-30

> 类型：PROFILE；工程目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。会话报告与建议分开记录；本次不读取或运行该工程。通用方法见 [工具方法参考](../../../references/CodexDaily/Development_Reference_2026-11-30.md)。规则来源为 [工具模块入口](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-DOC-03`、`TOOL-CMP-01`、`TOOL-UI-01`、`TOOL-OPS-02`、`TOOL-VAL-01`～`TOOL-VAL-03`。

## 1. SceneSwitcher 最终交互

来源：[01a22b64-1602-73f1-bbc7-212c166a1297](../../../../../VA_Worlk_memory/sessions/01a22b64-1602-73f1-bbc7-212c166a1297.md)，消息2～16（15:39～16:55）。

**项目事实/现象**：工具栏“当前场景”原使用多级菜单，场景数量多但缺搜索/滚动。第一版改成平铺分组后，用户指出“初始化/默认场景”子级丢失，随后要求隐藏路径并区分行背景。

**根因**：搜索弹窗替换了原菜单，平铺分组不符合用户期望的“分类→子级”导航。

**项目约束或修正**：仅改 `Assets/Editor/ToolbarExtender/UnityToolbarExtenderRight/SceneSwitcher.cs`。最终空搜索显示“初始化场景 > / 默认场景 > / 其他场景 >”；点击进入固定高度可滚动子列表，可返回。输入后按场景名/路径不区分大小写跨分类搜索。展示紧凑单行场景名，不显示路径也无路径Tooltip。交替深浅背景、悬停整行高亮、当前打开场景蓝色标记，适配深浅主题。场景切换沿用“保存/取消/直接跳转”。点击进入子级，不是原生菜单悬停向右展开。

**验证证据**：会话多次报告Unity2022.3引用编译和diff检查通过；全仓检查另有规则文档、本地化Key、Android权限白名单问题，不属于本脚本修改。

**未验证项/回退**：Unity内实际搜索、滚动、子级/返回、悬停/选中、保存取消、同名场景识别仍未验收。未在本次日报运行Editor。回退仅恢复本脚本界面改动；不回退用户场景资源。

## 2. 100901 Battle 生成的内部身份风险

来源：[01a22b20-e402-77c2-aaa9-fbcdc37f562e](../../../../../VA_Worlk_memory/sessions/01a22b20-e402-77c2-aaa9-fbcdc37f562e.md)，消息19～35（14:56～15:36）；Timeline损坏计数和资源历史见 [Main2 Timeline记录](../../../../TimelineDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)，避免在此重复复制完整事故记录。

**项目事实/现象**：QHigh/QLow生成结果保留了旧ID，而Battle发生大幅重写。助手起初分析 `CharacterPrefabBuilder`，用户指出截图为英雄生成编译器后，调查转到真实Battle工具；不能保留最初误认工具的归因。

**根因/代码路径（会话报告）**：`Assets/Editor/HeroGenerator/BattleSharedRigAuthoring.cs` 与 `HeroPrefabGenerationService.cs` 的Battle流程加载已有Prefab，从QHigh/QLow重组骨架，删除旧层级后挂回新层级；`Root`属于重建节点，内部`weapon_r`也被替换。工具处理新Battle内部引用，但没有同步重绑外部Timeline。

**项目约束或建议**：原位复用语义相同的Transform并更新父节点/位姿，可以同时保持身份与新层级；新增/删除节点不能强行沿用。建议增加依赖Timeline `GUID + fileID` 校验，失败时阻止交付并迁移引用。此为方案，当天没有修改生成器、修复Prefab或实现门禁。

**验证证据**：会话报告对照源码及Git结果，但Git没有记录当时点击了哪个工具；因此真实流程能够解释结果，不等于证明历史操作唯一来源。QHigh旧447个ID保留并新增37、QLow复用高模的结果，不能推导存在专门保ID逻辑；会话明确没有查到该逻辑。

**未验证项/回退**：原位更新方案、骨骼拓扑变化、人工组件保留、外部依赖门禁及真实生成/播放未执行。保持只读现状；后续修复先备份源和消费者成套资产，避免全量覆盖生成。

## 3. Bloom 恢复与运行实例核对

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息58～94（10:41～14:54）；渲染结果见 [Main2 Shader与后处理记录](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)。

**项目事实/现象**：用户明确要求恢复被回退Bloom代码。会话先报告恢复到Main2 `master`，随后文件再次消失；用户表示没有再次操作。助手报告共享工作区存在多次Git reset与一次无关提交回退，完整副本转入 `bloom-source-weights-recovery` 工作树。日报没有原始reflog，只记录该会话报告，不归责于某个操作者。

**根因/修正**：恢复快照基线据报告与当前master一致，只恢复Bloom相关文件/依赖；旧临时测试工程不完整，不能沿用旧成功结论。Panini断言把约0.0165误写0.1，已按线性HDR值修正。多个Unity实例和Shader编译内存不足导致早期GPU验证未完成，阶段性使用Bee响应文件编译URP Runtime/Editor/Editor.Tests。

**验证证据**：12:24报告三程序集及diff检查通过、未提交；14点用户仍说不生效，进一步区分恢复树和实际Unity主工程，再定位Shader阶段编译错误。后续渲染回归报告在Shader Profile单列，避免将离线C#编译当作完整恢复验收。

**未验证项/回退**：源码是否持续在盘、编辑器加载路径、Shader重新导入与运行效果需要分别确认；自动化本次未读Git或项目。恢复只处理任务文件，保留场景/Volume用户改动；备份和基线用于局部回退，禁止把整个共享工作区reset当恢复方法。

## 4. Painter 与生成式参数消费者

来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，消息107～130（16:35～17:44）。

**项目事实/现象**：七组角色参数和统一曝光扩展要求Painter导出与Timeline消费相同设置，而不只增加Inspector。

**根因/修正**：会话报告Painter导出已适配场景/角色参数，Timeline原生成器生成七种Clip；新增曲线需初始化且防止角色编辑污染场景曲线。渲染路径两LUT的材质状态分离在 [Main2 Shader与后处理记录](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md) 记录。

**验证证据**：17:39时渲染通过但测试浮点精确比较和反射调用失败；17:42报告修正后Timeline/Painter复验通过，17:44纳入47项专项测试。转录没有完整测试文件清单与每项结果，不推断未列出的覆盖。

**未验证项/回退**：生产Profile导出、实际Painter中观察及旧资产复杂组合无独立验收记录。旧曝光转换支持Undo；导出消费者与字段语义同步回退，不修改原Profile来临时凑出导出结果。

## 5. 候选区

- 生成器身份与外部消费者校验：对应 `TOOL-CMP-01`、`TOOL-VAL-02`，保留为Main2实施候选；缺原位更新的实际回归证据。
- 搜索新增后保持分类与保存语义：既有 `TOOL-UI-01`、`TOOL-CMP-01` 已表达，记录最终交互与未验点即可。
- 工作区恢复与测试分层：已有 `TOOL-VAL-01`～`TOOL-VAL-03` 覆盖；Git操作者缺证，不补推断。

<!-- END automation:ta date:2026-11-30 layer:PROFILE -->
