<!-- BEGIN automation:ta date:2026-12-09 layer:PROFILE -->
# ProjectACGMain MiniUnity、GM 调试与工具调查｜2026-12-09

> 类型：PROFILE。目标工程为 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG`；独立外包副本路径在下文注明。本轮只核对指定 sessions，没有检查当前磁盘工程。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-09.md)、[子工程与资源变体参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)。

## 1. 来源

| 会话 ID | 当日消息 |
| --- | --- |
| [01a258dc-170c-72e2-8f44-d030added6eb](../../../../../VA_Worlk_memory/sessions/01a258dc-170c-72e2-8f44-d030added6eb.md) | 2–23；独立 UI 外包工程建立、改范围和最后导入检查 |
| [01a25a22-b408-7483-bb2d-4fe043c375ed](../../../../../VA_Worlk_memory/sessions/01a25a22-b408-7483-bb2d-4fe043c375ed.md) | 2–9；MiniUnity 报错与程序集引用定位 |
| [01a259bf-dea8-7530-929c-e2826b36e1e6](../../../../../VA_Worlk_memory/sessions/01a259bf-dea8-7530-929c-e2826b36e1e6.md) | 2–6；GM 暂停需求初步分析 |
| [01a259bc-2bab-73e0-8bd0-2e6426c5e2a8](../../../../../VA_Worlk_memory/sessions/01a259bc-2bab-73e0-8bd0-2e6426c5e2a8.md) | 2–27；GM 暂停实现、被回退及重加 |
| [01a258f2-d8c5-7550-a8fc-bafa9fe7881c](../../../../../VA_Worlk_memory/sessions/01a258f2-d8c5-7550-a8fc-bafa9fe7881c.md) | 2–18；Magica Cloth 工具能力调查 |

## 2. UI 外包 MiniUnity 导出状态

- **项目事实/现象**：会话在 `OutsourceExports/UI_Outsource_MiniUnity` 创建 Unity `2022.3.62f3`、URP `14.0.12` 副本，包含 4 个目标 UI Prefab。初次按截图理解的范围有修正；后续扫描报告四个 UI 不引用 VFX 的 `Animation`、`Mesh`、`Prefab`、`timeline`，`Material`、`Texture` 按指定范围整目录保留，另将 29 个被引用的 `linshi` 资源迁入 `Assets/OutsourceSupport/VFXDependencies/` 并保留 GUID，`linshi` 原目录排除。
- **问题与修正**：移除下载失败且非必需的 `com.coffee.upm-git-extension` 后包解析通过；缩减资源后修复两个失效字体材质 GUID 并清理未启用材质槽。中间 Unity 编译发现缺失 Editor UI 生成依赖，后续补带所需编辑器代码。
- **验证证据**：会话报告目录/文件范围、GUID 唯一、URP 配置静态核对通过；导入曾开始编译，但最终消息仍在核对整目录材质引用目标和导入日志。
- **未验证项/回退**：未出现最终干净重开或完整 Unity 导入结束报告，因此不能标记“无报错，可直接交付”。随后副本 Unity Console 报错定位到 `MaterialPropertyValueTests` 及 AOT 生成项目引用：测试程序集本身引用 AOT，组件在 AOT 定义；MiniUnity 没有 `Assets/GameScripts`，但生成 `.csproj` 仍留引用，且 NuGet assets 不完整。此处没有通过改测试源码掩盖导出边界，构建验证未完成。回退/重做以目标 Prefab 清单、文件范围、GUID 和包/URP 配置快照为依据。

## 3. GM 战斗分组全局时间暂停按钮

- **项目事实/现象**：原分析建议复用带句柄的战斗暂停系统；用户随后明确选择全局 `Time.timeScale = 0`，并要求按钮放在“战斗”分组。
- **项目修正**：会话报告在 `GMUI.cs` 加入暂停与继续按钮；继续时恢复暂停前倍率，GM 销毁或切场景时清理。实现曾被回退，随后按用户指示基于当前代码再次加回。
- **验证证据**：初轮 `dotnet build Client/GameLogic.csproj` 报 0 错误、`git diff --check` 通过；但回退后的最终重加版本，`git diff --check` 通过，编译被缺失 `GachaBannerItem.cs` 阻断。前一轮编译不能替代最终版本编译。
- **未验证项/风险**：没有 Unity 战斗内点击、截图和切场景实测；用户明确选择全局暂停，因此依赖缩放时间的动画/延时会冻结，使用非缩放时间驱动的表现仍可继续。原战斗暂停句柄方案是曾讨论的替代设计，不是最终实现。

## 4. Magica Cloth 编辑工具调查

- **项目事实/现象**：调查报告项目使用 Magica Cloth 2.16.0；插件已有 SceneView 布料/碰撞体绘制和编辑网格入口，项目也有 Prefab 映射/模块迁移工具，但后者不是日常角色布料管理面板。
- **方案建议**：先做角色选择后扫描、列表与 Hierarchy/Inspector/SceneView 联动的 MVP，并复用插件 gizmo；后续再评估身体分区、镜像/复制、预设、Undo/Prefab Mode；独立动态预览需额外验证，近似模拟不能充当实际求解器验收。
- **验证边界**：用户选择“先调查后给实现拆分”。当日没有新建或修改工具；上述内容是方案，不是实现结果。实际宿主交互、Prefab Mode、Undo/Redo 尚未验证。

## 5. 候选与现有规则

MiniUnity 依赖闭包与 GM 全局暂停清理都依赖本工程目录、生成项目和生命周期约定，仅作为 Profile 经验；不由一次操作升为通用 CORE。移植与验证可参考[子工程交付参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)。
<!-- END automation:ta date:2026-12-09 -->
