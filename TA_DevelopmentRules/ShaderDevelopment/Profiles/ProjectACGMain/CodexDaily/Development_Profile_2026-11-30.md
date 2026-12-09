<!-- BEGIN automation:ta date:2026-11-30 layer:PROFILE -->
# ProjectACGMain 手机 Shader 异常待验证记录｜2026-11-30

> 类型：PROFILE；来源工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`，资源路径相对其 Client。仅记录北京时间11月30日消息，本次未连接ADB、读取项目或构建产物。方法见 [Shader方法参考](../../../references/CodexDaily/Development_Reference_2026-11-30.md)；既有验证要求引用 [Shader模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `VAL-01`～`VAL-03`。

## 1. 2012002 怪物在手机上整片粉色

来源：[01a22cd1-fba5-72a3-9d1b-7242433dd988](../../../../../VA_Worlk_memory/sessions/01a22cd1-fba5-72a3-9d1b-7242433dd988.md)，消息2～6，22:18～22:22。

**项目事实/现象**：用户已连接ADB并反馈图中怪物粉色。会话报告设备截图确认对象为2012002；整片亮粉支持Shader失效方向，不像单纯贴图偏色。本地高画质 `mesh_2012002_body_QHigh_Ed` 三个材质槽均引用 `Valkyria/Chara/Monster_V2`，源码存在且 `#pragma target 3.5`。

**根因**：未确认。会话提出两类较可能原因：设备安装包/热更Shader与本地资源版本不一致，或构建剥掉所需变体；现有证据无法区分，也未排除设备API支持问题。

**项目约束或排查步骤**：设备型号报告为Xiaomi 25010PN30G，安装版本 `0.2.665`，更新时间当日20:02；最近15,000条Unity日志未捕获Shader编译/缺失错误。排查从全Assets搜索收窄到怪物资源目录，先核对材质槽和Shader，再对照该版本构建变体报告与手机实际加载资源。仓库存在大量既有Unity资源改动，调查保持只读。

**验证证据**：以上截图、ADB、日志及资源检查均为会话报告，转录没有完整原始输出；日报未独立复验。“本地链路看起来正常”不能证明安装包正确，日志无错误也不能证明未剥离。

**未验证项/回退**：待查 `0.2.665` 对应APK/热更包的Shader与变体内容、真实加载版本和设备API；当天没有修复、重装或改手机资源。Main2的晶体材质/SVC静态证据见 [Main2 Shader与后处理记录](../../ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)，它不能直接作为本Main安装包收录证据。没有资源修改可回退，继续保留现场版本/日志。

## 2. 手机天空黑色：窗口截止时尚未归因

来源：[01a22d1a-307f-7800-bca5-53dde0725a94](../../../../../VA_Worlk_memory/sessions/01a22d1a-307f-7800-bca5-53dde0725a94.md)，只纳入消息2～3，23:37～23:38。该文件后续还有12月1日消息，全部排除。

**项目事实/现象**：用户报告手机天空为黑色，指出 `Assets/Shader/Scene/New/CustomSkybox/CustomSkyPlane.shader` 与截图中的RenderFeature。转录仅保留图片占位，未提供可验证的Feature名称。

**根因**：缺失。窗口内只见助手准备核对Shader/Feature/Android渲染配置并抓ADB日志，没有排查结果、版本/API证据或修正。

**项目约束或后续路径**：按未绘制、变体缺失、图形API兼容三类检查；这是会话启动计划，不是已排除的原因。具体步骤结果留待后续日期资料，不用当天外消息补全。

**验证证据**：直接可见的是用户现象描述和排查启动消息；没有测试成功证据。**未验证项/回退**：实际Feature资产、设备当前API、日志首错、包中Shader与Draw执行均未确定；当天未见实施，不声称已修复或需回退。

## 3. 候选与边界

两项均保留为未解决项目记录，不升级CORE。优先补对应构建与实际加载资源证据；不要由本地材质正常推出包体正确，也不要跨Main/Main2套用结论。既有 `VAL-01`、`VAL-03` 已表达验证层级，无需新规则ID。

<!-- END automation:ta date:2026-11-30 layer:PROFILE -->
