<!-- BEGIN automation:ta date:2026-12-02 layer:PROFILE -->
# 外部工具封装与安卓安装器记录｜2026-12-02

> 类型：PROFILE；来源项目/软件：Win11Debloat、PortableApps 与 APK Installer。待归类原因：这些会话是 Windows 外部工具和 Android 安装器使用支持，不对应现有 Unity Shader、Timeline、动画、DCC 或 Unity Editor 工具模块；本日报不为其新建开发模块。以下事实来自指定 sessions 的 12 月 2 日消息，未独立运行相关软件。
>
> 可复用的安装器与封装经验暂放本待归类记录；只有确定归属模块后再迁移。相关会话：[Win11Debloat/PortableApps](../../../VA_Worlk_memory/sessions/01a236bf-f2cc-75f1-a2e5-9b51d30b24cb.md)、[APK Installer/Android 模拟器](../../../VA_Worlk_memory/sessions/01a236e8-246a-7d90-accf-e5386b1b3023.md)。

## 1. Win11Debloat PowerShell 启动器与 PortableApps 菜单

来源：[01a236bf-f2cc-75f1-a2e5-9b51d30b24cb](../../../VA_Worlk_memory/sessions/01a236bf-f2cc-75f1-a2e5-9b51d30b24cb.md)，消息 1–15，20:34–21:12。

**项目事实/现象**：用户希望把 Win11Debloat 改成 EXE 启动，并让它出现在 PortableApps 菜单。会话报告原软件主体是 PowerShell 脚本，原有 `Run.bat` 会申请管理员权限。生成的 EXE 是启动外壳，运行时仍依赖同目录脚本、配置与资源，不是单文件软件；启动会触发 Windows 管理员确认。原始 ZIP 据报告保持未修改。

**根因**：PortableApps 菜单扫描依赖其应用目录元数据；普通 EXE 目录缺少识别信息时不会自动列出。添加 `App/AppInfo/appinfo.ini` 后会话称菜单可以识别应用名称/版本，但列表行仍为空。后续检查将空白归因于启动器 EXE 缺少 Windows 版本资源中的文件说明。

**项目约束或修正**：会话报告已生成完整启动目录与 ZIP，并补充 PortableApps `appinfo.ini` 和 EXE 名称/版本资源；修正同步进 ZIP。启动器编译通过，未实际运行，避免触发系统设置修改。

**验证证据**：启动器关键文件和编译结果、EXE 文件说明值是会话报告。没有在 PortableApps 重启后确认列表显示，也没有实际执行管理员操作。

**未验证项/回退**：需要重新启动 PortableApps 检查名称和启动入口，再在确认可修改系统前检查脚本默认选项、管理员权限和回滚方式。保持完整目录/ZIP 配套，不能只拷贝启动 EXE；若菜单仍空白，继续核对 AppInfo 包结构及 EXE 版本资源。

## 2. APK Installer 的 ADB 与 PC 运行边界

来源：[01a236e8-246a-7d90-accf-e5386b1b3023](../../../VA_Worlk_memory/sessions/01a236e8-246a-7d90-accf-e5386b1b3023.md)，消息 1–13，21:18–21:23。

**项目事实/现象**：会话中 APK Installer 最初提示缺少 ADB；随后选择 Unity 2022.3.62f3 自带 Android SDK 的 `platform-tools/adb.exe`。配置 ADB 后设备列表仍为空，因此安装按钮不可用。截图诊断还称 `For WSA only?` 已启用，会限制普通 USB 设备或非 WSA 模拟器的发现。

**根因**：ADB 路径配置与设备连接是两个独立条件；选好 `adb.exe` 不代表手机/模拟器已被 ADB 检测。APK Installer 只负责向 Android 设备安装 APK，不提供 Android 运行环境。

**项目约束或修正**：若安装到手机，需要启用 USB 调试、数据线连接、解锁并批准电脑授权，然后在安装器中选择已连接设备；若目标是普通模拟器，应关闭 WSA-only 过滤并启动模拟器。用户最终说明希望在电脑玩游戏，会话建议安装 Android 9 及以上的 64 位 MuMu/雷电实例并直接拖入 APK；有独立 OBB/数据包时还需单独导入。

**验证证据**：会话报告 ADB 已配置，但设备列表为空且安装流程未继续；用户目标是电脑模拟器。没有安装或启动游戏的结果。

**未验证项/回退**：模拟器选择、APK ABI/Android 版本兼容、游戏启动和 OBB 数据均未验证。ADB 连接受阻时先确认设备/模拟器已运行、WSA-only 开关和授权状态；不要把安装器本身当作模拟器。
<!-- END automation:ta date:2026-12-02 layer:PROFILE -->
