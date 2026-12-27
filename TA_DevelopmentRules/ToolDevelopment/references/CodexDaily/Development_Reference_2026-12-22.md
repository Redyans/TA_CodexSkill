<!-- BEGIN automation:ta date:2026-12-22 layer:REFERENCE -->
# 工具性能诊断、报告口径与安全交付参考｜2026-12-22

> 类型：REFERENCE；适用场景：图形抓帧/离线分析工具、原生 Windows 小工具和 Unity 资产生成器的性能与验证。

导航：[当天总览](../../../Codex_Development_Digest_2026-12-22.md)、[RenderDoc Profile](../../Profiles/RenderDoc/CodexDaily/Development_Profile_2026-12-22.md)、[Tool 入口](../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 性能问题先拆分来源

分别测量单次 Draw/Dispatch GPU 时间、回放等待、事件列表/纹理预览刷新、窗口交互、启动/解码和内存峰值。GPU 时间属于整次 Draw/Dispatch，不能直接当作某个 Shader 阶段毫秒；界面卡顿也不能仅凭截图中的 GPU 时间归因。

## 2. 实现或排查步骤

1. 选择真实 Draw/Dispatch EID，排除父级 marker；记录加载、回放、面板更新和显示四段耗时。若增量回放因状态调用被拒绝而退回帧头重放，先定位调用副作用，再只放行无资源创建/同步副作用的状态调用。
2. Shader 报告按哈希、Pass/阶段、入口、关键字、后端和 GPU 目标配对。MOC/RGA 保留原始报告，失败写 `unavailable`，不用零填充；HTML、Markdown、JSON 同步来源和单位。
3. 原生图像工具把目录扫描、解码、缩略图和缓存放后台；GPU 绘制棋盘格/纹理时保持指令数量稳定，缓存按字节和像素预算管理。大图还需要渐进缩略图、取消过期任务、分块或多级分辨率，不能只凭一次 4K 测试承诺几 GB 图片不卡顿。
4. 资产生成工具记录输入、旧组件类型、序列化引用和可迁移字段；Renderer 类型转换使用显式映射，保留材质、手工组件、挂点和外部 Mesh。先在隔离工程跑保存/重载/重复生成/反向转换，再回主工程。
5. 原生窗口分组工具让每个应用独立运行，只管理位置、尺寸和激活，不做画面捕获转发；最大化、混合 DPI、拖入/拖出和恢复要单独实测。

## 3. 风险与验证

静态指令/寄存器/周期不能替代设备实时帧时间；远程手机回放、电脑回放和游戏原生运行不可互换。自动化测试不代表资源管理器拖放、鼠标交互、Unity 主工程视觉、混合 DPI 或目标设备行为已验收。隔离工程成功也不代表主工程当前编译、导入状态和渲染挂点已恢复。

保留旧便携目录、原 RDC、旧资源和生成前 Prefab；性能数字同时写采集环境、输入、版本、目标 GPU/平台、是否静态估算和未测范围。资产工具失败时停止保存，性能优化分支必须能回到原路径。

## 4. 来源

- [01a28734-7a71-7340-a19c-46d9584804de](../../../../VA_Worlk_memory/sessions/01a28734-7a71-7340-a19c-46d9584804de.md)
- [01a29d91-7285-7ce1-b463-8893ebeff399](../../../../VA_Worlk_memory/sessions/01a29d91-7285-7ce1-b463-8893ebeff399.md)
- [01a29d0d-4484-7bd0-9ca0-976ec616d77d](../../../../VA_Worlk_memory/sessions/01a29d0d-4484-7bd0-9ca0-976ec616d77d.md)
- [01a29ded-599c-7620-b438-4d6a5cd15a25](../../../../VA_Worlk_memory/sessions/01a29ded-599c-7620-b438-4d6a5cd15a25.md)
<!-- END automation:ta date:2026-12-22 layer:REFERENCE -->
