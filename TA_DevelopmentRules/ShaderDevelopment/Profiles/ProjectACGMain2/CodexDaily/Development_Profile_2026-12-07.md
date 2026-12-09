<!-- BEGIN automation:ta date:2026-12-07 layer:PROFILE -->
# ProjectACGMain2 材质 LUT 接入、缓存异常与特效变体｜2026-12-07

> 类型：PROFILE。目标 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。以下源码、编译、GPU 自检均为会话报告，本轮只核对 Markdown，没有读取项目、图片或原测试报告。导航：[总览](../../../../Codex_Development_Digest_2026-12-07.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-07.md)、[工作台与使用步骤](../../../../ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-07.md)。

## 1. 来源与范围

| 来源会话 ID | 窗口内消息 | 采用范围 |
| --- | --- | --- |
| [01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) | 511–640，11:32–20:50 | 130 条中采用 95 条；9 条交接摘要、26 条 Historical reasoning 注入排除 |
| [01a23f31-a46d-7421-aff0-5e418bac9dea](../../../../../VA_Worlk_memory/sessions/01a23f31-a46d-7421-aff0-5e418bac9dea.md) | 74–78，21:53–22:01 | 采用 4 条；消息 78 与 77 去掉嵌入记忆引用后正文一致，去重 |

第一会话元数据 cwd 为 C 盘旧 `bloom-source-weights-recovery` worktree，但正文反复明确实施在 D 盘 Main2；不与 Main 的 LDR 固定曲线实现混写。只采用上述北京时间 12 月 7 日消息，不用前日设计或交接摘要补全实现。

## 2. 材质调色与全屏 Tone 的职责

**项目事实/现象**：用户要求实施 `add-material-color-grading-lut-workflow`。早期多次核查仅有类型/工作台原型，正式渲染链未接通；当晚报告核心功能可用，完整场景和设备验收仍缺失。早期清单数字出现 0/46、随后 0/36，最终正文未给出完整勾选数，不自行宣称 36/36。

**根因**：存在未被 Pass 调用的运行时、相机缓存按类型共用、LUT 命令绕过相机渲染队列、HDR/LDR Tone-only 路由错误、角色可见输出漏接以及全屏再次调色等断点。类型编译成功无法证明这些数据流闭环。

**项目约束或修正**：

| 模式/阶段 | 会话报告的最终职责 |
| --- | --- |
| `LegacyPostProcess` | 默认保留旧路径；后续仍需回归共享管线代码 |
| `MaterialGroups` | 场景/角色在材质阶段调色；全屏 LUT 只做 Tone，跳过已执行的调色、曝光和 ColorLookup；保留 Bloom、AA 等公共后处理 |
| `CharacterPreGrade` | 额外角色调色走独立 Profile/材质入口，继续原全屏调色；场景离线 LUT 与当前 Tone 在小纹理上合成供原全屏阶段使用 |
| 相机时序 | 最早角色/场景颜色绘制前准备与绑定；每相机开始重置材质调色状态，避免上一相机残留 |
| 场景来源 | 启停注册场景绑定，替代逐帧全场景搜索；支持场景设置与相机覆盖 |
| Shader 消费 | 头发/刘海、眼睛/眉毛/描边、BaseLit、四层混合、草木、地形；后来补怪物变体、玻璃、地形远近路径 |
| 材质独立 LUT | 参数纳入统一 `UnityPerMaterial`；会话报告保留 SRP Batcher 布局 |
| 玻璃 | 自身表面与已调色屏幕背景分开处理，防止背景二次调色 |

会话报告材质调色未新增角色几何重绘。22 个消费者 Shader 的完整名单未出现在非交接正文中，不凭摘要列出；部分特殊 Shader 仍需适配。

**验证证据**：先后修复 8 个签名/命名空间/Builder 参数编译错误、重复 Pass 方法与 Shader 声明问题；随后 Runtime/Editor C# 构建通过。18:29 报告 22 Shader 当前 DX11 默认关键字编译通过，Cloth 高低 LOD 通过，但有采样器警告。它不是全部 API/变体的证明。

**未验证项/回退**：多部位完整场景、特殊 Shader、透明混合、实际 Mask/Bloom 路由、全部变体和手机性能未验。恢复 Legacy 不能隔离共享代码缺陷；回退需匹配管线、Shader、工具与资源合同。

## 3. LUT 合同、缓存与异步生命周期

**项目事实/现象**：原型有“设置存在但不生效”、无效 LUT 变白、材质 helper 声明冲突、场景/角色构建共用材质状态、离线回实时使用错误参数等问题。

**根因与修正**：

| 问题 | 会话中的修正与取舍 |
| --- | --- |
| 输入域只写进签名 | 将 LogC/HDR 输入域接入生成、资产元数据与生产采样映射 |
| 实时与离线签名不一致 | 统一资产合同、参数快照与采样；曝光/有效签名进入实际解析 |
| helper 引入全屏顶点结构 | 修正角色 Shader 结构冲突与 Builder 缺失纹理声明 |
| MaterialGroups 角色漏采样/无效 LUT 变白 | 补角色分组入口和无效资源处理 |
| 多相机与构建状态串用 | 独立相机上下文、分离构建材质状态；同签名 LUT 可共享缓存 |
| 相机快照重复 Volume 权重 | 修正为不重复混合；离线角色回实时沿用烘焙参数组 |
| 过渡中断跳色 | 从上一帧显示的 Look 继续；补离线外观过渡 |
| 尺寸改变/资源失效 | 补尺寸切换中途改向与 GPU 纹理内容丢失后的重建 |
| 资源交接 | 补释放接口、构建依赖/预检与 YooAsset 异步加载适配；核对旧 owner 卸载不取消新场景请求 |
| 中性调色 | 接入实时、离线、材质指定 LUT 和过渡采样的直通 |
| Unity 组件识别 | 场景/相机配置类拆成同名脚本文件 |

合同最终升级 v4，旧 v3 LUT 需要重烘焙。源码中具体字段、缓存容量/淘汰策略和所有异常分支没有完整正文证据，不推断补全。

**验证证据**：

- 17:21 报告 16³、32³、64³ 在 ACES/非 ACES 下，重复烘焙、格式、Alpha、GUID、纹理引用保持检查通过，重复误差 0。
- 17:49 报告实时 VolumeStack 与离线 LUT 经生产采样器误差 0；同一消息指出极端 HDR 彩色样本相对解析公式的误差仍需处理，64³ 未稳定优于 32³。
- 18:47 报告新增 `16→64→32` 尺寸切换并中途改向测试，当时仍待 Unity 加载。
- 20:23 报告最新 v4 GPU 自检已通过实时/离线一致性、中性/曝光、双相机缓存、过渡中断和纹理恢复。

**未验证项/回退**：以上功能通过不自动证明解析误差、完整游戏场景、全部 Timeline 驱动、异步包体交接和移动端性能。最终正文未提供新的 HDR 最大误差/阈值。保留烘焙源参数与旧资产，版本回退需匹配对应读取代码；不把增大 LUT 尺寸作为质量合格的替代证据。

## 4. HDR 显示能力读取异常与实际管线改动

**项目事实/现象**：用户在 20:33 提交 Console 截图询问是否与本次修改有关。图片原件未读；正文明确承认异常来自新 LUT 缓存。

**根因**：项目未开启 HDR 显示输出，缓存代码仍读取 HDR 显示器色域。这里是显示输出能力访问条件，不能与是否使用 HDR 中间颜色缓冲混同。XR 警告被描述为可能由渲染异常中断引发，未证明独立根因。

**项目约束或修正**：`Packages/com.unity.render-pipelines.universal@14.0.12/Runtime/Passes/ColorGradingLutPass.cs` 改为仅在 HDR 显示输出启用时读取色域；旧模式跳过新增缓存计算并清理缓存；缓存命中不再切换 XR 状态。无需以开启 HDR 设置绕开异常。

当日最后回复确认直接修改工程内嵌 URP 14.0.12 与部分 Core：

| 文件/区域 | 用途 |
| --- | --- |
| `UniversalRenderer.cs` | 当前相机配置、Mask/双 LUT 需求路由 |
| `UniversalRenderPipeline.cs` | 相机开始时重置材质调色参数 |
| `ColorGradingLutPass.cs` | LUT 生成/缓存、Tone-only 和组合 LUT |
| `PostProcessPass.cs` | 曝光与全屏调色路由 |
| LUT Shader、公共 HLSL | 实时/烘焙共用算法和材质采样 |
| Core `VolumeManager`、`TextureCurve` | 独立 Profile、烘焙基准与曲线缓存判断 |

**验证证据**：20:40 最终修复报告 C# 编译、diff 通过；建议 Ctrl+R、清空 Console 后观察，但窗口内没有后续刷新成功或画面确认。

**未验证项/回退与候选**：末次 Unity 运行仍待验；旧模式共享管线也受影响。提交需包含配套 Packages、Shader 和工具，升级 URP 需合并改动。这是项目实现事实，不是可迁移的“默认修改 Package”建议；与 [Shader 模块](../../../README_Tech_URPShaderDevelopmentRules.md) `ARC-02` 的管线边界一起保留审查，未提供的替代方案论证和全项目回归证据标为缺失。缓存能力条件、XR 状态与 Legacy 分支可作 `ARC-04`/ `VAL-02` 的项目候选，不升级 CORE。

## 5. 2013002 fire 特效的 SVC 与预热核查

**项目事实/现象**：用户要求检查 `Assets/AssetRaw/VFX/Prefab/monster/2013002/ePre_monster_2013002_skill01_fire.prefab` 的集合与预热。会话报告 10 个粒子 Renderer、9 个不同材质，均为 `Effects/NBShader`。

**根因/比对口径**：材质残留 `_SOFTPARTICLES_ON`、`_PARCUSTOMDATA_ON` 不代表当前 Forward 仍编译这些变体；前者已改参数，后者在当前 Pass 不再声明。

**项目约束或核查结果**：

| 节点 | 当前有效关键字 |
| --- | --- |
| path、line、lizi_dian、wenli、两个 ring_1 | `_DISSOLVE _FX_LIGHT_MODE_UNLIT` |
| glow_a、glow_an、shifaqianyao_xing | `_FX_LIGHT_MODE_UNLIT` |
| bao1 | `_ALPHAPREMULTIPLY_ON _FX_LIGHT_MODE_UNLIT` |

三组各自无雾/ `FOG_LINEAR` 共 6 个组合，`PassType = 13`，在主集合 `Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants` 和预热集合 `Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants` 均有精确记录。

`BattleEffectsShaderWarmup.cs` 的正常正式启动链加载 BattleEffects，每帧预热 16 个变体，Editor 跳过。

**验证证据**：仅会话静态源码/资源报告，无修改。**未验证项/回退**：设备资源是否为当前版本、构建是否保留以及预热是否成功未验；需目标日志 `[BattleEffectsShaderWarmup] Completed`。没有修改故无项目回退动作。不要将这里的 Main2 fire 检查与 Main hit 的检查合并成同一个 Prefab 结论。
<!-- END automation:ta date:2026-12-07 layer:PROFILE -->
