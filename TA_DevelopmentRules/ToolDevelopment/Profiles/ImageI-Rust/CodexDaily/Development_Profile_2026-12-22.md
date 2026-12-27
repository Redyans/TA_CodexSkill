<!-- BEGIN automation:ta date:2026-12-22 layer:PROFILE -->
# ImageI-Rust 图像查看器 Profile｜2026-12-22

> 类型：PROFILE；项目位置为 `C:\Users\admin\Desktop\ImageI-Rust`。当天最后一条用户消息提出新一批性能与对比功能需求，未留下本轮完整交付验收。

导航：[当天总览](../../../../Codex_Development_Digest_2026-12-22.md)、[Tool 参考](../../../references/CodexDaily/Development_Reference_2026-12-22.md)、[Tool 入口](../../../README_Tech_TAToolDevelopmentRules.md)。

## 1. 已报告实现

工具由 Rust `eframe/egui + OpenGL` 重写为单 EXE、免安装、无联网图像查看器，支持多种图片/贴图格式、后台解码、文件夹浏览、缩放拖动、通道查看、2～12 张对比、自动/手动列布局、同步视口和 Windows 用户级关联。后续报告增加画布裁剪、Delete 清空画布、旋转/翻转/重置、2～9 张画布、中文菜单和窗口拖动区域。

报告称目录扫描/图片处理移到后台，透明棋盘格改为 GPU 重复纹理，4K 透明 PNG 首次准备约 49 ms、缓存命中约 24–26 ms；100%/800%/6400% CPU 界面绘制准备中位数约 0.065/0.058/0.059 ms。该数字不含 GPU 上传和最终显示，也未覆盖超大图内存压力。

## 2. 当天新增需求与边界

用户要求智能预加载前后各两张、方向优先级、按可用内存动态缓存、渐进加载、超大图分块/视口渲染、快速翻图取消过期任务，以及 A/B 切换、滑动分割线、差异高亮和像素取色。当天没有后续消息证明这些功能已实现或验证，必须保留为待办。

## 3. 风险与验证

会话曾明确几 GB 图片无法保证正常打开，原图缓存上限约 96 MB，8K 以上解码内存显著增加。后续先用字节预算和像素上限保护，再验证资源管理器拖放、超大图、连续翻图取消、纹理上传和 GPU 内存峰值；CPU 绘制准备时间不能替代整体流畅度。

## 4. 来源

- [01a29d91-7285-7ce1-b463-8893ebeff399](../../../../../VA_Worlk_memory/sessions/01a29d91-7285-7ce1-b463-8893ebeff399.md)
<!-- END automation:ta date:2026-12-22 layer:PROFILE -->
