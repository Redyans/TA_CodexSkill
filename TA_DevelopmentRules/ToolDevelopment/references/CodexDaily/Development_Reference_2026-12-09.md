<!-- BEGIN automation:ta date:2026-12-09 layer:REFERENCE -->
# Unity 子工程交付与资源变体审计参考｜2026-12-09

> 类型：REFERENCE；适用范围：外包/裁剪 Unity 工程、材质变体覆盖检查；具体包版本、目录、程序集和构建脚本必须在目标项目重新确认。导航：[总览](../../../Codex_Development_Digest_2026-12-09.md)、[Main 工具证据](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-09.md)、[Main Shader 证据](../../../ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-09.md)。

## 1. 适用场景

- 从大型 Unity 工程抽取独立 UI/美术交付工程，同时保留必要资源、GUID、渲染管线和编辑器依赖。
- 诊断 SVC 缺项、Shader 预热或材质在不同设备上不一致的问题。

## 2. 前提与依赖

沿用 [Tool CORE](../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-CMP-01`、`TOOL-ARC-01…03`、`TOOL-OPS-01…03`、`TOOL-VAL-01…03`。写入前确认目标 Prefab、实际 Renderer/材质引用、目标平台、Unity/URP 版本、源与输出目录、生成文件和回退点；按最终消费者需要裁剪，不把主工程的编译项目文件误当成 Unity 资产闭包。

## 3. 实现或排查步骤

### 3.1 裁剪并交付可独立打开的 Unity 工程

1. 先把截图或口头范围转成显式包含/排除表，并向用户确认含糊标记。分别标记整目录交付、仅直接依赖、空目录占位和明确排除；截图理解修正后重算范围，不能沿用初轮复制清单。
2. 从目标 Prefab 的序列化引用递归建立依赖闭包，沿 Renderer 的材质与贴图引用查找；不能因共用顶层目录而复制其全部战斗资产，也不能只复制顶层 Prefab 留下丢失字体、脚本、材质或 RendererFeature。
3. 保留已交付资产的 `.meta` GUID；对迁移到支持目录的依赖维持 GUID，并检查重复 GUID 与缺失 PPtr。没有源资产的引用应明确记录，不用随意换 GUID 掩盖问题。
4. 核对 `ProjectVersion.txt`、Package Manager 依赖、URP Asset/Renderer、Shader 与 Editor 工具程序集。不可用的可选 Git 包应确认无消费者后移除；缺失生成依赖时先区分源代码问题、Unity 导入失败和旧 `.csproj` 残留引用。
5. 在最终精简后的目录上重新导入与编译；打开目标 Prefab 检查材质、字体、渲染路径，并执行一次干净重开。中间版本的编译结果不能替代最终目录状态。

### 3.2 SVC 与实际材质组合分层对照

1. 明确审计对象是 GPU 日志、某个 Prefab 的材质、全工程材质，还是 Shader 剥离 Profile。各自给出输入文件、包版本和统计去重键。
2. 用完整键 `Shader + PassType + 有效 Keywords` 比较。先处理 PassType/LightMode 映射，再区分“明确缺失”与“无法判定”；保留每个缺失组合所使用的材质或日志来源。
3. 将 GPU 日志的历史运行组合、材质序列化关键词、当前 SVC、剥离白名单、构建产物和设备预热分别报告。材质保存的某词若当前 Pass 不消费，不应直接当成有效变体；白名单内包含 Shader 也不表示全部组合齐全。
4. 对每轮增量单独记录：新增数量、剩余缺项、输入集合版本和校验方法。日志统计补齐与全工程材质审计常有不同覆盖范围，不直接相减或把两者合并成一个总数。
5. 对移动端异样再核对实际 Bundle/Player 中的材质 PPtr、依赖纹理、设备使用版本及抓帧结果。模拟清单中的资源路径或标签只证明模拟收集结果，不证明 APK 内置或设备当前包包含同一资源。

## 4. 风险与不适用边界

- “Unity 成功启动过”不代表最终精简工程无缺失引用；资产导入、C# 编译、URP 配置、Prefab 显示和最终重开是不同验证层。
- 项目生成 `.csproj` 可能残留已裁掉的源目录；不要通过修改测试源码掩盖错误的交付依赖边界。
- Unity 版本或 Package Manager 解析成功不证明第三方 Editor 工具和自定义 RendererFeature 都可编译。
- SVC 记录数不是最终 Player/Bundle 变体数量，也不证明运行时预热或画面效果。

## 5. 验证与回退

| 交付 | 验证 | 回退依据 |
| --- | --- | --- |
| 子工程 | 范围清单、引用闭包、GUID、包锁、URP Renderer、脚本编译、Prefab 检视、干净重开 | 复制前资产/`.meta` 清单及工程配置快照 |
| 变体审计 | 固定输入哈希、Pass 映射测试、完整键差异、按来源输出明细 | 原 SVC、剥离 Profile 与 JSON 清单 |
| 移动端资源 | 对应设备版本的实际 Bundle/Player、PPtr、纹理解码与 Frame Debugger | 已验证发布资源及源材质 GUID |

只有最终状态满足目标交付约定，才报告“可直接使用”；仍在导入、引用待补查或缺少包文件时应标注未完成。
<!-- END automation:ta date:2026-12-09 -->
