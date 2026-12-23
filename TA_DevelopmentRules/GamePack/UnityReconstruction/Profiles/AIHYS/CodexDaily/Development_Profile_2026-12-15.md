<!-- BEGIN automation:ta date:2026-12-15 layer:PROFILE -->
# AIHYS 雨后住宅巷场景交付记录｜2026-12-15

> 类型：PROFILE；项目目标为 `F:\UnityProject\AIHYS`。会话报告使用 Unity `6000.7.0f1` / URP `17.7` 与 Blender `5.3.1`。本日报没有读取交付资产或重新打开工程，以下验证均注明为会话报告。

导航：[总览](../../../../../Codex_Development_Digest_2026-12-15.md)、[可迁移参考](../../../references/CodexDaily/Development_Reference_2026-12-15.md)、[Unity Reconstruction 入口](../../../README_Tech_UnityCaptureReconstructionRules.md)。

## 1. Blender 源场景

来源：[场景会话](../../../../../../VA_Worlk_memory/sessions/01a272fd-22ac-7f43-99f5-cc26335f6071.md)。

- **项目事实/现象**：会话报告以 Blender 5.3.1 和 Cycles 重建雨后日式住宅巷场景。资产统计为 36 户住宅、258 个网格、约 745,190 个三角面、107 个材质、26 张内嵌图像及 100 个光源；包含 HDR 天空、湿润路面、积水反射/水纹、7 个固定机位、36 秒漫步动画与原创音乐/环境声。
- **根因/取舍**：天空采用原版体积云生成的 HDR 全景，灯光与材质以 Blender 原生节点重建；完整漫步动画已配置，但没有输出整段视频。
- **项目交付**：会话报告提供 Blender 包、`.blend`、7 张 Cycles 图和 `Ameagari.wav`。报告称重开工程后资源无缺失且音频混出正常。
- **验证证据**：实际 Cycles 渲染与工程重开/音频混出均为会话报告；本次未查看图像或文件哈希。
- **未验证项/回退**：没有整段视频输出报告；单独移动 `.blend` 后的所有外部路径闭包，本次没有检查。

## 2. Unity URP 场景部署

- **项目事实/现象**：目标在 `F:\UnityProject\AIHYS\Assets\Ameagari\Ameagari.unity`，交付目录在 `F:\UnityProject\AIHYS\AmeagariDelivery`。场景报告包含 36 户住宅、258 个 Unity 原生网格、745,190 个三角面、HDR 黄昏天空、双次反弹 GI、实时路灯/车灯、湿润沥青、实时平面反射、积水涟漪和墙面风化。体验包含自动漫步、WASD/鼠标、Shift、重置、头部晃动、静音与暂停控制。
- **根因/实现取舍**：源 `.blend` 与 Unity 原生资源分开交付；Unity 场景数据带必要 `.meta`。天空使用 HDR 全景，GI 为预计算光照体，水面倒影实时计算。
- **项目交付**：会话报告部署 Unity 场景、Windows 独立体验版、Unity 7 机位渲染、Blender 7 机位图、`.blend`、`Ameagari.wav` 与约 357 MB 的完整 ZIP。
- **验证证据**：报告在同配置工程副本中使用 Unity `6000.7.0f1` / URP `17.7`、RTX 3060 完成多机位实渲和 Play Mode 测试；自动行走、倒影、音乐以及手动接管/暂停/恢复/静音/重置通过；Windows 构建零错误；部署后核对文件哈希和资源引用。
- **未验证项/回退**：会话明确没有切换用户当前 Editor 场景。移动设备性能、不同 GPU/图形 API、完整漫步视频未验证/未交付。部署前保留的 SampleScene 和工程设置据会话报告未改；回退范围是本次新增 `Assets/Ameagari` 与 `AmeagariDelivery` 内容，不覆盖工程其他文件。

## 3. 候选与已有规则

固定机位的 DCC/Unity 对照、隔离副本构建与运行验收可供后续场景任务复用；具体模型数量、路径、URP 配置及质量结果仅属于 AIHYS Profile。证据、原生资产与隔离验证对应 `UCR-EVD-01`、`UCR-AST-01`、`UCR-ISO-01`、`UCR-VAL-01`，见[Unity Reconstruction 入口](../../../README_Tech_UnityCaptureReconstructionRules.md)。
<!-- END automation:ta date:2026-12-15 -->
