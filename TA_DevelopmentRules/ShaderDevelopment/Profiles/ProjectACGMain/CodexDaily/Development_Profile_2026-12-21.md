<!-- BEGIN automation:ta date:2026-12-21 layer:PROFILE -->
# ProjectACGMain Shader、阴影与调色记录｜2026-12-21

> 类型：PROFILE；对象为当天转录明确提及的 ProjectACGMain 工程。会话中的实现、配置和测试属于报告证据，本次没有读取工程源码或运行 Unity。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-21.md)、[Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. 场景 Shader LOD 对齐

来源：[场景 LOD 与 Shadow 会话](../../../../../VA_Worlk_memory/sessions/01a28746-4a47-7203-8165-8ce930c75810.md)。

- **项目事实/现象**：场景石头 Lite Shader 原为 LOD 300/200；会话报告把低档对齐到角色常用的 100。高档保留细节颜色、细节法线和混合计算；低档通过编译期条件剔除对应细节层计算。草地和水体已经是 LOD 300/100。
- **项目约束或修正**：用户确认只统一已有双档场景 Shader。Grass/Water 未改；Stone Lite 改为 300/100 并同步说明；单档场景 Shader 未新增低档，未报告接入场景画质自动切换。
- **验证证据**：会话报告隔离工程中将上限设为 100 后，Android 与 iOS AssetBundle 构建通过且低档变体保留。
- **未验证项/回退**：设备画面、运行时 maximumLOD 选择未验；构建报告仍有边缘染色函数可能使用未初始化值的警告。回退边界是 Stone Lite 低档与其说明，不扩展到单档 Shader。

## 2. PerObjectShadow 分辨率与 Receiver ID 绘制

来源：[阴影图与 Receiver ID 会话](../../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)。

- **项目事实/现象**：用户要求阴影对象数量上限为 16，并指定配置 1024 时 1 个对象 1024、2–4 个 512、5–8 个 256、9–16 个 128。
- **会话报告的实现**：Inspector/运行时最大对象数限制到 16，Atlas 最大边不超过配置上限。最终答复还列出配置 512/1024/2048/4096 的布局表：1 个对象分别 512/1024/2048/4096；2–4 个为 256/512/1024/2048；5–8 个为 128/256/512/1024；9–16 个为 128/128/512/1024。当前战斗与大厅配置仍报告为 4 个对象。
- **Receiver ID 变更**：在旧版角色材质确认不再使用后，环境投影开启而自阴影关闭时，会话报告不分配 Receiver ID RT、不绘制角色 Receiver ID，环境投影改用 PerObjectShadowVolume_EnvAll。自阴影开启仍保留 ID 隔离。
- **验证证据**：会话报告离线 C# 编译通过、64 种布局及 544 个 Tile 的 UV/越界检查通过、diff 检查通过。
- **未验证项/回退**：Unity Frame Debugger、实际阴影画面和真机性能未验；也没有核对所有自定义 Shader 是否仍采样 _ScreenSpaceShadowMap。若仍有旧版或自定义消费者，EnvAll 路径可能把环境阴影投到角色。可恢复 Receiver ID 路径并还原原对象上限。

## 3. 怪物场景调色遮罩与地面穿插候选

来源：[地面穿插诊断](../../../../../VA_Worlk_memory/sessions/01a28357-8196-76a3-8048-8c4300cf54ef.md)、[Monster Shader 修改](../../../../../VA_Worlk_memory/sessions/01a297cf-1066-7081-8006-d07bbee77ea2.md)。

- **项目现象**：用户报告怪物插入地面时像是穿透，关闭后处理后正常，并怀疑角色/场景调色分离。
- **根因判断**：会话对当前 Shader 的分析称 Monst_V2 主体写场景调色白色遮罩；不透明物体正常深度测试下，地面覆盖怪物时通常应写入自己的颜色与遮罩。因此“被遮挡后遗留角色遮罩”的链路未获支持。会话列出 PlanarShadow 作为候选：它可能只改颜色而沿用底层遮罩；但 Renderer/场景使用证据不足，不能认定为根因。
- **项目修正报告**：后续会话称把 Monst_V2.shader 主体、描边、透明及特效输出改成场景调色遮罩，调整 Stencil，并处理平面投影对角色调色标记的影响。报告称修改已进入提交 7fcede307d，58 项 GPU 检查以及 Android GLES3、Vulkan、iOS Metal 独立 Shader 构建通过。
- **未验证项/回退**：主工程场景画面、真机、资源包重建未验；原地面穿插现象的根因也未被最终复现。若回退，只回退该 Shader 的遮罩/Stencil 输出改动，不将它写成已证明的地面根因。

## 4. UberPost 重复 Shader 对象

来源：[Shader 对象重复会话](../../../../../VA_Worlk_memory/sessions/01a29798-a2ac-7302-803a-cc0d80be3099.md)。

- **项目事实/现象**：转录的对象引用显示同名 UberPost Shader 被两条资源路径引用：URP PostProcessData.ShaderResources 及其多个材质，另一份由 BattleEffects.shadervariants 关联并参与自动 Shader 打包/预热。
- **根因候选**：会话将其解释为 Player 内置来源和 AssetBundle 加载来源形成独立对象的可能情况；名称相同不会自动合并 Shader 对象。截图/引用链能支持重复对象及不同消费者，但第二份的最终来源仍待原始快照或构建报告确认。
- **验证与边界**：当天仅作只读引用链核查，没有修改打包或预热配置。不能仅删除变体集合条目就断定重复消失；需要追踪 Player、Bundle、RendererData 与材质引用后再决定统一来源。

<!-- END automation:ta date:2026-12-21 -->
