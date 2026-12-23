<!-- BEGIN automation:ta date:2026-12-15 layer:REFERENCE -->
# Blender 与 Unity 场景重建交付参考｜2026-12-15

> 类型：REFERENCE；适用范围：将可编辑 DCC 场景与渲染表现交付到目标 Unity/URP 工程。项目资产和工具版本见 AIHYS Profile；本参考记录流程经验，不保证目标工程兼容。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-15.md)、[AIHYS 项目证据](../../Profiles/AIHYS/CodexDaily/Development_Profile_2026-12-15.md)。依赖和证据引用[Unity 重建模块](../../README_Tech_UnityCaptureReconstructionRules.md) 的 `UCR-EVD-01`、`UCR-AST-01`、`UCR-ISO-01`、`UCR-VAL-01`。

## 1. 适用场景

需要同时交付可编辑的 Blender 源场景与可直接运行的 Unity URP 场景，并且目标工程已有用户内容或正在打开时使用。核心是保持源资产、目标引擎资源和渲染证据的来源关系，同时避免把 DCC 工程误当作 Unity 原生依赖。

## 2. 前提与依赖

先确认 Blender、Unity、URP、图形 API 与目标工程设置；固定参考机位、目标图像和需要支持的交互。列清输入模型、纹理、天空、声音及外部文件依赖。决定哪些必须转为 Unity 原生资产，哪些作为 DCC 源文件保留在交付目录。保留目标工程现有场景、设置和依赖。

## 3. 实现或排查步骤

1. 先让 DCC 工程达到可重开、可重渲的状态，检查贴图、HDR 和声音路径；若单独移动 `.blend`，同时检查外部 WAV 等依赖是否仍解析。
2. 转成 Unity 工程可独立引用的 Scene、Mesh、Material、Texture、Shader 和 Runtime 行为；避免把完整 DCC 工程直接放进 `Assets` 引发重复导入或额外依赖。
3. 在与目标 Unity/URP 配置一致的隔离副本中完成导入、编译与渲染，再仅复制目标场景和必要资源。记录实际资产数量、拓扑规模与缺失引用，而不是只交付生成脚本。
4. 使用同一组固定机位进行 DCC/Unity 视觉检查；之后另做 Play Mode 输入、相机移动、反射、音频、暂停/恢复/静音和构建测试。区分每种验证所证明的范围。
5. 交付包同时包含 Unity 原生资源、`.meta`、可编辑 DCC 源文件、其外置依赖、渲染图和简明操作方式；用清单或哈希核对复制前后闭包。

## 4. 风险与不适用边界

- DCC 图像匹配不能证明 Unity 场景的运行时输入、碰撞、音频或实时反射可用；单帧 render 也不能替代 Play Mode。
- 静态预计算 GI、离线天空与实时反射属于不同数据路径，不能笼统称为全部实时还原。
- 在隔离副本验证通过不代表用户已打开 Editor 已切换场景或设备性能通过；目标工程的资源导入还需核对引用。
- 纹理、音频与 HDR 的外部依赖可能在 `.blend` 移动后失效，压缩包完整性要在解压后重开验证。

## 5. 验证与回退

至少确认 DCC 工程重开无缺失、目标 Unity 资产引用有效、固定机位出图、交互在 Play Mode 可用、外置音频可访问，并记录是否构建过目标平台。部署前后对比文件清单与哈希；失败时移除本批新增场景目录即可回到原工程内容，保留源 `.blend` 与渲染图供对照。

来源：[AIHYS 场景会话](../../../../../VA_Worlk_memory/sessions/01a272fd-22ac-7f43-99f5-cc26335f6071.md)。本日会话报告了 Blender Cycles 和 Unity 多机位结果及 Play Mode/Windows 构建；本参考不代表本次重新执行这些验证。
<!-- END automation:ta date:2026-12-15 -->
