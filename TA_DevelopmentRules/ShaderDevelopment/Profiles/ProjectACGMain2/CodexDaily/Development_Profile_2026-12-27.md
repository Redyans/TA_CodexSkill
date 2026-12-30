<!-- BEGIN automation:ta date:2026-12-27 layer:PROFILE -->
# ProjectACGMain2 角色渲染与代理验证记录｜2026-12-27

> 类型：PROFILE；仅整理北京时间本日消息；工程为 `D:\work2025U3D\Valkyria\ProjectACGMain2\ProjectACG\Client`；以下成功及指标均为会话报告，本轮只直接验证归档与文档。

通用方法见 [Shader 本日参考](../../../references/CodexDaily/Development_Reference_2026-12-27.md)；正式规则引用 [Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ORG-03`、`ARC-03`、`VAL-03`。同日有多次互相交叠的修改，以下各批验证不合并为午夜最终工作树验收。

## 1. Chara / Gun / Monst 半精度边界

- **项目事实/现象**：Chara 局部颜色、材质、光照收为 half，后扩到 Gun_V2 和 Monst 主 Shader、Effect、Flowmap、Crystal、元素反应。
- **根因**：Skin 阴影函数返回类型会把内部 float 裁剪位置重新收窄；Cloth 各向异性分布与掠射可见性可能超过 half 范围；部分切线视线方向会继续参与视差 UV。
- **项目约束或修正**：UV、屏幕/LUT 坐标、深度、顶点、视差方向保留 float；BRDF 到 saturate 前、GGX/IBL/HDR 和公共 `out float3` 边界保留 float。共享 `Chara_Effect_V2.hlsl` 溶解结果改 half2，坐标仍 float；本批不改 Properties/Bindings。
- **验证证据**：00:38 与 01:51 的报告仅确认 diff 检查，Unity 日志仍有 `_GradientMinY` 缺失及旧错误，窗口截图也未取得可信编译结果。
- **未验证项/回退**：该时点不判整体编译通过；后续独立批次补做编译，仍不替代真机半精度和极端材质验证。回退需按修改前备份保留共享接口。

来源：[01a2b204-f99a-7940-b1e0-1a837e752ca8](../../../../../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md)，消息 #42、#43、#44、#47、#54、#55、#56（北京时间 00:24:25 至 01:51:46）。

## 2. 全目录常态精简和关键字兼容修正

- **项目事实/现象**：覆盖 15 个 Chara_V2 Shader 及 Common Pass；目标为常态去溶解/死亡无效工作、Editor Debug 隔离、冗余插值与零灯路径精简。
- **根因**：MPB 原驱动没有自动关键字切换；本地变体会被按材质记录裁剪；Debug uniform 被过度隔离；Monster Rim 缺绑定字段；Hair pragma 写成 `shader_featur_fragment`。
- **项目约束或修正**：最终按会话回读使用材质局部 `_CHARA_EFFECTS_ON` 并修正裁剪保留，死亡使用 `_DEATH_ON`。早期全局 multi_compile/虚拟灯编译开关是中间提案，不能当作最终方案。同步 `Dissolve.cs`、`CharacterDissolveEffect.cs` 的启停/材质恢复，处理武器溶解首帧描边。保留材质 AlphaTest 和半透明发丝 Stencil clip；删除仅传递无消费者的 UV1/调试数据，Monst 流动/视差 UV1 保留；Forward+、虚拟灯及 Face/Skin 等独立循环分别判零灯。
- **验证证据**：07:30 导入编译报告 15 Shader、0 错误、16 警告，取代中途 70 提示快照；09:39 后兼容复查报告 15 Shader/61 Pass/860 次跨平台编译最终零错误、203 Editor 检查、26 Play Mode 检查、隔离 Windows AssetBundle 通过。50% 死亡抖动读回 1024 像素保留 512。
- **未验证项/回退**：07:30 的“程序无需修改”被09:40发现纠正：新 Shader 必须与两份新 C# 一起更新；外部仅写抖动值的代码需同步死亡关键字。正式场景、移动包体和设备画面未验；未给出完整平台用例清单。

来源：[01a2b228-204d-7a70-aa25-5824ffce6263](../../../../../VA_Worlk_memory/sessions/01a2b228-204d-7a70-aa25-5824ffce6263.md)，消息 #46、#55、#56、#60、#65、#74、#76、#81、#85、#91、#92、#93、#94、#95、#96（北京时间 04:33:40 至 10:12:46）。

## 3. Hair 离线实验与高光视觉变化

- **项目事实/现象**：在提交 `8ac64ee8d7` 做 38 组 GLES3 / Mali-G78 离线对照，最新 Hair 已固定 Fresnel、删除渐变 UV；旧材质仍保存的字段不能代表运行中仍读取。
- **根因**：主层双高光 pragma 拼写错误使该计算未生成；实验移除某项计算也可能改变编译器调度并增加 spill。
- **项目约束或修正**：常态裁剪与调试/UV 清理优先；发尾第二高光按 `_DOUBLE_SPECULAR_ON` 与 `_AnisoSecondStrength` 控制。修复旧双高光拼写单列为视觉变化，不称绝对保真。
- **验证证据**：会话报告主层 LS 153→95.2、spill 136→52B、FP16 18%→31%；实验常态组合 LS 38.5，再加无灯为13，仅为隔离候选。单关发尾 LS 98.5、spill 88B 反而回退。9份高配材质同时启用各向异性和旧双高光；新旧像素对照确认关闭时一致，开启时刘海主 Pass 增加原先漏掉的高光。
- **未验证项/回退**：不能把实验组合数字当已发布性能或手机毫秒；9份正式材质尚需美术验收。早期 12,245 与后续 12,227 映射指令来自不同报告口径，旧 SHA 与当前源码不同，不并为统一基线。

来源：[01a2b228-204d-7a70-aa25-5824ffce6263](../../../../../VA_Worlk_memory/sessions/01a2b228-204d-7a70-aa25-5824ffce6263.md)，消息 #13、#19、#44、#59、#81、#90、#95、#96（北京时间 02:13:50 至 10:12:46）。

## 4. 生命周期与 Buffer 读取优化的最终批次

- **项目事实/现象**：在当前工作树建立备份后完成 P0/P1，检查15 Shader/46 HLSL，实际改13文件。
- **根因**：颜色分量、screenUV、各向异性方向及灯光字段跨长段存活；Debug 消费者和编译器重排限制源码改写收益。
- **项目约束或修正**：分阶段合成、延后向量/UV/视差、复用额外灯索引与阶段字段；保留原精度、公式、采样、阴影、LOD、Properties/Pass/Keyword/CBUFFER/.meta。GLES3 已合并胶囊阴影读取，因此保留旧接口；POM减步和强制展开未采用。
- **验证证据**：最终会话报告 Vulkan/GLES3/D3D/Metal 1160/1160编译、290/290 SPIR-V校验；D3D11 129组合成画面与120组乱序0/1/3/6灯输出一致。桌面Vulkan129组仅3像素不同，最大通道0.0009766，RGB8一致；新增警告0。
- **未验证项/回退**：两款GPU各6个变体spill局部上升，集中部分特效/刘海外层/Debug；工作寄存器和占用率未变。`Monst_Effect` 原有 `_CrystalUseParallax` 在 `UnityPerMaterial` 外的不兼容保持未修。实际角色和手机GPU时间未验；保留优化前备份，未提交Git。

来源：[01a2b204-f99a-7940-b1e0-1a837e752ca8](../../../../../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md)，消息 #66、#69、#72、#75、#79、#80、#81、#82、#84、#85、#86、#87、#88、#89（北京时间 02:15:19 至 11:08:55）。

最终高档附加灯 Vulkan 片元离线 spill（字节；来源为上一节消息 #89，中途丝袜30/Gun74不是最终数值）：

| Shader | Mali-G78 | Mali-G720 |
| --- | --- | --- |
| Cloth | 86 → 66 | 14 → 12 |
| Face | 2 → 0 | 0 → 0 |
| Hair | 22 → 10 | 4 → 0 |
| SilkStockings | 70 → 34 | 0 → 0 |
| Skin | 0 → 0 | 0 → 0 |
| Gun | 94 → 72 | 26 → 20 |
| Monst | 156 → 114 | 118 → 88 |
| Monst_Effect | 112 → 64 | 50 → 26 |

## 5. ShadowProxy 接管 MotionVectors

- **项目事实/现象**：`100101_QHigh` 代理约84,633三角形，单SubMesh/材质，保留骨骼权重/索引和上一帧蒙皮条件；并非大幅减面。
- **根因**：URP14 的 `fallbackMaterial` 可能在无原生Pass时仍提交代理；直接删除本体Pass无法保证少画。
- **项目约束或修正**：代理增加 `MotionVectors`，复用 `CharaMotionVectorsPass_V2.hlsl` 与两种TAA编码；有效且品质匹配时代理保持Object、本体切Camera；失效/停用/品质不匹配恢复本体。保留原角色Pass，不需手工改Prefab。
- **验证证据**：会话报告GameLogic编译与独立Unity实际Prefab测试通过；9个本体Renderer切Camera并读回，角色运动/相机运动拆开验证，预览渲染后恢复。
- **未验证项/回退**：11→2 Draw只是原大厅预期，未现场确认；代理缺UV/法线/BlendShape及部分眼眉几何，面部、头发、死亡/位移TAA拖影待验；无真机GPU收益。必要时面部回退独立运动矢量。

来源：[01a2b58d-a45b-7ca3-982f-6cc3654e242a](../../../../../VA_Worlk_memory/sessions/01a2b58d-a45b-7ca3-982f-6cc3654e242a.md)，消息 #4、#5、#7、#10、#12、#13、#14（北京时间 11:33:37 至 12:07:51）。

## 6. 代理描边烘焙仅为候选

- **项目事实/现象**：现代理缺 Normal/Tangent/VertexColor/UV0；现描边各部位宽度与Mask不同且采样各自BaseTex。
- **根因**：运动矢量只需位置链，而描边依赖平滑外扩法线、颜色和宽度，无法直接复用现有简化数据。
- **项目约束或修正**：建议复用 `OutlineColorUvBaker`：Normal存平滑法线，Color RGB存BaseTex乘描边色，A存归一化宽度乘Mask；保留位置和蒙皮，排除原本无描边部件。
- **验证证据**：只读分析；Shadow/ObjectMotion/Outline从17到3提交为目标估算，不含CameraMotion和其他Pass。没有生成代理描边或修改代码的完成证据。
- **未验证项/回退**：顶点色插值不能精确重现逐像素颜色；BlendShape、溶解、材质动态变化和Stencil一致性未解决；新增法线增加蒙皮/带宽，先单角色A/B，失败回原描边。此候选不升CORE。

来源：[01a2b58d-a45b-7ca3-982f-6cc3654e242a](../../../../../VA_Worlk_memory/sessions/01a2b58d-a45b-7ca3-982f-6cc3654e242a.md)，消息 #17（北京时间 12:22:09 至 12:22:09）。

## 7. 恢复逐物体阴影接收与两态接口

- **项目事实/现象**：阴影图已有绘制，但Cloth/Skin/Silk被清理成 `shadowAttenuation=1.0`；`cloth01–03`存POSOnly=2仍不生效。Face固定POSOnly、Hair固定Both是当次排查快照。
- **根因**：会话定位提交 `d7f692cfe3` 删除接收采样及混合逻辑，生产阴影图成功不能证明接收端有效。
- **项目约束或修正**：恢复三类 `_UsePerObjectShadow` 的Off/POSOnly开关；Off旁路采样，材质枚举映射到采样内部模式；保留全局控制器优先覆盖，未改现有材质。
- **验证证据**：报告Unity重新导入后目标无新增编译错误、diff检查通过；日志还有其他Shader错误。
- **未验证项/回退**：大厅实际效果未复验，不能把“无新增错误”写成全工程无错。与下节平面阴影为不同链路，不能靠恢复接收函数解决代理平面投影。

来源：[01a2b5d0-33eb-7171-826b-e0c8a20b5d9c](../../../../../VA_Worlk_memory/sessions/01a2b5d0-33eb-7171-826b-e0c8a20b5d9c.md)，消息 #4、#5、#7、#8、#9、#10（北京时间 12:49:54 至 14:23:46）。

## 8. 平面阴影代理门控和旧属性清理

- **项目事实/现象**：Frame Debugger有6次PlanarShadow却无画面。先前“原Shader删Pass所以需恢复”的解释被用户纠正；真正Draw来自代理。
- **根因**：`mat_common_shadow_proxy` 无 `_PLANARSHADOW_ON`，代理Pass执行 `clip(-1)`；`_PlanarShadowEnabled` 默认0，全局开关不自动打开本地keyword。
- **项目约束或修正**：大厅Mid/HighFidelity/Ultra RenderObjects已按PlanarShadow标签与Layer9筛代理；`PerObjectShadowProjector` 的ShadowCaster阴影图是另一条链。`CharacterMainLightController` 已识别代理，角色级启用/共享材质串扰需另处理。晚间仅从Cloth/Face/Hair/Silk/Skin各删6个残留属性，共30；保留Gun/Monst/代理、全局参数、公共HLSL及.mat历史值。
- **验证证据**：5个Shader的624项跨平台变体编译报告全部通过，已有警告保留；代理本地门控只完成诊断，无修复/画面复验证据。单Draw #185报告58,908顶点/74,987三角形，不能与100101 QHigh另一次84,633三角形快照混为一个对象。
- **未验证项/回退**：Battle Mid/High未发现同类RenderObjects入口；Gun/Monst若本体与代理都画有重复风险。角色级启用、关闭时跳过Pass、平面低模与自阴影高精度分离仅列候选；GPU耗时及生成工具性能未测。

来源：[01a2b5d0-33eb-7171-826b-e0c8a20b5d9c](../../../../../VA_Worlk_memory/sessions/01a2b5d0-33eb-7171-826b-e0c8a20b5d9c.md)，消息 #12、#13、#14、#15、#16、#18（北京时间 14:44:45 至 19:19:40）。

来源：[01a2b204-f99a-7940-b1e0-1a837e752ca8](../../../../../VA_Worlk_memory/sessions/01a2b204-f99a-7940-b1e0-1a837e752ca8.md)，消息 #94、#95、#97、#98（北京时间 21:08:00 至 21:45:36）。

## 9. F2280 报告不能验收当前手机版本

- **项目事实/现象**：晚间报告生成于12/27，但同指向F2280 Lobby、本机NVIDIA回放；Silk目录为空，Skin是会话分析时补充纳入。
- **根因**：没有shader hash/运行时CBuffer值，指令、采样、寄存器字段为空；捕获与当前HEAD/152项工作树变更无法建立编译身份对应。
- **项目约束或修正**：记录当次分支 `feature/TA_XNYH`、HEAD `8aaa3c0866` 为时点事实；Skin/Cloth/Hair只作单Draw候选，需同网格与覆盖A/B、整帧阶段测量；当前POS与ProxyMotion变化不能用旧帧定量。
- **验证证据**：本机单Draw排序：Skin765=3.011ms，Cloth677=2.542ms，Hair904=1.701ms，Face614=0.805ms，Cloth724=0.214ms，TransparentCloth1403=0.036ms，Bloom1849=0.010ms；30.861ms为已计时draw/dispatch合计。Bloom仅415×187 mip；不同Cloth网格不可归因为开关差异。
- **未验证项/回退**：缺当前移动设备A/B与完整Bloom链；消息引用旧Main/Xiaomi结果仅为历史背景，不作为本日报新增实测。随后工具导出修复不自动补齐这些旧报告，详见 [RenderDoc Profile](../../../../ToolDevelopment/Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-27.md)。

来源：[01a2b7b1-b77f-7152-a417-4d22a48cf11b](../../../../../VA_Worlk_memory/sessions/01a2b7b1-b77f-7152-a417-4d22a48cf11b.md)，消息 #5、#6（北京时间 21:35:15 至 21:47:39）。

<!-- END automation:ta date:2026-12-27 -->
