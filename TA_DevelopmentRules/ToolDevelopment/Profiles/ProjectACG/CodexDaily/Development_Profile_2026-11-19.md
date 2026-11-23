<!-- BEGIN automation:ta date:2026-11-19 layer:PROFILE -->
# ProjectACG 工具、资源迁移与兼容修复｜2026-11-19

> 类型：PROFILE；北京时间 2026-11-19。通用方法见 [工具 REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-19.md)，Shader细节见 [同日 Shader Profile](../../../../ShaderDevelopment/Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-19.md)，总览见 [日报索引](../../../../Codex_Development_Digest_2026-11-19.md)。既有规范引用 [模块入口](../../../README_Tech_TAToolDevelopmentRules.md) 的 TOOL-CMP-01、TOOL-ARC-01～03、TOOL-OPS-01～03、TOOL-VAL-01～03；目录约定仍以 [现有 ProjectACG Profile](../README_Tech_ProjectACGTAToolsProfile.md) 为准。

## 1. 项目与证据范围

- **Main**：`D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`，Unity根为 `Client`；采集器、NPC与PureNature在此。
- **ProjectACG**：`D:\work2025U3D\Valkyria\ProjectACG\Client`；UniStorm修复及管线检查在此。
- **Main2**：仅在采集器是否回退的对照中出现，不作为已恢复的目标。
- 本文编译、扫描和日志结论均为来源会话报告。未读取任何工程文件、原日志、截图或外部包，也未重跑工具。

## 2. Main：ShaderVariantCollection 增量采集器

来源：[01a1f2da-98f8-7930-8bf2-20b8eb80c50e](../../../../../VA_Worlk_memory/sessions/01a1f2da-98f8-7930-8bf2-20b8eb80c50e.md)，2–14、16–54、56–64；15/55续作摘要排除。

### 2.1 项目事实/现象与根因

- 旧流程依靠手动运行游戏后存 `Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants`。现有菜单可用YooAsset `DefaultPackage`、配置场景和材质目录，在临时场景逐批渲染，不进入游戏也能收集，但仍实际运行编辑器渲染。
- 当时主集合报告295个Shader、1960变体；Profile白名单8个Shader，矩阵High/Ultra。旧工具会按档写独立SVC并合并/替换，可能缩小已有主集合。用户最终明确要求只治理名单及后续新增项，且改为**保留主集合、去重并集、预览新增、确认追加**，不按8个名单清空旧内容。
- 运行时动态Keyword/动态材质不会由当前静态材质渲染自动穷尽；`IPreprocessShaders`看到编译候选，现有追踪日志不是SVC采集结果。

### 2.2 最终项目约束与实现报告

涉及以下4个文件，均在 `Client/Assets/TEngine/Editor/ShaderStripping/`：

- `ShaderVariantCollectionAutoCollectTool.cs`
- `ShaderStrippingProfile.cs`
- `ShaderStrippingProfileEditor.cs`
- `ShaderStrippingProfile.asset`

最终行为报告如下：

1. 使用Profile Shader名单与质量档矩阵；High/Ultra继续作为采集输入，不生成Low/Middle/High/Ultra独立SVC。旧四档资产保留，新流程不再生成或读取。
2. 各档走临时文件并在读取后清理，跨档按Shader、PassType和完整Keyword集合去重。
3. 与主SVC比较，只列缺项；可滚动窗口显示Shader名、资源路径、PassType和Keyword。无新增时提示无新增。
4. 取消/关闭不写；确认时重读主SVC重算缺项，暂存组装/校验后追加，保留已有记录并支持Undo。
5. 最终补回确认写回后同步 `ShaderVariantsCollect.json`；该兼容点曾在恢复版遗漏，消息59–61明确补齐。
6. `OutputPath`从质量矩阵移除；最终全仓引用检查报告没有其他调用者。主SVC路径、8个Shader名单、裁剪器、构建链和依赖扫描逻辑保持原契约；这只构成静态影响范围判断。

启动入口：退出Play Mode后，在 `ShaderStrippingProfile.asset` Inspector点“收集并预览新增变体”，或菜单 `TEngine/ShaderStripping/采集变体并预览写回`；先确认开始，全部档完成后再确认追加。尚未接入打包自动触发。

### 2.3 长耗时、无弹窗与明确失败

| 现象 | 会话中的判断/根因 | 修正与状态 |
| --- | --- | --- |
| 点菜单后确认框很久才出现 | 同步扫描 `Assets/AssetRaw/character` 全资产并递归依赖，发生在确认前；通用 `mscorlib.dll` 忙碌提示不定位函数 | 最终将依赖扫描放到“开始收集”确认之后；未实施分帧性能优化 |
| `ShaderVariantCollector.EditorUpdate`仍忙 | `GetAllMaterials`先扫整个DefaultPackage，之后才按8个Shader过滤；High/Ultra各扫一次 | 复用材质清单、分帧与进度仅建议；没有提速数据 |
| 显示“补充材质1660个” | 这是目录补充材质数量，不是新增变体数 | 计数口径分开，不把材质数当SVC增量 |
| 临时Sphere和场景留着，无最终确认 | 每批等Shader编译再等3秒，或采集异常未走完成回调；仅场景留存不能证明完成 | 查看Console、异步状态与清理路径，不重复启动 |
| 明确日志：`Cannot create a new scene additively with an untitled scene unsaved` | High启动临时Additive场景失败；此前“正常结束会弹窗”不能覆盖异常路径 | 耗时扫描前检查未保存过的Untitled场景，提示保存/关闭；不自动保存或丢弃；启动/异步异常增加失败弹窗 |

没有Profiler或精确耗时分解；前两项是代码路径分析中的主要嫌疑，不能把“可能几分钟”写成已测性能。明确Untitled错误只解释当次启动失败。

### 2.4 回退核对与恢复

- 用户问“是不是回退了”时仅做检查。消息47/48报告Main的4文件已恢复旧实现：独立 `OutputPath`、旧按钮和自动写回都在，新预检和确认窗消失；相对当时Git版本无脏改动。Main2也是旧版，运行Unity指向Main。
- **回退根因缺失**：当前文件状态能确认功能不在，不能证明谁或什么操作造成回退。
- 用户明确要求加回后恢复到Main；Main2没有恢复报告。此后消息59补齐JSON，消息61/64给出最终静态检查与域重载边界。

### 2.5 验证证据、环境错误与未验证项

- **较早版本**：曾通过 `TEngine.Editor` 编译，0错误、417条项目警告；`git diff --check`通过。该结果不能替代恢复并补JSON后的最终版本。
- **环境/代码错误分开**：缺 `.NETFramework 4.7.1` reference assemblies曾造成70条环境错误；临时指定Unity的4.7.1 API引用后早期编译通过。并行构建占用 `Client/Temp/bin/Debug/mscorlib.dll`，串行编译定位到真实局部变量 `message`命名冲突，改独立变量名后当轮编译通过。
- **最终版本**：命令行完整编译仍被 `Unity.Mathematics netstandard2.1` 与 `.NETFramework 4.7.1`引用冲突阻断；会话报告Unity已完成域重载，未发现本次脚本C#错误，目标文件diff检查通过。
- **未验证项**：完整采集、最终预览、取消不改资产、确认只追加、临时文件清理、预览期间目标变更、异常重试及Undo/JSON磁盘一致性。不能沿用最后一句“唯一没验完整采集”省略这些同链路行为风险。
- **回退**：按本任务4文件差异恢复，保留既有四档集合及无关未跟踪SVC；主SVC/JSON只在用户确认后变化，回退若涉及它们需成对核对。来源没有完整回退演练，不承诺一键恢复。

## 3. Main：NPC单步配置与无品质ShadowProxy

来源：[01a1eec8-eafa-7321-94a5-e047cdc01dd4](../../../../../VA_Worlk_memory/sessions/01a1eec8-eafa-7321-94a5-e047cdc01dd4.md)，22–27。

- **项目事实/现象**：用户给出FBX Mesh名 `mesh_npc_6001001_body_Ed`、`mesh_npc_6001001_face_Ed`，希望其他配置与Hero相同。报告命名解析保留部位与 `_Ed`，不固定改成body。
- **根因**：NPC配置缺少Hero基础QHigh步骤中的导入预设、组件模板、Animator、Layer、ShadowProxy和Prefab模板；直接复制品质专用项又不符合NPC单步无品质输出。
- **项目约束或修正**：以Hero基础步骤复用通用配置，移除QHigh/QLow专用项与LOD次品质；NPC仍单步。配置路径 `Assets/Editor/TA_Tools/Character/CharacterPrefabBuilder/PrefabBuildPipeline_npc.asset`。重置加载同阴影材质和挂点模板；无品质代理输出 `mesh_npc_6001001_shadow`，不留尾下划线，并支持按当前NPC FBX更新代理。
- **实现问题**：Proxy命名辅助函数错误引用窗口私有品质解析方法；定向编译抓到作用域错误后改为辅助函数自身规范化品质字符串。
- **验证证据**：报告Editor与Editor.Tests编译0警告、0错误。
- **未验证项/回退**：工作区无该NPC FBX，Unity EditMode未运行，真实生成结果未测；“可正常生成”只能理解为解析/配置结论。后续用真实FBX核对部位、材质槽、代理与重复生成；回退保存原配置与命名逻辑，不删除手工Prefab内容。

## 4. Main：PureNature CloudsVolume 资源闭包迁移

来源：[01a1f3c9-2490-78b1-9741-6c958d137d68](../../../../../VA_Worlk_memory/sessions/01a1f3c9-2490-78b1-9741-6c958d137d68.md)，2–22、24–33。

### 4.1 项目事实/现象与根因

- 最终源为 `F:\UnityProject\2018.4URP\Assets\StytleScen\PureNature`，目标为Main的 `Client/Assets/AssetRaw/Scene/PureNatureClouds`。最初相对路径未找到；Kamgam云包是另一套资源，不能替代 `CloudsVolume`。
- `CloudsVolume` 是多层网格透明云MonoBehaviour，非URP Volume组件。源组件每层单独绘制后又Instancing整组，存在重复绘制；Prefab/预设还序列化了需要源码对齐的Instancing开关。
- 第一次复制因尚不存在目录的路径解析失败，报告未写入目标；改用绝对路径创建目录后复制。

### 4.2 项目约束或修正

- 闭包包括 `CloudsVolume.cs`、`Clouds.shader`、2张噪声图、6材质、6组件预设、`Clouds.prefab`、图标和对应meta；Quad是Unity内置Mesh，无需额外模型。图标确认源为 `Textures/UI/Cloud.png` 后保留原引用。
- 对齐 `enableGpuInstancing` 字段，6材质启用Instancing；单次绘制路径避免重复，空引用保护，单批实例限制1023，支持非Instancing回退，用 `MaterialPropertyBlock`传云高度。
- 后续发现目标噪声Importer关闭mipmap而源开启，恢复两张图的源mipmap值，保留目标Unity2022格式及平台压缩。散射 `pow`非负保护与Shader验证见同日Shader Profile。
- 不改主场景，不混入已有未跟踪的 `AnimatedClouds`资源。

### 4.3 验证证据与统计限制

- 报告用Unity2022.3.62f3实际编译器及响应文件中491个可用程序集引用编译组件；主编辑器当时尚未更新程序集，随后另建隔离项目验证。
- 报告隔离Unity2022.3.62f3 / URP14.0.12导入完成，组件出现在 `Assembly-CSharp.dll`，ShaderImporter/ShaderCompiler处理成功；最终更改同步后第二轮指定Forward/ShadowCaster/DepthOnly变体 `ok=1`，诊断消失。
- 最终交付报告“源云资源37个文件全部迁入”；中途报告“44个源文件、29个meta”，最终引用扫描又报告“40个引用解析、28个meta无冲突”。这些统计范围未完整统一，不能相加或据此编造最终文件/meta总数；日报保留报告口径与缺口。
- 最终声明迁入目录配对和GUID校验正常。全仓门禁有任务开始前无关meta GUID改动；另有脚本GUID提示来自检查器未把未跟踪meta纳入映射的限制。局部门禁与全仓失败分别记录，不伪报全仓全绿。
- 早期“除脚本外逐字节一致”早于Shader/Importer最终修正，不能作为最终整个迁入包字节一致的结论。

### 4.4 未验证项/回退

主工程GameView、源/目标A/B、相机穿层、透明排序、Instancing回退、实际设备及性能未验。临时工程清理在中途被执行策略拦截，排除摘要后无后续清理成功证据，不能声称已删除。回退只处理本次迁入包及适配差异，保留既有脏改动；回退流程未验。

## 5. ProjectACG：UniStorm输入/API兼容与URP接入缺口

来源：[01a1f3fe-7484-7300-9111-f05a4b4f4af9](../../../../../VA_Worlk_memory/sessions/01a1f3fe-7484-7300-9111-f05a4b4f4af9.md)，1–8。

- **项目事实/现象**：Unity2022.3旧输入系统编译 `Assets/UniStorm Weather System/Scripts/Demo/UniStormCharacterController.cs`失败；另有打开场景看不到云/天气的问题。
- **编译根因与修正**：新输入代码漏条件保护导致 `Keyboard`未定义；脚本使用Unity6的 `Rigidbody.linearVelocity`。补新输入分支保护，改为Unity2022支持的 `velocity`。
- **验证证据**：报告用Unity2022.3编译器单文件复现原19错，修改后0错，余2条既有未使用字段警告；不是整个项目/Player编译或控制器运行证明。
- **效果缺失诊断**：项目是URP14.0.12，但UniStorm尚用内置管线云/后处理，URP支持包未导入；天气/云又在Runtime初始化，打开场景不足以展示完整效果。
- **未实施接入方案**：导入 `URP Support/UniStorm URP Support.unitypackage`，打开 `URP Support/Scene/URP Demo Scene.unity`，为实际相机Renderer添加云、云影、雾、日月光束Features并开Depth Texture，再Play看Game。插件菜单为 `Window → UniStorm → Add URP Renderer Features`。
- **项目陷阱**：报告安装菜单只读Graphics管线，当前Quality的High有另一管线/Renderer覆盖，直接点菜单可能装到不生效的Renderer。建议独立测试Renderer验证后再接项目；当天未导入支持包、未改管线。
- **未验证项/回退**：场景运行、输入行为、正确Renderer的Features和天气/云画面均未验。代码可按本次文件差异回退；支持包与Renderer接入尚未执行，不伪造其结果或回退步骤。

## 6. 规则候选

正式CORE未改。确认式写回、前置校验、异步失败可见和分层验证已有 TOOL-ARC-01、TOOL-OPS-01～03、TOOL-VAL-01～03，只引用原ID。

- **项目候选：SVC与JSON共同验收**。有恢复时遗漏JSON的明确报告；补一次确认/Undo/取消/异常下两份磁盘内容一致性后，再进入功能Tech README，不声称Undo已覆盖JSON。
- **项目候选：采集性能优化**。同步扫描和多质量档重复准备有代码路径报告，分帧/复用清单尚未实现，需阶段计时与最终增量相同的回归证据。
- **项目候选：PureNature依赖统计规范化**。迁入/引用/GUID报告分母不统一，需最终清单核对；现有证据不支持自动升级为全局规则。
- **项目候选：UniStorm安装器的Quality覆盖兼容**。只有静态诊断，先在隔离Renderer复现及运行验证；不把某插件安装器行为推广给所有URP工具。
<!-- END automation:ta date:2026-11-19 layer:PROFILE -->
