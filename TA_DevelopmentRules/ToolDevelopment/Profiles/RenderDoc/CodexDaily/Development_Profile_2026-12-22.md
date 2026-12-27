<!-- BEGIN automation:ta date:2026-12-22 layer:PROFILE -->
# RenderDoc Bread / BreadFrames 与 MuMu Profile｜2026-12-22

> 类型：PROFILE；功能、路径和数字均为当天会话报告，本日报未重新打开便携版或复测抓帧。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-22.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-22.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. Shader 分析

会话报告 `G:\renderDocChange` 的 BreadFrames/RdcBread 已支持 Unity `.shader`/`.compute`、Android Vulkan/GLES3、VS/FS/CS 拆分、SMOL-V、Compute AssetBundle Kernel、批量分析、Mali Offline Compiler、RGA、HTML/Markdown/JSON 报告和修改前后静态指标。RdcBread 另报告整帧 Shader 排行、GPU 毫秒/占比、调用次数、静态指令分类和源码行占比；行占比是静态分布，GPU 毫秒仍属于 Draw/Dispatch 整体。

## 2. 回放卡顿

真实 RDC 隔离基准会话报告 Draw 本身约 `0.005–0.008 ms`，事件切换回放段约 `118–128 ms`，面板更新约 `7–9 ms`；一次加载约 `4.3 GB` 私有内存。报告把 OpenGL 增量回放被 `glTexParameteri` 拦截、退回约 10,000 个事件重放列为主要瓶颈，并准备只放行该纯纹理参数状态调用。该修复和跨 RDC 正确性未由本日报复验。

## 3. MuMu 与 ADB

会话报告先遇到 ADB 设备为空，后连接 MuMu 12 `127.0.0.1:16384`，再报告增加 MuMu 自动识别、ARM32/ARM64/x86/x64、OpenGLES 抓帧和 RDC 回放，实测 2560×1440、27 DrawCall。随后又记录 AppInstaller/Unity 争抢 5037 端口，导致 ADB 重启、远程连接掉线；助手断线与游戏“运行异常”弹窗的直接关系未定。ADB 在线、助手服务在线、游戏进程状态必须分开记录。

## 4. 体积与保存

会话报告 MuMu-Snapshots 约 `2.17 GB` 程序文件，另有约 `396 MiB` 游戏快照；主要体积来自 AI/ReplayLab、RGA、Mali 编译器和 RenderDoc 依赖。快照未删除。快照默认保存到工具目录下按应用名分组的 `游戏快照/<package>/`，编译/目录创建测试通过。

## 5. 未验证

未验证 Shader 逐行指标、Sony RDC 回放、MuMu x64 兼容、ADB 断线重连、RGA/MOC 许可、不同 RDC 的增量回放正确性或新便携版体积。保留原便携目录、RDC 和结果 JSON。

## 6. 来源

- [01a28734-7a71-7340-a19c-46d9584804de](../../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)
<!-- END automation:ta date:2026-12-22 layer:PROFILE -->
