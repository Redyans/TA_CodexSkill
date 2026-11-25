<!-- BEGIN automation:ta date:2026-11-24 layer:REFERENCE -->
# Shader 功能参数化、精度与 URP 适配参考｜2026-11-24

> 类型：REFERENCE；适用范围：以材质参数替代局部 Shader keyword、收窄数值精度、设计 SubShader LOD 和将 Built-in 插件接入 URP。项目资产、版本与当前验证状态见 [ProjectACG Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-24.md)、[ProjectACGMain2 Profile](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-24.md) 和 [Pura Profile](../../Profiles/Pura/CodexDaily/Development_Profile_2026-11-24.md)。
> 既有规则见 [ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`CTL-02`、`ARC-03` 和 `VAL-03`；本参考补充当日方法，不增加强制规则。

## 1. 适用场景

- 单个 Shader 功能的 keyword 组合过多，想改为材质参数开关。
- 精度优化影响高光、阴影、坐标或共享函数，需要划定可先收窄与应保留的范围。
- 需要判断 `maximumLOD` 是否能切换低配实现。
- Built-in 插件使用相机事件或 `LightEvent`，需要迁移到 URP。

## 2. 前提与依赖

- 先明确当前活动 pragma、Pass、材质序列化值、Inspector/Drawer、运行时 Feature/Tier 写入者、SVC 匹配键和 fallback 行为。
- 参数化前记录属性继承、贴图/渐变来源、混合模式、UV/varying、各 Pass 支持矩阵；开关关闭必须仍保持目标功能语义。
- 精度修改先固定目标平台、画面与帧时基线，并检查 URP/项目共享函数的参数类型与输出签名。
- LOD 判断要读取目标 Shader 的全部 `SubShader` 和实际控制入口；单独设置上限不会自动生成备用实现。
- Built-in 到 URP 迁移要确认相机颜色/深度需求、Renderer Data、Renderer Feature、Pass 注入时间与旧路径的资源消费者。

## 3. 实现或排查步骤

### 3.1 用材质参数替代单一功能 keyword

1. 把“功能是否启用”和“功能内部模式/数据来源”分开。例如 Ramp 主开关与贴图/Gradient 来源开关是两个维度；移除主功能 keyword 时，不要顺手移除来源模式。
2. 用既有材质属性与质量档掩码组成权重，并保留各混合模式的原数学语义。加法项可按 `lerp(base, base + delta, weight)` 理解；乘法项需从单位因子插值到效果因子，Alpha 也要按旧公式处理。
3. 若关闭态必须跳过贴图采样和渐变计算，应把采样与计算放在实际条件分支内。无条件 `lerp` 只混合结果，不会自动消除先前执行的采样/计算；动态分支仍有分支成本，也要用目标 GPU 测量。
4. 更新 ShaderGUI、材质意图解析、Feature/Tier 表、各 Pass 的支持宏和 UV/varying 路径。检查旧 keyword 是否会被 Inspector 重新写入，或被运行时 Tier 更新清理。
5. 扫描现存材质的显式值与父材质继承；确认开关属性已经承载旧状态后，才决定清理磁盘 keyword。无活动 pragma 的旧材质 keyword 与运行时清理行为是不同问题，分别记录。
6. 对 SVC 按 Shader GUID/区块、PassType 和完整 keyword 集合解析；区分物理记录、去重后组合、归一化静态投影与最终 Player 结果。多行 YAML 的纯文本命中数不能代替记录数。

### 3.2 收窄 Shader 数值精度

1. 先从采样结果、颜色与有界参数等候选中逐段转换；世界/屏幕/UV 坐标、深度、方向、阴影坐标和范围较大的拟合计算先保留 `float`，除非目标平台证据支持收窄。
2. 检查共享函数的 `in/out` 类型。若 URP 或项目接口要求 `out float3`，保留该接口并在局部计算后转换；不要为了统一类型改变公共签名。
3. 各向异性高光等敏感路径单独评估，可独立保留 `float`；选择性回退某个光照分支时核对绑定参数类型及相关材质结构。
4. 半精度不是必然的性能收益。按同一场景/材质做画面 A/B，编译目标变体，并在目标设备查看寄存器、帧时或 GPU 瓶颈；没有这些证据时只记录为精度改动，不宣称性能收益。

### 3.3 设计 `maximumLOD` 备用实现

- `maximumLOD` 按 Shader 级上限筛选已编写的 `SubShader`；它不是距离 LOD、材质 Toggle，也不是自动降级生成器。
- 要得到低档效果，必须为目标 Shader 编写并验证独立低档 `SubShader`。每个版本需要明确保留的 Pass、材质属性、关键词和 fallback。
- 控制器若只遍历显式名单，只影响名单内 Shader；需分别验证 Editor/Player 的上限、加载/卸载时机和所有共用材质的影响。
- 对只有一个 `SubShader` 的角色 Shader，改 maximumLOD 不会带来新的低档路径。

### 3.4 将 Built-in 渲染插件接入 URP

1. 保留仍被使用的 Built-in 路径，并建立清晰的 URP 分支；避免在 URP 下继续注册 Built-in 相机事件或 `LightEvent`。
2. 把相机颜色/深度读取、云层/屏幕资源合成接入目标 Renderer 的 Feature/Pass，显式申请所需输入并确定透明物体前后的注入时序。
3. 将 Feature 放到实际质量档使用的 Renderer Data；逐个核对 Renderer 资产引用与相机 Renderer 选择。
4. 列明暂不支持的路径，例如 Deferred GBuffer 专用效果、级联阴影散射或旧管线事件注入；不要用 C# 编译通过代替 URP Shader 导入和画面验收。

## 4. 风险与不适用边界

- 参数化会减少编译组合，但功能代码仍可能进入同一个程序；运行时分支、varying 和材质接口仍有成本。
- 改用 `lerp` 可能改变 Add/Multiply/Alpha 的旧语义；“关闭态不采样”必须由实际控制流证明，不能从最终权重为 0 推断。
- 单次 Shader 的精度结果不能直接推广到其他 GPU、光照模型或高动态范围输入。
- SubShader LOD 和 URP 适配都依赖实际 Renderer/Pass；脚本、静态资产映射或独立 C# 编译通过不证明最终绘制正确。

## 5. 验证与回退

- 以现存材质（含父子继承）、各混合模式、贴图/渐变来源和每个相关 Pass 做参数开关 A/B；核对 keyword、Feature/Tier 和 SVC 写回结果。
- 重新解析 SVC，并执行目标 Player 构建、日志核对和动态加载验证；静态记录数下降不是包体变体数。
- 精度改动按目标平台编译全部相关变体，比较同输入画面和设备 GPU 数据；单独保留或回退误差敏感分支。
- LOD 在两个上限下实际绘制；URP 移植在目标质量档打开场景，检查 Feature 执行、深度/颜色输入、Shader 导入与 GameView。
- 若兼容性或画面回归，恢复相关材质值、keyword/SVC 快照、精度类型或 Renderer Feature 配置，不覆盖其他 Shader/Pass 的收集结果。

## 来源

- [01a1fdd6-f902-7963-81d6-aea3a02edf93](../../../../VA_Worlk_memory/sessions/01a1fdd6-f902-7963-81d6-aea3a02edf93.md)
- [01a20c7d-9329-76b2-8555-e4bd0b49a9aa](../../../../VA_Worlk_memory/sessions/01a20c7d-9329-76b2-8555-e4bd0b49a9aa.md)
- [01a208fa-16be-7340-a02a-4fbfafe03125](../../../../VA_Worlk_memory/sessions/01a208fa-16be-7340-a02a-4fbfafe03125.md)

<!-- END automation:ta date:2026-11-24 layer:REFERENCE -->
