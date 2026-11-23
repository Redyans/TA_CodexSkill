<!-- BEGIN automation:ta date:2026-11-21 layer:PROFILE -->
# ProjectACG NBShader 变体分析｜2026-11-21

> 类型：PROFILE；项目标识：ProjectACG；会话工作目录为 `D:/work2025U3D/Valkyria/ProjectACG/Client`。通用方法见 [Shader REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-21.md)；模块规则见 [ShaderDevelopment](../../../README_Tech_URPShaderDevelopmentRules.md) 的 CTL-02、VAL-03。以下只记录会话中的静态分析结果，本次未读取源码或重新生成报告。

## 1. `NBShader.shader` 收集数量与 PassType

来源：[01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)，北京时间 19:24–23:08。

- **收集快照报告**：当前 `HEAD` 变体 JSON 有 127 条记录：PassType 13 为 107、PassType 8 为 18、PassType 14 为 2。收集 JSON 存在未解决合并冲突，另一侧记录 424 条；两者都不能直接作为最终 Player 编译数。
- **理论组合边界**：会话按 Shader 源码 8 个 Pass 的 Keyword 笛卡尔积算出约 1.705 千万亿种组合；这是源码组合上界的机械估算，不是 Unity 实际编译数量或构建内存数据。
- **PassType 解释**：PassType 14 对应 `SRPDefaultUnlit`；PassType 8 对应 `ShadowCaster`；PassType 13 是多个 SRP Pass 聚合，包含 `GammaUI`、`UniversalForward`、`DepthOnly`、`NBCameraOpaqueDistortPass`、`NBDeferredDistortPass`、`Universal2D`。收集数据只保存 `PassType + Keywords`，没有 `passName`，不能拆出 PassType 13 中各 ShaderLab Pass 的计数。

## 2. Keyword 清单与减量候选

- **清单报告**：有效 `#pragma` 有全局声明 8 个、本地声明 61 个；3 个名称跨 Pass 重复，去重共 66 个名称。逐项作用和 Pass 范围保留在来源会话的窗口内回答中；本 Profile 不复制完整 66 项清单。
- **静态候选**：快照里 `_ALPHAPREMULTIPLY_ON` / `_ALPHAMODULATE_ON` 合并后约 127→95 条签名；Unlit 关键字统一后估算约再减 14 条。两者都需要评估材质状态迁移、Gamma UI/Alpha Test、运行时 Light Mode 切换和各 Pass 行为，不是本次修改结果。
- **保留建议报告**：`_FRESNEL`、`_MASKMAP_ON`、`_COLORMAPBLEND`、`_SOFTPARTICLES_ON`、`_DISSOLVE_MASK`、`_NOISE_MASKMAP`、`_VERTEX_OFFSET` 等已有材质参数/Tier Mask 控制；采样、顶点、深度相关 Keyword 不建议贸然改成运行时分支。
- **关键字使用盘点报告**：扫描到 1,714 个引用材质，1,712 Unlit、2 个 Blinn-Phong；全部材质关闭 `ShadowCaster`。两个 Blinn-Phong 烟雾材质由一个粒子 Prefab 引用，但没有静态场景引用证据，不能推断运行时当前加载。
- `_ADDITIONAL_LIGHTS_VERTEX`、`EVALUATE_SH_MIXED` 和 `_CASTING_PUNCTUAL_LIGHT_SHADOW` 在扫描的 8 个 URP 配置/当前材质范围内被列为可优先移除候选；`_ADDITIONAL_LIGHTS` 与 `EVALUATE_SH_VERTEX` 有现存 Blinn-Phong/URP 配置依赖，应保留或等效改写。删除 SH 模式开关不等于禁用 SH，可能切换到逐像素默认分支。
- 附加灯光声明与 `UNITY_UI_CLIP_RECT`、SH 声明与 `SOFT_UI_FRAME` 共用源码行；不能为删除单一选项而整行注释。

## 3. 验证状态与规则候选

- **会话报告**：本项是只读静态审计，没有改 Shader、解决 JSON 冲突、更新 SVC、运行 Player 构建或做设备帧捕获。
- **未验证项**：实际构建变体数、混合方式参数化后的旧材质外观、两种烟雾材质是否运行时加载，以及剥离后各 Pass 的支持状态均未验证。
- **CORE 候选**：无。本项依赖当前 Shader、收集器数据格式、材质库和 8 个 URP 资产，保留为项目 Profile；通用报告方法引用 `CTL-02` / `VAL-03`。

<!-- END automation:ta date:2026-11-21 layer:PROFILE -->
