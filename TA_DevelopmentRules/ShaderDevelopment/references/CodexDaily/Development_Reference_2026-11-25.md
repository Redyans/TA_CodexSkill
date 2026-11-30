<!-- BEGIN automation:ta date:2026-11-25 layer:REFERENCE -->
# Shader 功能状态迁移与变体证据参考｜2026-11-25

> 类型：REFERENCE；适用范围：Shader 功能开关迁移、局部雾效/变体收窄、低档 SubShader 与构建报告复核。工程实现和当前验证状态见下方 Project Profile；本参考补充当日经验，不增加强制规则。
> 既有规则见 [ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`CTL-02`、`VAL-03`；keyword 参数化与 `maximumLOD` 的基础分析见[前一日参考](./Development_Reference_2026-11-24.md)，变体剥离风险见[构建安全参考](../../references/shader-variant-stripping-and-build-safety.md)。

## 1. 适用场景

- 将编译关键字控制的功能改为材质参数，或缩减功能档位后发现旧材质结果变化。
- 移除某类 Fog/Feature 变体，需要确认没有其他运行时参数路径仍提供相同行为。
- 在低档 SubShader 中移除专有灯光循环，同时保留 URP 附加灯、普通 Rim 等其他照明职责。
- 解读构建报告、剥离报告与 SVC，判断统计口径和来源是否一致。

## 2. 前提与依赖

- 同时检查 Shader pragma/Pass、实际 HLSL 条件、材质显式值与父材质继承、Tier/Feature 掩码及其写入者。
- 追踪场景 Fog 等序列化设置如何进入 Shader 参数；仅搜索 `FOG_EXP` 或 `multi_compile_fog` 不能证明所有指数雾路径已移除。
- 确认被剪除的功能在每个 SubShader、共享 Include、Renderer Pass 和消费者中的所有权；区分循环光照、非循环全局光和标准 URP 附加灯。
- 构建报告、剥离报告、SVC 及材质使用数据是不同证据。先保留同一构建批次和时间，再进行比较。

## 3. 实现或排查步骤

### 3.1 审核关键字到参数的状态迁移

1. 对比旧 keyword 路径与新属性判断的完整条件，包括父材质继承值和 Tier 掩码，而不只检查贴图绑定或 Shader pragma。
2. 找出旧行为是否由材质 keyword 保存，而迁移后的行为是否改读 Toggle/参数。若有效参数状态与旧 keyword 意图不一致，修正对应材质状态；不要为了单个材质问题自动恢复整组变体。
3. 用明确启用、关闭、父材质继承及 Tier 不支持等样本核对采样和输出行为。记录材料扫描范围，避免把“未发现其他问题”说成全工程不存在问题。

### 3.2 收窄雾效或其他全局功能

1. 盘点目标目录中的 pragma 与手写宏判断，记录遗漏和不在目标范围内的 Shader。
2. 查找同一效果的参数化路径及所有写入者。例如雾效可能由场景模式写入自定义参数，再由 HLSL 实现 EXP/EXP2；修改编译宏不会自动禁用该路径。
3. 按 GUID 追踪 Scene、Prefab、Material 与 Shader 依赖，并评估原场景效果是否会改变。
4. 单独检查 SVC 旧记录。失效源码组合不会因此重新获得支持，但旧记录可能表示集合未同步，也可能影响白名单解释；只清理已确认目标 Shader 的范围。
5. 对照静态检查、Unity Shader 编译、实际场景和目标设备结果；日志缺失或旧日志不能当作新编译证据。

### 3.3 低档只移除目标循环

1. 将需要关闭的成本定位到具体循环和仅被它调用的辅助函数。
2. 在低档路径使用专用宏或独立实现，保留高档路径不变；分别识别虚拟灯循环、虚拟 Rim 循环、普通 URP 附加灯和非循环全局背光。
3. 核对两个 SubShader 的 Pass、属性、共享 Include 条件和低档保留效果。可用结构断言检查 Pass 数及禁用符号，但这不能代替 Shader 编译和画面比较。
4. 若用 Editor 窗口切换 `maximumLOD`，明确它作用于共享 Shader 实例及所有使用该 Shader 的材质；检查 Play Mode 初始化代码是否随后重置上限。

### 3.4 规范变体报告口径

1. 分开统计原始保留记录、按 Shader/Pass/keyword 去重后的组合数、编译阶段记录和完整 Player 变体总数。
2. 报告中的 `vp+fp` 表示同一记录覆盖两个阶段时，不把它机械地乘二。
3. 逐 Pass 对照构建报告和剥离报告；发现如 `Universal2D` 计数不一致时保留为未解决差异，不自行选一份当最终包结果。
4. 用 SVC 白名单匹配证据解释“为何保留”，不能从 SVC 推导该材质在游戏运行时实际出现过。

## 4. 风险与不适用边界

- 参数化会让旧 keyword 状态失去控制功能；磁盘 keyword 与有效参数状态不能互相替代。
- 删除编译变体不等于移除所有自定义运行时效果；参数写入者、混合路径或旧场景配置可能仍会触发相近逻辑。
- 低档只屏蔽某个循环时，不能把“虚拟光”泛化成全部附加灯或全局背光。
- 结构断言、脚本编译、SVC 行数和单份构建日志都不能单独证明目标设备画面或运行时功能正确。

## 5. 验证与回退

- 抽查材质及其父材质的序列化属性、Tier 位、贴图和旧 keyword；按功能开关状态验证对应 Pass。
- 对所有被修改的 SubShader/Pass 做 Unity Shader 编译，并在固定场景中比较高低档和相关材质状态。
- 构建后核对剥离报告、SVC 白名单命中和目标 Player/Bundle；运行时效果与场景 Fog 单独确认。
- 如出现兼容差异，按项目范围恢复属性值、keyword/变体快照或单个 SubShader 路径，不扩大到其他 Shader。

## 来源

- [01a21166-764f-7f43-bacd-6bbb6db3faa3](../../../../VA_Worlk_memory/sessions/01a21166-764f-7f43-bacd-6bbb6db3faa3.md)
- [01a2119a-5d18-7522-b9f0-e44b27eeb6c7](../../../../VA_Worlk_memory/sessions/01a2119a-5d18-7522-b9f0-e44b27eeb6c7.md)
- [01a20c7d-9329-76b2-8555-e4bd0b49a9aa](../../../../VA_Worlk_memory/sessions/01a20c7d-9329-76b2-8555-e4bd0b49a9aa.md)
- [01a2121d-0661-7f33-a2e3-338d6a8d35ae](../../../../VA_Worlk_memory/sessions/01a2121d-0661-7f33-a2e3-338d6a8d35ae.md)

<!-- END automation:ta date:2026-11-25 layer:REFERENCE -->
