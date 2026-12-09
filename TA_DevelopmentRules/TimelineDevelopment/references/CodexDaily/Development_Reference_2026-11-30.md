<!-- BEGIN automation:ta date:2026-11-30 layer:REFERENCE -->
# Timeline 外部节点引用与调色曲线接入参考｜2026-11-30

> 类型：REFERENCE；适用范围：嵌套角色Prefab更新后的Timeline引用校验、生成式Volume Clip扩展。使用前核对目标Unity/Timeline版本与真实消费者。项目事实见 [Main2 Timeline记录](../../Profiles/ProjectACGMain2/CodexDaily/Development_Profile_2026-11-30.md)；规范引用 [Timeline模块入口](../../README_Tech_TimelineDevelopmentRules.md) 的 `TML-DOC-01`、`TML-DOC-02`、`TML-CMP-01`、`TML-ARC-03`、`TML-BLD-01`、`TML-VAL-01`，不新增强制规则。

## 1. 资源仍存在但节点引用失效

**适用场景**：Timeline主体文件没改，却在重生成嵌套角色后出现武器脱挂或层级异常。来源：[01a22b20-e402-77c2-aaa9-fbcdc37f562e](../../../../VA_Worlk_memory/sessions/01a22b20-e402-77c2-aaa9-fbcdc37f562e.md)；基础绑定/生成方法见 [Timeline生成与持久绑定参考](../timeline-asset-generation-and-prefab-binding.md)。

**前提与依赖**：同时取得嵌套源Prefab与Timeline消费者在修改前后的序列化内容，区分整个Prefab资源GUID与内部节点fileID。

**实现或排查步骤**：

1. 先确认Timeline根分组是否仍在磁盘，不能凭Hierarchy截图断言整组被删。
2. 逐条校验覆盖目标、父节点引用及绑定的 `GUID + fileID`，检查目标是否属于当前源Prefab对象集合。保存资源GUID只解决文件身份，不解决内部节点身份。
3. 对每个源资源比较旧/新ID集合，并检查Timeline在同一提交是否变化。武器挂点失效可能只是大量覆盖失效中的一个；修单个挂点不构成完整恢复。
4. 重绑优先使用经过确认的节点映射/相对路径，重名报歧义；Unity不会因为新节点同名就自动更新旧编号。保存并重新检查全部消费者，不能依赖重新导入自动修复。
5. 长期保护可结合生成器原位更新、依赖扫描和生成后校验；“保ID＋校验”是候选实现，不保证任何现有工具已经具备。

**风险与不适用边界**：提交标题、时间和对象变化能定位引入点，但不能证明具体点击路径或误选原因。不同源Prefab本地ID空间独立，不能假设高模、低模、Battle同名节点ID必须相同。拓扑改变时保持编号也不代表绑定语义仍正确。

**验证与回退**：序列化引用检查通过后，仍要Unity重新导入并播放，覆盖挂点、角色覆盖、动画绑定和人工节点；对照修改前后异常是否复现。回退同时考虑源资源和消费者的一致版本，保留可逆映射与手工内容。

## 2. Volume新参数接入生成式Clip

**适用场景**：已有Volume扩展角色参数、旧曝光转换或曲线对象，需要Timeline驱动。来源：[01a1812c-3475-7912-aaad-2e3026f98eba](../../../../VA_Worlk_memory/sessions/01a1812c-3475-7912-aaad-2e3026f98eba.md) 消息105～130。

**前提与依赖**：建立Volume字段→Clip数据→Mixer/权重→消费者→停止恢复的映射。对数值、颜色、向量和曲线分别确认混合方式；沿用原生成器入口。

**实现或排查步骤**：更新生成模板/入口后再生成对应Clip；暴露独立Override并保持未覆盖继承场景。初始化曲线为有效默认值，测试“刚启用Override”是否意外变色；角色/场景曲线不要共享可变编辑状态。旧曝光字段继续服务旧资源，新模式使用统一解析避免叠加；转换单独可撤销。

**风险与不适用边界**：曲线参数原生可能整条切换，不保证曲线间平滑插值。渲染测试成功不能代替Clip生成、Inspector编辑刷新、暂停拖帧、Seek/Stop和旧资产兼容。只改生成文件会在下次生成时丢失。

**验证与回退**：生成所有受影响Clip，逐项检查默认值、继承、Override切换、编辑刷新、场景/角色隔离和停播恢复；HDR/LDR结果与原共享算法对照。保留旧字段与转换前资源，回退生成器、生成结果和消费者同一版本。

<!-- END automation:ta date:2026-11-30 layer:REFERENCE -->
