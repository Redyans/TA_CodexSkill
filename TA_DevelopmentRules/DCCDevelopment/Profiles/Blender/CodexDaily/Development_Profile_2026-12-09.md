<!-- BEGIN automation:ta date:2026-12-09 layer:PROFILE -->
# Blender 便携版升级记录｜2026-12-09

> 类型：PROFILE。对象为 `G:/Connect/Working-Software/PortableApps/PortableApps/Blender3.0` 便携式安装目录。版本及插件状态来自当日会话报告，本轮未启动 Blender。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-09.md)、[便携升级参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)。

## 1. 来源

[01a2592b-5e66-7a03-822c-3239481d0749](../../../../../VA_Worlk_memory/sessions/01a2592b-5e66-7a03-822c-3239481d0749.md)：消息 1–10；用户要求升级 Blender 和插件，结束时报告升级及测试状态。

## 2. 升级结果

- **项目事实/现象**：会话报告原目录升级到 Blender `5.3.1` 稳定版并设置简体中文；安装或更新 86 个插件/扩展。
- **兼容性例外**：`BsMax` 与 `Math Vis` 因兼容问题暂时禁用；未确认兼容的旧插件随旧版本完整备份保留。
- **验证证据**：会话报告启动、OBJ 导入/导出、FBX/glTF 和 BMAX 导出测试通过；启动器及升级说明链接在会话最终答复中给出。
- **未验证项/回退**：没有列出 86 项插件逐项兼容测试或复杂生产场景验证，不能从格式冒烟测试推断全部插件可用。回退方式为使用保留的旧版本备份；本轮没有再次核验备份可启动。

## 3. 候选与边界

具体 Blender 版本、扩展清单和禁用项是当前安装 Profile。通用升级步骤见[便携式 Blender 参考](../../../references/CodexDaily/Development_Reference_2026-12-09.md)，不把该版本称为后续仍然最新。
<!-- END automation:ta date:2026-12-09 -->
