<!-- BEGIN automation:ta date:2026-11-23 layer:PROFILE -->
# ProjectACGMain Animation Window 与 TMP 阴影记录｜2026-11-23

> 类型：PROFILE；项目标识：ProjectACGMain；会话工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`。通用审计/验证方法见 [Tool REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-23.md)；工具规则见 [ToolDevelopment](../../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-UI-01`、`TOOL-VAL-01`、`TOOL-VAL-02`。以下只记录窗口内会话报告。

## 1. Animation Window 骨骼快速检索

来源：[01a2075a-7ca7-7b31-951e-668b64818320](../../../../../VA_Worlk_memory/sessions/01a2075a-7ca7-7b31-951e-668b64818320.md)，北京时间 15:41–16:01。

- **问题**：Unity 原生 Animation 窗口的骨骼轨道较难查找。
- **实现报告**：在左下角 Dopesheet/Curves 附近加入搜索框，复用 Animation 轨道树的内部搜索机制；后续独立验证发现内部默认搜索只匹配 Position/Rotation 等属性名，骨骼名称需要按轨道绑定对象过滤。
- **交互结果**：搜索不区分大小写；会同步筛选轨道和对应关键帧；清空或按 Esc 恢复全部；切换动画时清除旧查询。
- **验证报告**：Unity 2022.3 程序集编译通过；独立 Unity 验证的 16 项检查覆盖骨骼匹配、XYZ 子轨、关键帧同步、无结果、Esc 和切换动画，且动画曲线数据未改。
- **未验证项**：主工程已生成工具程序集，但用户按 Esc 停止了桌面检查；当前 Animation 窗口实际布局和显示仍未复验。会话未给出完整实现文件列表，不能据此补写具体 API/反射细节。

## 2. UI 字体大偏移阴影方案（未实施）

来源：[01a207b4-2c16-73b2-8ead-e42ef91bd41a](../../../../../VA_Worlk_memory/sessions/01a207b4-2c16-73b2-8ead-e42ef91bd41a.md)，北京时间 17:19–17:36。

- **方案**：用两个 TMP 对象绘制相同文本，影子层放在主文本后面，并通过 RectTransform 的 `anchoredPosition` 实现大位移；适合少量标题/重点文本。
- 两层保持同一 Canvas/遮罩层级、矩形尺寸、锚点、Pivot、字体、对齐、换行和自动字号；影子层关闭 `raycastTarget`，只用独立文字颜色/透明度。
- 本地化文本、动态文本、富文本和显隐要同步；若使用 RubyTMP，两层共用原始本地化文本与 Ruby 设置。CanvasScaler 下偏移单位是 Canvas 本地单位；固定屏幕像素需按 Canvas 实际缩放换算。
- 项目 Gamma TMP Shader 的 Underlay 偏移作用于 SDF 图集 UV，属性范围为 `[-1, 1]`，不是屏幕距离；大偏移由 RectTransform 几何位移负责。不要仅凭 `Shadow` 组件名称推断其对 TMP 网格生效。
- **方案未实施**：本会话只给出设计方案，没有改 Prefab/脚本或运行 Unity。语言切换、Fallback 字体、Ruby、Mask/RectMask2D、CanvasGroup、不同分辨率和排序均待验；双 TMP 会增加网格及可能的批次。
- 会话提到的项目参考包括 `CharacterSkillButton.cs` 的双文字本地化同步和 Gamma TMP 材质说明；这些只作为后续核对入口，本日报未重新读取源码。

## CORE 候选与验证边界

- CORE 候选：无。Animation Window 搜索接入方式、Unity 版本、Gamma TMP Shader 和本地化组件均依赖当前项目。
- Animation 搜索需复验目标窗口视觉与切换动画状态；TMP 方案需先在代表性 Prefab 实施并覆盖上述 UI 边界。

<!-- END automation:ta date:2026-11-23 layer:PROFILE -->
