<!-- BEGIN automation:ta date:2026-12-10 layer:PROFILE -->
# ProjectACGMain Scene 工具、依赖面板与 MiniUnity 兼容记录｜2026-12-10

> 类型：PROFILE。内容来自当天 sessions 的工具实现报告；本轮未访问工作区源码或 Unity 窗口。

导航：[总览](../../../../Codex_Development_Digest_2026-12-10.md)、[Unity Scene 预览参考](../../../references/CodexDaily/Development_Reference_2026-12-10.md)。

## 1. 来源

| 会话 ID | 当日消息 |
| --- | --- |
| [01a25f68-b448-7672-8a31-db7abff64ede](../../../../../VA_Worlk_memory/sessions/01a25f68-b448-7672-8a31-db7abff64ede.md) | 2–19；Scene 粒子预览 Overlay、多选与追加行为 |
| [01a25eb5-fda3-7980-b21c-61b19ae43b42](../../../../../VA_Worlk_memory/sessions/01a25eb5-fda3-7980-b21c-61b19ae43b42.md) | 2–4；AssetHunter Pro 依赖图列表尺寸 |
| [01a25e0e-84c5-7232-a7ac-a5ef6a51afe8](../../../../../VA_Worlk_memory/sessions/01a25e0e-84c5-7232-a7ac-a5ef6a51afe8.md) | 2、6、8；外包 MiniUnity 组件独立性与回迁身份 |

## 2. Scene 粒子滑动预览

- **需求与修正**：原先 Inspector 预览不符合用户要在 Scene 窗口拖时间查看的需求，随后实现 Unity 原生 Scene Overlay，从 Overlays 菜单显示并可常驻/停靠。
- **状态行为报告**：多选目标共享播放、暂停、重播与滑条；取消选择时继续保留已预览项；选择新 Prefab 时追加到预览组，旧项暂停并保留显示，新项从头开始；默认预览时长改为 `1` 秒，显式“重置”清空全部预览。
- **验证证据**：Unity `2022.3.62f3` API 编译通过的会话报告。
- **未验证项**：未在 Unity Scene 真实操作 Overlay、查看粒子画面、验证多选同步、改选保留、取消选择或清理时机。参考会话明确 Scene 行为尚未实测。

## 3. AssetHunter Pro 依赖图窗口

- **项目修正报告**：在 `AH_DependencyGraphWindow.cs` 两个列表区域加入可拖动分隔条，列表高度分别可调并持久化；预览区域随列表增高缩小，空列表保留空状态提示。
- **验证证据**：会话报告 Unity 对应程序集编译及差异检查通过。
- **未验证项**：没有在 Unity 窗口实际拖动、保存偏好或重开验证。

## 4. UI 外包 MiniUnity 的组件兼容

- **项目事实**：目标是独立外包 Unity 工程，不应依赖主工程的 AOT/TEngine。会话发现本地包已有 `MaterialPropertyAgent` 副本，因此没有再次复制以避免重复脚本和 GUID 冲突。
- **序列化契约**：会话称外包副本与主工程脚本、Inspector 和 `.meta` 使用相同序列化身份；运行时类 `NBShader.MaterialPropertyAgent`、脚本 GUID `781e80efab11a1d438f7c4d37603bdff` 与 `data0` 等字段布局保持一致，已有如 `data0.colorValue.a` 的动画绑定可映射。
- **独立性报告**：脚本位于副本自己的 `Packages/com.xuanxuan.nb.fx`，不依赖主工程 AOT/TEngine。移动的 Prefab 仍需带齐其材质、Shader、贴图等依赖。
- **验证证据与限制**：静态身份/字段和曲线绑定检查据会话报告通过；没有实际将 Prefab 与动画导回原工程并在 Unity 往返验证。该 GUID 与目录均为项目事实，改动前需重新检查目标工程。

## 5. 候选与回退

Scene 预览对象的添加、保留和清理行为仅适用于此工具；回退时使用显式重置恢复无预览状态。MiniUnity 的 GUID、命名空间和字段布局属于项目序列化契约，必须保持原样或按迁移计划处理，不升级为跨项目 CORE。更通用的步骤见[工具参考](../../../references/CodexDaily/Development_Reference_2026-12-10.md)。
<!-- END automation:ta date:2026-12-10 -->
