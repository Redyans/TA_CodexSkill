<!-- BEGIN automation:ta date:2026-12-01 layer:PROFILE -->
# ProjectACGMain 渲染与 Shader 记录｜2026-12-01

> 类型：PROFILE；项目目录：`D:/work2025U3D/Valkyria/ProjectACGMain/ProjectACG/Client`。下列事实仅来自指定 sessions 的 12 月 1 日消息；本次未读取工程源码、包、日志或测试产物。编译、设备、像素与文件检查结果均标记为会话报告。可迁移做法见 [渲染与资源恢复方法参考](../../../references/CodexDaily/Development_Reference_2026-12-01.md)；规则引用 [Shader 模块入口](../../../README_Tech_URPShaderDevelopmentRules.md) 的 `CMP-01`、`ARC-03`、`ARC-04`、`ORG-03`、`WRK-01`、`VAL-01`、`VAL-02`、`EVO-01`。

## 1. Pixel 10 GLES3 手机天空黑色与远深度修正

来源：[01a22d1a-307f-7800-bca5-53dde0725a94](../../../../../VA_Worlk_memory/sessions/01a22d1a-307f-7800-bca5-53dde0725a94.md)，消息 4–18，00:01–01:05；跨日会话只纳入窗口内消息。

**项目事实/现象**：用户反馈战斗场景手机天空底色大面积黑色、部分星云仍可见。会话报告通过 ADB 确认 Pixel 10 实际使用 OpenGLES3（OpenGL ES 3.2），GPU 为 PowerVR D-Series；场景为 `Map_ACG_A2C2L4_port3D`，实际 Renderer 为 `URP-Battle-High`。安装包内天空 Shader、材质、白天贴图和 GLES 编译程序存在，`_LerpVal = 0`。天空网格原始半径约 197，缩放约 `(500, 400, 500)`，位置 Y 约 23000，顶点距原点约 9.6 万单位；场景相机 Far Clip 为 5000。Shader 顶点路径直接将网格位置变换到裁剪空间，并依赖 `ZClip Off`。

**根因**：会话判断为高可信原因候选：天空几何显著超出 Far Clip，GLES3 路径未可靠保留依赖 `ZClip Off` 的绘制，天空底层被裁剪后露出黑色。设备/API/资源/几何信息是会话报告的直接检查结果；“裁剪导致黑天空”仍需修复后同机 A/B 确认，不能记为已验证根因。

**项目约束或修正**：最小改动是在顶点函数保留原投影和雾计算，先执行 `ComputeFogFactor(o.posCS.z)`，再将 `o.posCS.z` 设为 `UNITY_RAW_FAR_CLIP_VALUE * o.posCS.w`。会话称材质残留的 `_ForceFarDepth` 字段未被该 Shader 使用；单改材质值不会生效。用户反馈不小心回退后，会话报告重新恢复同一深度行，差异检查通过，未提交 Git。

**验证证据**：修改和恢复的差异/代码顺序检查为会话报告；手机、Bundle 与 GLES 路径检查也来自会话。日报没有独立复查设备或代码。

**未验证项/回退**：修改后未完成 Unity 编译、Android Shader 资源重建、手机安装更新或同机画面验收。仍需在同一关卡和 API 下确认天空恢复、建筑遮挡、雾和云层顺序；本地修复不会自动更新手机安装资源。若排序回归，回退单点深度写入并复核 Far Clip、天空网格和 Pass 深度状态。

## 2. Chara_SkinTights_V2 融合实现、预设和源码恢复

来源：[01a22dc2-c011-7f52-b70d-84c40878374a](../../../../../VA_Worlk_memory/sessions/01a22dc2-c011-7f52-b70d-84c40878374a.md)，消息 2–33（排除仓库指令注入消息 23），02:41–04:41。

**项目事实/现象**：会话报告在 ProjectACGMain 基于 `Chara_Skin_V2` 新增 `Valkyria/Chara/Chara_SkinTights_V2`，保留原 Skin 185 个属性、肤色 LUT、法线、Ramp、光照/阴影和角色特效流程；新增丝袜控制不增加 Shader Keyword。丝袜遮罩通道约定为 R 作用范围、G 拉伸、B 厚度、A 印花；遮罩导入关闭 sRGB，建议开启 Mip Maps；黑遮罩保持原皮肤效果。丝袜在原漫反射/环境光之后参与着色，并取代丝袜区域的皮肤高光以避免高光叠加。

**根因**：第一阶段没有报告功能根因。后续用户反馈像是回退；会话检查发现五套材质仍在且哈希与先前版本一致，但主 Shader、Bindings HLSL、丝袜计算 HLSL 及其 `.meta` 缺失，材质仍引用原 Shader GUID。此前源码处于 Git 未跟踪状态；Git 无跟踪/提交记录，不能确定删除原因。Main2 中也没有该 Shader，先前实现位于 Main。

**项目约束或修正**：从隔离验证副本恢复三个源码文件及对应 `.meta`，保留原 Shader GUID，检查材质引用；会话报告六个文件哈希和验证副本一致，五套材质未改动。预设为薄黑丝、标准黑丝、厚黑袜、肤色丝袜、亮面黑丝；预览使用同一简化腿部模型、肤色和灯光，五套材质使用全覆盖遮罩。正式角色需换成实际范围遮罩并恢复对应皮肤贴图、法线和 MixMap。会话指出后续清理未跟踪文件时需保留这组依赖资产。

**验证证据**：会话报告在隔离 Unity 2022.3.62f3 / D3D11 环境下，32 组前向关键字组合与 5 个辅助 Pass 编译通过；黑遮罩/关闭丝袜与原 Skin 的像素对比、半强度混合、厚度/拉伸/印花通道、网纹淡出与极值检查通过，并生成五套材质的测试渲染图。恢复阶段只报告六个文件哈希和材质引用检查通过，未报告重新编译。

**未验证项/回退**：正式角色遮罩边界、材质参数、真实场景光照、恢复后导入、Android/iOS 性能尚未验证；公共 HLSL 有编译警告。隔离测试不能代替恢复后重新编译和正式角色验收。会话还报告整仓资源门禁因 5 个无关既有 `.meta` GUID 变化未通过。缺失原因未知；若 Shader 显示 Missing，可先 Reimport，出现回归时从匹配版本恢复源码与原 GUID `.meta`。

## 3. LambertOutline 顶点外扩与透明队列接入

来源：[01a23136-6d78-7b70-9516-46f2f52ae5f3](../../../../../VA_Worlk_memory/sessions/01a23136-6d78-7b70-9516-46f2f52ae5f3.md)，消息 1–39（消息 40 与 39 为重复末尾回答），18:48–20:45。

**项目事实/现象**：会话报告工程为 Unity 2022.3.62f3、URP 14.0.12，目标 Shader 为 `Valkyria/Scene/LambertOutline`。原描边沿模型/世界法线顶点外扩；属性名虽为 `_OutlineWidthPixels`，原始实现按 `0.01` 缩放成世界空间距离。用户观察到模型不同边缘宽度不一致，且材质切到透明后描边消失。

**根因**：宽度不均来自模型法线外扩并非屏幕轮廓的垂直等距偏移。将长度按屏幕像素换算并没有改变偏移方向，仍不能保证视觉等宽。透明描边消失的会话检查结果为：材质进入 Transparent 队列，而 Lobby Outline Feature 仅筛 Opaque；描边输出 Alpha 还乘了模型 `_Alpha`。这是透明绘制路径/Alpha 耦合，不代表透明模型无法描边。

**项目约束或修正**：尝试过裁剪空间按像素换算顶点偏移，但用户反馈仍不等宽；会话明确承认该方案不满足视觉等宽。Mask 屏幕扩张仅为分析建议，未实现。用户明确要求保留顶点外扩并让半透明模式显示后，新增透明专用描边 Pass：透明主体后绘制，线条 Alpha 独立于模型 `_Alpha`，沿用 Stencil 排除主体内部，并仅匹配 `LambertTransparentOutline` 标签。会话报告接入 Battle High/Mid/Ultra 与 Lobby HighFidelity/Low/Mid/Ultra 共 7 个 Renderer 配置，保留各自 Layer 筛选；补齐 `m_RendererFeatures` 登记和 fileID 映射。

**验证证据**：会话报告静态检查确认 7 个 Renderer 的序列化引用/子资源登记、Layer 和专用标签匹配有效，`git diff --check` 通过。自动审批曾拒绝共享 Renderer 修改；之后用户确认明确的 7 个 Renderer 范围并完成接入。Unity 批处理导入因许可证服务连接失败而退出，因此没有 Unity 编译或画面结果。

**未验证项/回退**：透明描边最终视觉、Stencil 内外、遮挡排序和实际构建未验证；顶点外扩的视觉等宽问题仍未解决。若后续改为屏幕 Mask，应另行实现并验证选中目标 Renderer 输入，不要把当前 Pass 当作等宽实现。回退透明功能需同步撤下 7 个 Renderer 的子资源映射与 Shader 专用 Pass，保留既有不透明描边。
<!-- END automation:ta date:2026-12-01 layer:PROFILE -->
*** Add File: G:/Connect/ConnectDocs/Doc/Resume/作品/工程/Codex/规则/TA_DevelopmentRules/TA_CodexSkill/TA_DevelopmentRules/ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-12-01.md.meta
fileFormatVersion: 2
guid: 21bd1f42ab1949d89450e9dd9d5cccf0
TextScriptImporter:
  externalObjects: {}
  userData:
  assetBundleName:
  assetBundleVariant:
