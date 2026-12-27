<!-- BEGIN automation:ta date:2026-12-24 layer:REFERENCE -->
# RendererFeature 迁移、渲染桥接与逐物体阴影参考

> 类型：REFERENCE；适用范围：Unity/URP 渲染入口迁移、热更与基础包边界、逐物体阴影优化；使用前提：必须以目标工程的程序集、RendererData、Shader Pass 和设备配置重新验证。

## 1. 适用场景

当渲染脚本需要整理目录、重新划分 AOT/基础包与 HotFix，或需要减少逐物体阴影的片元查找成本时使用。也适用于评估把多个 RendererFeature 统一接到热更桥接接口的方案。

## 2. 前提与依赖

先确认脚本实际编译程序集、所有 .asmdef/.asmref、序列化资源 GUID、RendererData 引用、RenderPassEvent 顺序和相机配置。目录位置不能单独证明程序集归属。质量档、相机类型、阴影接收者和 Shader Pass 必须列入验证矩阵。

## 3. 实现或排查步骤

1. **冻结资源身份。** 移动脚本时保留原 .meta GUID，逐项回查 RendererData、Prefab、Scene 和脚本引用。需要归入某个既有程序集时才使用指向它的 .asmref。若目标目录按默认 Assembly-CSharp 编译，应移除不必要的 .asmref。Assembly-CSharp 仍是基础包程序集，不能因此获得 HotFix 能力。
2. **分离入口与状态。** 让基础包保留 RendererFeature、契约和必须在启动阶段使用的组件，热更只传递参数、注册对象和生命周期状态。统一桥接接口应先覆盖注册、启用、相机上下文、清理和错误回退，再逐个接入现有效果。
3. **保持渲染契约。** 迁移时锁定 Pass 顺序、RenderPassEvent、材质参数、RT/Buffer 生命周期、每相机清理和质量档开关。不同 RendererData 不能被统一入口强行开启，否则可能重复绘制、漏绘制或污染下一台相机。
4. **评估 PCF 方案。** 运行时质量参数可避免新增变体，但每个片元仍按质量分支执行。若改用 _PCF_LOW/_PCF_MEDIUM/_PCF_HIGH 等编译期选择，环境投影与自阴影独立配置时需要 3×3=9 组质量组合，实际总数还会乘同一 Pass 的其他关键字并受剥离影响。Receiver ID 在 CPU 侧映射到数组 slot 可消除 Shader 逐项扫描，不增加 Shader 变体。按角色/枪械分组可跳过无关投影，但命中的投影仍要采样和合并。
5. **先查运行时选择。** 抓帧或无阴影画面先确认当前相机选择的 RendererData 是否挂载目标 Feature，再检查 Pass 是否执行、资源是否生成、材质是否采样。角色 Forward 正常不代表 Shadow、Depth、Outline 或后处理消费者完整。
6. **建立分层验证。** 先做源码/序列化检查，再做 Unity 编译、Frame Debugger/RenderDoc、固定场景画面和目标设备 GPU 时间。把“Feature 缺失”“Pass 未执行”“采样结果错误”分开记录，避免用 Shader 修改掩盖 Renderer 配置问题。

## 4. 风险与不适用边界

目录整理不能把基础包脚本变成 HotFix。.asmref 可能改变程序集身份并影响 Unity 生成的工程文件。统一桥接若忽略 RendererData 差异、Pass 顺序或清理协议，会造成跨相机残留和画面回归。编译期 PCF 可能增加构建时间、包体和变体审查成本；CPU 映射若未处理对象重建、ID 冲突和缺失回退，会采到错误阴影。静态抓帧线索不能替代 Unity 编译和真机验证。

## 5. 验证与回退

保留移动前的路径、GUID、程序集和 RendererData 清单。新旧版本用同一材质、相机、质量档和帧序列对照。若 Unity 刷新后程序集、资源引用或画面不一致，先恢复旧目录/.asmref 状态，再按单个入口迁移。若变体数或设备 GPU 时间超出预算，回退到运行时质量选择和 CPU 映射的独立优化。

## 6. 来源

- [01a279d2-978d-7062-9828-73766e90ec5f](../../../../VA_Worlk_memory/sessions/01a279d2-978d-7062-9828-73766e90ec5f.md)
- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a2a6b6-3bfb-7591-84ff-e119d609e073](../../../../VA_Worlk_memory/sessions/01a2a6b6-3bfb-7591-84ff-e119d609e073.md)
<!-- END automation:ta date:2026-12-24 layer:REFERENCE -->
