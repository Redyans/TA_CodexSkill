<!-- BEGIN automation:ta date:2026-12-22 layer:REFERENCE -->
# Shader 直采、阴影时序与变体覆盖参考｜2026-12-22

> 类型：REFERENCE；适用场景：把屏幕空间阴影合成迁移为 Atlas 直采，或排查 URP 变体剔除与阴影时序。使用前按目标项目的 Shader、RendererFeature、平台和材质消费者重新验证。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-22.md)、[ProjectACGMain Profile](../../Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-22.md)、[Shader 入口](../../README_Tech_URPShaderDevelopmentRules.md)。

## 1. 适用场景

阴影由角色/物体 Atlas 生成，再通过屏幕空间 RT 合成时，需要评估环境投影和自阴影是否能由场景或角色材质直接采样，以减少相机分辨率 RT、全屏合成和 Receiver ID 绘制；也适用于热更画质配置改变后 Forward 变体被剔除的排查。

## 2. 前提与依赖

先列出 Atlas、Tile/矩阵、PCF、强度、原始/最终通道、Receiver ID、场景 Forward、角色/Gun/Monster helper、Timeline 和 `CharacterLightData`。同时记录 `RenderPassEvent`、Depth/CopyDepth、MSAA、RendererData 和目标图形 API。构建时参与变体收集的管线资产与运行时热更管线资产要分开看。

## 3. 实现或排查步骤

1. 以旧屏幕合成路径为数学基线，分别记录环境投影、自阴影、角色/枪械通道和多投射器合并运算；旧路径使用的 `BlendOp Min`、ID 过滤和强度控制必须逐项复刻。
2. 只有所有消费者都能取得相同 Atlas 绑定、矩阵、Tile、PCF 和接收对象数据时才移除 `_ScreenSpaceShadowMap`。场景采样环境 Atlas；角色按接收 ID 采样匹配自阴影切片。不要只替换纹理名。
3. 对比时序：若地面 Forward 在当前阴影生成前执行，读取屏幕阴影图会得到上一帧；移到预通道后可能增加整场景 DepthOnly。用 Frame Debugger 对比实际 Draw 范围后再决策。
4. 后处理 Mask 可以表达类别，但通常不能区分每个角色的 Receiver ID，且生成时机可能晚于阴影合成，不能直接替代自阴影 ID。
5. 对新增 Atlas 绑定做 GLES3/Vulkan/Metal 真实变体编译，检查纹理槽、比较采样器和关键字。采样器可复用不等于所有变体纹理槽足够。
6. 变体排查时让 Project Settings 的 Low 管线资产覆盖低配状态，同时保持原高档 Bootstrap 的灯光/阴影。运行时热更的 `URP-Lobby-Low.asset` 无法补回已剔除变体；低档副本只作为构建收集输入。

## 4. 风险与不适用边界

省掉相机 RT 可能换来 Forward 每像素多次 Atlas/PCF 采样；带宽收益和 ALU/纹理成本必须分别测量。关闭 Receiver ID 只适用于自阴影关闭且角色材质明确跳过逐物体阴影的路径。直接把阴影压暗到 `CameraColor` 会改变高光、自发光和间接光的作用位置。离线 Shader 指令、Mali 周期或 RGA ISA 是静态指标，不是单 Shader 毫秒数；失败项应写 `unavailable`。

## 5. 验证与回退

固定场景、相机、灯光、质量、时间、材质和角色数量做 A/B；比较阴影边缘、重叠投射器、角色/枪械隔离、移动镜头和切镜，记录 Draw、RT、GPU 时间、变体和设备 API。任何未解释差异都回退到同一套旧 Shader、RendererData 和资源包。

## 6. 来源

- [01a2978c-afee-7751-b6cb-06d82ac8aaae](../../../../VA_Worlk_memory/sessions/01a2978c-afee-7751-b6cb-06d82ac8aaae.md)
- [01a29c71-caec-7ba0-8ff3-cf69a6b9eb5e](../../../../VA_Worlk_memory/sessions/01a29c71-caec-7ba0-8ff3-cf69a6b9eb5e.md)
- [01a28734-7a71-7340-a19c-46d9584804de](../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)
<!-- END automation:ta date:2026-12-22 layer:REFERENCE -->
