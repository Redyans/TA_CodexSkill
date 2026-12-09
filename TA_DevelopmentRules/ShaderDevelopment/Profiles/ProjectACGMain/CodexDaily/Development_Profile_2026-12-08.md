<!-- BEGIN automation:ta date:2026-12-08 layer:PROFILE -->
# ProjectACGMain Shader 精度、灰度、SVC 与运行特效诊断｜2026-12-08

> 类型：PROFILE。项目根 `D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`；下文实现路径相对此根。除用户原话外，源码发现、日志解析、编译和测试结果均为会话报告。本轮未读取工程、附件、原测试报告或设备。
>
> 导航：[总览](../../../../Codex_Development_Digest_2026-12-08.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-08.md)、[SVC 工具与贴图预设](../../../../ToolDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-08.md)。

## 1. 来源

| 会话 ID | 当日消息 | 主题 |
| --- | --- | --- |
| [01a24e66-def7-78c1-819a-a0c01ac0c048](../../../../../VA_Worlk_memory/sessions/01a24e66-def7-78c1-819a-a0c01ac0c048.md) | 18–34，排除摘要 21 | 场景精度与接口修复 |
| [01a25083-e6ae-7150-a944-ed64949f9838](../../../../../VA_Worlk_memory/sessions/01a25083-e6ae-7150-a944-ed64949f9838.md) | 56–58 | 恢复云实例化 |
| [01a250fd-cb21-7923-9753-dc622fabea59](../../../../../VA_Worlk_memory/sessions/01a250fd-cb21-7923-9753-dc622fabea59.md) | 6–62 | SVC 工具、日志对照及 BaseLit 增量 |
| [01a25136-23bd-7953-be7d-e82fd1e4ae11](../../../../../VA_Worlk_memory/sessions/01a25136-23bd-7953-be7d-e82fd1e4ae11.md) | 6–8 | 原版 FlowMap 不透明 |
| [01a25395-c57e-7a62-a279-727cd6bd2228](../../../../../VA_Worlk_memory/sessions/01a25395-c57e-7a62-a279-727cd6bd2228.md) | 2–14 | Terrain/Stone 阴影颜色 |
| [01a253d1-a101-7ea1-93e7-2bba31d67959](../../../../../VA_Worlk_memory/sessions/01a253d1-a101-7ea1-93e7-2bba31d67959.md) | 2–14 | 质量入口与 Low HDR |
| [01a254c5-6fc1-7ff0-9cd3-b7b07c03f509](../../../../../VA_Worlk_memory/sessions/01a254c5-6fc1-7ff0-9cd3-b7b07c03f509.md) | 2–12 | 变体取舍与 Grass/Terrain6 参数分支 |
| [01a254f8-bda2-7ce1-bd11-59d598bfd24d](../../../../../VA_Worlk_memory/sessions/01a254f8-bda2-7ce1-bd11-59d598bfd24d.md) | 2–14 | 单角色灰度 |
| [01a25577-545d-7880-b451-31ef1ed5f67e](../../../../../VA_Worlk_memory/sessions/01a25577-545d-7880-b451-31ef1ed5f67e.md) | 2–11 | HitZerg/fire 变体覆盖与补入 |
| [01a255e9-6b50-7ce3-9a5e-df95a3f62b17](../../../../../VA_Worlk_memory/sessions/01a255e9-6b50-7ce3-9a5e-df95a3f62b17.md) | 2–15 | 火反应旧枪花与全剔除冲突 |

注入的 AGENTS 文本未作为项目事实；跨天会话不使用窗口外结论。

## 2. 十个场景 Shader 的精度调整

- **项目事实/现象**：用户要求以下十个 Shader 参考角色精度，随后明确修正：`_ST` 保持 float/float4，已有 half 计算（包括高光）不要动。
- **根因**：仅将调用接收值改成 float 不能改变 URP 内部 half 运算，但用户最后不要求重写已有 half 高光；批量降精度还触发小常量下溢及数组接口不兼容。
- **项目约束或修正**：顶点、UV、纹理变换和原 float 高光保留 float；原 half 高光保持；其余目标参数/计算改 half 系列。撤销未写入的高光全面升精度方案。最终修改 15 个 Shader/HLSL；天空 7 处原 half4 的 `_ST` 恢复 float4，依赖内 50 处 `_ST`/`_LayerST` 为 float，`_LayerST0…7` 和 UV 缩放偏移保留。
- **验证证据**：文件回读、静态与 `git diff --check` 报告通过，15 个对应 meta 未变。最终只有 6 个 Shader 的 Unity 导入报告 0 错误；Stone 修复后的复编、SkyPlane、Terrain4/6 四项仍等编辑器响应。
- **未验证项/回退**：不能写全十个编译通过，手机画面未验；按最终精度差异回退，保留原接口和人工内容。全仓其他 UI GUID 差异不是本次 meta 修改。

路径范围（均位于 `Assets/Shader/Scene/New/`）：

```text
PBRStoneCover/3DScene_StoneV2_Lite.shader
PackedMaskPBR/BattleSceneBaseLit.shader
PackedMaskPBR/BattleSceneVertexBlend4.shader
PackedMaskPBR/BaseLitGlass.shader
BattleScene_Grass/BattleScene_Grass.shader
CustomSkybox/CustomSkybox.shader
CustomSkybox/CustomSkyCloudSurface.shader
CustomSkybox/CustomSkyPlane.shader
TerrainCustomLit/TerrainMeshBlend6.shader
TerrainCustomLit/TerrainMeshBlend4.shader
```

两处实际修正：公共 HSV 的 `1e-10` 在 half 下为零，改 `1e-4` 避免黑色除零；`SampleSH9` 不接受降为 `half4[7]` 的系数数组，报告修复了接口精度不匹配。消息未给出该数组最终具体改法，不补写。上述 epsilon 只属于此实现，不推广为所有函数默认值。

## 3. Terrain4/6 与 StoneLite 彩色阴影

- **项目事实/现象**：`SceneRealtimeShadowColorController.cs` 可控制 BaseLit 阴影，但原 Terrain4 不响应。
- **根因**：脚本只写 `_GlobalSceneRealtimeShadowColor`；BaseLit 的 `PackedMaskPBRLighting.hlsl` 将混合后的主光阴影衰减转为颜色，Terrain 共用 `SceneCustomPBRLighting.hlsl` 没有读取该颜色。
- **项目约束或修正**：在 `MixRealtimeAndBakedGI` 后、主光 PBR 前接入 `SceneRealtimeShadowColor.hlsl`，用宏限定指定消费者。先 Terrain4，后按用户要求加 Terrain6 与 StoneLite；脚本无需改。公共文件其他 Terrain8、TerrainCustomLit 等消费者不因共享而自动扩范围。
- **验证证据**：三次接入仅报告静态/diff 检查，无该任务的 Unity 编译及画面验收。
- **未验证项/回退**：需确认实际场景的烘焙模式与主光链路；回退对应宏/调用。黑色应保持原效果属于实现预期，仍需画面验证。

当日说明的操作为：

```hlsl
mainLight.color *= SceneResolveRealtimeShadowAttenuation(mainLight.shadowAttenuation);
mainLight.shadowAttenuation = 1.0h;
```

可改变主光实时阴影，以及已经参与主光衰减的 Mixed/Shadowmask 遮挡表现；不能单独改变已烘入 Lightmap RGB 的暗部，也没有改 Shadowmask 纹理数据。

## 4. Grass 与 Terrain6 去除两个关键字维度

- **项目事实/现象**：用户先询问 Grass、StoneLite、Terrain4/6 可参考 BaseLit 剔除什么，最终仅要求 Grass/Terrain6 将 `_SPECULARHIGHLIGHTS_OFF`、`_ENVIRONMENTREFLECTIONS_OFF` 改成参数分支。
- **根因/取舍**：这些开关并非无效；Grass 已有 6 个材质关闭高光，单删 pragma 会改变行为。
- **项目约束或修正**：复用现有共享光照参数分支，补 CBUFFER，GUI 改 `ToggleUI`，移除两个关键字声明；保留旧材质值及效果。
- **验证证据**：72 个材质参数值与旧关键字一致、diff 检查通过；两个二值开关的理论子组合 4→1。
- **未验证项/回退**：该任务未做 Unity 编译与开关画面对照，理论数量不是最终 Player 变体数或性能数据；恢复时需连同 GUI、常量及原关键字语义一起处理。

只读裁剪分析还报告：

| 项目 | 当时状态/取舍 |
| --- | --- |
| StoneLite、Terrain4 | 已共用 BaseLit 强制裁剪组，不重复添加 |
| Terrain6 | 已在同组且整 Shader 全剔除，仍有 3 个材质引用；是否进入发布资源未确认 |
| Grass | 尚未加入 BaseLit 专属组，实时阴影/额外光代码真实使用相关词 |
| 实例化 | Grass 69 材质中 46 开启；StoneLite 52 中 51 开启，但 StoneLite 已强制剔实例化，需复查；开关不等于实际合批 |
| 使用中的功能 | StoneLite 8 材质用 `_CRYSTAL_ON`；Terrain4 法线、光滑度数组和 HSV 有使用，不宜直接禁用 |

四个 Shader 当时统一剔除的开启态为 `_LIGHT_COOKIES`、`_REFLECTION_PROBE_BLENDING`、`_WRITE_RENDERING_LAYERS`、`_FORWARD_PLUS`、`_ADDITIONAL_LIGHTS_VERTEX`、`_ADDITIONAL_LIGHT_SHADOWS`、`_SCREEN_SPACE_OCCLUSION`，由 `AssetsShaderExtraStripKeywordNames` 控制。

主光/级联/屏幕阴影、软阴影、额外灯、Light Layers、动态 Lightmap、LOD Fade、`LIGHTMAP_SHADOW_MIXING` 和点光投影仅按实际用途裁剪；中高档仍有主光/额外灯，不能无条件照抄 BaseLit。建议保留烘焙 Lightmap、方向 Lightmap、Shadowmask、Box Projection、雾与 SH 路径。除两个参数开关外，其余是分析，不是本日已实施变更。

Grass 顶点检查报告各颜色/阴影/深度 Pass 没有风摆或时间位移；`_BaseBottomOffset`、`_BaseBottomStrength` 是草根到草尖颜色渐变，不是动画。

## 5. 单角色连续灰度

- **项目事实/现象**：原 `_CharacterShaderDebugMode = 10` 为全局 `Final Grayscale`，0 恢复；眼睛/眉毛未发现接入。暗部饱和度不是整体灰度。
- **根因**：没有统一单角色、可连续驱动的参数和全部部位输出入口。
- **项目约束或修正**：新增材质参数 `_CharacterGrayscale`，0 原色、1 全灰、中间连续，默认 0；公共实现 `Assets/Shader/Character/Chara_V2/Common/Chara_Grayscale_V2.hlsl`。15 Shader、17 处颜色输出覆盖眼/眉、叠加层、描边及现有 LOD；不增关键字或贴图采样，保留 Alpha 与溶解裁剪。
- **验证证据**：静态检查，Unity 桥检查 16 个相关 Shader 报告 0 错误、45 条警告，无灰度函数相关警告；15 是接入数，16 是检查范围，不能混为同一统计。
- **未验证项/回退**：实际多部位渐变、场景和手机未验，未提交 Git；默认值回零为功能回退，完整恢复仍需检查所有输出接入点。

单角色可通过目标 Renderer 的 `MaterialPropertyBlock` 控制。已有 `CharacterMaterialTimeline` 支持绑定角色根、应用所有匹配材质槽，参数填 `_CharacterGrayscale`，Float=1，曲线 0→1；无需新控制器。这里是复用入口建议，没有当天 Timeline 播放验收。

## 6. 质量入口、HDR 与尚未实现的联动

- **项目事实/现象**：用户想定位低档 Tone 与角色 Shader LOD，再明确要求打开两个 Low 管线 HDR。
- **根因/入口**：运行总入口 `QualityModule.ApplyForScene(Lobby/Battle)`，依次 `GetSceneQuality()`、`URPQualitySwitcher.Switch()`、`PerformanceSettingApplier.Apply()`、`OnSceneQualityApplied`。单独 `SetSceneQuality()` 只设档位，不保证应用。映射在 `Assets/Resources/QualitySettings.asset`，参数在 `QualityConfigAsset.asset`。
- **项目约束或修正**：实际只把 `Assets/AssetRaw/Settings/URP-Battle-Low.asset` 与 `URP-Lobby-Low.asset` 的 `m_SupportsHDR` 从 0 改 1；报告差异仅两开关。
- **验证证据**：源码核查称运行引用就是这两份资源，切档没有再关闭 HDR；未发现按 Low 设置 `Camera.allowHDR=false`。部分卧室模型预览、抽卡首帧专用相机另有关闭，与质量无关。
- **未验证项/回退**：未现场读取运行主相机或进行低端 GPU 测量，旧 Player 需重建才包含修改；回退两资产开关。相机与管线都允许 HDR 是该链路前提，不能用资产值代替运行状态。

早期定位建议未实施：在统一入口以持续 Volume 覆盖控制 Low 的 `Tonemapping.mode=None`、高档撤销恢复；考虑 Timeline 再混合，避免仅改一次 stack。角色只对指定 Shader 设置 `maximumLOD=100/300` 或恢复原值，不用全局 LOD；现有 `GammaUIShaderLodController` 只管 UI。模型 `LodBias` 无法替代 Shader LOD。Cloth LOD100 已调用 `ApplyCustomTonemapLdr()`，与全屏 Tone 叠加风险仍需验证。没有证据表明本日已完成这两项自动联动。

## 7. FlowMap 不透明与云实例化恢复

| 主题 | 事实与修正 | 验证/未验边界 |
| --- | --- | --- |
| 原版 FlowMap | 12 月 8 日 00:01–00:02 修改 `Assets/Shader/Effect/Effect_FlowMap.shader`：Blend 关闭、ZWrite 开启、Geometry 队列、Alpha 固定 1；报告保留流动/PBR/MatCap/发光 | 仅静态；Unity 编译与画面未验。不要混入前一天其他 FlowMap 版本 |
| 云恢复 | `Custom/Clouds` 恢复 `#pragma multi_compile_instancing`，BattleEffects 恢复两条实例化变体；`CloudsVolume` 已是原实例化判断，无需改 | 仅静态，无 Unity Shader 编译或画面复验；消息未展开两条完整关键词 |

这两项是本日有效改动，原效果/实例化实际运行成本缺实测。

## 8. 上传日志对照与 BaseLit 33 组增量

### 8.1 对照快照

来源覆盖工具会话消息 46–58。日志 `Uploaded shader variant to the GPU drive2.txt` 被报告有 1,130 条上传记录，按 Shader、PassType、完整词集去重为 79 Shader、344 组；BattleEffects 命中 238、缺失 106，56 Shader 全覆盖、23 有缺口。NBShader 的 56 组在该日志快照全部命中。

旁边 JSON 滞后，分析以实际 `.shadervariants` 为准。日志 Pass 名称可能不同但映射同一 SVC 类型，不能将不同名称直接多计。该结果不证明对应安装包内容，也不是当日所有后续写入完成后的最终总数。

| 缺口 Shader | 组合数 |
| --- | ---: |
| `Valkyria/Chara/Chara_Cloth_V2` | 4 |
| `Valkyria/Chara/Chara_Face_V2` | 4 |
| `Valkyria/Chara/Chara_Hair_V2` | 6 |
| `Valkyria/Chara/Chara_SilkStockings_V2` | 4 |
| `Valkyria/Chara/Chara_Skin_V2` | 4 |
| `Valkyria/Chara/Monster_V2` | 8 |
| `Valkyria/Scene/3DScene_StoneV2_Lite` | 10 |
| `Valkyria/Scene/BaseLit` | 33 |
| `Valkyria/Scene/Billboard` | 2 |
| `Valkyria/Scene/Planet` | 1 |
| `Valkyria/Scene/TerrainMeshBlend4` | 6 |
| `Hidden/Universal Render Pipeline/CopyDepth` | 1 |
| `Hidden/Universal Render Pipeline/Edge Adaptive Spatial Upsampling` | 1 |
| `Hidden/Universal Render Pipeline/FinalPost` | 2 |
| `Hidden/Universal Render Pipeline/LutBuilderLdr` | 1 |
| `Hidden/Universal Render Pipeline/Scaling Setup` | 2 |
| `Hidden/Universal Render Pipeline/UberPost` | 1 |
| `Custom/Clouds` | 2 |
| `VFX_Tc/ES_AdvancedParticle` | 10 |
| `Hidden/Core/FallbackError` | 1 |
| `Hidden/PerObjectShadowCaster` | 1 |
| `Hidden/Universal/CoreBlit` | 1 |
| `UI/Default` | 1 |

Cloth 四组均为 PassType 13：`_DEATH_ON`（日志 DepthOnly）、`_DEATH_ON _RIM_ON`、`_RIM_ON`、`_NEEDREFINEF0_ON _RIM_ON`（后三条日志 Unnamed Pass 0）。已有 PassType 12 的 `_DEATH_ON` 不能替代 13。

### 8.2 BaseLit 完整组合与写入边界

33 组均为 `Valkyria/Scene/BaseLit` 的 ForwardLit、PassType 13，都包含 `EVALUATE_SH_VERTEX`；是渲染状态组合数，不是材质数量。为保留用户“不要缩写组合”的要求，列全词：

```text
01. EVALUATE_SH_VERTEX
02. EVALUATE_SH_VERTEX _REFLECTION_PROBE_BOX_PROJECTION
03. EVALUATE_SH_VERTEX _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION
04. EVALUATE_SH_VERTEX _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT
05. EVALUATE_SH_VERTEX _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT _USE_BASE_HSV

06. EVALUATE_SH_VERTEX FOG_LINEAR
07. EVALUATE_SH_VERTEX FOG_LINEAR _REFLECTION_PROBE_BOX_PROJECTION
08. EVALUATE_SH_VERTEX FOG_LINEAR _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION
09. EVALUATE_SH_VERTEX FOG_LINEAR _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV
10. EVALUATE_SH_VERTEX FOG_LINEAR _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV

11. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON
12. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON _REFLECTION_PROBE_BOX_PROJECTION
13. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV

14. EVALUATE_SH_VERTEX FOG_LINEAR SHADOWS_SHADOWMASK
15. EVALUATE_SH_VERTEX FOG_LINEAR SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION
16. EVALUATE_SH_VERTEX FOG_LINEAR SHADOWS_SHADOWMASK _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION
17. EVALUATE_SH_VERTEX FOG_LINEAR SHADOWS_SHADOWMASK _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV
18. EVALUATE_SH_VERTEX FOG_LINEAR SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT _USE_BASE_HSV
19. EVALUATE_SH_VERTEX FOG_LINEAR SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV

20. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK
21. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION
22. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION
23. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV
24. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT _USE_BASE_HSV
25. EVALUATE_SH_VERTEX FOG_LINEAR LIGHTMAP_ON SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION _USE_BASE_HSV

26. EVALUATE_SH_VERTEX LIGHTMAP_ON SHADOWS_SHADOWMASK
27. EVALUATE_SH_VERTEX LIGHTMAP_ON SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION
28. EVALUATE_SH_VERTEX LIGHTMAP_ON SHADOWS_SHADOWMASK _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION
29. EVALUATE_SH_VERTEX LIGHTMAP_ON SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT

30. EVALUATE_SH_VERTEX SHADOWS_SHADOWMASK
31. EVALUATE_SH_VERTEX SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION
32. EVALUATE_SH_VERTEX SHADOWS_SHADOWMASK _ALPHATEST_ON _REFLECTION_PROBE_BOX_PROJECTION
33. EVALUATE_SH_VERTEX SHADOWS_SHADOWMASK _REFLECTION_PROBE_BOX_PROJECTION _SURFACE_TYPE_TRANSPARENT
```

日志另有四组已收录，来自 MotionVectors 与 DepthOnly 各自无关键词/`_ALPHATEST_ON`。只扫材质局部关键词无法覆盖雾、Lightmap、Shadowmask、探针的运行组合。

20:31 报告仅将这 33 组补入 `Assets/AssetRaw/ShaderVariants/BattleEffects.shadervariants`，BaseLit 85→118；全部命中、无重复、原条目保留，JSON 同步且静态校验通过。不是把 106 组全补入；没有正式包/设备预热验证。发布需重构建对应资源包。

## 9. 两个特效的精确覆盖与一条缺口补入

- **项目事实**：`ePre_Weapon_M4_AR_HitZerg` 四材质均为 NBShader，PassType 13。有雾都命中；无雾 `mat_fx_lzf_smoke_06_01` 缺一组，其余 `mat_fx_lzf_glow_01`、`mat_fx_lzf_smoke_06`、`mat_fx_lzf_glow_23` 已有。
- **根因/判定**：排除不参与主 Pass 的 `_PARCUSTOMDATA_ON`、`_SOFTPARTICLES_ON`，按当前有效词匹配；缺口为 `_CHROMATIC_ABERRATION _FX_LIGHT_MODE_UNLIT`。不能由有雾覆盖推断无雾。
- **项目修正**：21:25 在 BattleEffects 和 `Assets/TEngine/Editor/ShaderStripping/ShaderVariantsCollect.shadervariants` 各补一条 NBShader/PassType13/上述无雾组合。
- **验证证据**：报告无重复、原内容完整、diff 通过。
- **未验证项/回退**：Unity 导入、包内保留与真机预热未验；按新增键回退，保留其他并行写入。该段没有单独报告 JSON 同步，不能借用 BaseLit 任务的同步结论。

`ePre_monster_2011002_skill01_fire` 则有七材质，四份使用 `_FX_LIGHT_MODE_UNLIT`（`mat_fx_wss_glow_13`、`glow_14`、`glow_17`、`particle_04`）；另三份 `particle_01`、`trail_05`、`tile_02` 使用 `_DISSOLVE _FX_LIGHT_MODE_UNLIT`。两组各自带/不带 `FOG_LINEAR`，去重四组合，在两 SVC 的 PassType13 均命中，不需再补。此为静态集合覆盖，不是包验收。

## 10. 火反应后枪花切换到被裁剪的旧资源

- **项目事实/现象**：用户确认同一次运行中，放大招、换弹后每一枪持续异常。早期正常资源为 `ePre_Weapon_Vector_SMG_Fire`，八个直接材质用 NBShader；本地 High HDR 开启，正常资源主 Pass 预热覆盖，日志未记录 Shader 编译失败。
- **根因证据**：后续消息 14–15 报告日志 19:17:55.425 三颗火球触发 `BurnReaction`，代码每次开枪按元素反应切换武器表现；`Assets/AssetRaw/Weapon/Config/WeaponPresentation_SMG_Fire.asset` 引用旧 `Effects/Prefab/ePre_weapon_M4_fire`。旧资源 11 材质中 10 个使用 ES_AdvancedParticle / ES_BaseParticle，两 Shader 位于 `Assets/TEngine/Editor/ShaderStripping/ShaderStrippingProfile.asset` 全剔除名单。
- **项目约束或建议**：优先迁移火反应旧特效引用，或恢复必要 Shader。正常 Vector 的 NBShader 预热完整无法保护另一资源。此前“大招后处理未恢复/池状态残留”是排查假设，被更直接的资源切换链替代；换弹溶解只处理 Gun_PBR/Gun_V2，不直接改 NBShader 枪花。
- **验证证据**：配置引用与剔除冲突被会话报告确认；用户的触发方式和持续性直接见于转录。日志时间未注明时区，不转换为当天消息时间依据。
- **未验证项/回退**：本日只分析，未改文件、未设备复现/抓帧；紫黄各部分究竟对应哪条 Draw 尚未确认，不能宣布视觉根因完全闭环。源图片和日志原件本轮未读取。

## 11. 规则候选与后续验收

| 候选 | 当日依据/边界 | 关联既有规则 |
| --- | --- | --- |
| 降精度同时检查 epsilon 与数组接口 | HSV 下溢与 SampleSH9 报错；仅六项导入返回 | `ORG-03`、`VAL-01` |
| 区分 Shadowmask 数据与采样衰减染色 | 本日主光调用链说明；旧参考“停止条件”表述可能过宽 | `ARC-01`、`CMP-01`；留待人工审定 |
| 资源状态切换与全剔除配置联合审计 | BurnReaction 旧特效冲突；缺设备抓帧 | `VAL-02`、`VAL-03` |
| SVC 覆盖要带 PassType 与完整运行关键词 | Cloth 类型差异、BaseLit 33 组、HitZerg 无雾缺口 | 引用现有变体规则，不重复新增 |
| 单角色效果覆盖部位、LOD 与输出路径 | 灰度接入/编译报告；缺实际角色与 Timeline 验收 | `CMP-01`、`VAL-02` |

规则来源：[Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md)、[既有彩色阴影参考](../../../references/scene-render-settings-and-colored-shadow.md)。本自动化保留候选，不修改正式规则、原工程和裁剪资产。
<!-- END automation:ta date:2026-12-08 -->
