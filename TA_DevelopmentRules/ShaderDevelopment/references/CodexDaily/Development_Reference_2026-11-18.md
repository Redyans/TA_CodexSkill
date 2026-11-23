<!-- BEGIN automation:ta date:2026-11-18 layer:REFERENCE -->
# Shader 变体、移动端差异与深度问题排查参考｜2026-11-18

> 类型：REFERENCE；适用范围：Unity Shader 的 SVC/构建裁剪、材质开关迁移、Android 与 Editor 差异、共享 HLSL 错误和描边深度异常；使用前提：重新核对当前 Unity/URP、材质、构建候选、平台附件格式和设备画面。
> 关联既有规则：DOC-03、CMP-01、CTL-02、VAL-03；模块入口：[ShaderDevelopment](../../README_Tech_URPShaderDevelopmentRules.md)。项目事实见 [ProjectACG Shader Profile](../../Profiles/ProjectACG/CodexDaily/Development_Profile_2026-11-18.md)。

## 1. 适用场景

- 对照 SVC、Shader 源码关键词、构建裁剪日志和 Android 实际绘制，解释变体数量或设备材质异常。
- 把 Shader 关键词切换改为材质数值开关，同时保持存量材质外观。
- 多个角色 Shader 报出相同 HLSL 错误，或描边在远距离/窄 FOV 下闪烁、破碎。

## 2. 前提与依赖

- 分开记录源码编译轴、SVC 记录、构建候选/最终 Player 变体、PassType、完整关键词和全局运行时状态。SVC 统计不等于最终包体程序数；PassType 也不总能反推源码 Pass 名。
- 修改开关前，冻结属性默认值、存量材质关键词、材质变体继承、所有消费者 Pass 和目标设备基线。
- 设备问题需要确认实际安装包/热更版本、平台图形 API、运行时相机参数及 RenderTexture/深度附件格式；工程资源序列化值不能代替运行时附件证据。

## 3. 实现或排查步骤

1. **统计变体**：按 Shader 身份和 PassType 解析 SVC，列出总记录、关键词组合与关键词交集；过滤时删除包含禁用关键词的完整组合，不把删除其中一个关键词后的字符串当作另一个有效变体。
2. **核对裁剪顺序**：先应用针对 Shader/Pass 的强制规则，再匹配 SVC 和选择 fallback；fallback 候选也必须受同一禁用约束。输出保留/剔除数和无候选处理结果。
3. **迁移材质开关**：把旧 Keyword 有效状态与数值属性逐项比对，包括父级材质变体；Forward、场景烘焙和 Meta 等消费者分别保持原有语义。运行时分支/lerp 不会自动免除采样或指令成本，仍需在目标 GPU 测量。
4. **诊断设备外观**：同一场景/材质下先核对包体与资源清单版本、材质属性和有效 Keyword，再检查目标 API 的编译/上传日志；用相同动画时刻与 HDR/曝光对照。单次构建时间差或缺少 SVC 组合只能构成风险证据，不能单独证明根因。
5. **诊断共享 HLSL 错误**：若多个 Shader/Pass 指向同一 include 和同一诊断，先检查公共函数中的 Texture/Sampler 配对和条件编译作用域，再修共同源并确认受影响消费者全部重编译。
6. **诊断描边深度**：投影深度为非线性；远距离、大 Far/Near 比与毫米级描边壳结合时，可能让 ZTest 结果对动画顶点变化敏感。确认现象与相机/附件事实后，保持构图做单变量 A/B：提高 Near、收紧 Far，或移近相机并相应增大 FOV；检查近裁剪、背景和其他遮挡。FOV 通常通过改变维持构图所需距离间接影响深度精度，不是独立的深度精度开关。

## 4. 风险与不适用边界

- 剔除实时光照/阴影关键词可能改变直射光颜色、Mixed Lighting 与 Shadowmask；不能把“构建后只少影子”当作默认结论。
- ALPHATEST、透明表面、GPU Instancing、Lightmap/Shadowmask、Meta 和 ShadowCaster 是不同功能路径；不能按低频或单一目标一并删除。
- 关闭描边 ZWrite 不会自动取消它与深度的 ZTest 关系；改深度状态会改变描边和场景物体的遮挡。
- 通用手机日志或 PC 截图不能证明目标 Android 附件精度、实际变体或视觉等价。
- 参数开关转换可能保留更多指令但增加运行时判断；存量材质枚举/变体继承遗漏时会静默改变外观。

## 5. 验证与回退

- 先用解析脚本复核 SVC 计数、材质迁移差异、Pass 语义和匹配候选；再跑目标 Unity Shader 编译。
- 构建后读取平台变体/剥离报告，再按目标图形 API 验证代表性材质、Alpha Clip、阴影、烘焙、动态特效和描边。
- 对描边使用固定相机/角色帧做基线与单因素 A/B，并记录 graphicsDeviceType、Camera FOV/位置/Near/Far、深度附件格式。
- 回退需恢复 Shader、材质和裁剪配置并重新构建；只恢复 SVC 而保留不兼容规则并不完整。

## 来源与证据边界

- [BaseLit 开关与裁剪](../../../../VA_Worlk_memory/sessions/01a1e8fa-53c6-7570-8796-c6ec61c5b961.md)、[变体计数](../../../../VA_Worlk_memory/sessions/01a1eed8-aade-73a1-aa64-16838aeb451d.md)
- [NBShader Android 特效与材质迁移](../../../../VA_Worlk_memory/sessions/01a1ed9b-492e-7e70-8dab-539f69227f1a.md)、[技能曝光排查](../../../../VA_Worlk_memory/sessions/01a1eeea-723a-7320-b50c-09ffb070cd54.md)
- [角色公共 HLSL 采样器错误](../../../../VA_Worlk_memory/sessions/01a1ecb4-858d-7d71-8370-3b6a87f00113.md)、[真机描边闪烁](../../../../VA_Worlk_memory/sessions/01a1ef0c-4429-7643-9fab-03e9d59560da.md)、[RT 相机裁剪范围](../../../../VA_Worlk_memory/sessions/01a1ef02-b2c1-7e92-9355-48dff1d327d2.md)、[Story RT A/B 建议](../../../../VA_Worlk_memory/sessions/01a1ef23-3180-7e52-9ba2-b78af2f33c35.md)

数量、材质扫描、设备日志和相机参数均来自来源会话报告；日报未重新读取项目 Shader、材质、SVC、构建日志或设备。
<!-- END automation:ta date:2026-11-18 layer:REFERENCE -->
