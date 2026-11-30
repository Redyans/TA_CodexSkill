<!-- BEGIN automation:ta date:2026-11-27 layer:PROFILE -->
# ProjectACGMain2 100201 入场武器生成缩放修正｜2026-11-27

> 类型：PROFILE；项目标识：ProjectACGMain2；工作目录：`D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`。可迁移的挂点缩放诊断见 [Timeline REFERENCE](../../../references/CodexDaily/Development_Reference_2026-11-27.md)；生成器与 Prefab 绑定边界见[Timeline 资产生成参考](../../../references/timeline-asset-generation-and-prefab-binding.md)及 `TML-DOC-01`、`TML-VAL-01`。以下事实来自当天会话对该 checkout 的检查与修改报告；本次日报未重读工程源码/Prefab。

## 1. 现象与静态根因

来源：[01a21c2b-42be-7511-8a6c-df52cca5b1f9](../../../../../VA_Worlk_memory/sessions/01a21c2b-42be-7511-8a6c-df52cca5b1f9.md)，北京时间 16:43–20:03。

- **现象**：Timeline 基础资源生成器从抽卡演出生成 100201 入场资源后，`prop_group/pre_weapon_AWM_SR_QHigh` 不显示或不随挂点缩放；删除 `admission_timeline` 后重生成仍复现。
- **排除项**：会话核对生成出的 Timeline 仍有 Prop Track、`MountFollowClip`、`mountId: weapon_r`、XYZ 缩放跟随和原始动画 Clip 引用；因此没有证据支持“武器动画轨道/Clip 引用被复制丢失”。
- **根因证据**：抽卡源武器实例根序列化缩放约为 `1e-8`，并原样复制到入场；嵌套武器 Prefab 根默认缩放为 `(1,1,1)`。`MountFollowBehaviour` 首次实例化/绑定时把目标现有 localScale 存为基准，再乘挂点动画的 lossyScale 和倍率。即使动画挂点缩放恢复到 1，近零基准值仍会使武器不可见。动画本身包含有效的挂点显隐缩放关键帧。
- 先前把问题归因于“入场专用位姿被抽卡源覆盖”不足以解释所有情况；会话进一步检查后以近零基础缩放和运行时乘法关系作为强静态证据。内部约 `1e8` 的层级是 `Weapon_AttachPoint/MuzzlePoint` 辅助节点，并带 `_keepBaseSize: 1`；它不是武器网格或实际武器 Root，不应假设该值抵消外层缩放。

## 2. 生成器修正与当前资源

- 生成器为 `Assets/Editor/TA_Tools/Animation/UltimateSkillCameraTimelineGenerator/AdmissionTimelineCopyService.cs`；原有目标覆盖通过文件复制保留目标 `.meta`，目标不存在时经 AssetDatabase.CopyAsset 新建，两个分支都会复制源实例数据。
- 会话报告已把生成逻辑改为恢复异常接近零的武器基础缩放，并将当前 100201 入场 Prefab 根修复为 `(1,1,1)`；动画中的显隐缩放关键帧保持不变。修正方向是生成目标实例，而不是更改共享挂点运行时行为或抽卡源 Prefab。
- 会话报告称工具和新增回归测试代码编译通过；未报告已实际运行这些回归测试。资源检查发现工作区已有 GUID 变化，本次修正没有改 `.meta`。
- **实现细节缺项**：最终会话回答未记录近零缩放判定阈值、修复函数名称或自动测试运行结果，不能据日报推断这些细节。

## 3. 未验证项与后续验收

- Unity 实际播放、挂点解析、武器显隐/尺寸和质量档场景仍未验证。编译通过不等于生成资产或 Timeline 画面验收。
- 编译后需停止旧预览、重新打开入场 Prefab 并播放实际 Timeline，避免预览保留旧 Transform 状态；分别验首次生成、覆盖生成和删除后重生成。
- 回退应限于生成器中的近零实例缩放修正和本次目标 Prefab 变更；保护抽卡源、原 `.meta` 和 Timeline 其它轨道。

## CORE 候选

- 无。生成器路径、100201 武器 Prefab、实例序列化值和运行时行为属于 ProjectACGMain2；跨项目经验仅留在 Timeline REFERENCE。

<!-- END automation:ta date:2026-11-27 layer:PROFILE -->
