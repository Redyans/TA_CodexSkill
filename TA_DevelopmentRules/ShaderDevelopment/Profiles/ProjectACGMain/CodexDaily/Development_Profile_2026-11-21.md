<!-- BEGIN automation:ta date:2026-11-21 layer:PROFILE -->
# ProjectACGMain Shader 与云效果记录｜2026-11-21

> 类型：PROFILE；项目标识：ProjectACGMain；会话工作目录为 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-21.md)；模块规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 CMP-01、CTL-01、CTL-02、VAL-01～03。以下是窗口内会话报告，本次未独立访问项目文件或日志。

## 1. AnimatedClouds 重新迁移

来源：[01a1ede0-d35d-7793-bfa7-df195aaf8145](../../../../../VA_Worlk_memory/sessions/01a1ede0-d35d-7793-bfa7-df195aaf8145.md)，北京时间 00:53–01:53。

- **项目事实/现象**：用户报告资产曾被意外回退，要求重新迁移 UE `AnimatedClouds` 到 ProjectACGMain。
- **实现报告**：从 UE 5.7.4 资产导出 32 张 PNG、16 个 FBX 和 32 个材质实例；目标新增 URP Lit/Unlit Shader、Editor 生成器、README，生成 32 个材质与 16 个示例 Prefab。迁移目录为 `Client/Assets/AssetRaw/Effects/AnimatedClouds/`。
- **验证报告**：UE 导出清单记为 0 错误；Unity 2022.3.62f3 隔离 harness 编译并生成资源，C# / Shader 错误为 0，材质贴图绑定、Prefab 网格引用、导入设置和 GUID 检查通过。
- **行为边界**：Shader 是根据导出参数重建的 URP Lit/Unlit 实现，不是一比一 UE 节点图迁移；目标 GameView 和设备画面未验。临时 `Client/Temp/AnimatedCloudsHarness` 因清理命令被拦截而保留；临时探测/自动生成脚本报告已清理。
- **未验证项/回退**：目标场景与设备显示、资源包体和 harness 清理未闭环。迁移时保留源导出、旧材质和 `.meta`，需要回退时按 GUID/引用恢复，不以隔离 harness 编译替代正式工程验收。

## 2. CloudsPlane 云层 Shader、预设与雾效

来源：[01a1f88b-63bc-7302-8a4a-ddcc6e9d9603](../../../../../VA_Worlk_memory/sessions/01a1f88b-63bc-7302-8a4a-ddcc6e9d9603.md)，北京时间 00:03–20:59。

### 2.1 Shader 修改与最终状态边界

- **实现报告**：`Client/Assets/Shader/Scene/New/CloudSea/CloudsPlane.shader` 的颜色、采样结果、密度/侵蚀、散射颜色/相位、最终颜色和 Alpha 改为 `half`；顶点色输入/插值为 `half`，世界坐标、深度、光照方向和 UV 坐标保留 `float`。当时 `git diff --check` 通过，Unity 日志未见该 Shader 编译错误；目标平台精度和性能未测。
- **移除功能报告**：删除“噪声顶点增厚”，同时去掉 Shader 参数、噪声顶点位移、`CloudsVolume.cs` 扩界网格/材质写入及测试材质旧值。全工程搜索未报告残留引用，GameView 未复验。
- **散射/阴影变更顺序**：曾加入主光直射散射、环境 SH 散射和主光接收阴影；之后按用户要求移除阴影坐标及 `GetMainLight(shadowCoord)` 阴影采样、相关参数和主光/软阴影变体，再移除“启用主光直射散射”及其参数/计算。会话最后报告保留迎光亮边和环境散射；普通主光读取仍用于迎光边效果。最终删除后的 Shader 编译与画面未重新确认。
- **环境散射解释**：会话说明其从 Unity SH 取环境光作为柔和补光，不是 Directional Light 阴影，也不是真实体积多次散射。

### 2.2 预设与暗部层次

- **第一批预设报告**：在 `Client/Assets/TA_Test/LYJ/SeaCloud/Clouds/Presets/` 生成 8 种 `Custom/Clouds` 材质和 4 张 512×512 无缝线性噪声贴图，覆盖稀云、积云、薄云、阴天、风暴、日落、黎明和山岚；以确定性程序算法生成贴图。另建三层穿山雾海预览场景、单层/三层截图和顶点色遮罩 A/B。
- **隔离视觉验证报告**：Unity 2022.3.62f3 / URP 14 / RTX 3060 隔离项目中，Shader Pass 可用、8 套材质各有截图、预览网格中心顶点色 R 为 1、GUID 无缺失或重复。蓝白云海穿山构图属于代理山体近似还原；灯光按近地平线视角调试，不是俯视验收，也不包含参考图载具/发光流线。
- **暗部功能报告**：增加独立 DarknessNoise 与云内部遮罩，暗部颜色可调；后续增加 `_DarknessScatteringStrength` 控制暗部对基础色及散射的衰减，默认值为 0。会话静态检查确认 6 套新材质有暗部贴图/参数引用。
- **第二批材质**：基于较新 Shader 状态报告新增 6 个预设，均配置给 `mesh_common_plane05_1`、采用模型 UV 与顶点色 R 边缘遮罩：

| 预设 | 场景用途 | `volumeSamples / volumeSize` |
| --- | --- | ---: |
| `09_Overlook_SparseLarge` | 俯视稀疏大云团 | 28 / 420 |
| `10_Overlook_DenseShadow` | 俯视浓密云海、暗部明显 | 48 / 700 |
| `11_Horizon_LayeredMist` | 平视分层薄雾 | 36 / 320 |
| `12_Horizon_StormShelf` | 平视风暴云墙 | 56 / 760 |
| `13_CloudSea_PuffyMedium` | 中尺度蓬松云海 | 44 / 560 |
| `14_CloudSea_SunlitSmall` | 小尺度晴日云 | 32 / 420 |

- **第二批未验证**：由于目标工程已经在 Unity Editor 中打开，同工程 Batch 渲染被拒绝；没有生成新截图。资产配对检查有会话报告，整体 harness 仍被工作区其他已有文档链接、`.meta` 与本地化检查问题阻断。不能把第一批截图当成第二批效果验收。

### 2.3 线性雾、自定义 Height Fog 与条纹

- **标准 Linear Fog**：会话报告改用 URP `ComputeFogFactor` + `MixFog`，增加 `_FogStrength`（0 不应用、1 完整应用），覆盖基础云色、散射和迎光边；`_ViewDistance` 继续独立控制透明度淡出，`_UseFog` 关闭时跳过标准雾。隔离 Unity 2022.3.62f3 / URP 14 编译及 0/1 强度渲染对比有报告；没有验证所有质量档或目标设备。
- **自定义 Height Fog**：当前 Shader 不读取 `MergedHeightFog` 参数。该 RenderFeature 会话所见注入点在透明绘制前，云在透明阶段后绘制，因此默认不受它影响。仅把全屏 pass 移到透明后仍无法由场景深度恢复不写深度的云层高度/透明度；按 `positionWS` 在云 Shader 接入参数是建议，尚未实施。
- **横向条纹候选**：低层数/大 `VolumeSize` 导致切片间距偏大、暗部对比放大，以及暗部噪声跨高度重复采样，被提出为可能原因；未在目标镜头做开关 A/B，不能定为确认根因。建议固定其他参数分别翻倍层数、关闭暗部强度/散射衰减、减小体积尺寸，观察条纹变化。每层增加侧面可能增加透明覆盖与排序问题；若只缺外轮廓厚度，可评估独立外围网格，但不能解决内部横纹。

### 2.4 变体、过绘与实例化

- **成本报告**：测试场景层数出现 20/30/44 等配置；透明材质由 `CloudsVolume` 逐层 `Graphics.DrawMesh`，CPU 提交和 GPU overdraw 是两种不同成本。优化报告建议在安全条件下提前返回空片元、按需跳过侵蚀/暗部 UV、将 SH 移至顶点，并在功能关闭时跳过散射方向计算。Shader Compiler 曾报告某次优化的顶点/片元阶段 `ok=1`，但没有场景 A/B 或设备 GPU Profiler 数据。
- **变体估算报告**：在移除主光/软阴影变体前理论上限约 512；删除相关路径后报告约 64。24 个材质当时使用 3 种本地 Keyword 组合；这些是静态估算，不是最终构建变体数。之后改动没有重新给出完整构建统计。
- **GPU Instancing 报告**：组件新增默认关闭的“透明材质强制 GPU 实例化”选项；需同时启用组件实例化、强制选项、材质 Inspector 的 GPU Instancing，且设备支持。50 层报告为一次 `DrawMeshInstanced`，超过 1023 层分批。透明层按实例批次提交后不会逐层排序，可能改变混色。`git diff --check` 通过；C# 编译因缺少 `Client/Temp/obj/AOT/project.assets.json` 且没有新 Unity 日志而未验证。
- **未验证项**：没有目标设备 GPU ms/温升；新实例化选项没有 C# 编译证据；移除直射散射后的 Shader 没有新编译记录；正式场景俯视与平视效果未验。

## 3. Gamma TMP Android Pass 修正

来源：[01a1fd08-20e3-7ef1-9393-86e979b99fd4](../../../../../VA_Worlk_memory/sessions/01a1fd08-20e3-7ef1-9393-86e979b99fd4.md)，北京时间 15:35–16:53。

- **项目事实/现象**：会话分析到 Editor 将 Gamma TMP Shader LOD 设为 200、Android Player 为 100。LOD 100 只有 `GammaUI`，缺少普通 `UniversalForward`；`GammaUICompositeFeature` 只在名为 `UICamera` 的 Overlay Camera 上处理 Layer 5。问题 Prefab 内 `TmpIndex`/`RubyTMP` 是 `MeshRenderer`，分别在 Layer 9/0，无法进入该 Gamma UI 路径，也没有 Android LOD 可用的普通绘制 Pass。
- **修正报告**：在 `GammaTMPMobile.shader` 与 `GammaTMPMobileDistanceField.shader` 的 LOD 100 子 Shader 保留 `GammaUI` 并增加带 Guard 的 `UniversalForward`，避免 Gamma UI 相机重复绘制；同步更新 `README_GammaUI.md`。
- **验证报告**：两份 Shader 的 LOD 100/200 Pass 结构、`git diff --check` 和 Unity Editor 重新导入无目标 Shader 编译错误有报告。
- **未验证项**：未重建/发布 Android Shader 资源包，设备需要加载新资源后复测文字显隐、颜色、描边、裁切、排序与重影。会话指出 `WeaponDetailPanelV3.SetPropByAttributeTypeId` 空引用是独立问题，不在本项修复范围。

## 4. CORE 候选与待验证

- **CORE 候选**：本日没有足够跨项目复现证据支持新增 Shader CORE。透明排序、变体报告和行为保真已有 ShaderDevelopment 规则覆盖，本 Profile 只保留 ProjectACGMain 路径与当前验证状态。
- **主要待验证项**：最新云材质画面、正式场景/设备 GPU 性能、Height Fog 接入、Shader 最新改动编译、TMP Android 新资源包和设备复测。

<!-- END automation:ta date:2026-11-21 layer:PROFILE -->
