<!-- BEGIN automation:ta date:2026-12-10 layer:PROFILE -->
# Blender 5.3.1 MMD 插件默认启用记录｜2026-12-10

> 类型：PROFILE。对象为会话所指的 Blender 便携配置。版本和插件状态来自会话中的操作/启动复核报告；本轮没有启动 Blender 或读取配置文件。

导航：[总览](../../../../Codex_Development_Digest_2026-12-10.md)、[插件启用与冒烟参考](../../../references/CodexDaily/Development_Reference_2026-12-10.md)。

## 1. 来源

[01a2592b-5e66-7a03-822c-3239481d0749](../../../../../VA_Worlk_memory/sessions/01a2592b-5e66-7a03-822c-3239481d0749.md)：消息 11–17；用户要求让 VMD/VPD 的 MMD Tools 默认启用并重启确认。

## 2. 插件状态

- **版本事实**：会话称 Blender `5.3.1`；VRM 插件 `4.10.5` 和 CATS `5.3.1.0` 已启用。
- **项目修正**：将 MMD Tools `4.5.14` 与 MMD Tools Append `4.5.14` 设为便携配置的默认启用项并保存偏好。
- **验证证据**：会话报告重启后两项仍启用；PMX/PMD、VMD、VPD 导入以及 VMD/VPD 导出操作器已注册。
- **警告与未验证项**：插件退出清理时有 Python 警告；报告称未影响启动和操作器注册。未用真实模型/动作文件测试完整导入导出，也未在本轮复核配置是否仍保持此状态。
- **回退**：可在该 Blender 实例的插件设置中关闭插件并保存偏好；本 Profile 不代表其他 Blender 安装或配置目录。

## 3. 规则候选与边界

插件版本、默认启用和退出警告依赖当前 Blender 配置，保留为 Profile 事实。通用的重启后操作器检查与真实文件冒烟测试见[插件参考](../../../references/CodexDaily/Development_Reference_2026-12-10.md)。
<!-- END automation:ta date:2026-12-10 -->
