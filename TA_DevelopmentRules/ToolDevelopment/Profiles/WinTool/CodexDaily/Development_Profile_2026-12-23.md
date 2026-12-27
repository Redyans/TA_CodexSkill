<!-- BEGIN automation:ta date:2026-12-23 layer:PROFILE -->
# WinTool FileFlow、GlassBridge 与 FolderFollow Profile｜2026-12-23

> 类型：PROFILE；工程根为 `G:\WinTool`。版本、测试和功能状态来自当天会话报告，本日报未运行 EXE 或复测。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-23.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-23.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. FileFlow：本地同步第一阶段

用户先询问 FileGee 同类工具方案，初始建议为 Tauri 2 + React、Rust 传输引擎和 SQLite；实现阶段因当时环境可离线构建，改用 Rust + egui。目标范围限定为本地目录、移动盘和 NAS 路径。

进度报告称扫描与并发复制已移到后台、路径/模式变化会使预览计划失效、增量时间戳判断已修正、镜像删除进入隔离目录；隔离区不会被下一轮镜像当作待删文件，部分复制字节不会提前计入完成量，单实例锁改为命名互斥体。测试报告为 4/4 通过，Release 编译成功，EXE 已复制到 `G:\WinTool\FileFlow\dist\FileFlow.exe`。

**未验证/未完成：**最后进度仍在做冷启动和发布检查；当日末尾开始评估第二阶段双向同步及人工冲突处理，没有实现结果。FTP/SFTP、云连接器和计划任务仍为后续范围。没有吞吐基准或真实大目录压力测试报告。

## 2. GlassBridge：远程控制第一阶段

会话报告 `G:\WinTool\GlassBridge` 第一阶段实现 Windows Host 与浏览器控制端、LAN/Tailscale HTTPS 直连、公网 WebRTC broker、H.264 软件编码、鼠标/键盘/触摸输入、文本剪贴板、受限目录文件传输、一次性免账号链接、断开后自动锁屏、多显示器选择和窗口切换基础接口。公网 SDP 使用 AES-256-GCM；有单会话限制、连接超时、输入释放与锁屏竞态处理。synthetic 模式用于测试，不操作真实输入设备、剪贴板或锁屏。

会话报告 `cargo test --workspace` 的 Host 9、Platform 6、Protocol 1、Signal 1 项和 `npm test` 7 项通过，Release 构建及 synthetic 启停/链接撤销流程通过。两份 EXE 报告了 SHA-256；本日报没有校验发布文件。

**未验证/限制：**真实手机、iPad、LAN、Tailscale、公网/TURN 未验收；硬件 H.264 未验；自签名证书需首次确认指纹；防火墙规则需手动配置；UAC、安全桌面和 SYSTEM helper 属第二阶段；EXE 未签名。不能把 synthetic 测试写成真实远控验收。

## 3. FolderFollow 1.2.0

会话报告发布 `G:\WinTool\FolderFollow\dist\FolderFollow.exe`，大小 288,256 字节。性能优化包括 16 ms 合并鼠标移动事件、线程内缓存资源管理器路径但每次仍确认当前 PIDL、相同目录跳过重复导航、带句柄/PID/父子关系校验的目录树缓存，以及 STA 后台线程空闲 15 秒回收 COM。

多 `ShellTabWindowClass` 时旧逻辑会失败，后台标签的 `SHELLDLL_DefView` 不可见会误报路径无效；修正后优先取焦点标签 `IShellBrowser`，无法确定时提示当前标签暂不可用，不跳错目录。会话报告 91 项启动模拟、悬停、经典打开、多选、单实例、`/exit`、中文空格路径和 4 个资源管理器窗口路径测试通过，并给出 EXE SHA-256。

**未验证：**没有重放用户截图里的 FileGee 和 ChatGPT 窗口现场流程；需使用交付版实测该场景。

## 4. WinTool 项目约束

会话中的用户要求把 WinTool 工具各自放入独立目录、优先免安装的独立 Release EXE、统一中文深色 UI、扫描/解码/批处理放后台、可取消并丢弃过期任务、缓存设上限、开机启动默认关闭，且在工具目录维护 README。该约束属于 WinTool 项目 Profile，不是跨项目 CORE。

## 5. 来源

- [01a29fe3-34d9-7540-b4b4-3049209c89eb](../../../../../VA_Worlk_memory/sessions/01a29fe3-34d9-7540-b4b4-3049209c89eb.md)
- [01a2a0ed-eeaf-7993-a6f6-4df4fc1d1397](../../../../../VA_Worlk_memory/sessions/01a2a0ed-eeaf-7993-a6f6-4df4fc1d1397.md)
- [01a2a0ee-b717-78c0-b91a-3454d20794dc](../../../../../VA_Worlk_memory/sessions/01a2a0ee-b717-78c0-b91a-3454d20794dc.md)
- [01a2a2de-c43e-7133-8a0d-393706078c7f](../../../../../VA_Worlk_memory/sessions/01a2a2de-c43e-7133-8a0d-393706078c7f.md)
<!-- END automation:ta date:2026-12-23 layer:PROFILE -->