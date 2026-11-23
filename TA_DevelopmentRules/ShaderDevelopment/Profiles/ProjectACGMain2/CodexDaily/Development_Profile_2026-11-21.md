<!-- BEGIN automation:ta date:2026-11-21 layer:PROFILE -->
# ProjectACGMain2 体积云 UV 与性能记录｜2026-11-21

> 类型：PROFILE；项目标识：ProjectACGMain2；会话工作目录为 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-21.md)；模块规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 CMP-01、CTL-01、CTL-02、VAL-01～03。数据均为会话报告，日报未独立读取工程源码或日志。

## 1. `World / Volume` UV 与场景绑定

来源：[01a1f98a-9ef9-7a31-8b2a-7bb502e4124d](../../../../../VA_Worlk_memory/sessions/01a1f98a-9ef9-7a31-8b2a-7bb502e4124d.md)，北京时间 00:05–13:19。

- **需求/现象**：模型绕 Y 轴旋转时，使用模型 UV 的云采样没有随模型旋转。
- **实现报告**：`SeaCloudVolume.shader` 增加 `World / Volume` UV 空间选项，默认 `World` 保持旧效果；`Volume` 下高度图与噪声按体积局部坐标采样。`SeaCloudsVolume.cs` 以体积 Transform 处理旋转、偏移和层片排序，切片轴随体积轴排列。
- **场景配置报告**：`Cloud1111` 中活动 `ff` 改用新 `SeaCloudsVolume`，停用的 `ff_1` 保留旧 `CloudsVolume`。旧组件未改名或覆盖，新旧类型保持分开。
- **静态验证报告**：场景脚本、材质、Shader Keyword 和体积矩阵引用一致；AOT 程序集晚于脚本修改；Shader Navigator 对目标 Shader 返回 0 条诊断，日志报告 World 变体 `ok=1`；资源 GUID 与 `git diff --check` 检查通过。
- **未验证项**：日志未证明 Volume Keyword 变体已编译；没有 Unity 场景旋转画面、Android/YooAsset 全包或目标设备验收。独立 AOT `dotnet build` 被 Unity TestRunner 项目循环引用阻断，不能当作构建通过。

## 2. 自阴影开关与 Ray Marching 成本估算

- **自阴影开关报告**：`SeaCloudVolume.shader` 的 Lighting 区域新增默认关闭的 Self Shadow 材质选项，使用本地编译变体；关闭时跳过两次额外云密度采样。`CloudSeaVolume.shader` 另一套 Shader 未修改。静态逻辑检查通过；Shader 编译、变体保留和 Player 构建未验证。
- **活动场景路径报告**：当时 `Cloud1111.unity` 挂载旧 `CloudsVolume`，活动样本 30 层并使用透明 `Clouds_Cloudy.mat`；旧路径关闭 GPU Instancing、逐层调用 `Graphics.DrawMesh`。新 `SeaCloudsVolume` 未挂载，旧脚本不写新 Shader 所需 `_CloudWorldToVolume` / `_CloudVolumeUp`。因此该场景不能直接作为新组件性能基线。
- **静态采样估算报告**：新组件默认 50 层、高度 500，Shader 每层步数由射线长度和 `_RaySteps` 上限决定。按会话假设：

| 视线与体积轴关系 | 每层估算 | 50 层估算 |
| --- | ---: | ---: |
| 接近轴向 | 约 2 步 | 约 100 次迭代/云像素 |
| 约 60° | 约 4 步 | 约 200 次迭代/云像素 |
| 约 80° | 可接近步数上限 | Cloudy 上限 5 时约 250；默认上限 12 时约 600 |

- 每步至少做一次主密度查询；有贡献时最多再做两次太阳方向密度查询。密度查询会读取高度图，并在高度有效区继续读取两张噪声图；单层片段还会读场景深度。会话给出的轴向极端上界约 900 次云纹理采样和 50 次深度采样/云像素；高度早退、侧边退出、透明度和阴影分支会降低实际值。这些是代码级上界估算，不是设备帧耗。
- **优化取舍报告**：单独将层数 50 降到 24，在 `/96` 步距设定下，轴向迭代估计约 100 降至 96，主要减少切片覆盖/混合/深度读取；把步距改粗到约 `/64` 后估计约 72 步，约少 28%，但需验证条带与云形。关闭自阴影可省两次附加密度查询，单次阴影可作画质/成本折中；包围盒整程 Ray Marching 是结构性方案，但不保证同样步数下纹理查询减少。

## 3. 验证边界与候选

- **未验证项**：没有 Profiler GPU ms、真实镜头 A/B、目标设备采样、Volume Keyword 确认编译或完整资源包体。不得把理论上界转述成实测性能。
- **CORE 候选**：无。控制器、场景、材质和 Shader 均是 Main2 特定资产；将新组件绑定到实际旋转对象、并核对完整坐标契约的通用步骤已收入 Shader REFERENCE。

<!-- END automation:ta date:2026-11-21 layer:PROFILE -->
