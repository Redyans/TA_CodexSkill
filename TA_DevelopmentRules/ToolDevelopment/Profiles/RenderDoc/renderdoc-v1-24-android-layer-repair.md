# RenderDoc 1.24 Android 层修复与独立交付总结

本文属于 PROFILE，记录 2026-12-18 这次 ProjectACG 手机抓帧排查中的源码修正、构建、产物和证据。跨项目方法见 [RenderDoc Android 抓帧修复与工具接入经验参考](../../references/renderdoc-android-capture-repair-and-integration.md)。

## 1. 目标与当前结论

目标是交付一份独立 RenderDoc，让用户后续通过桌面 GUI 连接手机并调查游戏黑屏。

- 已生成独立桌面包，包含重新编译的 Windows x64 核心库和此前编译的 Android arm64 实验组件。
- 已有 Pixel OpenGLES 和 Sony Vulkan 捕获文件，Pixel 的一次捕获完成过桌面与同设备回放。
- 最终桌面整包未启动，GUI 与新核心库的兼容性、自动安装 helper 和完整 GUI 抓帧流程待验。
- EGLImage 与外部纹理支持仍有缺口，当前交付保持实验版定位。
- 用户已明确游戏内黑屏需要通过抓帧分析。启动层缺陷与游戏场景问题分别追踪，游戏黑屏根因尚未在本次工作中闭环。

用户最后要求只编译打包，停止验证，设备由其他人使用。此后没有运行 RenderDoc、ADB 或操作手机。本总结只读取现存文件和源码，不新增设备测试。

## 2. 环境、版本与关键入口

### 2.1 组件身份

| 项目 | 本次记录 |
| --- | --- |
| RenderDoc 基线 | `1.24`，commit `f3fd33defb742eef867665648a76387865d86ba5` |
| 目标应用 | `com.xverse.projectacg/com.unity3d.player.UnityPlayerActivity` |
| Pixel | Pixel 10，PowerVR D-Series DXT-48-1536，实际捕获为 OpenGLES |
| Sony | XQ-FE72，Adreno 710，实际捕获为 Vulkan |
| 修复阶段 helper | `org.renderdocfix.renderdoccmd.arm64` |
| 最终实验 helper | `org.renderdocexperiment.renderdoccmd.arm64` |
| 交付 ABI | 仅 `arm64-v8a`，目标应用 ABI 需可被识别 |
| 设计使用路径 | Android 10 及以上的原生 GPU 调试层 |
| helper target SDK | `34`，构建缓存中的 `ANDROID_PLATFORM` 为 `android-23`，二者含义不同 |

源码目录是独立复制的源码树，没有 Git 元数据。基线 commit 用于识别上游版本，补丁和产物哈希用于识别本次改造，不能把 commit 相同理解为内容完全相同。

### 2.2 本机路径索引

| 用途 | 路径 |
| --- | --- |
| 独立交付目录 | `C:\Users\admin\Desktop\RenderDoc-1.24-Android-Experimental-20261218` |
| 打开入口 | 上述目录内的 `qrenderdoc.exe` |
| 使用与风险说明 | 上述目录内的 `使用说明.txt` |
| 最终实验源码 | `C:\Users\admin\AppData\Local\Temp\renderdoc-src-1.24-capture-experiment` |
| Android 构建目录 | `C:\Users\admin\AppData\Local\Temp\renderdoc-src-1.24-capture-experiment-build` |
| Windows 构建日志 | `C:\Users\admin\AppData\Local\Temp\renderdoc-experiment-win-build.log` |
| 原版桌面目录 | `G:\Connect\Working-Software\PortableApps\PortableApps\RenderDoc_1.24_64` |

本次证据根目录在下方，后续表格中的证据文件名均相对此目录。

```text
C:\Users\admin\.codex\visualizations\2026\12\18\01a28734-7a71-7340-a19c-46d9584804de
```

| 相对位置 | 内容 |
| --- | --- |
| `renderdoc-v1.24-source` | 启动修复阶段的源码参考 |
| `RenderDoc-Pixel10-Repair/renderdoc-1.24-fix.patch` | 启动修复阶段相对于基线的补丁 |
| `RenderDoc-Pixel10-Repair/artifact-manifest.json` | 启动修复 helper 的身份与哈希 |
| `RenderDoc-Pixel10-Capture-Experiment/experiment-relative-to-repair.patch` | 抓帧实验相对于修复参考的增量补丁 |
| `RenderDoc-Pixel10-Capture-Experiment/org.renderdocexperiment.renderdoccmd.arm64.apk` | 抓帧实验 Android APK |

临时源码和构建路径存在被系统清理的风险。本总结没有搬迁源码、APK、RDC 或日志，也没有生成覆盖最终桌面集成全部差异的新补丁。重建时以最终源码树和本文件的改动清单共同核对。

## 3. 故障归因与修复经验

### 3.1 启动阶段的 Hook 重入

早期 Pixel 加载原层后停在启动黑屏。线程栈、函数地址和映射调查定位到 GLES 下一层函数指针被后续平台分发入口覆盖，引起再次进入 RenderDoc Hook。

修正在 `renderdoc/driver/gl/gl_hooks.cpp` 的 `HookedGetProcAddress` 内。`CheckUnsupported` 只在 `unsupported_real_*` 尚未初始化时写入，保留 Android GLES 层初始化获得的下一层地址。

证据保存在 `pixel10-black-render-thread.txt`、`pixel10-black-function-pointer.txt`、`pixel10-trampoline-proof.txt` 和 `pixel10-trampoline-proof-2.txt`。修复阶段曾观察到游戏通过启动阶段并显示大厅，范围限于当时设备、组件和场景。

### 3.2 无配置 EGL context

`renderdoc/driver/gl/egl_hooks.cpp` 增加 `ReadConfigParameters`，处理 `EGL_KHR_no_config_context` 允许的空 config。

- 创建 context 时初始化 framebuffer 参数，跳过对空 config 的属性查询。
- 当前 surface 有效时，通过 `EGL_CONFIG_ID` 解析对应配置并读取参数。
- 无配置 context 每次按当前 surface 解析，避免错误固定到某一 surface。
- 检查查询结果，初始化尺寸和采样数，并在 context 销毁时清理配置记录。

该项补齐上下文兼容路径，不能单独用于解释游戏内的场景黑屏。

### 3.3 登录视频导致捕获持续禁用

启动视频使用 `glEGLImageTargetTexture2DOES` 和 `GL_TEXTURE_EXTERNAL_OES`。原修复包保留不支持 API 的保护，因此能继续启动，但捕获仍被禁用。视频结束后，该进程的禁用状态仍可能存在。

修复阶段还把 `SetDriverUnsupportedMessage` 的 driver 从固定 `OpenGL` 改成 `GetDriverType()`。这是状态归属修正，当时的远程支持提示仍不能证明抓帧可用。

抓帧实验只对 `glEGLImageTargetTexture2DOES` 做有限放行，并增加外部纹理的独立跟踪槽位和映射。它支持继续调查场景，尚未实现完整的外部图像内容序列化与回放。

### 3.4 脚本修复与 GUI 的组件选择不一致

脚本临时选择修复 helper 后，如果原版桌面核心重新配置设备，下一次启动可能回到旧层。曾经在抓帧后恢复原 helper，导致后续登录重新进入早期黑屏，之后已切回实验 helper。

因此最终桌面核心同步使用实验 package base，保留原版安装，并将 helper 发现、安装、版本比较和启动连成同一条路径。恢复动作需要符合用户下一次启动的预期，不能默认切回原层。

## 4. 源码改动地图

以下路径均相对于最终实验源码目录。

| 层次 | 文件与主要符号 | 修改目的 |
| --- | --- | --- |
| 启动 Hook | `renderdoc/driver/gl/gl_hooks.cpp`，`HookedGetProcAddress` | 保留最初下一层地址，避免平台 trampoline 回入 |
| EGL context | `renderdoc/driver/gl/egl_hooks.cpp`，`ReadConfigParameters`、`RefreshWindowParameters` | 空 config、surface 参数和销毁清理 |
| 不支持状态 | `renderdoc/driver/gl/gl_driver.cpp`，`UseUnusedSupportedFunction` | 按实际 driver 记录原因 |
| 实验纹理跟踪 | `renderdoc/driver/gl/gl_driver.h`、`gl_common.cpp`、`gl_resources.cpp` | 纹理槽位从 11 扩至 12，外部 target 使用索引 11，补充 binding 映射 |
| 实验调用与诊断 | `renderdoc/driver/gl/gl_dispatch_table_defs.h`、`gl_hooks.cpp`、`wrappers/gl_texture_funcs.cpp`，以及 `egl_hooks.cpp` | 有限放行与 `RDOCPROBE` context、share group、纹理生命周期日志 |
| Android 包构建 | `renderdoccmd/CMakeLists.txt`、`renderdoccmd/android/AndroidManifest.xml` | 可配置包名与 target SDK，生成路径和构建依赖同步 |
| 桌面包身份 | `renderdoc/common/globalconfig.h`，`RENDERDOC_ANDROID_PACKAGE_BASE` | 使用 `org.renderdocexperiment.renderdoccmd` |
| 桌面安装与启动 | `renderdoc/android/android.cpp` | Android API 30+ 安装重试保留 `--force-queryable`，隐藏实验 helper，拒绝非 arm64 或无法识别的应用 ABI |
| 桌面架构枚举 | `renderdoc/android/android_utils.cpp`，`GetSupportedABIs` | 对应仅提供 arm64 APK 的交付范围 |
| Windows 构建兼容 | `renderdoc/renderdoc.vcxproj`，QuadOverdraw DXC 命令 | 对该命令显式指定 `-HV 2018` |

实验补丁相对于启动修复参考涉及七个文件。它没有包含最终桌面侧的全部集成改动，也不能直接作为纯上游源码的一步补丁。`experiment-relative-to-repair.patch` 的补丁头含 Windows 绝对路径，文件名中的 relative 表示比较基线。迁移时先把补丁头路径规范化到目标源码根目录，检查基线和应用预检结果，再执行补丁应用。

## 5. 编译与独立打包记录

### 5.1 Android 构建

使用 Unity `2022.3.62f3` 附带的 SDK、NDK 和 OpenJDK，配合 CMake 与 Ninja。缓存记录 `Release`、`arm64-v8a`、`BUILD_ANDROID=ON`、GLES 与 Vulkan 开启，Qt GUI 与 Python 模块关闭。

下面是按已有缓存整理的重建命令，编写总结时没有重新执行。在长期维护目录重建前，应先迁移并核对源码以及 host 编译器包装脚本。

```powershell
$source = 'C:\Users\admin\AppData\Local\Temp\renderdoc-src-1.24-capture-experiment'
$build = 'C:\Users\admin\AppData\Local\Temp\renderdoc-src-1.24-capture-experiment-build'
$androidTools = 'C:\Program Files\Unity\Hub\Editor\2022.3.62f3\Editor\Data\PlaybackEngines\AndroidPlayer'
$env:JAVA_HOME = Join-Path $androidTools 'OpenJDK'
$env:ANDROID_HOME = Join-Path $androidTools 'SDK'
$env:ANDROID_NDK_HOME = Join-Path $androidTools 'NDK'
& 'C:\Program Files\CMake\bin\cmake.exe' -S $source -B $build -G Ninja `
  '-DCMAKE_MAKE_PROGRAM=C:/Tools/ninja/ninja.exe' `
  '-DBUILD_ANDROID=ON' '-DCMAKE_BUILD_TYPE=Release' `
  '-DANDROID_ABI=arm64-v8a' '-DANDROID_PLATFORM=android-23' `
  '-DENABLE_QRENDERDOC=OFF' '-DENABLE_PYRENDERDOC=OFF' `
  '-DRENDERDOC_ANDROID_PACKAGE_NAME=org.renderdocexperiment.renderdoccmd.arm64' `
  '-DRENDERDOC_ANDROID_TARGET_SDK=34' `
  '-DHOST_NATIVE_CPP_COMPILER=C:/Users/admin/AppData/Local/Temp/renderdoc-host-c++.cmd'
& 'C:\Program Files\CMake\bin\cmake.exe' --build $build --target apk
```

`renderdoc-host-c++.cmd` 使用 VS2022 的 `VsDevCmd.bat` 初始化本机 x64 编译环境，再将 `include-bin` 生成器编译为 Windows 程序。该 host 工具与 Android SO 使用不同编译器。重建后的输出需要重新确认签名与哈希，不能直接沿用本次校验值。

### 5.2 Windows 核心与 GUI 复用

本次使用 Visual Studio 2022 Build Tools、v143、Windows x64 Release。构建日志记录了 MSVC `14.44.35207`，核心库编译及链接成功。

solution 中本次构建的是 `DLL\renderdoc` 目标。该目标来自当前 `.sln`，不应照搬到其他版本。构建还处理了新 SDK/DXC 与旧 HLSL 的语义兼容，以及第三方弃用诊断带来的构建问题。

下面按成功构建时的参数整理命令，并增加当前目录和 `CL` 环境变量的恢复。编写总结时没有重新执行。源码中 QuadOverdraw 的 DXC 命令已加入 `-HV 2018`，直接用于未修改的上游源码时仍需先核对该差异。

```powershell
$source = 'C:\Users\admin\AppData\Local\Temp\renderdoc-src-1.24-capture-experiment'
$msbuild = 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe'
$previousCl = $env:CL
Push-Location -LiteralPath $source
try {
  $env:CL = '/D_SILENCE_STDEXT_ARR_ITERS_DEPRECATION_WARNING'
  & $msbuild renderdoc.sln '/t:DLL\renderdoc' `
    '/p:Configuration=Release' '/p:Platform=x64' '/p:PlatformToolset=v143' `
    '/m:4' '/v:minimal' '/fl' `
    '/flp:logfile=C:\Users\admin\AppData\Local\Temp\renderdoc-experiment-win-build.log;verbosity=normal'
}
finally {
  $env:CL = $previousCl
  Pop-Location
}
```

`_SILENCE_STDEXT_ARR_ITERS_DEPRECATION_WARNING` 用于本次旧第三方代码触发的 MSVC 弃用诊断。命令没有设置 Vulkan 或 `TreatWarningsAsErrors` 属性，也没有全局关闭全部警告。其他版本遇到诊断时仍需重新定位来源。

本机缺少 Qt 开发 SDK，因此保留原版 `1.24` GUI 和随附依赖，替换独立副本中的 `renderdoc.dll`，并加入实验 APK。`qrenderdoc.exe` 与 `renderdoccmd.exe` 沿用已有二进制，本次没有完整重编桌面 GUI。

整包目录中的 `plugins/android` 只包含实验 arm64 APK。桌面核心与该 APK 配套，原版安装没有被覆盖。插件路径还保留原发行包的 Android 辅助工具，不表示它们已更新为最新版本。

### 5.3 交付文件身份

| 文件 | 字节数 | SHA-256 |
| --- | --- | --- |
| `renderdoc.dll` | `18,210,816` | `5E10771E4BE625D2AC2C60CBF9169D4756D6334D63EBFFCE3F6CBFE07EE65377` |
| `plugins/android/org.renderdocexperiment.renderdoccmd.arm64.apk` | `8,028,863` | `EAFB329906D7074C44A027BE2DEBC713E984612AAF00DD839501982986604A23` |

这些值用于识别本次交付内容。编译、复制和静态身份核对已经完成，运行能力限于下节已有历史证据。

## 6. 已有捕获与回放证据

以下操作均发生在用户要求停止验证之前，使用当时实验组件和脚本。最终桌面整包没有完成同样流程。

### 6.1 Pixel OpenGLES

| 证据 | 结果或位置 |
| --- | --- |
| 捕获文件 | `pixel-scene-gles-experiment.rdc`，帧 `2471`，`128,532,302` 字节 |
| SHA-256 | `050986758EA79D2908F9FAD8B9DC90FCB55AB265BB8E94E7E202B1B48C2C5EF5` |
| 传输结果 | `pixel-gles-experiment-capture.json`，记录 `NewCapture` 和 `CaptureCopied` |
| 桌面回放 | `pixel-gles-experiment-replay.json`，打开成功，694 个 action，543 个 draw |
| 同设备回放 | `pixel-gles-remote-replay.json`，连接与打开成功，动作数一致 |
| 中间结果 | `pixel-independent-outputs.json`、`pixel-remote-outputs.json` 及配套 PNG |
| 捕获时日志 | `pixel-gles-experiment-logcat.txt` |

在事件 `3502`、`6305`、`6358`、`6587`、`6628` 导出的所查输出，桌面与手机 PNG 字节一致。所查主相机不透明、透明、TAA 和 Uber 阶段输出为黑色。UI 与最终输出在两种回放中存在小差异。

这说明该捕获可用于有限范围的场景调查。它没有证明所有资源保真，也未确定游戏黑屏根因。日志还存在以下问题。

- 两处 `GL_SAMPLER_EXTERNAL_OES` uniform 未处理错误。
- 十一处查询非颜色 attachment 的 `GL_FRAMEBUFFER_ATTACHMENT_TEXTURE_SAMPLES_EXT` 导致的 `GL_INVALID_ENUM`。
- 部分 renderbuffer 初始内容未初始化，以及深度读回格式警告。
- 本地回放能力提示为 `SuggestRemote`。

### 6.2 Sony Vulkan

| 证据 | 结果或位置 |
| --- | --- |
| 捕获文件 | `sony-scene-vulkan.rdc`，帧 `33651`，`76,953,257` 字节 |
| 传输结果 | `sony-vulkan-capture.json`，记录 `NewCapture` 和 `CaptureCopied` |
| 缩略图 | `sony-vulkan-thumbnail.png` |
| 桌面回放 | `sony-replay-check.json`，RTX 3060 缺少 `VK_ANDROID_external_memory_android_hardware_buffer` |
| 远程回放 | `sony-remote-replay.json`，连接失败，随后设备断开 |

该文件已保存，完整回放仍待验证。不能用 Pixel 的 OpenGLES 回放结果替代 Sony 的 Vulkan 验证。

## 7. 剩余限制与恢复经验

### 7.1 后续接手需要保留的边界

1. 最终 GUI 启动、GUI 与核心 ABI、自动安装与版本判断、目标选择和按钮抓帧未验证。
2. 当前只提供可识别 ABI 的 arm64 应用路径。32 位、x86、ABI 未知、Android 10 以下和 JDWP 回退不在已验证范围。
3. EGLImage、外部 OES 纹理、初始内容及 sampler 支持尚未完整，不能承诺所有捕获可靠或以后不再出现问题。
4. `RDOCPROBE` 诊断仍在实验库中，额外日志与长期运行影响未单独测量。
5. 同一基线 commit 的多个补丁版本需要独立身份。当前已有静态配对记录，自动更新策略尚无整包运行证据。
6. 上游 PR `#2845` 曾被评估，未作为完整支持合入。后续不能仅凭该 PR 的主题宣称问题已有成品修复。
7. 手机设置是历史状态，连接关系和实际加载库可能已改变。本文件不代表当前设备在线或配置有效。

### 7.2 恢复与数据边界

原版 RenderDoc、原 helper、游戏 APK 和游戏数据均保留，ProjectACG 工程源码未因这次工具修复被修改。

旧 `RenderDoc-Pixel10-Repair` 目录含设置备份与恢复脚本，但它属于较早的修复阶段。使用前核对备份和用户需要的最终状态。此前一次恢复旧 helper 曾使下一次登录重新加载旧层，因此后续不自动执行该恢复。

需要继续使用修复工具时，从独立桌面目录进入。需要回到原版时，完整切换桌面目录，并在获准的设备维护时段单独核对和恢复设备设置，保留 RDC 和日志。

## 8. 后续快速接入任务模板

```text
先读取 ToolDevelopment/references/renderdoc-android-capture-repair-and-integration.md
以及 ToolDevelopment/Profiles/RenderDoc/renderdoc-v1-24-android-layer-repair.md。

目标是将已有修复接入指定设备、应用或调试工具。
从实际源码、交付目录和现有证据开始，核对包名、ABI、图形 API 与版本。
启动层修复、捕获放行和资源回放正确性分别报告。
保留原安装、helper、游戏和数据，避免旧 GUI 覆盖修复层设置。
按当前授权范围操作，若用户仍要求不验证，只进行源码或打包工作。
交付时列明新增产物、已有证据、未验证项和恢复目标。
```
