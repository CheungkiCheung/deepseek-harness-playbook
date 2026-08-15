# find-simplifications 主动找简化

> 用途：主动找冗余 / 简化候选时加载。源自 DeepSeek Harness 的 `dsh-find-simplifications`，已通用化。

## 核心原则

- 盯这几类：死代码、重复、投机性泛化、加完又删的、该用现成依赖却手写的。
- 证据优先，宁可几个实锤候选，不要一堆薄猜测。

> 来源：`.agents/skills/dsh-find-simplifications/SKILL.md`（deepseek-harness，MIT）
