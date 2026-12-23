<!-- BEGIN automation:ta date:2026-12-11 layer:PROFILE -->
# ProjectACGMain2 分组调色运行合同与 Shader 接入｜2026-12-11

> 类型：PROFILE；目标为 `D:/work2025U3D/Valkyria/ProjectACGMain2/ProjectACG/Client`，会话内路径指向 URP `14.0.12`。会话文件头仍指向 C 盘 Bloom worktree，但当日消息明确在 Main2 工作；两者不可混用。本轮未读取工程源码或测试产物。

导航：[总览](../../../../Codex_Development_Digest_2026-12-11.md)、[Shader 参考](../../../references/CodexDaily/Development_Reference_2026-12-11.md)、[面板和烘焙工具 Profile](../../../../ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-12-11.md)。

## 1. 来源

[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) 的 836–885 落在本日窗口；排除交接摘要 838/850/862、仅图无文字 845，以及与 884 重复的 885。以下主取 848–884 的需求纠正、实现报告和说明，不读取图片。

## 2. 分组调色与全屏后处理的职责

- **项目事实/现象**：用户要场景/角色独立调色，最终移除“传统全屏后处理”“角色材质预调色”模式选项。会话最终报告面板固定材质分组调色，只留“仅角色”“仅场景”“角色与场景分别调色”三种生效范围。
- **根因**：旧面板混合了执行模式、作用范围与 LUT 来源，容易误选传统模式而看不到材质变化；新配置七项全关时仍可能切到 Tone-only，也是需修正的边界。
- **项目约束或修正**：两组七类效果独立启用，新配置默认全关；角色参数左侧覆盖勾选决定覆盖或继承，右侧启用开关决定效果模块是否应用。当前生效范围内全关时跳过材质调色并沿用原全屏后处理。
- **验证证据**：会话 854/856 报告全关旁路修正；881 报告最终模式简化及运行时、Editor、测试程序集编译通过。测试程序集可编译不等于测试已执行。
- **未验证项/回退**：旧配置迁移细节未完整给出，Inspector 及场景画面未实测；不能断言所有旧资产都已变成新模式。关闭分组功能的原画面恢复仍需实际确认。

“保留相机全屏后处理”在会话中的实际语义是是否叠加原 Volume 的全屏调色：关闭后，分组调色激活时全屏调色阶段只留公共 Tonemapping，Bloom 等仍由原相机/Volume 控制；开启则再叠加一次 Volume 调色。这不等于关闭相机 Post Processing。会话建议用户的独立分组需求保持该选项关闭。

## 3. 三种 LUT 来源与性能边界

| 来源策略 | 结果选择 | 参数与失配行为 | 成本说明 |
| --- | --- | --- | --- |
| `Realtime` | 参数变化后按需生成，稳定时复用缓存 | 实时参数驱动 | 拖动调参会增加生成工作，不是稳定时每帧重建 |
| `Baked Preferred` | 匹配时用离线 LUT | 颜色形状或资源失配回退实时；曝光、组强度仍可调 | 仍有匹配检查与必要的实时生成 |
| `Baked Locked` | 固定离线 LUT | 不响应实时形状与曝光修改；组强度仍可调；缺失时中性 | 避免实时生成，但当前仍有 CPU 参数解析与检查 |

- **项目事实/现象**：用户询问三种策略及关闭模块是否降低成本。会话说明 LUT 保存颜色变换形状，曝光和强度另存；Locked 使用烘焙曝光，不能将“曝光不必重烘”理解为 Locked 仍跟随实时曝光。
- **实现分析**：当前非中性材质调色为两次条带纹理采样加插值；烘焙主要节约生成成本，正常显示时三种策略的材质采样成本基本一致。七类模块合成一张 LUT，不因每启用一项就额外增加一次材质采样、Draw 或变体。
- **关闭边界**：部分模块关闭使用中性参数，共享生成器未逐项删除运算；生效范围内全部关闭才整体跳过生成和采样，但仍有 CPU 检查与 Shader 分支；仅曝光且其余颜色参数中性时可直接乘曝光系数而无需 LUT 采样。
- **锁定边界**：Locked 中单独关掉某模块不能从已烘焙纹理中去掉该效果；需回到实时调整后重烘。全部关闭仍触发整体跳过。
- **验证证据与未验证项**：这些是 884 的会话代码成本分析，885 是重复存档，不算第二份证据。没有手机 GPU 毫秒、温升或内存测量，不能量化性能收益。建议调试用实时、定稿后评估离线锁定，具体选择仍需目标设备验证。

## 4. 公共 HLSL 接入合同

- **项目事实/现象**：用户确认其他 Shader 是否只需 include 并调用。会话 877 说明当前工程的运行时生成、加载及资源绑定已存在。
- **项目约束或实现方式**：公共文件实际位于 `Packages/com.unity.render-pipelines.universal@14.0.12/ShaderLibrary/MaterialColorGrading.hlsl`；Shader 中通过包逻辑路径引用：

```hlsl
// 放在 URP Core.hlsl 等基础依赖之后。
// 示例来自会话；本轮未编译这段代码。
#include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/MaterialColorGrading.hlsl"

// 角色、怪物、枪械等跟随角色组；与下面场景组二选一。
color.rgb = ApplyMaterialColorGrading(color.rgb, 1.0);
// 场景组：
// color.rgb = ApplyMaterialColorGrading(color.rgb, 0.0);
```

- **调用顺序**：光照、自发光之后，雾、Tonemapping、Gamma 转换之前；输入线性 RGB，保留 Alpha。预乘透明在乘 Alpha 前调用。
- **覆盖范围**：实际使用的颜色 Pass/LOD 都要检查；需要跟随的描边也接入。ShadowCaster、DepthOnly 不需要该颜色变换。
- **属性依赖**：单纯跟随组无需增加材质属性；单材质禁用或独立 LUT 才需 `MaterialColorGradingProperties.hlsl` 和相应 Shader Properties。
- **职责边界**：include 负责分组选择、曝光与查表，七类效果由运行时生成或加载 LUT。移植其他工程不能只复制 include。
- **验证证据/未验证项**：这是会话报告的接口核对，未提供所有新接入 Shader 的实际编译、透明描边画面与移动端结果。若出现问题，先按有效 Pass/LOD 排查接入与调用顺序，保留原颜色路径作对照。

## 5. 证据、候选与回退

当天早期 856 的 Unity 编译缺少构建资产/引用循环，与后期 870/881 的程序集编译通过是不同阶段，不能将早期阻塞继续描述为最终全部无法编译，也不能把后期编译等同 GPU 烘焙成功。最终仍缺实际 GPU 烘焙、重载对照、主场景/透明效果与设备性能验收。

正式规则沿用 [Shader CORE](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `ORG-01`、`CMP-01`、`VAL-02`。全关旁路、仅曝光快速路径与 Locked 开关语义保留为当前项目合同及待验候选，不升级 CORE；回退时同时检查设置资产、运行时路由和 Shader 调用点，具体回退提交缺失。
<!-- END automation:ta date:2026-12-11 -->
