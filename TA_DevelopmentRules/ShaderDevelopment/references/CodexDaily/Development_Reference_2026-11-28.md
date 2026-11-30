<!-- BEGIN automation:ta date:2026-11-28 layer:REFERENCE -->
# Shader 变体阶段限定、效果保真与构建证据参考｜2026-11-28

> 类型：REFERENCE；适用范围：评估 Shader 关键字的阶段/作用域、清理生成式代码和变体，以及解释构建报告与移动端颜色异常。使用前必须按目标工程的材质、URP 配置、运行时关键字和构建规则重新验证。
> 既有边界见 [ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md) 的 `DOC-03`、`CTL-*`、`CMP-01`、`VAL-03`，以及[变体裁剪与构建安全参考](../../references/shader-variant-stripping-and-build-safety.md)。本文只沉淀可迁移的核对方法，不增加与 CORE 并行的强制规则。

## 1. 适用场景

- 需要判断 `shader_feature`、`multi_compile`、`local` 和 `fragment` 是否能减少变体或改变运行时控制范围。
- 需要从 ASE/生成式 Shader 整理成可手工维护的代码，同时保持材质属性、关键字、Pass 和画面行为。
- 需要清理 DepthOnly/Shadow/Lightmap 等重复变体，或解释“收集到、通过剔除、编译过、进入最终包体”之间的差异。
- 需要排查透明材质自发光变暗、移动端输出发白等颜色/合成问题。

## 2. 前提与依赖

- 同时读取每个 Pass 的 `#pragma`、顶点/片元实际 `#if` 分支、Alpha Clip、顶点位移、光照/阴影资源和材质序列化关键字；只看 pragma 名称不能证明功能生效。
- 明确关键字作用域：非 `local` 的 `shader_feature_fragment`/`multi_compile_fragment` 可被全局关键字影响，`*_local_fragment` 只属于该 Shader；两者都可由材质控制，但 `local` 不会自动减少组合数。
- `fragment` 只表示该关键字不参与顶点程序；若顶点位置、深度或 varying 依赖它，不能限定到片元阶段。
- 变体证据按层分开记录：SVC/收集 JSON、构建保留日志、剔除日志和目标平台最终包体。不同 Pass、阶段和回调的重复记录不能直接当作唯一 GPU 程序。

## 3. 实现或排查步骤

### 3.1 阶段、作用域与组合

1. 先画出“关键字 → 代码分支 → Pass/阶段 → 材质或运行时控制”的表，再决定 pragma 形式。
2. 材质自身的片元效果（溶解、边缘光、颜色叠加）通常可用 `shader_feature_local_fragment`；确实需要多个 Shader 共享全局开关时才用非 `local` 形式。
3. `multi_compile_fragment` 仍会产生开/关候选，适合运行时切换；它只减少顶点阶段参与，不保证最终包体一定保留。
4. 独立的关键字组应保持独立声明；把 `LIGHTMAP_SHADOW_MIXING`、`SHADOWS_SHADOWMASK`、`DIRLIGHTMAP_COMBINED` 等可同时开启的维度合成一行，只会得到互斥选项，反而丢失合法组合。只有互斥选项才应放在同一组。
5. 统计理论组合时按各组状态相乘；再用材质、运行时切换、剥离器和构建报告逐步缩小，不能把理论值当成最终数量。

### 3.2 按 Pass 清理变体

1. 对 `DepthOnly`/深度相关 Pass，只保留改变顶点位置、Alpha Clip 或深度写入结果的关键字；只改变 RGB、Fresnel、Bloom、边缘光的分支通常不应复制到该 Pass。
2. 清理前确认透明深度是否需要 Alpha Clip、贴图 Alpha、溶解或顶点位移；“最终颜色不使用”不等于“深度不依赖”。
3. 删除无效路径时同步删除 pragma、隐藏字段、坐标计算和 Include，并检查是否存在 `ShadowCaster`、`MotionVectors` 或其他 Pass 的独立消费者。
4. 任何材质关键字都要再查运行时脚本动态设置；静态材质没有命中不能证明运行时永远不会开启。

### 3.3 生成式代码的保真整理

1. 保留 Shader 名称、`.meta`、属性名/默认值、关键字名、Pass 标签、Render State 和已有材质序列化格式。
2. 先把顶点/片元入口、varying 构建和完全相同的纯函数命名，再逐块抽取 UV 旋转、采样和颜色计算；每一步保持原 `sin/cos`、矩阵、采样顺序和精度形式，避免“可读性重构”变成视觉改动。
3. ASE 节点图数据是否保留要单独决定：它不参与运行时着色，但删除后不能再由 ASE 继续编辑；不要把生成器标记和实际 HLSL 分支混为一谈。
4. 每一步都做预处理块、入口、属性和文本差异检查；静态等价只能说明结构/公式未变，最终仍需 Unity 编译、代表材质 A/B 和目标设备验证。

### 3.4 变体报告与颜色异常

1. 先确认日志是否真的包含目标 Shader。`ShaderVariantsCollect.json` 的条目只能说明被收集；`ShaderVariantBuild.txt`/最终变体列表才支持“通过该阶段”的判断；剔除日志还要结合原因和重复口径；没有目标平台信息时不要声称最终包体已包含。
2. 透明发光排查时同时看 `Blend`、片元是否已经把 RGB 乘 Alpha、发光贴图默认值、发光颜色 Alpha、强度和 Bloom 链路。若片元先做 Alpha 预乘而 Blend 仍是 `SrcAlpha`，发光贡献可能近似变成 `RGB × Alpha²`。
3. 发光颜色本身不产生 Bloom；发光贴图为空/黑图时，颜色乘法仍为黑色。需要把材质槽、Shader 绑定和实际磁盘材质状态对齐后再判断。
4. 移动端整体发白时，先抓设备画面和日志，再对照材质环境光、主光/附加光、HDR Fresnel、颜色空间、后处理和图形 API；几何仍可见而颜色饱和到白通常更像过曝，不能仅凭截图断言编译失败。

## 4. 风险与不适用边界

- `shader_feature` 未使用变体可被构建剔除，`multi_compile` 只是生成候选；任何运行时切换都必须有保留证据，不能只看 pragma。
- `local` 解决的是关键字命名/全局作用域隔离，不等于性能优化；阶段限定也不等于减少片元程序数量。
- 删除颜色功能的变体不能直接套用到深度、阴影或运动向量 Pass；删除 `ShadowCaster` 或 Lightmap 分支会改变其他消费者的资源契约。
- 记录数、唯一关键字组合数和最终编译程序数是三个不同口径；跨 Pass/阶段重复项必须明确去重方式。
- 透明合成、HDR/LDR、颜色空间和 Bloom 都依赖目标 Renderer/平台；静态公式不能代替同场景实渲。

## 5. 验证与回退

- 变体修改后分别保存：源码残留扫描、材质/运行时关键字清单、剥离配置、收集记录、构建保留与剔除报告；把“未记录”写成证据缺失，不写成“没有变体”。
- 生成式 Shader 至少做 Unity 导入编译、代表材质 A/B、深度/阴影/透明回归和目标 Player/Bundle 报告；移动端颜色问题还要保留设备截图、API、日志和参数对照。
- 回退只恢复本次明确删除的 pragma、分支或函数抽取，保留用户已有的其他材质和资源改动；若日志口径不一致，先恢复并重新生成同一构建报告。

## 来源

- [01a22015-97c1-7f81-8b07-34e56db01239](../../../../VA_Worlk_memory/sessions/01a22015-97c1-7f81-8b07-34e56db01239.md)
- [01a22064-1dd9-75c1-8ea6-4bd97a546fbe](../../../../VA_Worlk_memory/sessions/01a22064-1dd9-75c1-8ea6-4bd97a546fbe.md)
- [01a220da-5f1b-7a52-affe-f9cd72f9ab5f](../../../../VA_Worlk_memory/sessions/01a220da-5f1b-7a52-affe-f9cd72f9ab5f.md)
- [01a220fa-8178-7b31-bba1-bb0eae90ef50](../../../../VA_Worlk_memory/sessions/01a220fa-8178-7b31-bba1-bb0eae90ef50.md)
- [01a22192-b429-7d80-b8c6-d82e054ff545](../../../../VA_Worlk_memory/sessions/01a22192-b429-7d80-b8c6-d82e054ff545.md)
- [01a22194-7288-7bf1-8045-47cdcdee362d](../../../../VA_Worlk_memory/sessions/01a22194-7288-7bf1-8045-47cdcdee362d.md)
- [01a22200-a854-7530-a8e8-4bd7661ac394](../../../../VA_Worlk_memory/sessions/01a22200-a854-7530-a8e8-4bd7661ac394.md)
- [01a2221b-85f7-7e61-bf4b-60ed91e24087](../../../../VA_Worlk_memory/sessions/01a2221b-85f7-7e61-bf4b-60ed91e24087.md)

<!-- END automation:ta date:2026-11-28 layer:REFERENCE -->
