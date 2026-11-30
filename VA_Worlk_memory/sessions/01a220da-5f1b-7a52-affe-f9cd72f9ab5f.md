# Codex 会话记忆

- 会话 ID：`01a220da-5f1b-7a52-affe-f9cd72f9ab5f`
- 会话开始：2026-11-28T06:31:52.009Z
- 最近保存：2026-11-28T18:47:35+08:00（北京时间）
- 工作目录：`D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client`
- 保存事件：SessionEnd
- 文字消息数：25

> 本文件自动更新，记录用户提问、Codex 进度说明和回答。

## 1. 用户

时间：2026-11-28T06:32:20.614Z

# AGENTS.md instructions for D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client

<INSTRUCTIONS>

# Repository Guidelines

本文件只保留仓库地图、任务路由、硬约束和最常用命令；详细流程与验证要求统一放在 `docs/ai-coding/`，领域细则以 `docs/ai-coding/rules/` 为准。

## 仓库地图

- `Client/`：Unity 客户端工程（Unity `2022.3.62f3`）
  - 代码：`Client/Assets/GameScripts/`（`AOT/` + `HotFix/`）
  - 热更入口：`Client/Assets/GameScripts/HotFix/GameLogic/GameApp.cs`
  - 运行时配置：`Client/Assets/AssetRaw/Configs/`
  - 不提交的 Unity 生成目录：`Client/Library/`、`Client/Temp/`、`Client/Obj/`、`Client/Build/`、`Client/Logs/`
- `aigame_rpc/`：proto / gRPC 协议与代码生成脚本
- `aigame_config/`：Luban / 配置源
- `BuildCLI/`：Android 打包脚本与 Jenkins 流水线
- `Tools/`：开发工具与辅助脚本

## 规则入口与任务路由

根文件只保留主题入口；细分 checklist、排障记录和补充说明由主题 README 内部链接，不在这里重复列出。

| 任务 | 入口 |
| --- | --- |
| 通用流程 / 验证 / harness | `docs/ai-coding/README.md`、`docs/ai-coding/workflow.md`、`docs/ai-coding/verification-matrix.md`、`docs/ai-coding/project-harness.md` |
| 领域规则 | `docs/ai-coding/rules/README.md`，并读取目标目录最近的 `AGENTS.override.md` |
| UI / HotFix / 网络 / 配置 | `docs/ai-coding/rules/ui-development.md`、`docs/ai-coding/rules/ui-visibility-channel.md`、`docs/ai-coding/ui/ui-lifecycle-listener-localization-governance.md`、`hotfix-development.md`、`network-integration.md`、`config-module.md` |
| 多语言 / 本地化文本 | skill `.agents/skills/projectacg-localize-table/SKILL.md`（首选入口）、`docs/ai-coding/rules/config-localize-tool.md`（命令、域策略与风险细则） |
| AVPro 视频播放 / 视频 UI | `docs/ai-coding/rules/avpro-video.md`；必须使用 `MediaPlayer -> DisplayUGUI`，并检查 Gamma UI 材质、Canvas 遮挡和平台纹理格式 |
| Battle / Monster AI / 红点 | `docs/battle/README.md`、`docs/ai-coding/monster-ai/README.md`、`docs/ai-coding/red-dot/README.md` |
| OpenSpec | `docs/ai-coding/openspec-workflow.md`、`openspec/AGENTS.md` |
| AI 自进化 / 文档漂移 | `docs/ai-coding/ai-self-evolution.md`、`docs/ai-coding/docs-context-loop.md` |

出现以下情况时，先读取 `openspec/AGENTS.md` 和 `openspec/config.yaml`，并结合相关 `openspec/changes/**` / `openspec/specs/**` 文档，不要直接实现：

- 用户明确要求创建 / 应用 / 归档 OpenSpec 工件
- 涉及 breaking change、跨模块公共契约、架构边界、协议 schema 或配置格式变更
- 需要形成可长期追踪的 proposal / design / spec delta；普通计划、局部修复和只读方案讨论不因出现 `plan` / `proposal` / `spec` / `change` 单词而自动进入 OpenSpec

## 问题探索与多 agent

- 默认单 agent。只有用户明确要求，或适用的 `AGENTS.md` / skill 明确授权 delegation / parallel agent work，且问题簇可独立归因、并行收益明显高于同步成本时，才使用子 agent。
- 先聚类现象并判断共同根因；同源问题单线收敛。子 agent 优先承担只读查证、日志 / 测试定位和独立复核，默认不递归委派。
- 主 agent 始终负责目标边界、归因、写入集成、最终验证和交付；reviewer 按风险触发，不作为固定仪式。

## 仓库级硬约束

- 禁止使用 `dynamic`
- 设计优先组合，避免无必要的深继承和巨型单例
- 默认写实例方法；只有纯工具、无状态、无生命周期依赖、无上下文依赖的方法，才写静态方法。
- 新增或修改的运行时代码日志优先使用 `TEngine.Log`，避免直接使用 `UnityEngine.Debug`
- 新增或修改的 HotFix 手写运行时代码禁止引用 `UnityEditor`，命名空间优先保持 `GameLogic`；历史例外不要在普通任务里顺手扩散
- 所有网络协议的唯一真相源是 `aigame_rpc/**/*.proto`；禁止手改 `Client/Assets/GameScripts/HotFix/GameProto/NetProto/`，协议变更必须先改 `aigame_rpc/` 并通过生成链同步
- `[Window(..., location: "...")]` 的 `location` 视为稳定 ID，不要随意改名
- 事件、按钮监听、网络 Handler 必须成对注册 / 注销，并在销毁或关闭时清理
- 生产 UI 默认禁止使用 `RemoveAllListeners()`；固定回调精确 `RemoveListener`，lambda / 捕获变量使用 `UIListenerBindings` 管理当前 owner 的监听；框架自有清理和 vendor 独占事件按所有权单独评审
- 生产 UI 禁止 `async void`；同步事件入口转调返回 `UniTask` 的实现并显式 `.Forget()`，异步实现必须处理取消、异常和销毁边界
- 保持既有分层：`UI -> Controller -> NetworkModule -> WebSocket/HTTP -> Server`
- 服务地址、鉴权和环境配置统一从 `GameModule.Config.Config.Server` 读取，避免硬编码
- `TargetId`、本地化 Key、PlayerPrefs / EditorPrefs Key、跨模块事件 Key、配置查询 Key 等稳定字符串标识必须集中到对应系统的 `*Ids` / `*Keys` / 常量目录文件中维护，不要在业务调用点裸写字符串 key
- 用户可见文本必须走本地化 Key；代码、配置、预制体、样例数据和引导流程中不要硬编码中文/英文展示文案，也不要用代码内置中文 fallback 代替本地化表。新手引导相关本地化 Key 统一维护在 `aigame_config/GameConfig/Localize/UI/#Guide_Localize.xlsx`，并通过本地化合并 / 导入流程同步到 `aigame_config/GameConfig/Localize/UILocalization.xlsx` 和 `Client/Assets/AssetRaw/Configs/Localization.csv`
- 处理任何新手引导、Guide Flow、NewbieGuide、引导目标或战斗引导任务前，必须先读 `docs/ai-coding/newbie-guide/newbie-guide-task-playbook.md`；需要历史取舍或相似问题证据时继续读同目录的 `newbie-guide-evidence-ledger.md`。新表驱动 `NewbieGuideModule` 的固定 UI 目标以 `NewbieGuideUiTarget` 为真相源，旧/通用 `GuideModule` 才使用 `Client/Assets/AssetRaw/Guide/GuideTargetCatalog.json`，动态目标走明确 resolver/provider，业务 UI 不要手写逐按钮注册
- 新的视频 UI 播放链路统一使用 AVPro `MediaPlayer -> DisplayUGUI`；禁止新增 Unity `VideoPlayer`、`VideoClip`、`RawImage` 或通过 `RenderTexture` 复制视频帧的旧链路。详细绑定、Gamma UI、SoftMask、平台输出和验证要求见 `docs/ai-coding/rules/avpro-video.md`
- 使用 `UICamera` 的普通单纹理 AVPro `DisplayUGUI` 必须显式绑定 `Client/Assets/AssetRaw/Materials/AVProVideoGammaUI.mat`（Shader：`Valkyria/UI/AVProVideoGammaUI`）；普通 UI 继续使用 `GammaUIDefault.mat`。OES/YCbCr/多纹理/立体/透明输出必须使用兼容 Gamma UI Pass 的 AVPro Shader，动态创建的显示层同样适用；不得把“已解码/已播放”当作“用户可见”的证据
- 不提交密钥、`*.keystore`、本地环境配置；本地差异使用 `local.properties` 或环境变量

## 修改边界

- 可以直接修改：`Client/Assets/GameScripts/**`、`aigame_rpc/`、`aigame_config/`、`BuildCLI/`、`Tools/`、`docs/`
- 需要额外谨慎：`Client/Assets/AssetRaw/Configs/`、UI `location`、资源路径、`.meta`、构建脚本中的环境分支
- 三平台版本索引路径保持同一工程契约：内网 `local-dev` mutable `versions.json` 使用 `ProjectACG/<Platform>/<PatchTrack>/<Job>-<SourceBranch>/versions.json`，源码分支独立于 `RELEASE_CHANNEL`；外网 COS canonical 使用 `ProjectACG/<Platform>/<PatchTrack>/versions.json`，不带 Job/分支。修改 Android、PC（Windows64）或 iOS 任一平台时，必须保持另外两个平台路径不变并检查对应回归；资源对象路径和 direct immutable snapshot 是独立契约，不随索引路径变更。
- 不要主动修改：Unity 生成目录、协议生成目录、提交凭据或其他机器本地配置
- `aigame_rpc/`、`aigame_config/` 可能是独立 Git 工作区；涉及它们时需分别检查 `git -C aigame_rpc status --short` / `git -C aigame_config status --short`，不要只看主仓状态

## 常用命令

- 项目初始化：`setup_project.bat`（Windows）或 `./setup_project.sh`（Mac/Linux）
- 项目 harness 检查：`powershell -ExecutionPolicy Bypass -File Tools/Codex/check-projectacg-harness.ps1 -Scope Repo`
- 静态上下文 readiness：`powershell -ExecutionPolicy Bypass -File Tools/Codex/check-project-context-readiness.ps1 -Scope Repo`
- 模型能力 readiness：`powershell -ExecutionPolicy Bypass -File Tools/Codex/check-model-readiness.ps1 -Scope Repo -Model gpt-5.6-sol -Effort high`；配置或模型变化后加 `-RunModelEval` 刷新真实 smoke 报告
- Android 打包：`BuildCLI\\build_android.bat <branch> [dev|prod|uat]`
- 协议生成：在 `aigame_rpc/` 下运行 `./build.sh game_logic_service`
- Swagger 生成：在 `aigame_rpc/` 下运行 `./build_swagger.sh game_logic_service`
- 静态资源服务：在 `Tools/FileServer/` 下运行 `npm install && npm run dev`
- Source Generator：`dotnet build Tools/GameEventSourceGenerator/SourceGenerator.sln`
- UI 生命周期、监听与本地化门禁：`powershell -NoProfile -ExecutionPolicy Bypass -File Tools/Codex/check-ui-governance.ps1 -Scope Repo`
- Git hooks 说明：`Tools/GitHooks/README.md`（克隆后优先执行 `setup_project` 完成 hooks 配置）

## 交付要求

- 按 `docs/ai-coding/verification-matrix.md` 执行与任务匹配的最小充分验证
- 修改规则、文档入口、生成边界或 harness 脚本后，运行 `Tools/Codex/check-projectacg-harness.ps1`
- 普通提交信息必须遵循本地 / 远端 Git hooks 规则，主题或正文包含 `--story`、`--task`、`--bug` 之一；不要使用缺少 TAPD 源码关键字的提交主题
- 结果说明至少包含：做了什么、如何验证、未验证项、剩余风险
- 若任务涉及 UI、资源、协议、配置生成或构建链路，额外说明是否需要 Unity 内复验、重新生成产物或人工确认环境依赖

</INSTRUCTIONS>
<environment_context>
  <cwd>D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client</cwd>
  <shell>powershell</shell>
  <current_date>2026-11-28</current_date>
  <timezone>Asia/Shanghai</timezone>
  <filesystem><workspace_roots><root>D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client</root></workspace_roots><permission_profile type="disabled"><file_system type="unrestricted" /></permission_profile></filesystem>
</environment_context>

---

## 2. 用户

时间：2026-11-28T06:32:20.648Z

Valkyria/Scene/Billboard 这个shader的自发光好像不生效了 你分析分析


---

## 3. Codex（进度）

时间：2026-11-28T06:32:32.198Z

我先定位 `Valkyria/Scene/Billboard` 的自发光计算、材质参数和 Inspector 绑定，检查哪里可能断开；这次先分析，不修改。


---

## 4. Codex（进度）

时间：2026-11-28T06:32:43.107Z

仓库级说明已读；这是只读 shader 分析，不涉及 HotFix 或资源生成。刚才的全局检索命中的是无关的旧 shader 变体记录，我会以当前材质、ShaderGUI 和 include 中的实际绑定为准继续查。


---

## 5. Codex（进度）

时间：2026-11-28T06:33:10.390Z

找到了实际 Shader 文件：`Assets/Shader/Scene/Shader_Scene_Plane.shader`，没有专属 ShaderGUI 命中。当前工作区改动很多，我会只读目标文件、它的历史和使用它的材质，不碰现有改动。


---

## 6. Codex（进度）

时间：2026-11-28T06:33:57.919Z

Shader 里确实有发光累加，但它被 `_USEEMISSION_ON` 编译开关包住，而且最后还会按最终 Alpha 做预乘。重点正在收敛到两处：相关材质是否保存了这个关键字，以及当前透明混合/Alpha 是否把发光压低；历史 ShaderGUI 从 LWGUI 换成 `Scarecrow.SimpleShaderGUI` 后值得核对开关迁移。


---

## 7. Codex（进度）

时间：2026-11-28T06:34:25.181Z

目前最像回归点的是渲染混合：Shader 默认仍用标准透明混合（源因子 `SrcAlpha`），但 5 月的改动又在片元着色器里先调用了 `AlphaModulate`，预乘一次 RGB。这样最终 RGB 会再次乘 Alpha，发光在低不透明度、贴图透明区或顶点 Alpha 较低的地方会被额外压暗。下一步我在核对历史改动和典型材质参数，确认这是实质影响还是仅理论风险。

---

## 8. Codex

时间：2026-11-28T06:35:11.468Z

目前最可疑的是透明混合与 RGB 预乘不匹配，可能让自发光明显变暗。[Shader_Scene_Plane.shader](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Scene/Shader_Scene_Plane.shader:80) 使用标准透明混合，默认源因子是 `SrcAlpha`；但片元代码在 [第 216 行](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Scene/Shader_Scene_Plane.shader:216) 又用 `AlphaModulate` 把 RGB 乘了一次 Alpha。GPU 混合时再乘源 Alpha，结果发光贡献大致变成 `原值 × Alpha²`。

这与历史改动相符：5 月 6 日的 shader 调整加入了 `AlphaModulate`，但 Blend 设置仍是 `SrcAlpha`。一个实际使用该 Shader 的材质保存了 `_SrcBlend: 5`、`_Opacity: 1`、`_UseEmission: 1`，而 `_BaseColor.a` 是 `0.745`；若贴图 Alpha 为 1，仅这项就会把混合贡献压到约 `0.55`。贴图 Alpha 或顶点 Alpha 更低时还会继续变暗。

我检查的材质和变体记录里都能找到 `_USEEMISSION_ON`，所以目前没有证据表明这个材质的发光开关或收集到的变体整体丢失。建议先确认现象是否集中在半透明材质；同时检查 `_EmissionTex` 是否有有效亮度、`_EmissionColor.a`、`_EmissionIntensity`，以及距离雾是否削弱颜色。另需区分“发光颜色变亮”和 Bloom 光晕：这个 Shader 会把发光加到输出颜色，但不会自行产生 Bloom 或照亮周围物体。

本次只做了静态分析，没有修改文件，也没有在 Unity 场景中复现。若要修复，需要先按材质实际混合模式决定统一采用直通 Alpha 还是预乘 Alpha，避免只改 Shader 后影响其他材质。

---

## 9. 用户

时间：2026-11-28T06:48:27.124Z

调成黄色没显示黄色啊

[图片附件；这里只记录文字]

---

## 10. Codex（进度）

时间：2026-11-28T06:48:42.328Z

从截图看，最直接的线索是“Emission Map”没有明显显示已赋贴图，而 Shader 的发光计算是“发光贴图 × 发光颜色 × 强度”。我先找这个材质的序列化内容，确认是不是贴图为空或混合状态把颜色完全覆盖了。

---

## 11. Codex

时间：2026-11-28T06:49:39.970Z

截图里这个问题更像是**自发光贴图为空或是黑图**：黄色的“Emission Color”只是贴图的乘色。Shader 实际计算的是：

`发光贴图 RGB × 发光颜色 RGB × 发光颜色 Alpha × 强度`

而 [Shader_Scene_Plane.shader](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Scene/Shader_Scene_Plane.shader:43) 把发光贴图默认设成了 `"black"`。如果这个贴图槽为空，黄色乘黑色仍然是黑色，所以调颜色看不到黄。截图中的强度 `2.72`、Emission 开关和黄色颜色本身看起来都已设置。

可以先给 Emission Map 填一张白图做验证；白图会让黄色直接通过。另一个线索是截图里 `Src Blend = One`、`Dst Blend = Zero`，这会直接显示 Shader 输出，不会把黄色发光按透明混合压暗；它也不会自动产生 Bloom 光晕。

有个状态差异需要留意：截图显示该材质使用 Billboard Shader，但仓库里的同名材质文件当前引用的是 PackedMask Shader，且序列化的 `_EmissionEnabled` 为 `0`。这说明截图中的 Inspector 状态可能尚未保存，或与当前磁盘文件不是同一份状态。

---

## 12. 用户

时间：2026-11-28T06:51:54.348Z

&#x20;\
&#x20;           \#pragma shader_feature_local\_ \_ \_RIM_ON 可以写成下面这样子把 只出现在片元里\
&#x20;       \#pragma shader_feature_local_fragment \_ \_RIM_ON


---

## 13. Codex

时间：2026-11-28T06:52:14.029Z

可以。`#pragma shader_feature_local_fragment _ _RIM_ON` 是有效写法，适用于 `_RIM_ON` 只控制片元阶段代码的情况。若顶点阶段或其他阶段也使用该关键字，就应保留普通的 `shader_feature_local`。

---

## 14. 用户

时间：2026-11-28T06:55:59.477Z

\#pragma multi_compile \_ \_DEATH_ON这种呢？

[图片附件；这里只记录文字]

---

## 15. Codex（进度）

时间：2026-11-28T06:56:16.296Z

`multi_compile` 也有阶段限定写法，不过这段在 `MotionVectors` Pass 里，死亡关键字可能影响顶点位置计算。我先查 `_DEATH_ON` 在该 shader 的顶点和片元函数中分别怎么用，再判断是否能限定到片元阶段。

---

## 16. Codex

时间：2026-11-28T06:56:51.862Z

可以写成：

```hlsl
#pragma multi_compile_fragment _ _DEATH_ON
```

它仍是全局 `multi_compile`，只是把这个变体限制到片元阶段；不会改变关键字的全局/局部属性。

截图里的 `MotionVectors` Pass 可以这样改：我查到该 Pass 引用的 `_DEATH_ON` 溶解判断在 `CharaMotionVectorsFragment` 中，顶点函数没有使用它。其他 Pass 则要分别检查；若顶点阶段也用到了 `_DEATH_ON`，那些 Pass 不能限定为 fragment。

---

## 17. 用户

时间：2026-11-28T06:57:24.214Z

这样写会少一些变体组合把


---

## 18. Codex

时间：2026-11-28T06:57:33.750Z

会减少**阶段组合变体**：`_DEATH_ON` 不再让顶点阶段也生成两套程序。不过片元阶段的开/关两个变体仍然存在，所以不会少掉 `_DEATH_ON` 本身的功能组合；主要收益是避免它参与顶点阶段组合，具体能省多少取决于平台编译器的阶段拆分方式。

---

## 19. 用户

时间：2026-11-28T07:05:41.457Z

&#x20; \#pragma shader_feature \_ALPHATEST_ON 这个变体在  Assets/Shader/Character/Chara_V2这里面的shader起作用吗


---

## 20. Codex（进度）

时间：2026-11-28T07:05:56.415Z

我会检查 `Chara_V2` 下每个 Shader 的 AlphaTest pragma、关键字声明和 `clip` 实际使用，区分“编译了变体”和“运行路径确实会触发裁剪”。

---

## 21. Codex

时间：2026-11-28T07:07:28.754Z

在 `Chara_V2` 里，`#pragma shader_feature _ALPHATEST_ON` **不是每处都有实际裁剪效果**。pragma 只声明编译变体；还要有 `#if defined(_ALPHATEST_ON)` 下的 `clip()`，或调用会检查该关键字的 Pass 函数，AlphaTest 才会改变渲染结果。

能确认实际生效的例子：

- [Chara_Skin_V2.shader](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Character/Chara_V2/Chara_Skin_V2.shader:485)：Forward 和其他相关 Pass 都有关键字判断及 `clip()`。
- [Chara_Unlit_V2.shader](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Character/Chara_V2/Chara_Unlit_V2.shader:66)：也有关键字判断及 `clip()`。
- [Monst_V2.shader](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Character/Chara_V2/Monst_V2/Monst_V2.shader:888)：DepthOnly Pass 使用 URP 的 `DepthOnlyPass.hlsl`，其中会按 AlphaTest 关键字裁剪。

但 `Chara_Cloth_V2`、`Chara_SilkStockings_V2`、`Gun_V2` 和 `Monst_V2` 的 Forward Pass 虽声明了 `#pragma shader_feature _ALPHATEST_ON`，对应代码里没有找到 `_ALPHATEST_ON` 条件裁剪；**这些 Forward Pass 里的 pragma 单独看不会产生 AlphaTest 效果**。

所以需要按具体 Pass 判断，不能因为它声明了这个变体就认定 AlphaTest 生效。若某个 Pass 的裁剪代码只在片元阶段，pragma 可以用 `shader_feature_local_fragment` 限定阶段；改之前要确认材质关键字由材质本地开关控制，并检查对应的运行时变体是否会被保留。

---

## 22. 用户

时间：2026-11-28T07:33:07.726Z

&#x20;\#pragma shader_feature_fragment \_ANISOTROPIC_ON\
&#x20;           \#pragma shader_featur_fragmente \_DOUBLE_SPECULAR_ON这两个变体开关 shader还在用吗  有材质球在用吗


---

## 23. Codex（进度）

时间：2026-11-28T07:33:20.769Z

我按上一问的范围检查 `Assets/Shader/Character/Chara_V2`：分别找两个关键字的 pragma、HLSL 条件分支，再按 Shader GUID 查材质的序列化关键字。`shader_featur_fragmente` 这个拼写我也会核实是否真在源码里。

---

## 24. Codex（进度）

时间：2026-11-28T07:34:17.836Z

源码里只在 `Chara_Hair_V2` 找到这两个开关：HLSL 确实有各向异性和双高光分支，双高光还嵌套在各向异性开关内；第一 Pass 的双高光 pragma 拼写有误。现在我在按该 Shader 的 GUID 统计材质，确认这些分支是仅存在于代码，还是材质也实际保存了关键字。

---

## 25. Codex

时间：2026-11-28T07:42:31.291Z

这两个开关在 `Chara_Hair_V2.shader` / 共用 HLSL 里仍有代码路径，材质也有保存它们；但 `_DOUBLE_SPECULAR_ON` 的一个 Pass 写错了 pragma。

- `_ANISOTROPIC_ON`：Forward 和 FringeOuter 两个 Pass 都有正确的片元变体声明，共用 HLSL 也有对应分支。
- `_DOUBLE_SPECULAR_ON`：HLSL 确实使用它，但只有同时启用 `_ANISOTROPIC_ON` 时才执行双高光计算。FringeOuter Pass 的声明正确；Forward Pass 写成了 `shader_featur_fragmente`，这是拼写错误，不能正常声明该变体。[Shader 源码](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Character/Chara_V2/Chara_Hair_V2.shader:322) [HLSL 分支](/D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client/Assets/Shader/Character/Chara_V2/Chara_Hair_V2/Chara_HairFringeForwardShared_V2.hlsl:612)

按 `Chara_Hair_V2` 的 Shader GUID 统计 `Assets` 下材质：共 18 个，17 个保存了 `_ANISOTROPIC_ON`，16 个保存了 `_DOUBLE_SPECULAR_ON`，其中 15 个同时启用。这里统计的是材质文件里的关键字状态，不能单凭它确认材质当前被场景或运行时引用。

---
