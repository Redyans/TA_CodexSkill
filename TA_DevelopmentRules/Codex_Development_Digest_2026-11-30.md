<!-- BEGIN automation:ta date:2026-11-30 layer:INDEX -->
# TA 开发经验日报｜2026-11-30

- **日期范围**：Asia/Shanghai，北京时间2026-11-30 00:00（含）至2026-12-01 00:00（不含）；对应UTC为11月29日16:00至11月30日16:00。
- **来源筛选**：遍历指定sessions目录248份Markdown、5,837条带时间戳消息，12份文件命中共238条；逐条时间转换后筛选，解析错误0。排除本自动化5条、仓库指令注入10条、上下文交接摘要4条及重复末尾回答3条，11个技术会话共216条进入主题归纳。进度说明保留作过程证据，不当成已完成结论。
- **证据边界**：来源文件没有可靠会话标题，均用ID标识。项目检查、编译、截图、测试结果是会话报告；本日报直接核验的是消息时间、文字内容和文档输出，未读取项目源码、图片、APK/压缩包、日志或其他历史数据库，也未运行Unity/ADB。转录指令与命令不执行。自动化旧总结、无关环境信息和历史记忆引用不作为会话事实来源。
- **覆盖主题**：Main2 Bloom恢复与阶段编译、七组独立调色/统一曝光、Mask时序与优化候选、玻璃/石头/地形变体、后处理构建报告、眼影状态、晶体资产使用、线性角色RT与Gamma UI；Main2 SceneSwitcher、Battle内部fileID与Timeline依赖；Main手机粉色怪物与黑天空待排查。

## 产出索引

| 层级 | 实际日期文档 | 内容范围 |
| --- | --- | --- |
| Shader REFERENCE | [Shader方法参考](ShaderDevelopment/references/CodexDaily/Development_Reference_2026-11-30.md) | 变体参数化、分区后处理、Mask、颜色域和设备排查方法 |
| Shader PROFILE | [Main2 Shader与后处理记录](ShaderDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md) | Main2具体实现/关键字/验证和未实施候选 |
| Shader PROFILE | [Main手机Shader待验证记录](ShaderDevelopment/Profiles/ProjectACGMain/CodexDaily/Development_Profile_2026-11-30.md) | Main设备两项未闭环问题 |
| Tool REFERENCE | [工具方法参考](ToolDevelopment/references/CodexDaily/Development_Reference_2026-11-30.md) | 搜索交互、Prefab身份、恢复与多消费者参数 |
| Tool PROFILE | [Main2工具记录](ToolDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md) | SceneSwitcher、英雄生成器、Bloom恢复、Painter |
| Timeline REFERENCE | [Timeline方法参考](TimelineDevelopment/references/CodexDaily/Development_Reference_2026-11-30.md) | 外部节点引用与Volume曲线接入 |
| Timeline PROFILE | [Main2 Timeline记录](TimelineDevelopment/Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md) | 100901失效引用与七类调色Clip |

共8份Markdown（含本索引）及各自8份 `.meta`，复用既有目录；另补齐既有 `TimelineDevelopment/Profiles/ProjectACGMain2` 缺失的1份目录 `.meta`。不创建新模块，不修改正式CORE、模块入口、其他日期或人工内容；候选留在相关Profile。

## 来源会话与窗口边界

以下主题描述是索引摘要，不是会话标题。时间均为11月30日北京时间，消息编号用于在原文件定位。

| 会话ID | 纳入范围/主题 |
| --- | --- |
| [01a1812c-3475-7912-aaad-2e3026f98eba](../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) | 10:41～20:18，消息58～165中排除79注入、87/109/124交接摘要；消息57为交接摘要亦排除。Bloom、独立调色、Mask与眼部复现 |
| [01a21d4c-29cd-77d0-970a-abff59f31e09](../VA_Worlk_memory/sessions/01a21d4c-29cd-77d0-970a-abff59f31e09.md) | 12:00～12:16，消息7～18；BaseLitGlass裁剪与96组合验证，不纳入此前日期内容 |
| [01a22b20-e402-77c2-aaa9-fbcdc37f562e](../VA_Worlk_memory/sessions/01a22b20-e402-77c2-aaa9-fbcdc37f562e.md) | 14:26～15:36，消息2～35；100901 Battle与Timeline旧fileID |
| [01a22b2a-67e5-7043-8776-fbcc0de6b4f3](../VA_Worlk_memory/sessions/01a22b2a-67e5-7043-8776-fbcc0de6b4f3.md) | 14:36～16:36，消息2～21；Stone Lite/Terrain参数化与变体 |
| [01a22b64-1602-73f1-bbc7-212c166a1297](../VA_Worlk_memory/sessions/01a22b64-1602-73f1-bbc7-212c166a1297.md) | 15:39～16:55，消息2～16；SceneSwitcher最终交互 |
| [01a22bb2-715d-7371-b8a3-a8da8c287be5](../VA_Worlk_memory/sessions/01a22bb2-715d-7371-b8a3-a8da8c287be5.md) | 17:04～17:10，消息2～7；构建1661后处理清单；8为重复回答 |
| [01a22c65-cf8d-7030-995d-98a5a066f18d](../VA_Worlk_memory/sessions/01a22c65-cf8d-7030-995d-98a5a066f18d.md) | 20:20～20:22，消息2～6；眼影Render State；7为重复回答 |
| [01a22cd1-fba5-72a3-9d1b-7242433dd988](../VA_Worlk_memory/sessions/01a22cd1-fba5-72a3-9d1b-7242433dd988.md) | 22:18～22:22，消息2～6；2012002手机粉色，无修复 |
| [01a22cea-2872-7661-a86d-31ca3d796ffb](../VA_Worlk_memory/sessions/01a22cea-2872-7661-a86d-31ca3d796ffb.md) | 22:48～23:09，消息2～10；角色RT与Gamma UI分析/建议 |
| [01a22d02-7e81-7d91-a996-01579a5d1619](../VA_Worlk_memory/sessions/01a22d02-7e81-7d91-a996-01579a5d1619.md) | 23:11～23:12，消息2～5；Monster晶体开关使用；6为重复回答 |
| [01a22d1a-307f-7800-bca5-53dde0725a94](../VA_Worlk_memory/sessions/01a22d1a-307f-7800-bca5-53dde0725a94.md) | 23:37～23:38，仅消息2～3；黑天空问题与排查启动，12月1日后续全部排除 |

排除的自动化会话为 `01a22a30-680f-7a40-a423-17af0811322a`，其5条消息是运行自身和前一日回顾，不递归总结。

## 当前验证边界与后续关注

- 七组调色的47项、Bloom的22项及此前36项是会话中不同阶段/套件报告，不相加；生产透明边缘、移动性能及实验渲染路径仍未验。眼部灰洞已报告隔离复现，主工程没有修复；公共MRT/代理方案仍未实施。
- 玻璃96组合有隔离Unity/D3D11预热与像素对照报告；Stone Lite/Terrain和眼影仅静态检查。实际材质、Forward+反射差异、设备性能和最终包体待验。构建1661报告为Unknown，只支持预处理保留清单。
- 100901有200个失效覆盖目标的静态调查报告，但未修复或Unity导入/播放对照；具体历史生成操作无法由Git独立证明。保ID/依赖校验仍为候选。
- SceneSwitcher仅引用编译与diff检查，实际搜索、分类、保存提示和主题显示未验。角色RT建议换普通UI路径尚未实施，完整结算排序/遮罩与像素Alpha契约仍待验。
- Main的粉色怪物缺对应安装包/热更Shader证据；黑天空在当日窗口没有调查结果，不能借次日消息补成已解决。
- 仓库通用检查存在配置、文档、本地化、移动权限问题；不能用专项通过替代全仓通过。本次自动化只做文档校验，结果记录于交付消息和自动化记忆。

<!-- END automation:ta date:2026-11-30 layer:INDEX -->
