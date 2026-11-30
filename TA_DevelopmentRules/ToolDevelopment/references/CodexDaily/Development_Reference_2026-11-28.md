<!-- BEGIN automation:ta date:2026-11-28 layer:REFERENCE -->
# Unity/移动构建与调试工具链参考｜2026-11-28

> 类型：REFERENCE；适用范围：连接 Android 模拟器、采集 Memory Profiler、追踪 Shader 变体、获取 iOS 崩溃报告，以及确认源贴图进入移动构建。使用前须按目标 Unity 版本、设备、构建脚本和资源系统重新验证。
> 既有边界见 [ToolDevelopment](../../README_Tech_TAToolDevelopmentRules.md) 的 `TOOL-DOC-03`、`TOOL-CMP-01`、`TOOL-VAL-*`；Shader 变体判断补充见 [Shader REFERENCE](../../../ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-28.md)。

## 1. 适用场景

- Unity Memory Profiler 需要连接 MuMu/Android 设备，或设备已被 ADB 识别但没有出现在可采集目标中。
- 需要让项目工具只打印指定 Shader 的保留变体和剔除原因。
- 需要在未发布的 iOS 游戏上取得 `.ips` 崩溃报告，并判断 Windows 与 Mac 的工具边界。
- 需要确认 PSD 等源贴图是否会以导入后的纹理形式进入 AB 并在手机上显示。

## 2. 前提与依赖

- Android 侧使用与 Unity 编辑器一致的 embedded ADB；模拟器必须开启调试端口，Memory Profiler 目标还要求设备上运行带 `Development Build` 的 Unity 游戏。
- Shader 日志工具需要启用追踪器、设置 Shader 名称/对象和独立文本输出；构建缓存可能不触发新的编译回调。
- iOS 崩溃符号化依赖与构建版本匹配的 `.ips` 和 dSYM；设备日志获取可以不发布，但完整 Xcode 调试需要 Mac。
- 源格式能否被 Unity 导入，不等于资源系统会自动分配 AB；必须检查 AssetBundle/Addressables/YooAsset 等实际收录规则和平台纹理覆盖。

## 3. 实现或排查步骤

### 3.1 MuMu 与 Memory Profiler

1. 用 Unity embedded ADB 执行 `adb devices -l`，先确认设备序列号、状态和型号。
2. 若列表为空但 MuMu 端口监听，执行 `adb connect 127.0.0.1:7555`，再重新检查 `devices -l`。
3. 在 Memory Profiler 的 `Local → Devices` 选择已连接设备；不要把 Direct Connection 的 IP 当成 ADB 设备。
4. 若设备已连接但菜单仍只有 Editor，先在模拟器内启动带 `Development Build` 的游戏，再刷新目标列表。
5. 出现主线程忙碌/快照读取提示时，先观察 Unity 进程内存和 CPU、Editor.log 及快照大小；大型快照可能仍在处理，无法仅凭等待时长判断完成。取消或结束进程前先保护未保存状态。

### 3.2 指定 Shader 变体日志

1. 在项目工具菜单打开 `TA_Tools → TA → Shader变体日志追踪器`，启用追踪器。
2. 拖入 Shader 对象或输入完整 Shader 名称，移除无关项；名称筛选为包含匹配且不区分大小写。
3. 启用“同时写入独立 txt 文件”，构建后读取 `Client/Logs/ShaderVariantReports/ShaderVariantBuild.txt` 和 `ShaderVariantStripping.txt`。
4. 远程 Jenkins/batchmode 需要同步配置资产并设置 `SHADER_VARIANT_LOG_TRACKER=1`；命中构建缓存时可能没有新的回调记录。
5. 把收集 JSON、保留日志、剔除日志和最终包体分别记录，避免把收集到的 Shader 误报成已进入 Player。

### 3.3 iOS 崩溃报告

1. 真机可从 iPhone/iPad 的“设置 → 隐私与安全性 → 分析与改进 → 分析数据”导出游戏相关 `.ips`；`JetsamEvent` 更常表示内存压力终止，不等于应用主动崩溃。
2. 连接 Mac 后在 Xcode `Window → Devices and Simulators → View Device Logs` 查找设备报告；用 Xcode 直接运行时同时查看 Debug console 和调用栈。
3. 已发布应用可以从 App Store Connect 获取崩溃统计；未发布应用仍可从开发设备取日志。
4. 用匹配构建的 dSYM 对地址做符号化。Windows 可以接收和初步阅读 `.ips`，但不能运行 Xcode，完整设备调试和常规符号化仍需 Mac/Xcode。

### 3.4 PSD 与移动 AB

1. Unity 会把 PSD 导入成 `Texture2D`/平台纹理，AB 中应是处理后的纹理数据，手机不需要解析 PSD 源文件。
2. 检查 TextureImporter 的 Android/iPhone 最大尺寸、压缩格式、颜色空间和 Alpha；再检查实际 AB 构建流程是否给资源分配包名。
3. 用构建清单或资源系统报告确认纹理进入目标 AB，并在手机上检查材质引用、纹理格式和运行时加载路径；仅看到 `.meta` 中 `assetBundleName` 为空不能证明或否定其他收录方式。

## 4. 风险与不适用边界

- ADB `device` 状态只证明调试连接，不证明 Memory Profiler 能附加到运行中的 Unity Player；没有 Development Build 或游戏未启动时目标可能不出现。
- Shader 日志只有在编译回调真正触发时才会更新；缓存命中、筛选配置错误和目标 Shader 未出现在报告中都可能造成空结果。
- `.ips` 未配对 dSYM 时只能做崩溃类型和线程线索分析；不要把地址直接当作源代码位置。
- PSD 可导入不代表贴图尺寸、格式、AB 分配和材质引用正确；源文件和构建产物的责任边界要分开检查。

## 5. 验证与回退

- 保存 `adb devices -l`、连接命令、设备/Player 版本、Memory Profiler 采集结果和 Unity 日志；失败时先恢复设备连接，再判断采集器或快照问题。
- Shader 日志至少确认目标 Shader 出现在 Build/Stripping 文件，并以同一构建编号的包体或运行时资源回读为最终证据。
- iOS 记录设备型号、崩溃时间、构建号、`.ips` 和 dSYM 配对关系；缺少符号文件时保留原始报告，不覆盖或猜测地址。
- 贴图导入或 AB 配置回退只恢复目标资源的导入/收录设置，保留源 PSD 和其他平台覆盖；重新构建后再验证手机加载。

## 来源

- [01a22002-4212-7c61-a86a-3cf0dc021043](../../../../VA_Worlk_memory/sessions/01a22002-4212-7c61-a86a-3cf0dc021043.md)
- [01a22128-9716-7c50-874e-830a5934e58f](../../../../VA_Worlk_memory/sessions/01a22128-9716-7c50-874e-830a5934e58f.md)
- [01a2219f-1665-7ea3-845c-613d86d14977](../../../../VA_Worlk_memory/sessions/01a2219f-1665-7ea3-845c-613d86d14977.md)
- [01a22225-e986-7b70-8831-6de71586f512](../../../../VA_Worlk_memory/sessions/01a22225-e986-7b70-8831-6de71586f512.md)

<!-- END automation:ta date:2026-11-28 layer:REFERENCE -->
