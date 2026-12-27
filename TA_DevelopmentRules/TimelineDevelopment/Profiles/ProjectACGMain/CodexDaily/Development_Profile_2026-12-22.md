<!-- BEGIN automation:ta date:2026-12-22 layer:PROFILE -->
# ProjectACGMain GameArt 热更与 Timeline Profile｜2026-12-22

> 类型：PROFILE；项目事实来自 GameArt 迁移会话，本日报不重新打开主工程或修改其 OpenSpec。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-22.md)、[Timeline 参考](../../../references/CodexDaily/Development_Reference_2026-12-22.md)、[Timeline 入口](../../../README_Tech_TimelineDevelopmentRules.md)。

## 1. 项目目标与已报告进展

目标是把 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG` 中 `AOT/GameArt` 的 TA 表现代码逐模块迁移到 `HotFix/GameArt/GameArt.dll`，支持热更 Bug、参数和 Timeline 功能，同时保持 Prefab、Timeline、Profile、Shader、材质和资源配置引用。会话报告已建立 `GameArt.asmdef`、`GameArtRuntime`、预载/加载程序集准备链，并将两个 `GlobalShaderFloatTimeline` 脚本迁入 HotFix，保留原 `.meta`、GUID、字段、算法和停止时机。

会话还报告 GameProto → GameArt → GameLogic 登记、DLL/程序集身份检查和 Android IL2CPP 隔离试验；T2 七个角色渲染/主光脚本迁入 HotFix，定向 GameArt、AOT 和 `GameLogic.EditMode.Tests` 编译通过；142 个引用文件、284 个文件与 `.meta` 哈希、30 个动画绑定与 T2 快照一致。这些均是会话报告，本日报未重跑。

## 2. 依赖与停止条件

T2 依赖全局枚举整数值、角色/主光接口、PerObjectShadow Feature/Pass、`CharacterShotPreviewIsolation`、Editor API 拆分和 Profile/动画绑定。T3 阴影模块必须按 Feature、Pass、Utils、DirectBinding/ScreenSpace、数据结构和 Editor 适配器闭包处理。T1 固定 Player 验收未完成前，不应把阴影组件继续迁入并宣称可发布。完整工程编译曾被并行 PerObjectShadow 改造中 `PerObjectScreenSpaceShadowsPass.cs:245` 读取已移除 Feature 字段阻断。

## 3. 未验证与回退

没有正式固定 Player、正式资源包、三端发布、真机、画面或性能验收；主工程 Unity 的 StackOverflow/编译链历史问题未形成唯一根因。回退使用同一 Base 的旧 AOT DLL、HotFix DLL、AOT 元数据和资源包，保留工作区其他脏改动，不恢复用户删除文件或覆盖未跟踪现场。

## 4. 来源

- [01a279d2-978d-7062-9828-73766e90ec5f](../../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
<!-- END automation:ta date:2026-12-22 layer:PROFILE -->
