<!-- BEGIN automation:ta date:2026-12-01 layer:PROFILE -->
# ProjectACGMain2 反射盒投影记录｜2026-12-01

> 类型：PROFILE；项目目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。以下仅记录指定 sessions 的消息；会话称进行了当前源码核对，但本次日报没有读取源码或在 Unity 中重验。可迁移方法见 [渲染与资源恢复方法参考](../../../references/CodexDaily/Development_Reference_2026-12-01.md)；规则引用 [Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ARC-02`、`ARC-03`、`VAL-01`、`VAL-02`。

## BaseLitGlass 与 BaseLit 的环境反射路径

来源：[01a22e40-e4a1-7aa0-bf31-8f1030bb1bb9](../../../../../VA_Worlk_memory/sessions/01a22e40-e4a1-7aa0-bf31-8f1030bb1bb9.md)，消息 2–5，04:59–05:04。

**项目事实/现象**：问题是 `Assets/Shader/Scene/New/PackedMaskPBR/BaseLitGlass.shader` 的反射是否与 `BaseLit` 一样支持 Box Projection。会话将玻璃反射分为 URP 反射探针与材质手动 `_CubeMap` 两条路径：前者进入 `UniversalFragmentPBR(inputData, surface)` 并编译 `_REFLECTION_PROBE_BOX_PROJECTION`；手动 Cubemap 在 `SampleGlassReflection()` 中执行 `reflect()` 后以 `SAMPLE_TEXTURECUBE_LOD()` 采样，再加到 `surface.emission`。会话称当前 `BaseLit` 启用 `SCENE_PACKED_MASK_PBR_RUNTIME_MATERIAL_SWITCHES` 的分支调用三参数 `GlossyEnvironmentReflection()`，未传世界位置，因此绕过探针混合与盒投影修正。

**根因**：相似的材质 UI/Keyword 与反射名称覆盖了不同的反射来源和采样路径。只检查 Keyword 声明不能证明当前激活分支使用了盒投影所需的位置输入。

**项目约束或修正**：结论为“并非所有反射一致”：`BaseLitGlass` 的 URP PBR 探针分支有盒投影调用路径；手动 Cubemap 不支持该位置修正；本次检查的 `BaseLit` 当前运行分支也未实际走盒投影。场景生效还需要管线/Renderer 开启反射探针功能、Probe 勾选 Box Projection 且目标物体受 Probe 影响。

**验证证据**：会话报告仅做源码调用链检查，未修改文件；结论来自消息所列函数和分支。日报未独立读取工程源码。

**未验证项/回退**：没有 Unity 场景、Probe 盒、材质 Keyword 或画面实测，不能据此断言当前场景反射效果。后续若改 `BaseLit` 分支，需验证世界位置传递、探针混合、手动 Cubemap 回退和现存材质状态；异常时恢复原调用路径。
<!-- END automation:ta date:2026-12-01 layer:PROFILE -->
*** Add File: G:/Connect/ConnectDocs/Doc/Resume/作品/工程/Codex/规则/TA_DevelopmentRules/TA_CodexSkill/TA_DevelopmentRules/ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-01.md.meta
fileFormatVersion: 2
guid: 723c9119b320455095e4b23c2e16e0da
TextScriptImporter:
  externalObjects: {}
  userData:
  assetBundleName:
  assetBundleVariant:
