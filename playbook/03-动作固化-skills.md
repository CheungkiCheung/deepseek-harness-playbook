# 03 · 动作固化：把工程判断外化成 Skills

> **一句话**：skill 是把「人脑里的工程判断」外化成「agent 能按需加载的指令」。而 `trim-cot-leakage` 这个 skill 揭示了 agent 开发自带的新 bug 类——思维链泄漏。

## Skill 是什么

一个 markdown 文件，开头 `name` + `description`（什么时候用它），正文告诉 agent「怎么干」。本质是**把隐性知识变成可加载的显性指令**——对比「规范写在 Wiki 里等人去悟」。

> 区分（解读）：skill 是 DSH 的**通用运行时机制**（`skill` 工具 + `dsh-skill`/`dsh-skill-filesystem` 插件，任何人跑 DSH 都能给 agent 配技能）；`.agents/skills/` 里这批是**「开发 DSH 仓库」这个场景的技能库**。机制是产品的一部分，这批 skill 是用法的一部分——DeepSeek 把用法也开源了。

## 11 个 skill 清单

| skill | 干什么 | 什么时候加载 |
|---|---|---|
| dsh-code-review | PR 评审 | 评审改动时 |
| dsh-pre-push-checks | 推送前最小检查 | push 前 |
| dsh-merging-stacked-prs | 合并依赖 PR 链 | 合并堆叠 PR |
| dsh-prose-standard | 文案/注释标准 | 写文档注释时 |
| dsh-trim-cot-leakage | 修剪思维链泄漏 | 审/修 prose 时 |
| dsh-doc-standards | 文档放置/预算 | 写文档时 |
| dsh-doc-site-sync | 文档站点同步 | 发布文档网站 |
| dsh-translate-docs | 中英双语文档 | 翻译文档时 |
| dsh-find-simplifications | 主动找简化 | 找冗余时 |
| dsh-archive-agent-notes | 归档决策记录 | 审计 Agent Notes |
| record-browser-gif | 录 GUI demo GIF | 改 GUI 的 PR |

## 两个代表 skill

### dsh-code-review：装「代码之外的标准」

原文自述 "review-specific checks that **code alone can't show**"。要点：

- 自认 "guidance, not a complete checklist"——语义审查不能靠打勾。
- 名言："a short review with one substantiated blocker is better than a list of nits."（一个实锤 blocker 胜过一堆吹毛求疵。）
- 与 Agent Note 意见不一致 = 设计讨论，不是自动否决。

### dsh-trim-cot-leakage：agent 开发自带 bug 类的修补器

**Chain-of-Thought Leakage（思维链泄漏）** = 写进代码/注释/文档的文字，视角是「作者当时那个会话」，而不是「仓库最终状态」。这是**用 agent 大规模写文档时被系统性放大的坏味道**——agent 天然倾向复述思考过程而非陈述最终状态。

**The one test（一刀切判定）**：一个读者站在 HEAD，没有会话记录/PR 线程/未提交草稿，能不能解析每个引用、验证每句话？不能 = 泄漏。

8 类泄漏里的典型：

| 泄漏类型 | 坏例子 | 为什么坏 |
|---|---|---|
| 死设计会话引用 | `// (decision 7)`、`// design §4.7` | 引用了只有那个会话可见的东西 |
| 堆叠/PR 视角 | `// this PR adds`、`// a later PR in this stack` | 读 HEAD 的人不知道「this PR」是哪个 |
| 改动叙述 | `// used to be...`、`// no longer...` | 写「改了什么」而非「现在是什么」 |
| 评审编排 | `// Rejected in review:`、`// v5 of this note` | 把评审对话搬进产物 |
| 面向评审者辩解 | `// the cast is safe — it simply...` | 注释在自证清白，而非陈述不变式 |
| 犹豫残留 | `// probably fine for now` | 该改 TODO 或写死边界 |

> 解读：这与你私人笔记正好相反——学习笔记/决策记录里推理路径要**留**（私人记忆）；交付的代码/文档/注释里推理路径要**删**（给未来读者看的最终事实）。

## 可复用的结论

1. 把你反复做的工程动作（自检清单、记录格式、评审标准）写成一个 skill/模板，而不是每次在脑子里重演。
2. 让 AI 写笔记/文档/注释时，过一遍 **the one test**：一个没有你对话上下文的人能不能读懂、能不能验证？不能的「(决策N)」「之前是…」「这个改动…」就是该删的思维链泄漏。

## 来源

- `.agents/skills/`（11 个 skill）
- `.agents/skills/dsh-code-review/SKILL.md`、`.agents/skills/dsh-trim-cot-leakage/SKILL.md`
- 仓库：https://github.com/deepseek-ai/deepseek-harness （master）
