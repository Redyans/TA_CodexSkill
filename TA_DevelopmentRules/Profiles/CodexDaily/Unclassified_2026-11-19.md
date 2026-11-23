<!-- BEGIN automation:ta date:2026-11-19 layer:PROFILE -->
# 待归类项目经验｜2026-11-19

> 类型：PROFILE候选；模块明确为DCC开发，项目归属缺失，按约定保留根目录待归类位置，不创建新模块或假定项目名。方法见 [DCC事件签名参考](../../DCCDevelopment/references/CodexDaily/Development_Reference_2026-11-19.md)，总览见 [日报索引](../../Codex_Development_Digest_2026-11-19.md)。

## 1. FacialExpressionJsonExporter：文本提交回调参数修正

来源：[01a1f28b-027e-7303-8a1c-57444fa716ef](../../../VA_Worlk_memory/sessions/01a1f28b-027e-7303-8a1c-57444fa716ef.md)，消息1–6，均在北京时间2026-11-19。

### 项目事实/现象

- 用户提供共享脚本 `D:/work2025U3D/共享包体/FacialExpressionJsonExporter.ms`及报错图片，要求说明并修复。
- 来源工作目录名为 `DCC_AI`，但没有明确资产所属项目；共享路径也不能证明属于ProjectACG，故暂不放入该项目Profile。
- 转录中的错误解释为“需要0个，得到1个”，位置在脚本约340行、`expressionEdit`的 `entered`事件。原截图只有占位，日报没有独立读取。

### 根因

来源给出的旧声明为 `on expressionEdit entered do`，没有形参；3ds Max触发该事件传入一个参数，因此与处理器签名不符。该解释与JSON输出路径无关。

### 项目约束或修正

只改为 `on expressionEdit entered newText do`，接收文本形参并保留原逻辑。没有迁移文件、修改导出协议或重构工具的报告。

### 验证证据

会话最终报告已核对脚本修改。可直接看到旧/新签名文字，但无工具输出、宿主重载、成功提交或实际JSON产物证据；3ds Max版本也未给出。

### 未验证项/回退

在目标3ds Max重新加载脚本后输入并提交表情名称，确认原参数错误消失，再检查既有导出流程。必要时只回退该事件形参改动，不覆盖其他编辑。项目归属、版本及宿主结果补齐前，保留候选状态；不提升CORE。

## 2. 候选与既有规则关系

事件签名和真实宿主验证已有 [DCC模块](../../DCCDevelopment/README_Tech_DCCDevelopmentRules.md) 的 DCC-UI-01、DCC-VAL-01表达，本日仅保留这次局部修正及验证缺口，不创建同义强制规则。
<!-- END automation:ta date:2026-11-19 layer:PROFILE -->
