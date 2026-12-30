---
name: ta-development-rules
description: 面向 Unity 与 DCC 技术美术的可迁移开发规则入口。按 Shader、工具、Timeline 与 DCC 开发分模块维护，并将跨项目 CORE 与项目 PROFILE 明确隔离。
---

# TA 通用开发规则（Shader + 工具 + Timeline + DCC）

## 0. 写作前置规则（所有 AI 必须先执行）

> 在本目录新增或修改模块、规则、技巧、经验、技术说明前，必须先完成“内容分层”和“格式归一”。未确定落位层级、事实来源与验证边界时，不得直接写入 CORE，也不得把一次项目排查记录包装成通用规则。

### 0.1 先分层，后写作

| 层级 | 只允许写入 | 禁止写入 | 默认位置 |
| --- | --- | --- | --- |
| `CORE`（通用型） | 跨项目稳定成立、能由工程原理或充分证据支持的职责边界、兼容性、安全和验证要求。 | 项目名、固定路径、Unity/DCC/包补丁版本、具体类型/字段/枚举、菜单、资产、GUID、Shader Pass/Keyword、Controller/节点名、当前缺口或团队历史约定。 | 对应模块入口的“通用规则（CORE）”。 |
| `REFERENCE`（通用技巧/经验） | 可迁移的实现模式、排查方法、决策表、检查清单、示例和报告模板；使用前仍需按目标项目验证。 | 与 CORE 平行的强制规则、未经说明的项目事实、只描述一次故障过程的流水账。 | 对应模块的 `references/`。 |
| `PROFILE`（项目定制） | 项目版本、目录、类型、字段、枚举、菜单、资产、场景/Rig、渲染或求值时序、团队约定、当前限制、验证状态和回退边界。 | 冒充跨项目结论，或以项目习惯弱化 CORE 的安全、兼容性和验证要求。 | 对应模块的 `Profiles/<Project>/`；短小 Profile 可保留在模块入口，但不得与 CORE 混写。 |
| 功能 README | 单个 Shader、工具、Timeline 或 DCC 功能/资产的使用方式、参数、维护记录和局部约束。 | 应由整个模块共享的规则，或为了集中管理而复制的实现文档。 | 继续紧邻实际源码或资产。 |

落位判断按以下顺序执行：

1. 内容只要依赖项目名、固定路径、版本、类型名、字段、枚举、菜单、资产、GUID、Pass、Keyword、Renderer 配置或当前验证状态，默认归入 `PROFILE`。
2. 去除上述项目事实后仍能跨项目成立，并且证据足以支撑规范性要求，才允许提炼为 `CORE`。
3. 内容主要回答“如何实现、如何排查、如何选择”，且存在多种合理方案时，归入 `REFERENCE`，并引用相关 CORE ID，不另造平行强制规则。
4. 只有一次故障、尚未复现或验证不足的经验先作为候选保留在对应项目 Profile 的验证/候选区；不确定时宁可归入 `PROFILE` 或候选，也不得提前升级为 `CORE`。

### 0.2 新模块统一参考 ShaderDevelopment 结构

新模块默认参考 [ShaderDevelopment/README_Tech_URPShaderDevelopmentRules.md](ShaderDevelopment/README_Tech_URPShaderDevelopmentRules.md) 的层级与语气，不复制 Shader 领域内容。模块入口按以下顺序组织：

1. YAML front matter：`name`、`description`。
2. 一级标题：`TA 通用开发规则｜<领域> 开发模块（实际包含的层级）`。
3. `概览`：文档模式、语言/编码、总入口、适用范围、排除范围和分层说明。
4. `工作流程`：按“加载上下文 → 分类 → 冻结契约 → 最小实现 → 分层验证 → 交付演进”编排。
5. `通用规则（CORE）`：按职责域分组，使用稳定 ID。
6. `项目定制规则（PROFILE）`：较长时拆到 `Profiles/<Project>/`，模块入口只保留边界和链接；不得在 CORE 段落中穿插项目事实。
7. `资源加载与规则维护`：列出按任务最小加载的 reference、Profile、源码/资产和验证入口。

通用技巧、经验、实现模式和检查清单统一放入 `references/`；项目 Profile 统一放入 `Profiles/<Project>/`。已有模块尚未拆目录时可以渐进迁移，但新增内容必须直接落到正确层级，不继续扩大混写。

### 0.3 规则、技巧与经验使用同一写作格式

规范性规则统一使用以下骨架；没有内容的字段可省略，但顺序不变：

```markdown
#### <稳定 ID>｜<动作性标题>

<先写结论及适用范围，不写调查过程。>

- **必须（MUST）**：<不可缺失的行为或边界。>
- **应当（SHOULD）**：<默认做法；偏离时说明理由。>
- **禁止（MUST NOT）**：<会破坏兼容性、安全或验证的做法。>
- **验证**：<可执行的检查及通过条件。>
- **例外与回退**：<允许例外的条件、影响和回退方式。>
```

规则 ID 沿用模块既有前缀与编号，不为“补充说明”创建同义新规则，也不重排已有 ID。`PROFILE` 规则须使用能够识别项目层级的前缀或位于明确命名的项目 Profile 中。

通用技巧、经验和技术参考统一使用以下骨架，不使用 MUST/SHOULD 创造新的强制层：

```markdown
# <主题>参考

> 类型：REFERENCE；适用范围：<范围>；使用前提：必须以目标项目代码、资产和版本重新验证。

## 1. 适用场景
## 2. 前提与依赖
## 3. 实现或排查步骤
## 4. 风险与不适用边界
## 5. 验证与回退
```

项目经验若需要保留现象与根因，统一写入对应 `PROFILE`，按“项目事实/现象 → 根因 → 项目约束或修正 → 验证证据 → 未验证项/回退”表达；不能只保留聊天记录、时间线或没有结论的排查日志。

### 0.4 统一文风与写入检查

- 结论先行，使用工程规范语气；同一概念、标题层级、表格列名和 MUST/SHOULD 术语保持一致。
- 中文内容、UTF-8、英文文件名；代码标识符、路径、菜单、Pass、Keyword 和命令使用反引号。
- 事实与建议分开写；项目事实注明来源和当前验证边界，未验证内容不得写成已确认结论。
- 一个要求只保留一个规范来源：已有规则能表达时修订原条目，其他文档只引用稳定 ID 或相对链接。
- 新增或移动 Unity 文档资产时同步维护 `.meta` 并保持 GUID 唯一；所有相对链接必须可解析。
- 完成后至少检查：分层是否正确、结构是否匹配、ID 是否唯一、链接是否有效、UTF-8/乱码、尾随空白、项目事实是否误入 CORE、REFERENCE 是否偷渡强制规则。

## 1. 目的与使用边界

本目录是 TA 开发规范的单一入口，覆盖以下工作：

- Shader 开发：场景、角色、URP PBR、Toon、Custom Lighting、RendererFeature、材质 Inspector 与变体。
- 工具开发：Unity Editor 窗口、资产扫描/批处理、预览、导入辅助、资源生成与维护工具。
- Timeline 开发：Track、Clip、Mixer、Layer、绑定、材质/渲染状态、Inspector 与 Scene Handle。
- 动画解包与 Unity 导入：AnimationClip/ACL 解码、Avatar/TOS 绑定、Generic/Humanoid `.anim`、AnimatorController 与可复现验证。
- 客户端到 Unity 渲染还原：Unity/Unreal 资源、展示动作与次级运动、RenderDoc 实际渲染链、目标 Unity/URP 适配与分层画面验证。
- DCC 开发：3ds Max、Maya、Blender、Substance 3D Painter 等宿主内的脚本、场景状态、求值、模拟、Bake、导入导出与恢复工具。

规则以可迁移性为优先目标。跨项目稳定的工程约束写入模块 CORE；Unity/DCC 版本、URP、插件、目录、菜单、ShaderGUI、Controller/节点结构、已有资产、第三方库和团队约定写入对应 PROJECT PROFILE。迁移到其他工程时，保留 CORE 与参考文档，删除或重建 Profile；禁止把当前工程路径、枚举、Pass、Controller、包版本或历史工具目录当成通用事实。

本目录只集中维护规范性文档、参考清单和报告模板。每个具体 Shader、Unity 工具、Timeline 或 DCC 工具的 Art / Tech README 继续紧邻其资产或源码，作为该功能的用户说明和维护记录；不得为集中目录而批量移动既有资产文档。

## 2. 模块入口

| 模块 | 入口 | 适用内容 |
| --- | --- | --- |
| 客户端到 Unity 渲染还原 | [GamePack/UnityReconstruction/README_Tech_UnityCaptureReconstructionRules.md](GamePack/UnityReconstruction/README_Tech_UnityCaptureReconstructionRules.md) | Unity/UE 资源与动作依赖闭包、实际状态求值、GPU draw/Pass、渲染还原、并行隔离和分层验证。 |
| 旧 Unity 工程与依赖恢复 | [工程与依赖恢复参考](GamePack/UnityReconstruction/references/legacy-unity-project-and-dependency-recovery.md) | 工程根、定制包、能力降级、DLL 契约、配置/GUID/动态依赖、幂等恢复与包读取诊断。 |
| 独立武器检视与定制渲染恢复 | [展示与渲染参考](GamePack/UnityReconstruction/references/weapon-showcase-and-custom-rendering-recovery.md) | 全紫/发白、灯组、反射、后处理、姿态/皮肤、运行网格读取与临时状态。 |
| Unity 还原工具与证据管理 | [工具与验证参考](GamePack/UnityReconstruction/references/unity-recovery-tooling-and-evidence.md) | 工具选型、Windows 后台验证、真实运行覆盖、批次证据、指标与任务模板。 |
| AlphaAce 工程恢复与大厅武器检视 | [AlphaAce Profile](GamePack/UnityReconstruction/Profiles/AlphaAce/project-and-weapon-showcase-recovery.md) | 具体版本/路径/参数、编译与资源恢复、背景缺口、运行换枪修正及验证边界。 |
| Unity 资源和渲染复刻工作流 | [GamePack/UnityReconstruction/references/unity-asset-and-render-reconstruction-workflow.md](GamePack/UnityReconstruction/references/unity-asset-and-render-reconstruction-workflow.md) | 工具选择、解包/动画、DXBC 到 URP、环境、反射、AO、TAA 和交付顺序。 |
| 批量角色制作与光照验收 | [GamePack/UnityReconstruction/references/batch-character-reconstruction-playbook.md](GamePack/UnityReconstruction/references/batch-character-reconstruction-playbook.md) | 首角色复用边界、目录组织、实际槽位、sampler/Domain 排错、独立复拍、逐角色验收和近似限制。 |
| 依盖之书批量制作经验与状态 | [GamePack/UnityReconstruction/Profiles/BookOfYog/batch-reconstruction-lessons-and-status.md](GamePack/UnityReconstruction/Profiles/BookOfYog/batch-reconstruction-lessons-and-status.md) | 工具/源码入口、真实修正、25/30 号近似、28 号遗留问题、阶段证据与后续复现。 |
| RenderDoc 验证与故障排查 | [GamePack/UnityReconstruction/references/renderdoc-validation-and-troubleshooting.md](GamePack/UnityReconstruction/references/renderdoc-validation-and-troubleshooting.md) | 同输入 GPU、实时场景和整图指标分层；动作、贴图、管线、阴影及后处理问题定位。 |
| 依盖之书玲珑展示场景 Profile | [GamePack/UnityReconstruction/Profiles/BookOfYog/linglong-showcase-reconstruction.md](GamePack/UnityReconstruction/Profiles/BookOfYog/linglong-showcase-reconstruction.md) | 实际版本、路径、资源、实现、修复、验证结果和未验证边界。 |
| UE 解包与工具链参考 | [GamePack/UnityReconstruction/references/unreal-extraction-toolchain.md](GamePack/UnityReconstruction/references/unreal-extraction-toolchain.md) | 容器/映射/依赖、模型贴图动作导出、原生默认值、工具选择、错误定位与可重复提取。 |
| UE 动画与次级运动参考 | [GamePack/UnityReconstruction/references/unreal-animation-and-secondary-motion.md](GamePack/UnityReconstruction/references/unreal-animation-and-secondary-motion.md) | Montage/Notify、RichCurve、单位与镜像四元数、动态 Alpha、惯量和约束、独立数值与实际播放验证。 |
| UE 渲染管线移植参考 | [GamePack/UnityReconstruction/references/unreal-render-pipeline-porting.md](GamePack/UnityReconstruction/references/unreal-render-pipeline-porting.md) | 顶点通道、Shader、GBuffer/阴影/反射、后处理、FSR3、Niagara、原生分辨率与分层差异定位。 |
| 编辑态预览与自由相机适配 | [GamePack/UnityReconstruction/references/editor-preview-and-camera-adaptation.md](GamePack/UnityReconstruction/references/editor-preview-and-camera-adaptation.md) | 黑屏与资源恢复、临时管线生命周期、Scene/Game 完整渲染链、View 常量、多相机历史、反射比例、深度回写和分层验收。 |
| 独立 Unity Worker 与交付验证 | [GamePack/UnityReconstruction/references/isolated-unity-worker-and-delivery-validation.md](GamePack/UnityReconstruction/references/isolated-unity-worker-and-delivery-validation.md) | 后台宿主、并行写入所有权、异步完成语义、全工程编译、基线保护、退出诊断与最终哈希清单。 |
| 龙之剑觉醒六角色还原 Profile | [GamePack/UnityReconstruction/Profiles/DragonSwordAwakening/character-rendering-reconstruction.md](GamePack/UnityReconstruction/Profiles/DragonSwordAwakening/character-rendering-reconstruction.md) | 实际工具/版本/路径、实现落点、故障根因修正、资源与运行验证、证据链和迁移边界。 |
| Shader 开发 | [ShaderDevelopment/README_Tech_URPShaderDevelopmentRules.md](ShaderDevelopment/README_Tech_URPShaderDevelopmentRules.md) | Shader 分类、URP 复用、Pass、变体、ShaderGUI、角色/场景 Profile、行为保真重构。 |
| Shader 性能优化 | [通用优化方案与验证清单](ShaderDevelopment/references/ta-shader-optimization/SKILL.md) | 寄存器、Buffer、采样、分支与真机 A/B。精度缩减先查 `CMP-01` 和技能 §3.3，黑白点与溢出排查见 `OPT-05`。 |
| 2D 条带式 3D 颜色 LUT 参考 | [ShaderDevelopment/references/packed-3d-color-lut-sampling-and-debugging.md](ShaderDevelopment/references/packed-3d-color-lut-sampling-and-debugging.md) | `N³ → N²×N` 布局、颜色域、半 texel、第三轴插值、黑白圈层 Debug、Importer、生成器与暗部职责划分。 |
| 当前工程肤色颜色 LUT Profile | [ShaderDevelopment/Profiles/ProjectACG/skin-color-lut.md](ShaderDevelopment/Profiles/ProjectACG/skin-color-lut.md) | ProjectACG Skin/Face 的 LUT 路径、暗部合成、生成器、代表性色块、历史 G 半 texel 偏移、A/B 与回退边界。 |
| Unity 与 Painter Shader 对齐参考 | [ShaderDevelopment/references/unity-substance-painter-parity.md](ShaderDevelopment/references/unity-substance-painter-parity.md) | 从材质通道、直接光、IBL、颜色空间、Debug 和最小 Harness 分层定位 Unity/Painter 差异。 |
| 当前工程 Painter Shader Profile | [ShaderDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGSubstancePainterShaderProfile.md](ShaderDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGSubstancePainterShaderProfile.md) | ProjectACG `Chara_Cloth_V2` 的 MRA、Ramp、相机偏置高光、Unity 预卷积 Cubemap Atlas、间接高光与当前验证边界。 |
| Specular AA 与法线贴图方差过滤参考 | [ShaderDevelopment/references/specular-aa-and-normal-map-filtering.md](ShaderDevelopment/references/specular-aa-and-normal-map-filtering.md) | 几何/纹理法线方差、smoothness/roughness 转换、BRDF 接入、强制开启取舍、常见错误与验证回退。 |
| 当前工程 BaseLit Specular AA Profile | [ShaderDevelopment/Profiles/ProjectACG/base-lit-specular-aa.md](ShaderDevelopment/Profiles/ProjectACG/base-lit-specular-aa.md) | ProjectACG `PackedMaskPBR` 的实际落点、投影模式、`_BumpMap` 数据流、无开关决策、几何法线覆盖和未验证边界。 |
| 溶解空间、阈值与材质生命周期参考 | [ShaderDevelopment/references/dissolve-space-threshold-and-material-lifecycle.md](ShaderDevelopment/references/dissolve-space-threshold-and-material-lifecycle.md) | UV/本地/世界/屏幕采样、0-1 阈值、定向范围、骨骼传值、材质实例与 Undo 预览生命周期。 |
| 当前工程角色死亡溶解 Profile | [ShaderDevelopment/Profiles/ProjectACG/character-death-dissolve.md](ShaderDevelopment/Profiles/ProjectACG/character-death-dissolve.md) | ProjectACG `CharacterDeath + Chara_V2` 的参数、轴向空间、材质/MPB 写入、撤回丢材质根因、提交证据和验证边界。 |
| 加密 Shader 解密恢复与 ShaderGUI 迁移参考 | [ShaderDevelopment/references/shader-decryption-recovery-and-shadergui-migration.md](ShaderDevelopment/references/shader-decryption-recovery-and-shadergui-migration.md) | 解密后的 `CustomEditor` 反编译、精确 Shader 名分支陷阱、Property/Mode/Keyword/顶点流映射、兼容 GUI、Blend/Queue 联动和跨工程迁移文件闭包。 |
| Unity 与 DCC 本地预览链路参考 | [ToolDevelopment/references/local-dcc-preview-link.md](ToolDevelopment/references/local-dcc-preview-link.md) | 美术简易状态流、一键准备、显式目标、多材质独立实例、工程映射缓存、临时会话、颜色/Dirty/GPU 与运行时版本排查。 |
| 当前工程 Painter 材质预览桥接 | [ToolDevelopment/Profiles/ProjectACG/painter-material-preview-bridge.md](ToolDevelopment/Profiles/ProjectACG/painter-material-preview-bridge.md) | ProjectACG Bridge `2.10.1` 的美术简易模式、工程指纹映射、Unity-SP 参数/贴图/灯光/相机、版本端口与验证边界。 |
| 后处理整体显隐与 Timeline 权重参考 | [ShaderDevelopment/references/post-effect-visibility-and-timeline-weight.md](ShaderDevelopment/references/post-effect-visibility-and-timeline-weight.md) | 参数调查、覆盖式淡出、曲线/Clip 权重组合、实例与停帧预览、性能边界和验证回退。 |
| 当前工程后处理显隐 Profile | [TimelineDevelopment/Profiles/ProjectACG/custom-post-processing-timeline.md](TimelineDevelopment/Profiles/ProjectACG/custom-post-processing-timeline.md#9-整体显隐参数与-timeline-控制2026-10-20) | ProjectACG 整体显隐的属性归属、实际混合公式、提交与源码证据、既有预览依赖和待验项。 |
| RendererFeature 状态与时序 | [ShaderDevelopment/references/renderer-feature-stencil-and-timing.md](ShaderDevelopment/references/renderer-feature-stencil-and-timing.md) | 相机共享 Stencil、临时对象 ID、同帧/历史缓存、Pass 时序、清理策略与运动镜头验证。 |
| 人物 Mask、扰动描边与软边参考 | [ShaderDevelopment/references/screen-space-mask-distorted-outline.md](ShaderDevelopment/references/screen-space-mask-distorted-outline.md) | 原始/形状/保护 Mask 分工、屏幕 UV 与厚度单位、软边/软溶解、降分辨率缺口和深度取样对齐。 |
| 屏幕特效制作、性能与交付参考 | [ShaderDevelopment/references/screen-space-effect-production-and-validation.md](ShaderDevelopment/references/screen-space-effect-production-and-validation.md) | Kawase/Gaussian 成本、画质与 Clip/材质职责、预设、专用化、GUID 迁移、工具和分层验证。 |
| 当前工程人物后处理描边 Profile | [ShaderDevelopment/Profiles/ProjectACG/custom-post-processing-outline.md](ShaderDevelopment/Profiles/ProjectACG/custom-post-processing-outline.md) | Main2 当前 EffectOutline、粉蓝材质、Mask/Blur/投影实现、历史 17 组离线 A/B 与当前未验证边界。 |
| Shader 变体裁剪与构建安全 | [ShaderDevelopment/references/shader-variant-stripping-and-build-safety.md](ShaderDevelopment/references/shader-variant-stripping-and-build-safety.md) | `IPreprocessShaders` 回调粒度、Editor Pass/关键字/局部组合/全量剔除分层、证据采集、零变体风险和回退。 |
| 当前工程 Shader 变体裁剪 Profile | [ShaderDevelopment/Profiles/ProjectACG/shader-variant-stripping.md](ShaderDevelopment/Profiles/ProjectACG/shader-variant-stripping.md) | ProjectACG 的 TEngine 裁剪器、SVC 白名单、6 个全量剔除项、Lit 引用风险和验证边界。 |
| URP Shader 资源所有权与 Bundle 去重 | [ShaderDevelopment/references/urp-shader-resource-ownership-and-bundle-dedup.md](ShaderDevelopment/references/urp-shader-resource-ownership-and-bundle-dedup.md) | 区分源文件、运行时 Shader 对象和变体；沿 URP Pipeline/Renderer/PostProcessData 与 AssetBundle 收集链定位 `UberPost` 等重复资源，建立唯一所有者和验证矩阵。 |
| 当前工程 URP 资源所有权与 Bundle 去重 Profile | [ShaderDevelopment/Profiles/ProjectACG/urp-resource-ownership-and-bundle-dedup.md](ShaderDevelopment/Profiles/ProjectACG/urp-resource-ownership-and-bundle-dedup.md) | ProjectACG 的 URP 资产排除、质量映射、YooAsset 收集器、运行时加载边界、已改文件和当前静态/待补验证证据。 |
| URP 材质默认值、3ds Max 导入与 SH 求值参考 | [ShaderDevelopment/references/urp-material-import-and-sh-evaluation.md](ShaderDevelopment/references/urp-material-import-and-sh-evaluation.md) | 默认材质 Shader、Physical Material→Unlit 数据适配、`Per Pixel` SH、Mixed Lighting 变体区分和构建/视觉验证。 |
| 当前工程 URP 材质导入与 SH 求值 Profile | [ShaderDevelopment/Profiles/ProjectACG/urp-material-import-and-sh-evaluation.md](ShaderDevelopment/Profiles/ProjectACG/urp-material-import-and-sh-evaluation.md) | ProjectACG 的导入器版本、Unlit 映射、默认材质策略、8 个质量档 URP Asset、Lit 引用风险和未验证边界。 |
| Bloom Toon 算法对齐与 Blur 排查 | [ShaderDevelopment/references/bloom-toon-parity-and-debugging.md](ShaderDevelopment/references/bloom-toon-parity-and-debugging.md) | Bloom 亮部提取、Gaussian 核、横/纵向 CommandBuffer 状态、Mip/Atlas 对齐、Frame Debugger 和 A/B 验证。 |
| 当前工程 Bloom Toon URP14 移植 Profile | [ShaderDevelopment/Profiles/ProjectACG/bloom-toon-urp14-port.md](ShaderDevelopment/Profiles/ProjectACG/bloom-toon-urp14-port.md) | ProjectACG URP14 `Bloom` 合并入口、6/9/16/20 点核、13 Draw、已解决的纵向覆盖问题和未闭环边界。 |
| 场景 RenderSettings 总控与实时彩色阴影参考 | [ShaderDevelopment/references/scene-render-settings-and-colored-shadow.md](ShaderDevelopment/references/scene-render-settings-and-colored-shadow.md) | 实时阴影染色、GI/Lightmap 边界、公共 HLSL、全局参数所有权、Slider 兼容迁移、MixMap 固定读取和总控设计。 |
| 当前工程 BaseLit 彩色阴影与 RenderSettings Profile | [ShaderDevelopment/Profiles/ProjectACG/scene-baselit-colored-shadow-and-render-settings.md](ShaderDevelopment/Profiles/ProjectACG/scene-baselit-colored-shadow-and-render-settings.md) | ProjectACG `BaseLit` 路径、217 个材质、MixMap/Slider 扫描、控制器 GUID、POS 合并、真实全局写入者、验证边界与总控未实现项。 |
| 工具开发 | [ToolDevelopment/README_Tech_TAToolDevelopmentRules.md](ToolDevelopment/README_Tech_TAToolDevelopmentRules.md) | 与 Shader 模块统一采用“概览 → 工作流程 → 生成规则 → CORE → PROFILE → 资源加载与维护”结构，覆盖 Editor 工具边界、UI、批处理、资产写入、日志、文档与验证。 |
| RenderDoc Android 修复与接入经验 | [通用排查与集成参考](ToolDevelopment/references/renderdoc-android-capture-repair-and-integration.md) 与 [1.24 修复案例](ToolDevelopment/Profiles/RenderDoc/renderdoc-v1-24-android-layer-repair.md) | GLES 层重入、无配置 context、捕获禁用、外部纹理边界、桌面与 helper 配对、独立打包、证据和迁移入口。 |
| 按需 Inspector 与可搜索属性选择器参考 | [ToolDevelopment/references/progressive-inspector-and-searchable-property-picker.md](ToolDevelopment/references/progressive-inspector-and-searchable-property-picker.md) | 参数依赖表、能力并集、折叠摘要、帮助与诊断、限高搜索列表、序列化回调、多选、主题与窄面板布局。 |
| Unity Editor 资源表格性能与缓存参考 | [ToolDevelopment/references/unity-editor-resource-table-performance.md](ToolDevelopment/references/unity-editor-resource-table-performance.md) | 大列表热点定位、可见行算法、筛选快照、Importer/平台预览缓存、失效事件、引用统计、批处理与分层验证。 |
| 当前工程 Scene Explorer 性能 Profile | [ToolDevelopment/Profiles/ProjectACG/scene-explorer-resource-table-performance.md](ToolDevelopment/Profiles/ProjectACG/scene-explorer-resource-table-performance.md) | ProjectACG Materials/Textures 优化落点、计数与全选分支错误、实际源码、2000 组算法证据、宿主验证缺口与剩余风险。 |
| Unity 模型导入规则与编译快照参考 | [ToolDevelopment/references/unity-model-import-rules-and-snapshot.md](ToolDevelopment/references/unity-model-import-rules-and-snapshot.md) | 预设源、ProjectSettings 编译快照、目录/文件名优先级、限定 `OnPreprocessModel`、显式重导入、问题排查与验证矩阵。 |
| 当前工程通用模型导入规则 Profile | [ToolDevelopment/Profiles/ProjectACG/model-import-rule-pipeline.md](ToolDevelopment/Profiles/ProjectACG/model-import-rule-pipeline.md) | ProjectACG 的 Model/Rig/Animation/Materials 规则、菜单、资产路径、独立实现、验证证据与当前限制。 |
| Unity Mesh 属性批处理开发参考 | [ToolDevelopment/references/unity-mesh-batch-processing.md](ToolDevelopment/references/unity-mesh-batch-processing.md) | 旧工具调查、选择与写入粒度、UV 编号、来源分派、导入持久化、最小修改、共享资源、回滚、取消与分层验证。 |
| ProjectACG Mesh 批处理开发案例 | [ToolDevelopment/Profiles/ProjectACG/mesh-batch-processing.md](ToolDevelopment/Profiles/ProjectACG/mesh-batch-processing.md) | 原实现结构、读写与通道策略、导入期不可读判断修正、临时日志证据、当前源码缺失状态及未完成回归。 |
| DCC 开发 | [DCCDevelopment/README_Tech_DCCDevelopmentRules.md](DCCDevelopment/README_Tech_DCCDevelopmentRules.md) | DCC 场景兼容、显式状态、时序求值、非破坏控制器接管、两阶段 Bake、全局偏好恢复、脚本 UI 与目标宿主验证。 |
| 3ds Max Spring 动画编辑与可逆 Bake | [DCCDevelopment/references/3ds-max-spring-controller-edit-and-reversible-bake.md](DCCDevelopment/references/3ds-max-spring-controller-edit-and-reversible-bake.md) | Quick Edit、真正 Bypass、显式 `Time`、顺序采样、PRS Controller/Key 语义、动态 Scale、直接/List 可逆存储、预检回滚与验证矩阵。 |
| 当前工程 Spring Animation Baker | [DCCDevelopment/Profiles/ProjectACG/spring-animation-baker.md](DCCDevelopment/Profiles/ProjectACG/spring-animation-baker.md) | ProjectACG `2.1.0` 路径、胸部 Rig、直接 PRS、兼容/严格 Bake、逐版诊断证据、时间单位根因和当前待验边界。 |
| Timeline 开发 | [TimelineDevelopment/README_Tech_TimelineDevelopmentRules.md](TimelineDevelopment/README_Tech_TimelineDevelopmentRules.md) | Track、Clip、Mixer、Layer、绑定、材质参数混合、相机级渲染状态、Inspector、Scene Handle 与 Timeline 验证。 |
| Timeline 自定义后处理参考 | [TimelineDevelopment/references/timeline-custom-post-processing-renderfeature.md](TimelineDevelopment/references/timeline-custom-post-processing-renderfeature.md) | Clip/Mixer、当前相机目标、Mask、临时材质、RendererFeature、刷新分层与性能排查。 |
| Timeline 材质属性控制器参考 | [TimelineDevelopment/references/timeline-material-property-controller.md](TimelineDevelopment/references/timeline-material-property-controller.md) | 曲线乘幅度、源值混合、Toggle 元数据、最终值驱动 Keyword、暂停保留、停帧改材质刷新与分层验证。 |
| 当前工程 Custom Post Processing Timeline Profile | [TimelineDevelopment/Profiles/ProjectACG/custom-post-processing-timeline.md](TimelineDevelopment/Profiles/ProjectACG/custom-post-processing-timeline.md) | ProjectACG 的代码落点、面板简化、搜索、Float/Toggle、暂停预览、问题根因、工具、证据和待验边界。 |
| 当前工程 CharacterRender Timeline Profile | [TimelineDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGCharacterRenderTimelineProfile.md](TimelineDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGCharacterRenderTimelineProfile.md) | ProjectACG 的 CharacterRenderController、CharacterRender Timeline、PerObjectShadow、Shader 接口和当前验证边界。 |
| Timeline Profile 参数导入与 Clip 二次调整 | [TimelineDevelopment/references/timeline-profile-to-clip-import-and-safe-override.md](TimelineDevelopment/references/timeline-profile-to-clip-import-and-safe-override.md) | 预设 Profile 一次性复制到 Clip、本地二次调整、Inspector 顶部入口、字段映射、覆盖权重、旧 Timeline 兼容、验证与回退。 |
| 当前工程 Timeline Volume Profile | [TimelineDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGTimelineVolumeProfile.md](TimelineDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGTimelineVolumeProfile.md) | ProjectACG 的 URP/Timeline 版本、Global Volume Track、Clip 本地 Profile、生成式单效果、菜单和当前限制。 |
| 动画解包与 Unity 导入 | [AnimationDevelopment/README_Tech_TAAnimationDevelopmentRules.md](AnimationDevelopment/README_Tech_TAAnimationDevelopmentRules.md) | 压缩动画/ACL 解码、绑定哈希与 Avatar/TOS、Generic/Humanoid `.anim`、AnimatorController、单位校准、批量生成和验证。 |
| 动画解包与 Unity 导入参考 | [AnimationDevelopment/references/endfield-animation-extraction-and-unity-import.md](AnimationDevelopment/references/endfield-animation-extraction-and-unity-import.md) | 可迁移的解包、解码、绑定、生成、排错、回退和验收步骤。 |
| Endfield 角色页动画 Profile | [AnimationDevelopment/Profiles/Endfield/role-page-animation-reconstruction.md](AnimationDevelopment/Profiles/Endfield/role-page-animation-reconstruction.md) | 当前终末地工作区、工具路径、49 个 clip、17 个角色、98 个 `.anim`、34 个控制器、Avatar 限制和已验证问题修复。 |
| Timeline 预览刷新与运行时数值同步 | [TimelineDevelopment/references/timeline-preview-refresh-and-live-value-sync.md](TimelineDevelopment/references/timeline-preview-refresh-and-live-value-sync.md) | `RefreshReason` 三分支、重建图导致预览退出与 Game 视图闪动、两级刷新派发、数值字段每帧读片段、暂停态即时生效、销毁还原与验证矩阵。 |
| Timeline 目标解析与嵌套挂点跟随 | [TimelineDevelopment/references/timeline-object-attachment-resolution.md](TimelineDevelopment/references/timeline-object-attachment-resolution.md) | 绑定优先、歧义报错、路径消歧、候选根自身可作目标、父 Director 的层级与 Control Track 双规则反查、缓存限流、编辑器提前校验与候选诊断输出。 |
| Timeline 相对位姿、偏移倍率与 Scene Handle | [TimelineDevelopment/references/timeline-relative-pose-authoring.md](TimelineDevelopment/references/timeline-relative-pose-authoring.md) | 相对位姿公式、动态捕获与编辑器烘焙、原始/有效偏移倍率、Scene Handle 反算、轴掩码、动画后校正、生命周期、问题定位和最小验证矩阵。 |
| Timeline 资产生成、Prefab 绑定与增量组装 | [TimelineDevelopment/references/timeline-asset-generation-and-prefab-binding.md](TimelineDevelopment/references/timeline-asset-generation-and-prefab-binding.md) | 模块生成/组装分离、原路径更新、工具轨道所有权、Prefab 持久对象二次绑定、单轨 Transform/FOV、分作用域自检与回退。 |
| Timeline 重复生成、手工内容保护与收尾镜头 | [TimelineDevelopment/references/timeline-regeneration-preservation-and-tail-camera.md](TimelineDevelopment/references/timeline-regeneration-preservation-and-tail-camera.md) | 结构/参数/绑定/时长分项保留、有限快照、所有权与迁移、尾窗和交叠计算、工具排查表、验收矩阵与 Codex 任务模板。 |
| 当前工程大招重复生成与收尾镜头案例 | [ToolDevelopment/Profiles/ProjectACG/ultimate-skill-timeline-regeneration.md](ToolDevelopment/Profiles/ProjectACG/ultimate-skill-timeline-regeneration.md) | ProjectACG 当前源码保护边界、Battle 末尾 0.3 秒历史方案与当前缺失、旧引用清理风险、持久绑定、源码证据和未验证项。 |
| Timeline 嵌套 Prefab 保存与生成器绑定 | [TimelineDevelopment/references/timeline-nested-prefab-save-and-generated-binding.md](TimelineDevelopment/references/timeline-nested-prefab-save-and-generated-binding.md) | 最近实例根解析、外层 Prefab 拒绝策略、克隆解包后写回、同步导入与实例覆盖清理、重复源阻止、生成器字段写入与运行时验证。 |
| Timeline 镜头制作、Editor 预览与运行边界 | [TimelineDevelopment/references/timeline-camera-authoring-editor-preview-and-runtime-boundary.md](TimelineDevelopment/references/timeline-camera-authoring-editor-preview-and-runtime-boundary.md) | DCC 相机单轨多 Clip、Transform/FOV 同动画、Virtual/Direct/Entity 三模式、临时 Brain、相机状态恢复、Player 空操作与正式运行接入边界。 |
| BlendShape Timeline 制作与动态绑定 | [TimelineDevelopment/references/timeline-blendshape-track-authoring-and-runtime-binding.md](TimelineDevelopment/references/timeline-blendshape-track-authoring-and-runtime-binding.md) | 多 Renderer/BlendShape 编辑、搜索下拉、双绑定模式、动态模型 Generic Binding、Mixer/Layer 混合、原值恢复、缓存性能、故障矩阵与验证回退。 |
| 当前工程 BlendShape Control Track Profile | [TimelineDevelopment/Profiles/ProjectACG/blendshape-control-track.md](TimelineDevelopment/Profiles/ProjectACG/blendshape-control-track.md) | ProjectACG 当前轨道文件、绑定 API、混合模式、实现能力、静态编译证据与尚未完成的 Unity 行为验证。 |
| 当前工程挂点跟随轨道 Profile | [TimelineDevelopment/Profiles/ProjectACG/mount-follow-track.md](TimelineDevelopment/Profiles/ProjectACG/mount-follow-track.md) | ProjectACG `fx` 命名空间的两条挂点跟随轨道、片段类型隔离、绑定对象自身与子层级皆可作挂点、解析范围、片段面板校验、刷新与恢复策略、性能现状与验证边界。 |
| 当前工程 Timeline 基础资产生成器 | [ToolDevelopment/Profiles/ProjectACG/ultimate-skill-timeline-generator.md](ToolDevelopment/Profiles/ProjectACG/ultimate-skill-timeline-generator.md) | ProjectACG 大招/剧情/抽卡三种制作类型、三种镜头模式、Editor-only 预览边界、单轨多镜头/FOV、模块生成/组装、Prop/FX/Shot 持久绑定和验证状态。 |
| Unity ModelImporter 预设与安全 Mesh/Prefab 生成参考 | [ToolDevelopment/references/model-importer-preset-and-safe-mesh-generation.md](ToolDevelopment/references/model-importer-preset-and-safe-mesh-generation.md) | 临时导入设置、独立覆盖、外置 Mesh、原值快照/恢复、异常回滚和双工程同步检查。 |
| 当前工程 CharacterPrefabBuilder ModelImporter 预设 Profile | [ToolDevelopment/Profiles/ProjectACG/character-prefab-model-importer-preset.md](ToolDevelopment/Profiles/ProjectACG/character-prefab-model-importer-preset.md) | ProjectACG 两个 Client checkout 的配置字段、实现路径、同步边界、验证证据和未验证项。 |
| 工具模式 | [ToolDevelopment/references/tool-development-patterns.md](ToolDevelopment/references/tool-development-patterns.md) | 依据工具类型选择单文件、分层窗口、扫描器、批处理、预览或受控 Hook 的最小实现。 |
| Windows 多工程窗口与分支识别参考 | [ToolDevelopment/references/development-environment-window-and-branch-context.md](ToolDevelopment/references/development-environment-window-and-branch-context.md) | TidyTabs 窗口聚合、VS Code 工程路径标题、Git/GitLens 分支显示层、扩展验证、问题排查与回退边界。 |
| Unity 动画预览生命周期与姿态恢复 | [ToolDevelopment/references/unity-animation-preview-lifecycle-and-pose-restoration.md](ToolDevelopment/references/unity-animation-preview-lifecycle-and-pose-restoration.md) | Selection 目标快照、AnimationMode 所有权、播放/暂停/停止/取消语义、源模型姿态复制、问题排查与验证矩阵。 |
| 当前工程 AnimationClipPreviewer | [ToolDevelopment/Profiles/ProjectACG/animation-clip-previewer.md](ToolDevelopment/Profiles/ProjectACG/animation-clip-previewer.md) | ProjectACG 动画预览工具的路径、菜单、锁定目标、Clip 搜索、取消预览、FBX 姿态恢复和当前验证边界。 |
| 动画批量截图与短 Clip 采样 | [ToolDevelopment/references/animation-batch-screenshot-and-clip-sampling.md](ToolDevelopment/references/animation-batch-screenshot-and-clip-sampling.md) | 多 Clip 资源展开、静态 Pose 识别、短动画代表帧、按 Clip 帧率采样、输出恢复与验证矩阵。 |
| 当前工程 AnimationBatchScreenshotTool | [ToolDevelopment/Profiles/ProjectACG/animation-batch-screenshot-tool.md](ToolDevelopment/Profiles/ProjectACG/animation-batch-screenshot-tool.md) | ProjectACG 动画批量截图工具的路径、菜单、Pose/短动画开关、实现方式、问题根因和当前验证边界。 |
| Unity LODGroup 场景实例精简参考 | [ToolDevelopment/references/lod-group-scene-instance-stripping.md](ToolDevelopment/references/lod-group-scene-instance-stripping.md) | 按 Renderer 引用定位 LOD、场景实例与 Prefab 源隔离、LOD1 固定显示、LOD0 依赖保护、整批 Undo/回滚和验证矩阵。 |
| 当前工程 LOD 批量工具 | [ToolDevelopment/Profiles/ProjectACG/lod-group-batch-tool.md](ToolDevelopment/Profiles/ProjectACG/lod-group-batch-tool.md) | ProjectACG 菜单/源码位置、仅场景实例修改、LOD1/LOD0 行为、共享 Renderer 与骨骼保护、42 条自动化断言和人工复核边界。 |
| 当前工程 Character Prefab 模块快照与恢复 | [ToolDevelopment/Profiles/ProjectACG/character-prefab-module-snapshot-and-restore.md](ToolDevelopment/Profiles/ProjectACG/character-prefab-module-snapshot-and-restore.md) | ProjectACG CharacterPrefabBuilder 的快照 Schema、FBX 来源识别、Hierarchy Object、Animator、Magica Cloth 2、双栏恢复 UI、已解决问题与当前验证边界。 |
| 当前工程 CharacterPrefabBuilder 生成与材质槽同步 | [ToolDevelopment/Profiles/ProjectACG/character-prefab-builder-generation-and-material-sync.md](ToolDevelopment/Profiles/ProjectACG/character-prefab-builder-generation-and-material-sync.md) | ProjectACG CharacterPrefabBuilder 的 FBX 生成、外置 Mesh、SubMesh/材质槽、旧槽保留、LOD、导入预设、坐标重建、问题根因与验证矩阵。 |
| 批量烘焙工作区与安全取消 | [ToolDevelopment/references/batch-baker-workspace-and-cancellation.md](ToolDevelopment/references/batch-baker-workspace-and-cancellation.md) | 单个/批量模式 UI、执行计划、自动命名、覆盖确认、真实阶段进度、安全取消、临时文件提交与验证矩阵。 |
| 模块化批量资源工具设计 | [ToolDevelopment/references/modular-batch-resource-tool-design.md](ToolDevelopment/references/modular-batch-resource-tool-design.md) | 模型/GameObject、材质和贴图模块切换、Selection/目录范围、材质变体安全转换、紧凑 UI 与验证矩阵。 |
| SVC 多来源合并工具 | [ToolDevelopment/references/shader-variant-collection-merge-tool.md](ToolDevelopment/references/shader-variant-collection-merge-tool.md) | SVC 序列化双路径读取、去重键、覆盖/并集、目标兼作输入、软依赖清单、大列表变体选择器和跨工程副本迁移检查。 |
| Prefab 模块快照、映射与事务恢复 | [ToolDevelopment/references/prefab-module-snapshot-and-restore.md](ToolDevelopment/references/prefab-module-snapshot-and-restore.md) | 重新生成前快照、稳定路径、组件和层级对象原子模块、引用重绑、Analyze/Preview/Apply/Commit、第三方缓存重建、双栏映射 UI 与验证矩阵。 |
| Unity 网格拆分、清理与撤销参考 | [ToolDevelopment/references/unity-mesh-split-cleanup-and-undo.md](ToolDevelopment/references/unity-mesh-split-cleanup-and-undo.md) | 数据映射、源目录/自定义路径、先保存后清理、LOD/Prefab 引用、逐项事务、取消、Undo/Redo 与隔离验证。 |
| 当前工程子网格拆分开发 Profile | [ToolDevelopment/Profiles/ProjectACG/submesh-splitter-cleanup-and-output.md](ToolDevelopment/Profiles/ProjectACG/submesh-splitter-cleanup-and-output.md) | ProjectACG SubmeshSplitter 的实现决策、Undo 修正、33 项历史断言、可复用自检材料和未验证边界。 |
| 工具集成检查 | [ToolDevelopment/references/tool-integration-checklist.md](ToolDevelopment/references/tool-integration-checklist.md) | 新增/修改工具、资源写入、导入/构建 Hook、菜单和 asmdef 的检查清单。 |
| FBX 源数据编辑器开发参考 | [ToolDevelopment/references/fbx-source-asset-editor-development.md](ToolDevelopment/references/fbx-source-asset-editor-development.md) | FBX SDK 原始资源写回、单位/Pivot/UV/顶点色/材质槽/骨架实现、回读校验、程序集边界和问题规避。 |
| 当前工程 FBX 源资源编辑器 | [ToolDevelopment/Profiles/ProjectACG/fbx-source-asset-editor.md](ToolDevelopment/Profiles/ProjectACG/fbx-source-asset-editor.md) | ProjectACG FBXEditor 的路径、菜单、程序集、实现文件、已验证功能、已知限制和维护检查。 |
| 当前工程工具 Profile | [ToolDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGTAToolsProfile.md](ToolDevelopment/Profiles/ProjectACG/README_Tech_ProjectACGTAToolsProfile.md) | ProjectACG 的目录、菜单、UI、README、历史目录和构建链边界。 |
| Mini 工程导出与交付参考 | [ToolDevelopment/references/outsource-mini-project-builder-delivery.md](ToolDevelopment/references/outsource-mini-project-builder-delivery.md) | Mini 工程最小依赖闭包、脚本/渲染配置边界、内部/强制模式、阻断修复、临时副本和验证流程。 |
| 当前工程 Mini 工程生成 Profile | [ToolDevelopment/Profiles/ProjectACG/outsource-mini-project-builder.md](ToolDevelopment/Profiles/ProjectACG/outsource-mini-project-builder.md) | ProjectACG 工具路径、三套 Profile、字段语义、MMD MaterialEditor、Warning 修正和当前验证状态。 |
| 当前工程 Painter 调色 LUT 工具 | [ToolDevelopment/Profiles/ProjectACG/painter-color-profile-baker.md](ToolDevelopment/Profiles/ProjectACG/painter-color-profile-baker.md) | `PainterColorProfileBaker` 的可烘焙范围、Identity、White Point、sRGB、路径和黑图排查。 |
| Unity 工具集跨工程迁移与旧件下线 | [ToolDevelopment/references/unity-editor-tool-cross-project-migration.md](ToolDevelopment/references/unity-editor-tool-cross-project-migration.md) | 迁移单位与 `.meta`/GUID、四项冲突预检、`Editor` 目录语义、硬编码路径改写、同名助手禁用去重、旧组件下线顺序、示例资产裁剪与回退备份。 |
| Unity Editor 脚本离线编译校验 | [ToolDevelopment/references/unity-editor-script-offline-compile-verification.md](ToolDevelopment/references/unity-editor-script-offline-compile-verification.md) | 用 Unity 自带 Roslyn 校验 Editor 脚本、netstandard/netfx shim 引用、`UNITY_EDITOR` define、排除 `Assembly-CSharp*`、旧 Roslyn 假阳性判读与结论边界。 |
| Editor 笔刷与顶点色绘制 UI | [ToolDevelopment/references/editor-brush-and-vertex-color-ui-patterns.md](ToolDevelopment/references/editor-brush-and-vertex-color-ui-patterns.md) | 笔刷缩略图 `StretchToFill`、绘制/显示通道分离、预览材质属性驱动单通道显示、另存与覆盖的保存方式门槛、预览生命周期与验证。 |
| 当前工程网格地形与地表工具集 | [ToolDevelopment/Profiles/ProjectACG/mesh-surface-terrain-toolset.md](ToolDevelopment/Profiles/ProjectACG/mesh-surface-terrain-toolset.md) | ProjectACG `Assets/Editor/TA_Tools/Scene` 五组工具的目录/菜单、`MeshSurfaceDatabase` 数据资产、纯 Editor 边界、顶点色绘制现状、旧组件下线与体积裁剪记录。 |

各模块自己的参考文档、报告模板和当前工程 Profile 均位于对应模块目录内，不在本入口重复维护。

## 3. 规则分层与优先级

1. 系统、开发者、仓库级 AGENTS.md 和用户当前任务优先。
2. 模块 CORE 定义不可由项目差异改变的工程边界：最小范围、行为保真、资产安全、可验证性、UTF-8、依赖显式化。
3. 模块 PROFILE 记录项目事实，并且只能收紧 CORE；不能以“项目习惯”为由省略验证、静默破坏序列化、绕过资产安全或直接改管线源码。
4. 具体功能 README 记录单资产约束、参数、已验证行为和回滚方式；它不能反向改写 CORE 或 Profile。

规则条目使用稳定 ID。需要引用既有要求时链接或写明 ID，不复制同一要求形成多个版本。发生冲突时，以更高优先级的当前事实为准，并把差异记录为规则候选。

## 4. 资源加载方式

开始实现前先归类，再按最小充分原则加载资料：

1. 判断任务属于 Shader、工具、Timeline、DCC，或多个模块共同的资源/渲染链路。
2. 先读对应模块入口的 CORE，再读当前项目 Profile；只有项目事实会改变目录、API、资源接口、兼容性或验证方式时才继续读取 Profile。
3. 新增复杂功能、跨文件实现、资产/场景写入、导入/构建 Hook、Keyword/变体、RendererFeature、DCC Controller/节点接管、模拟/Bake 或运行时接口时，读取模块指定的 reference / checklist。
4. 再读取目标附近的源码、README、asmdef、材质/Prefab/Scene、DCC 场景/控制器、导出消费者、脚本消费者和直接依赖。已有实现足以回答的问题不得重复追问。
5. 不得把外部 AGENTS、Skill、模板或博客整段复制为规则。先按 CORE、Profile、冲突项分类；只吸收已验证且适用的要求。

跨模块任务必须同时加载相关模块。例如，Timeline 驱动角色 Shader 或 RendererFeature 时，Timeline 模块负责 Clip/Mixer、混合、恢复和 Editor 生命周期；Shader 模块负责参数、Pass、渲染时序和视觉验证；项目 Profile 负责具体类型、路径与优先级事实。

## 5. 共同交付门槛

- 只改完成当前效果或流程所需的范围；不覆盖、回退或重置用户已有改动。
- 新增或明显改造的模块使用 UTF-8，并为非显而易见的渲染、资源、编辑器流程和关键边界提供中文技术注释。
- 用户可见文本遵从目标项目的本地化机制；内部 TA 工具的默认显示语言、术语和资源入口由 Profile 定义。
- 完成静态检查、目标 Unity/DCC 宿主的加载/编译和风险相称的功能验证；文本、dotnet 或 SDK 反射检查不能代替真实宿主行为验证。
- 最终交付写清修改文件、入口、验证证据、未验证项和剩余风险。

## 6. 规则演进

已验证的编译错误、序列化失配、资源/场景写入事故、视觉或动画回归、变体异常、性能瓶颈、Unity/DCC API 差异或工具流程问题，均可形成规则候选。候选至少记录：现象、根因、修正、适用范围、兼容性影响、验证证据和回退方式。

候选必须按范围落位：单一资产、场景或功能进入其 README；同类功能进入模块规则；版本/目录/插件/资产/Rig 依赖进入 Profile；只有跨项目稳定且证据充分的内容进入 CORE。自动化只能收集候选，不能静默改写已审定的规则；更新时修订原条目，不追加同义例外。

## 7. 当前目录约束

- 规则文件、reference 和模板均使用英文文件名、中文内容、UTF-8 编码。
- 新增 Unity 资产文档时必须提供对应 .meta；移动文档资产必须同时移动 .meta，保持 GUID 不变。
- 本目录不承载 Shader/HLSL、Editor C#、材质或 Prefab 的实现代码，也不替代各工具/Shader 紧邻的 Art / Tech README。
