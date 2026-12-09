<!-- BEGIN automation:ta date:2026-12-07 layer:PROFILE -->
# ProjectACGMain2 材质调色工作台与离线 LUT 用法｜2026-12-07

> 类型：PROFILE。实际目标为 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`；会话元数据中的 C 盘旧 worktree 不是本次落地工程。来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md)，只采用北京时间 12 月 7 日消息 511–640；交接摘要和 Historical reasoning 注入已排除。导航：[总览](../../../../Codex_Development_Digest_2026-12-07.md)、[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-07.md)、[运行时与最终异常](../../../../ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-07.md)。

## 1. 项目事实/现象

用户要求完整实现既有材质调色与 LUT 工作流，并在当晚询问使用方式。会话 20:23 报告核心功能可使用、v4 GPU 自检通过；20:40 又修复新缓存读取 HDR 显示器色域的异常，最终修复仍待 Unity 刷新。不能把前一阶段自检通过直接写成当日最终版本全部验收。

工作台位于 `Assets/Editor/TA_Tools/Render/MaterialColorGrading/`，操作说明为该目录 `README.md`。新增资产和组件不代表消费者已经接入；工具提供扫描入口帮助检查覆盖。

## 2. 根因与前提

原型阶段存在运行时与离线签名不一致、输入域只进签名不控制采样、参数组混用和场景绑定未闭环等问题。后续统一到实时/离线共用的参数与采样合同，LUT 资产版本升级到 v4。会话要求旧 v3 LUT 重新烘焙。

场景和角色分开调色依赖实际生效的 Volume 覆盖状态：角色字段未勾覆盖会继承场景值。选错相机、绑定未保存、Shader 未接入、使用旧资产或未开后处理，都不能用“已建设置资产”排除。

## 3. 项目约束或修正：操作步骤

以下是消息 632 的用法报告，供目标工程复验；并非本日报实际操作结果。

### 3.1 先建立实时效果

1. Project 右键 `Create → Rendering → Scene Color Grading Settings`。
2. 将执行位置设为“场景 / 角色材质调色 + 公共 Tone”；场景来源与角色材质来源均选“实时参数”，实时 LUT 尺寸先用 `32³`，场景/角色强度为 `1`。
3. 打开 `TA_Tools → Render → 场景与角色调色`，拖入“场景调色设置”，点击“将此设置绑定到当前活动场景”，保存场景。
4. Game 相机开启 Post Processing，Scene 视图开启后处理预览。
5. 在当前实际生效 Volume 的 Color Adjustments 中打开“单独角色色彩调整”，同时启用参数左侧覆盖。Scene / Shared 调场景，Character 调角色；需要独立的角色字段也启用覆盖。
6. 可用场景 Post Exposure = `-1`、角色 Post Exposure = `+1` 且两者覆盖开启来检查分组，再调整 White Balance、Channel Mixer、SMH、Lift/Gamma/Gain、Split Toning、Color Curves。

### 3.2 烘焙并选择来源

1. 指定实际渲染相机，勾选“烘焙相机有效 Volume”。
2. 尺寸先用 `32³`，输入域先保持 `0～1`；这只是会话给出的起步配置，不是所有 HDR 内容的通用域。
3. 点击“烘焙并创建/更新场景配对资产”，将生成设置绑定到场景。
4. 根据用途选择来源：

| 来源 | 会话定义的行为 |
| --- | --- |
| 实时参数 | 调试时实时修改 |
| 离线优先 | 参数匹配用离线 LUT；Volume/Timeline 改动时实时生成 |
| 锁定离线 | 固定烘焙外观；后续形状参数调整不生效 |

每场景绑定自己的设置，角色默认跟随当前相机环境，不要求给每个角色挂组件或复制 LUT。旧 v3 资产需重烘焙。离线优先涉及 Timeline 参数变化，但当天正文没有给出独立 Timeline Track/Clip 实现、版本清单或完整播放验收，不能补称 Timeline 全面完成。

### 3.3 额外角色调色与工具能力

执行位置切到“额外角色材质调色 + 原全屏后处理”，指定“额外角色参数 Profile”。该 Profile 使用其 Scene / Shared 七组参数调角色，原全屏调色继续叠加；Volume 的 `Character Material Grading` 可覆盖该 Profile、附加曝光与强度。

当日工具报告还包含：批量重烘焙、EXR＋元数据导出、差异及超域预览、角色/场景 Shader 扫描、场景绑定入口和构建预检。独立角色 Bloom 仍使用原 Mask 配置；扫描发现未接入 Shader 时，配置资产不会自动补齐其着色代码。

## 4. 验证证据

| 阶段 | 会话报告 | 不能据此推出 |
| --- | --- | --- |
| Runtime/Editor 构建 | 修正签名/API 后 C# 构建通过 | Shader 或场景画面可用 |
| 17:21 GPU 烘焙 | 16³、32³、64³ × ACES/非 ACES：重复烘焙、格式、Alpha、GUID、纹理引用保持通过；重复误差 0 | 解析曲线误差、实时/离线一致性均已验 |
| 17:49 生产采样对照 | 实时 VolumeStack 与离线 LUT 经生产采样器误差 0 | 极端 HDR 近似合格；当时 64³ 未稳定优于 32³ |
| 20:23 v4 结果 | 中性/曝光、实时/离线、双相机缓存、过渡中断与纹理恢复通过；22 Shader DX11 默认变体通过 | 全变体、特殊 Shader、全部场景和手机性能通过 |
| 20:40 缓存异常修正 | C# 编译与 diff 通过 | 最后修复已经 Unity 刷新复验 |

全仓检查另报告缺失配置仓文件、旧文档链接和本地化 Key 问题，未作为本功能修复处理。没有读原报告、图片或日志，以上全部为会话报告；用户回复“ok”只说明收到刷新请求，不单独证明测试通过。

## 5. 未验证项/回退与候选

待验：最后异常修复后的 Console/实际画面、特殊 Shader 覆盖、完整场景调色、透明折射、Timeline 连续变化、资源包加载和手机性能。极端 HDR 解析近似误差没有在最终正文给出新阈值或数字，不以 v4 功能检查替代这一项。

旧场景可选择 Legacy，但共享管线代码仍有回归面；完整回退需同时考虑 Packages、材质 Shader、工作台与版本化 LUT，避免新旧合同混用。精确回退提交或备份位置未提供。

候选：相机有效参数烘焙、原位更新 GUID/引用保持与生产采样对照，作为本工程的工具验收补充；稳定边界引用 [工具模块](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-VAL-02`、`TOOL-VAL-03`，不修改 CORE。
<!-- END automation:ta date:2026-12-07 layer:PROFILE -->
