<!-- BEGIN automation:ta date:2026-11-18 layer:PROFILE -->
# ProjectACG Shader 变体、角色描边与云 Shader Profile｜2026-11-18

> 类型：PROFILE；项目：ProjectACG / ProjectACGMain；记录指定会话报告中的 Shader、设备和移植现况；日报未重新读取源码、资产或构建产物。
> 关联参考：[Shader 变体、移动端差异与深度问题排查](../../../references/CodexDaily/Development_Reference_2026-11-18.md)；模块入口：[ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. 项目事实与现象

### 1.1 BaseLit 材质开关与 SVC

- Valkyria/Scene/BaseLit 的 _EMISSION、_SPECULARHIGHLIGHTS_OFF、_ENVIRONMENTREFLECTIONS_OFF 改为保留数值属性并使用材质参数控制；Forward、SceneViewColorBake 和 Meta 对发光语义分别处理，避免烘焙发光丢失。
- 会话扫描 431 个引用材质、1,293 组开关状态，与旧关键词状态报告为全部一致，未改材质资产。BaseLit 默认 SVC 报告由 334 条降至 179 条，质量档由 75 降至 39；这是 SVC 记录，不是最终 Player 变体数。
- 另一组构建剔除配置覆盖实时主光/附加光阴影相关关键词、INSTANCING_ON 等；会话报告配置共 12 个关键词，并对 BaseLit Meta 按 Shader 名与 Pass 名强制剔除。按指定 8 个关键词对默认 179 条静态记录过滤后报告剩 18 条：PassType 8 为 2、PassType 11 为 1、PassType 13 为 15。Meta 源 Pass 保留以支持 Editor 烘焙。
- 会话报告 Unity 编译桥当前 Shader 0 条诊断、git diff --check 通过；未执行 Player/Android 构建。剔除附加光可能改颜色；剔除 Instancing 可能改变性能；LIGHTMAP_SHADOW_MIXING 不能仅凭场景已烘焙就判定无用。

### 1.2 NBShader 材质功能改参数与 Android 特效

- Effects/NBShader 的 _FRESNEL、_MASKMAP_ON、_COLORMAPBLEND、_SOFTPARTICLES_ON 改为材质参数/Tier mask 控制；Tier 保留旧 Keyword 名作为功能 ID，Shader 编译变体不再包含这四个开关。
- 会话报告扫描 1,521 个 NBShader 材质；首次解析因 YAML 列表标记未匹配而误报零差异，修正后发现 4 个遮罩材质和 1 个软粒子材质有效 Keyword 为开、参数默认却为 0，随后把对应参数设为 1。
- SVC/JSON 报告从 369 条收敛到 148 条且逐条一致。HLSL 预处理块/括号和目标改动 git diff --check 报告通过；活动 Unity 日志未见 NBShader 编译错误。未运行 Player/Android 构建或设备画面 A/B。
- 100501 E 技能 Android 画面被报告为偏白/曝光。技能粒子材质发光强度报告为 10；旧的 62 条变体清单缺少 ring 的 _MASKMAP_ON + _SOFTPARTICLES_ON 和粒子的 _EMISSION + _SOFTPARTICLES_ON 组合。之后工作区清单报告增至 148 条，而安装包版本/时间早于该次修改。变体覆盖不足叠加高发光只是优先假设：当次 ADB 未捕获爆白瞬间，不能认定唯一根因或证明安装包实际使用哪版清单。

### 1.3 角色 Shader 错误与描边深度候选

- 角色死亡溶解四条编译日志来自公共 Func_Chara_Dissolve_V2.hlsl：采样 _DissolveNoiseMap 时传入 sampler_DeathMask，而代码声明 sampler_DissolveNoiseMap。建议修正四处噪声采样器配对；当天只诊断，未改文件或运行 Unity 编译。
- Android 真机描边闪烁与 Story RT 角色描边碎片被分别排查。会话确认工程描边 Pass 使用 Cull Front、ZWrite On、ZTest LEqual，描边为法线外扩并另加视空间 Z Offset；远距离深度竞争是合理候选。
- StoryCharacterRTStage 资源报告相机 Z=230、FOV=1°、Near/Far=0.05/300；普通 24 位深度近似下 230 距离处量化级约 6 cm，而描边外扩例值约 0.5–1 mm。真机问题会话提到的 0.3/300、100–140 距离下估算约 2–3.9 mm，是不同参数场景的粗略估计，不应混用。
- ADB 会话报告真机 Android 16/Adreno 830，未发现明显 GL/Shader 编译错误；但运行时相机参数、实际深度附件格式、相同姿态 A/B 均未采集。FOV=18/Far=80 后正常是用户观察，不能拆分距离、Far 与 FOV 各自贡献。MuMu 截图对照画面状态不同，不能单独证明变体缺失。

### 1.4 AnimatedClouds 移植现况

- UE 5.7.4 来源资产会话报告导出 32 张 PNG、16 个 FBX、32 个 Lit/Unlit 材质实例；ProjectACG Unity 2022.3.62f3/URP 中加入 Lit/Unlit Shader、公共 HLSL、Editor 资产生成器和来源清单。
- 另一会话报告修正三份云系统脚本，保留类名、命名空间、Prefab 序列化字段和 GUID；AOT 编译产物有更新，日志未见云脚本 C# 错误。独立 dotnet build 因 Unity 生成依赖未能运行；Unity 日志中另有无关测试字段编译错误。
- Unity 生成器尚未完整运行，未确认材质/Prefab 实际生成；一次 BatchMode 被已打开工程阻断，后续界面操作因用户键盘 Escape 停止。会话核对云 Shader 为透明混合，可对不透明场景深度做交界淡化，但不是真正体积融合；与透明模型交界未保证。

## 2. 根因、修正与取舍

- Keyword 改参数能减少编译组合，但把部分成本移到运行时；必须让现有材质状态、父材质继承、Meta/烘焙和其他 Pass 等价，并测目标设备性能。
- SVC/JSON 统计与设备异常之间还隔着 Player 构建、安装包版本、资源热更和运行时 Keyword。日志显示 Shader 上传，不等于上传组合符合材质需求。
- 描边闪烁更符合远距离薄描边壳与深度比较不稳定假设，不像 FOV 公式算术溢出；但运行时相机/深度格式未读取。优先固定画面做 Near/Far/距离单因素 A/B，不把改 ZWrite 当作已验证修复。
- 公共 HLSL 的 sampler 错配可使多个依赖 Shader/Pass 同时报错；应修共同 include，再确认所有消费者重新编译。

## 3. 会话报告的验证证据

| 检查 | 会话报告 | 边界 |
| --- | --- | --- |
| BaseLit | 431 材质/1,293 状态一致；SVC 更新；Unity Shader 编译桥 0 诊断。 | 没有 Player/Android 构建和设备表现。 |
| NBShader | 1,521 材质扫描；4 个遮罩和 1 个软粒子状态修复；SVC/JSON 148 条一致。 | 没有 Player/Android 构建和画面 A/B。 |
| 100501 技能 | ADB 检查了设备/日志/材质与变体信息，未捕捉异常瞬间。 | 变体缺失和强发光只是候选。 |
| 角色描边 | 资产/Shader 配置静态检查与 ADB 观察被报告。 | 实际相机参数、深度附件和同输入对照缺失。 |
| 溶解 HLSL | 公共 sampler 声明与采样点静态定位。 | 未修改、未重新编译。 |
| AnimatedClouds | Unity Editor 日志和 AOT 编译产物检查报告完成。 | 生成材质/Prefab、交界效果与设备性能未验。 |

## 4. 未验证项与候选

- BaseLit/NBShader：用目标 Player 构建报告核对最终变体，再按 Android API 验证阴影、Alpha Clip、反射、软粒子、Mask 和发光。
- 100501：同包同设备同技能时刻记录材质 Keyword/参数、变体上传及 HDR/曝光；先确认安装包构建输入再定因。
- 描边：读取 graphicsDeviceType、Camera FOV/位置/Near/Far、RT/深度附件格式；固定姿势先关 Outline，再单独收紧 Near/Far 或移近相机并调大 FOV，确认近裁剪没有切掉角色/特效。
- sampler 错误：修正公共 include 后重编译 Skin、Face、EyeShadow、EyeBlend 相关 Pass。
- 云 Shader：在目标 Unity Editor 生成并检查材质/Prefab，验证不透明交界、透明排序、HDR/Alpha 和 Android GPU 成本。
- 这些内容依赖 ProjectACG 当前实现或设备状态，留在 Profile；当天没有足够跨项目证据升级正式 CORE。

## 来源会话

- [01a1e8fa-53c6-7570-8796-c6ec61c5b961](../../../../../VA_Worlk_memory/sessions/01a1e8fa-53c6-7570-8796-c6ec61c5b961.md)
- [01a1eed8-aade-73a1-aa64-16838aeb451d](../../../../../VA_Worlk_memory/sessions/01a1eed8-aade-73a1-aa64-16838aeb451d.md)
- [01a1ed9b-492e-7e70-8dab-539f69227f1a](../../../../../VA_Worlk_memory/sessions/01a1ed9b-492e-7e70-8dab-539f69227f1a.md)
- [01a1eeea-723a-7320-b50c-09ffb070cd54](../../../../../VA_Worlk_memory/sessions/01a1eeea-723a-7320-b50c-09ffb070cd54.md)
- [01a1ecb4-858d-7d71-8370-3b6a87f00113](../../../../../VA_Worlk_memory/sessions/01a1ecb4-858d-7d71-8370-3b6a87f00113.md)
- [01a1ef0c-4429-7643-9fab-03e9d59560da](../../../../../VA_Worlk_memory/sessions/01a1ef0c-4429-7643-9fab-03e9d59560da.md)
- [01a1ef02-b2c1-7e92-9355-48dff1d327d2](../../../../../VA_Worlk_memory/sessions/01a1ef02-b2c1-7e92-9355-48dff1d327d2.md)
- [01a1ef23-3180-7e52-9ba2-b78af2f33c35](../../../../../VA_Worlk_memory/sessions/01a1ef23-3180-7e52-9ba2-b78af2f33c35.md)
- [01a1ece0-7413-7812-a25e-ae0949ac43ab](../../../../../VA_Worlk_memory/sessions/01a1ece0-7413-7812-a25e-ae0949ac43ab.md)
- [01a1ede0-d35d-7793-bfa7-df195aaf8145](../../../../../VA_Worlk_memory/sessions/01a1ede0-d35d-7793-bfa7-df195aaf8145.md)

<!-- END automation:ta date:2026-11-18 layer:PROFILE -->
