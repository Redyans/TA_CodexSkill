<!-- BEGIN automation:ta date:2026-12-04 layer:PROFILE -->
# 2026-12-04 ProjectACGMain Timeline Prefab 光照经验

> 类型：PROFILE；来源 [01a23b0b-bd36-7c41-befe-4b1cc48e16fa](../../../../../VA_Worlk_memory/sessions/01a23b0b-bd36-7c41-befe-4b1cc48e16fa.md) 消息 98–104、112–120，排除 101 交接摘要。目标日为北京时间 2026-12-04。会话报告环境为 Unity 2022.3.62f3 / Timeline 1.7.7；项目为 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`。

本次未检查工程/日志或运行宿主，下列实现和测试均注明为会话报告。导出、Reflection/Light Probe 格式与工具界面详见 [当天工具 Profile](../../../../ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-04.md)；通用生命周期方法见 [当天 Timeline 参考](../../../references/CodexDaily/Development_Reference_2026-12-04.md)。

## 1. 首次实例化正确，重新启用仍需重检

### 项目事实/现象

用户要求把光照导出入口放到 TA 工具的 Scene 下，并确认 Timeline 加载或普通实例化是否保留贴图效果。最终菜单为 `TA_Tools → Scene → 预制体光照导出工具`，组件名保持 `PrefabBaker`。

### 根因

会话报告首次实例化已有自动恢复，但运行时重新启用缺少映射检查；隐藏期间场景全局贴图表被重建，重新显示后旧索引可能失效。菜单变化和运行时生命周期修复分别记录，不把菜单移动当作行为验证。

### 项目约束或修正

报告补上运行时重新启用的光照映射检查并更新 `Client/Assets/Plugins/PrefabBaker/README.md`。标准 `Instantiate`、Control Track 创建、Activation Track 隐藏/重现和重播，均由组件恢复，无需额外事件；前提是保留组件和贴图依赖、场景 LightmapsMode、材质和构建变体兼容。

如果其他系统在对象持续激活时覆盖全局贴图表，需在覆盖后调用 `BakeApply()`；并非所有任意外部改写都会被自动察觉。保存的 Custom Reflection Probe 引用随 Prefab 使用，但移动/旋转不会重新计算原烘焙阴影、间接光或反射。

### 验证证据

会话报告独立 Unity Play Mode 132 项检查通过：普通实例化、非激活父节点下实例化、Control Track 连续五次重播、Activation Track 显隐；检查贴图索引/UV 恢复和 Cubemap 引用保留。只把它作为数据恢复/生命周期证据，不当作目标项目画面验收。

### 未验证项/回退

真实项目 Timeline 镜头、具体材质和 Player 打包画面未验。正常创建/显隐路径的结论不覆盖任意自定义轨道、未保留依赖的动态加载或无通知外部全局表替换。若回退组件修正，需恢复原全局表/映射并重新验证重播，不能保证旧实现仍安全。

## 2. Light Probe 全局状态随 Timeline 释放

### 项目事实/现象

后续 Light Probe 功能报告支持完整快照及匹配现有布局两模式；隐藏、重播、销毁需要释放占用，不能让某段 Timeline 的探针永久污染后续场景。

### 根因

探针数据属于全局表，Prefab 多实例及多个 Timeline 可能争用同一快照或同一位置系数。只给 Prefab 保存引用不足以决定何时应用、冲突或恢复。

### 项目约束或修正

相同快照多实例共用，不同快照并发拒绝；匹配模式拒绝缺失、歧义和与其他实例冲突。最后使用者退出后恢复原状态。两模式均要求保持烘焙时世界位置、旋转、缩放，Timeline 移动场景不是受支持的重新布光方式；详细资源写入和版本兼容修正在工具 Profile 中维护。

### 验证证据

后续套件报告 153 Editor＋55 Play Mode 断言，包含 Timeline 显隐重播及释放恢复。该套件与前述 132 项可能交叠，不加总；未提供逐案例原日志，日报未直接复验。

### 未验证项/回退

实际探针接收画面、场景切换/构建和全局其他写入者的完整组合未闭环。停用/销毁恢复是实现报告；异常退出或所有外部系统组合的行为没有充分证据。

## 3. 候选与规则引用

沿用 [Timeline 模块](../../../README_Tech_TimelineDevelopmentRules.md) `TML-ARC-02`、`TML-LIF-02`、`TML-VAL-01`。项目候选为“全局光照表代际变化后的启用重检与多实例所有权”，证据为上述隔离运行报告；适用范围限标准创建/显隐及当前组件，未晋升 CORE。
<!-- END automation:ta date:2026-12-04 layer:PROFILE -->
