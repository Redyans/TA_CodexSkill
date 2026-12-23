<!-- BEGIN automation:ta date:2026-12-11 layer:PROFILE -->
# ProjectACGMain 抽卡武器绕拍配置与生成待验｜2026-12-11

> 类型：PROFILE；目标 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。本轮仅整理会话文字，未读取 Prefab、Timeline、FBX、源码、图片或编译日志。会话最终仅报告工具代码交付，点击窗口按钮后才生成资产。

导航：[总览](../../../../Codex_Development_Digest_2026-12-11.md)、[既有镜头制作参考](../../../references/timeline-camera-authoring-editor-preview-and-runtime-boundary.md)。来源：[01a2640a-05c5-7d03-a994-f6bcab7aa9c0](../../../../../VA_Worlk_memory/sessions/01a2640a-05c5-7d03-a994-f6bcab7aa9c0.md)，消息 2–53；排除 1 环境、45 交接摘要及 22–25、27、29–33、35–42 共 18 条不可用注入，只用其余 33 条。

## 1. 资产结构与真实动画内容

- **项目事实/现象**：用户从 `ePre_gacha_RoleAhow_P` 出发，提供 `Assets/AssetRaw/character/weapon/common/ani/meshA_weapon_common_01_rotate.fbx` 与 `Assets/AssetRaw/character/weapon/common/anim_clip/ani_a_weapon_common_01_rotate.anim`，希望在 `WeaponR` 内配置通用绕拍。
- **会话报告的结构**：

```text
ePre_gacha_RoleAhow_P
├─ Timeline                              主 PlayableDirector
├─ CamPos                                镜头动画绑定根
│  └─ Camera_Root
│     ├─ Camera.Target
│     └─ Camera                          舞台实际输出相机
├─ WeaponCamera                          当前主要供武器预热，默认禁用
├─ CharacterMgr/OutGameCharacterRoot      动态角色挂点
├─ WeaponR/Weapon/WeaponAnim/Pos_*         武器展示及分类挂点
├─ pre_ACG_Gacha_Detail                   场景、背景、后处理
└─ light_root                            灯光
```

- P/G/R 实际共享 `ePre_gacha_RoleAhow_RTimeline`，B 使用另一份；不能按 P 的名字推断为 P 专属 Timeline。
- 原主 Timeline 包含星级动画、角色激活、粒子/背景控制等；`Recorded_1` 混合旧 UI 与镜头 FOV 曲线，不能被新的镜头 Clip 整体替代。
- 源 Clip 为 30 FPS、5.6 秒，驱动 `root/Camera`、`root/Camera.Target` 等位置/目标及 Roll 数据；没有武器本体动画，也没有 FOV 动画曲线。FBX 带静态镜头参数和 LookAt 关系。会话后续分析明确指出没有完整相机旋转曲线，仅拖 Clip 不足以保证朝向。
- **根因/不匹配**：源曲线根路径与现有 `Camera_Root/...` 不一致；旧 Clip 还有 `CamPos/Camera`，而实际已为 `CamPos/Camera_Root/Camera`。这类路径/求值差异是替换风险，不是已经实播复现的唯一故障根因。
- **验证边界**：以上为会话中的资源及代码只读分析，本轮没有直接复核原资产。

## 2. 最终范围、中心与输出相机

- **最终需求**：P/G/R 有镜头绕拍，武器本身静止，B 不改；采用独立 Prefab + 子 Timeline，工具保持简单。此前一次 B/P/G/R 全品质说法已被用户后续限定纠正。
- **挂点合同**：中心跟随运行时当前武器使用的 `Pos_*`，例如 `Pos_Rilfe`、`Pos_Sniper`、`Pos_Fallback`；挂点位置不是镜头动画绑定根，不能让动画驱动 `WeaponAnim` 或 `Pos_*` 而带动武器旋转。视觉中心偏移可作为待调参数。
- **相机合同**：舞台输出仍为 `CamPos/Camera_Root/Camera`；`WeaponCamera` 的武器预热职责不能据名称误判成最终渲染。绕拍源 Rig 姿态送往原输出相机，保留其渲染配置。
- **父变换约束**：会话分析 `WeaponR` 带旋转及约 1.184 倍缩放，轨迹会继承父变换，需要在各武器类型上验构图。
- **时序纠正**：文件中残留“1.5 秒激活 WeaponR”的轨道未接入有效轨道树，不能当实际起播依据。奖励信息默认约 6.17 秒揭晓；起播点加 5.6 秒动画的衔接需确认。这些时值属于项目分析报告，未提供实际运行复验。

## 3. 最终工具结构与实现边界

- **项目修正**：简化后为 `WeaponR/GachaWeaponOrbit` 子 Prefab，内部相机动画 Rig 和子 Director；P/G/R 共用 RTimeline 添加一条 Control Track，按当前 `Pos_*` 定位中心。源 AnimationClip 直接复用，不再生成烘焙副本。
- **编辑入口**：`TA_Tools/Animation/抽卡武器绕拍配置`；窗口可替换源 FBX、动画并调整起播时间。点击按钮后才生成并写入 Prefab/Timeline；会话没有用户实际点击并成功生成的证据。
- **代码定位**：
  - `Assets/Editor/TA_Tools/Animation/GachaWeaponOrbitConfigurator/GachaWeaponOrbitConfiguratorWindow.cs`。
  - `Assets/GameScripts/AOT/GameArt/TimelineTrack/GachaWeaponOrbitRig.cs`。
  - `Assets/GameScripts/HotFix/GameLogic/UI/Gacha/GachaSingleShowQualityNode.cs`。
- **生命周期风险**：早期分析指出品质节点自动收集全部 Director，父 Control Track 与子 Director 单独播放可能争用时钟；中途曾计划排除子 Director、烘焙朝向、增加相机桥接等，之后用户要求简化。这些早期草案不能当最终已实现功能。
- **朝向边界**：会话发现把 `LightAnchor` 直接挂在 Camera 上可能每帧改写位置，曾尝试烘焙 LookAt/Roll；最终报告删除额外烘焙并复用源 Clip。因此最终朝向如何稳定求值、约束是否争写，缺少闭环证据。
- **API 修正**：AOT 编译发现所用 Timeline 状态 API 没有 `Stopped` 值，改为仅在 Director 播放时同步镜头。具体表达式未提供，不推断补全；暂停/预览不抢相机与正确预览是不同验收项。

## 4. 验证证据与剩余工作

| 层次 | 会话最终状态 | 不能据此推断 |
| --- | --- | --- |
| 构建准备 | 早期 `Client/Temp/obj` 缺 NuGet 资产使 `--no-restore` 无法启动，后续尝试恢复依赖 | 不是源代码已全部验证 |
| Runtime AOT | 修正状态 API 后编译通过 | 不等于 HotFix、Editor 和资源生成均通过 |
| Editor 整体 | 被已有缺失类型 `SubPlayResourceInfoReadResponse` 阻断 | 不能报告工具全部编译成功 |
| Prefab/Timeline | 工具按钮才写入；没有生成成功报告 | 不能列为已生成/已改好 P/G/R 业务资产 |
| 画面与生命周期 | 尚需 Unity 内验证 | 不代表 LookAt、Roll、各挂点构图及跳过恢复已完成 |

优先补齐目标工程编译条件，再显式运行生成工具，检查每个 P/G/R Prefab 的绑定、父子 Director 时钟、激活窗口和输出相机。验收武器/角色奖励分支、不同武器挂点、完整播放、暂停拖动、跳过、结束、切换奖励和重播；确认 B 与原星级/背景/UI 表现保持原状。

本日独立 REFERENCE 写入因 `PermissionError: [Errno 13] Permission denied` 受阻，未创建；本 Profile 已保存。此处不链接不存在的文件，相关通用背景参见上方既有参考。

## 5. 候选与回退

沿用 [Timeline CORE](../../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-LIF-01`、`TML-LIF-02` 和 `TML-VAL-01`。共享轨道识别、嵌套时钟和实际输出相机的区分已有规则可表达，不另造同义 ID。简化后朝向与恢复仍为项目候选，暂不升级 CORE。

当前仅工具代码交付；后续生成前保留舞台 Prefab/共享 Timeline 的版本。回退需对应撤销新增 Control Track、子 Prefab 引用与运行时接线，并保留无关资产改动。具体生成资产名、GUID 与回退提交未在有效当日消息中给全，不补造。
<!-- END automation:ta date:2026-12-11 -->
