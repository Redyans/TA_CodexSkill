<!-- BEGIN automation:ta date:2026-12-28 layer:PROFILE -->
# ProjectACGMain2 编译与程序集迁移｜2026-12-28

> 类型：PROFILE；归档日：2026-12-28（Asia/Shanghai）。

会话事实仅来自指定 sessions 的当日消息。以下编译、渲染、设备和发布结果均为会话报告，本轮未重跑项目、附件或工具。直接可见的证据是会话中的请求、文字结果和时间；提及的报告、图片与源码未在本轮打开。缺少现场证据的内容保留为候选。

规则引用[工具入口](../../../README_Tech_TAToolDevelopmentRules.md)的 `TOOL-CMP-01`、`TOOL-ARC-02`、`TOOL-VAL-01/03`。

## 1. CS0246：缺失 Shader 目录，不能只删旧 Inspector

**项目事实/现象**：`CustomPostProcessingTimelineEditor.cs:1164` 找不到 `CustomPostProcessingRendererFeature`；12:57排查报告Shader目录878个Git跟踪文件全部未暂存删除，RenderFeature118文件含20 C#缺失。

**根因**：CustomEditor仍引用旧Feature兼容空壳；HEAD保有cs/meta，故不是单纯缺using。删除来源原因没有确认。NBPostProcess仍在，但依赖缺失的CustomPostProcessingMask.shader；Battle High/Bootstrap还引用旧GUID。

**项目约束或修正**：仅只读分析；建议误删时优先找回原目录及未提交优化，迁移时检查目标与原meta。直接删1164～1173可消单错误，不能修资源链。

**验证证据**：来源会话报告文件/引用/历史核对，未修改或Unity重编。另一当日会话13:05说明Shader文件已恢复；只记录观察时间，不推断恢复者或恢复完整性。

**未验证项/回退**：旧Git版本无法恢复未提交修改；恢复原因及完整资源导入未验证。此类候选对应现有TOOL-CMP-01，不提升为新CORE。

来源：[01a2bb00-0c33-7b20-8b35-6cc6b35bc70d](../../../../../VA_Worlk_memory/sessions/01a2bb00-0c33-7b20-8b35-6cc6b35bc70d.md)，消息 2（12:54:35）、4（12:55:39）、5（12:56:39）、6（12:57:30），均为北京时间。

补充来源：[01a2badb-7886-77c1-8cfe-2056f280f5ac](../../../../../VA_Worlk_memory/sessions/01a2badb-7886-77c1-8cfe-2056f280f5ac.md)，消息 19（13:06:58），均为北京时间。

## 2. HybridCLR AOT 引用热更程序集的构建修复

**项目事实/现象**：Android构建失败，日志关键异常为Assembly-CSharp引用GameLogic，Player无法携带该热更程序集。

**根因**：会话通过DLL类型引用定位唯一调用方SetSDFProperty.cs，使用CharacterMainLightController/GetWorldDirection；12月24日50fe06c4b0将后者迁入GameLogic但漏调用方。Editor两程序集都在所以可编译，Player过滤时失败。

**项目约束或修正**：将SetSDFProperty.cs及原meta一起迁入GameLogic，代码与GUID不变；不能删除，因为角色生成工具会挂该组件。7个直接资源引用在TA_Test。最终报告feature/TA_XNYH及远端含f49ca7ae00，仅移动两文件。

**验证证据**：Unity Editor编译、Android IL2CPP模式离线C#编译、DLL无Assembly-CSharp→GameLogic依赖、提交范围资源检查均报告通过。旧离线缓存缺接口时重编依赖；将移动当删除的检查改按完整重命名范围复核。

**未验证项/回退**：未完成Jenkins全包和真机。已检出旧提交的构建需重新触发；离线IL2CPP模式C#检查不是IL2CPP完整构建。回退保持cs/meta成对与引用兼容，不能只移回脚本制造同依赖。

来源：[01a2bc5b-aca3-79a3-af92-ba688a9659fb](../../../../../VA_Worlk_memory/sessions/01a2bc5b-aca3-79a3-af92-ba688a9659fb.md)，消息 4（19:15:22）、5（19:18:01）、6（19:18:54）、9（19:24:09）、10（19:35:59）、12（19:41:42）、13（19:55:01）、14（19:55:53），均为北京时间。

<!-- END automation:ta date:2026-12-28 layer:PROFILE -->
