<!-- BEGIN automation:ta date:2026-11-20 layer:PROFILE -->
# Unity2018_4URP 云效果调试与回退｜2026-11-20

> 类型：PROFILE；项目目录名来自 `F:/UnityProject/2018.4URP`，不代表实际 Unity 版本；窗口内会话报告 Unity 2022.3.62f3、URP 14.0.12。通用云层取舍见 [云层参考](../../../references/CodexDaily/Development_Reference_2026-11-20.md)；本 Profile 与 ProjectACG Main 的云资产分开维护。

## 1. PureNature 分层云的排序、实例化和调试

来源：[01a1f492-8931-7003-ad8d-60393a762785](../../../../../VA_Worlk_memory/sessions/01a1f492-8931-7003-ad8d-60393a762785.md)，北京时间 00:10–14:03。

- **项目事实/现象**：`Assets/Scenes/CLOUD.unity` 使用 `CloudsVolume.cs` 沿 Y 排列水平 Quad，Shader 使用两张 2D 噪声，不是连续 3D 密度场。会话检查发现原脚本同时逐层调用 `Graphics.DrawMesh` 和整批调用 `Graphics.DrawMeshInstanced`，形成重复绘制；俯视与仰视对透明层的前后次序要求不同。
- **修正报告**：删除重复路径；按相机方向排序，SceneView 使用当前 Scene 相机、运行时使用 `Camera.main`；补空数组/相机检查；修正 `Clouds_Cloudy` 的 `_Noise02` 贴图引用。显式排序与 GPU Instancing 作为互斥路径测试。排序切片各自绘制，实例化路径不保证批次内部透明排序。
- **问题与回退报告**：后续改动加入相机方向模式、流速/风速、Vertex 起伏、透射光/雾和实例化选项后发生问题；会话报告回退这些特性，恢复逐层排序绘制，保留基础散射/阴影/移动/风速，中文属性标签保留可解析语法。回退前快照报告位于 `Backups/LayeredClouds_BeforeRollback_20261120_133458`。C# 编译与六个 Shader Pass 的隔离编译报告通过；场景画面未测。
- **性能边界**：100 层逐层绘制会带来约 100 个提交项；若每层覆盖完整 1080p，助手给出的约 2.07 亿片元是上界式估算，Render Scale 增大还会提升工作量，不是实测 GPU 时间或手机帧率。Instancing 只可能降低提交，无法消除 Overdraw，且可能破坏透明排序。
- **未验证项**：Unity GameView、目标手机和 GPU 时间均无实测；回退后的每个默认值没有逐项 A/B。

## 2. 资产归档与另一套 CloudSea 迁移

- **归档报告**：原 `CLOUD` 场景、Prefab、脚本、Shader/HLSL、两份材质和两张噪声图归到 `Assets/Clouds/LayeredClouds/`。文件与 `.meta` 一起移动，静态核对 GUID、场景/材质/贴图引用及 Shader 相对 Include；未在 Unity 打开场景验收。
- **迁移暂停**：从 ProjectACG Main 复制 CloudSea 到本工程的工作在用户提出闪烁后暂停。会话截图记录固定 `Bottom To Top`、GPU Instancing 关闭、起伏振幅为 0；这些值本身不能解释持续闪烁。日志有大量 `CloudsVolume.Update()` 空引用，但堆栈行号与当前源码不匹配，根因未定位。
- **后续移除报告**：用户要求删除截图所指的 CloudSea 迁入资源后，助手报告移除 9 项资源及对应 `.meta` 到回收站，并静态搜索无残留引用。原有分层云资源仍保留。此状态是会话报告，未独立检查当前磁盘。
- **未解决依赖**：Unity 刷新后，URP 因缺少 Unity UI 依赖而编译失败，之后进度报告继续补齐锁定版本依赖；截至 14:03 尚无最终修复/成功确认。

## 3. 来源与适用边界

该工程曾把多个云系统放在同一工作区：PureNature 分层云与 CloudSea 体积云不能混为同一实现。路径、Queue、排序模式、移动端预算和回退快照只适用于该次工程状态。逐层排序与实例化的取舍见通用 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-20.md)，并引用 Shader 模块 CTL-02、VAL-01～03，不新增 CORE。
<!-- END automation:ta date:2026-11-20 layer:PROFILE -->
