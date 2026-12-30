# TA_CodexSkill
日常经验包

## Shader 优化

- [通用 Shader 性能优化方案与验证清单](TA_DevelopmentRules/ShaderDevelopment/references/ta-shader-optimization/SKILL.md)，后续跨项目通用方法统一更新到这里。具体项目的优化记录归入 [Shader 项目档案](TA_DevelopmentRules/ShaderDevelopment/Profiles/)。
- 优化其他 Shader 时，先按技能 §3.3 排除禁止降精度的计算，再按 §3.6 选优化项。遇到黑点、白斑或闪烁，按 `OPT-05` 定位首个异常值。
