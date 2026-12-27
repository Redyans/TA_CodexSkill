<!-- BEGIN automation:ta date:2026-12-25 layer:PROFILE -->
# ProjectACGMain Shader 与性能记录｜2026-12-25

> 类型：PROFILE；目标为会话明确的 `D:\work2025U3D\Valkyria\ProjectACGMain\ProjectACG`。这里只记录北京时间本日消息；未读取项目源码、RDC、截图、ADB 原始文件或报告本体。以下编译、回放、设备与发布结果均为会话报告，本轮直接验证限于日报文本、来源日期和链接。

## 1. 来源和证据范围

| 来源会话 ID | 本日使用消息 | 环境/范围 |
| --- | --- | --- |
| [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md) | M140–147、149–156，11:48–13:00 | 小米 25010PN30G / Adreno 830 / GLES 3.2，F3088 阴影问题及修复报告。M148 交接摘要不作新增证据。 |
| [01a2ab94-ad1b-7a51-b480-008f058d303e](../../../../../VA_Worlk_memory/sessions/01a2ab94-ad1b-7a51-b480-008f058d303e.md) | M8–14、17–22、28–32、35–44，13:18–17:33 | 小米 15 Ultra 多次性能分析；F1066、F2280、F1683、F4671 独立记录。M26 交接摘要排除。 |

## 2. F3088：Atlas 有深度，但硬件比较与接收 ID 均不正确

### 项目事实/现象

用户反馈安卓包缺阴影。会话报告此帧走 `URP-Lobby-HighFidelity`，Environment Atlas 为 1024²，Self Atlas 为 2048²，均有角色深度轮廓；实际比较模式为 `GL_NONE`，Shader 使用 `sampler2DShadow`。投射器 ID 为 2，可见衣服、皮肤、头发、脸的 Receiver ID 为 0。

### 根因

M145 报告 `PerObjectShadowPass.cs` 使用 `RenderingUtils.ReAllocateIfNeeded` 时未启用阴影纹理分配，造成普通深度纹理与比较采样器不匹配。Receiver 列表为空又使 ID 只写到 `ShadowProxy`，可见网格走了环境分支。这是两项独立问题。

同帧离线替换保持 ID 为 0，仅改深度比较即恢复明暗；再修 ID 才进入自身切片。该对照支持分离两项影响，但本轮未查看对照图。

### 项目约束或修正

M154 报告完成四项修改：

1. 两张 Atlas 改用 `ShadowUtils.ShadowRTReAllocateIfNeeded`。
2. `ShadowProxy` 保留投射职责，可见 Renderer 自动绑定同一 Receiver ID；支持禁用清理、对象池复用与嵌套武器隔离。
3. 阴影矩阵数组移入独立 Constant Buffer；角色只读 Self Atlas，场景只读 Environment Atlas。`Monster_V2` 在 GLES3 预算不足时关闭可选特效贴图采样，保留基础、晶体、死亡和阴影路径。这包含表现降级边界，不能称为全效果无损。
4. Receiver ID 到 Self slot 建立 256 项 CPU 映射，环境数组按角色/枪械连续分组，删除片元 Self 遍历；没有恢复 Receiver ID RT。

`ShadowProxy` 仍负责将轮廓画进 Atlas。若删除它，需要改由可见网格投射，并重新验证顶点成本、透明/裁剪、变形及轮廓；直接采样本身不能生产阴影深度（M155–156）。

### 验证证据

- M145：142 条 GLSL 链接错误中，102 条涉及阴影 Uniform、28 条涉及 sampler；不能据此认定当前帧所有异常都由失败变体引起。
- M151：原 `Monster_V2` 普通组合 17 个 sampler，效果叠加时 21 个。
- M153：小米设备返回片元上限 16 个纹理单元、256 个 Uniform 向量；9 组新 Shader 的独立 GLES 链接报告通过。
- M154：`GameArt`、`Assembly-CSharp` 编译和 Unity GLES3/Vulkan Shader 编译报告通过，并再次报告 Adreno 链接通过。

### 未验证项/回退

手机仍运行旧 APK，修复后新包的画面、Shader 最终版本与完整组合覆盖未完成验收。M153 的九组链接发生在最终交付报告之前，不能推出后续每次编辑均被这九组覆盖。对象池/换装/停用虽有实现声明，窗口消息没有独立完整的结果清单。Harness 的两项既有文档缺失被报告为无关失败，未由本轮复核。回退需成套恢复绑定、缓冲与采样消费协议，不单独删除投射代理。

来源：S 会话 M145、150–156。

## 3. 四次性能分析分别保留测量口径

### 项目事实/现象

| 帧 / 场景 | RenderDoc 回放时间 | 真机呈现与应用级计数 | 主要边界 |
| --- | --- | --- | --- |
| F1066，大厅高画质 | 15.286 ms | 后续独立 Vulkan 窗口 28.31 s、59.17 FPS、P99 24.97 ms | GPU 时间最初来自当前截图；随后取回同帧 RDC。Vulkan 采样场景未核实，不能与 GLES 抓帧合并。 |
| F2280，单角色大厅，0.2.788 | 14.746 ms | 60.57 s / 1,819 个间隔；30.03 FPS、P99 33.30 ms；UID active 69.51%；温度 56.2–63.2°C | 1,813 个间隔接近 33.3 ms，帧率上限需核查；不能直接断定 GPU 跑满。 |
| F1683，多角色养成/编队 | 最终报告 16.671 ms；DetailCharacterCamera 15.605 ms，UI 0.876 ms | 约 30.00 FPS、P99 41.635 ms、最长 66.613 ms；UID active 约 70% | 首轮 ADB 中断，仅 21 s GPU 累计数据；后续报告使用完整采样，但窗口正文未逐项列出最终有效时长。 |
| F4671，战斗高画质 | 顶层 42.730 ms；主战斗相机 40.912 ms / 95.74% | 60 s 窗口；29.52 FPS、P99 49.986 ms、最长 266.571 ms；UID active 73.4% | 只取得顶层计时，主相机内部各 Pass 毫秒缺失。 |

`UID active` 来自应用 GPU 活跃累计时长占采样墙钟时间的比例，不是硬件核心利用率或 occupancy。回放 GPU ms 也不能换算成同一时刻游戏的真实 FPS。10～11 ms 是会话提出的预算目标，不是已达成结果。

### 根因与已纠正判断

- F1066 初版借用了 F3088 Shader 数据，并把 Self 8 taps 与 Environment 4 taps 加成每像素 12 次。M11–12 取回同帧后确认服装 ID 为 0，走环境分支，撤回该累加判断。不能继续引用初版的 12 taps 作为实测。
- F2280 报告角色改读屏幕空间阴影；F3088 修复报告则保留直接 Atlas 采样。它们对应不同捕获/包状态，窗口消息不足以建立统一部署先后或证明四项修复已进入 F2280 包。
- F1066 与 F2280 整帧差 0.540 ms，但版本与条件不同，不能全部归因于阴影优化。

### 项目约束或优化候选

F2280 的 TAA 3.646 ms、UI 2.761 ms、最终后处理 1.432 ms，合计 7.839 ms / 53.2%。服装两次不透明绘制合计 1.697 ms，其中 EID677 为 1.168 ms、EID724 为 0.529 ms；头发双层 1.668 ms。建议先对全屏链和 EID677 各向异性做同输入 A/B。TAA 报告为 3 张全分辨率 RGBA16F 约 48 MiB，带运动矢量约 64 MiB；41 处静态纹理调用不等于每像素执行 41 次。

F1683 热点转为不透明与透明角色 6.682 ms / 40.1%、MotionVectors/Outline/PlanarShadow 合计 3.149 ms、头发 1.846 ms、阴影 1.267 ms；不能沿用单角色大厅以 UI 为首的顺序。会话列出 Cloth 约 64 draw、Hair 约 18 draw；这些是提交统计。

F4671 为 1,234 draw：`BattleScene_Grass` 653，`BaseLit` 不透明 105，透明 81（其中 `NBShader` 32）。MotionVectors 提交约 372,898 三角形，Outline 182,022，Fringe 与 FringeOuter 各 45,173。Cloth 约 2,928 行/14 资源/19 处纹理调用，Hair 约 2,566～2,593 行/11 资源/18 处，Monster 16 资源/27 处，NB 约 2,586 行/10 资源；用于筛选候选，不能排名真实子 Pass 毫秒。

M42 明确更正：653 个草地 Draw 已在 `RenderLoop.DrawSRPBatcher` 下。后续候选是检查网格/材质碎片、覆盖率、Instancing、LOD、距离裁剪和重复 Pass；“未启用 SRP Batcher”不是根因。M44 所述角色网格重复是多 Pass 重复提交，不是证明多份 Mesh 内存分配。

### 验证证据

四轮报告被会话声明按次归档到 `C:/Users/admin/Documents/ProjectACG/RenderDoc/`，分别使用后缀 `Lobby_HighFidelity_F1066`、`Lobby_HighFidelity_F2280`、`Lobby_Formation_HighFidelity_F1683`、`Battle_High_F4671` 的日期目录，包含 MD/HTML、设备画面及可用原始证据。M9 要求今后维持同一数据栏目与版式。此处保留文字路径供定位，不读取或链接未经本轮验证的外部报告。

F2280/F1683 仍报告 14 条 `Monster_V2` GLES link error；F1683 的 215 条超过或达到 100 ms 的 Shader 上传、最高约 700 ms，属于首用/切换卡顿线索，不能加到稳态帧时间。

### 未验证项/回退

没有本日 Shader 优化收益的受控同场景 A/B 结论；F4671 内部 Pass 计时缺失，报告图表显示效果未由本自动化检查。真机帧率设置、温控和持续负载因果未闭环。所有建议保留开关与原质量档回退，并分别检查动态画面、透明/阴影层级及帧率。

来源：P 会话 M8、11–14、17–22、28–32、35–44。

## 4. 规则候选与维护边界

共享资源和相机生命周期引用 Shader 入口 `ARC-04`；编译、目标设备与同输入 A/B 引用 `VAL-01`～`VAL-03`，不新建同义 CORE。本次“接收 ID 生命周期”“缓冲布局和可选贴图降级”“按设备/帧隔离证据”保留为项目候选。需要最终包、对象生命周期和多设备证据后，才讨论是否具有跨项目适用性。本自动化不修改正式 CORE。

[可迁移方法](../../../references/CodexDaily/Development_Reference_2026-12-25.md) · [本日总览](../../../../Codex_Development_Digest_2026-12-25.md)
<!-- END automation:ta date:2026-12-25 layer:PROFILE -->
