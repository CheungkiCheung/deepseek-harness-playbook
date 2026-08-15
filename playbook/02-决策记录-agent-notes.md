# 02 · 决策记录：Agent Notes 写「为什么这么做」

> **一句话**：每个非平凡变更必须落一条决策记录，路径编码状态与类别，强制写 Alternatives，机器校验而非靠自觉。它防的不是遗忘，是**返工和重复争论**。

## 它解决什么问题

高速迭代时，代码只能告诉你「做了什么」，不能告诉你「为什么不做别的」。一个月后看到一段奇怪实现，没人答得上「当初为啥不直接 XX」。

Agent Notes 记录的是：**一个决策 + 它放弃了什么（Alternatives）+ 换来了什么（Consequences）**。

## 长什么样：四段式

原文（`.agents/notes/README.md`）定义的骨架，以真实样例 `2026-07-19-remove-generated-agent-note-index.md` 为例：

| 段 | 含义 | 样例要点 |
|---|---|---|
| `## Problem` | 动机，独立于方案，能「不看方案也看懂为什么」 | 提交的索引重复了路径里已有的信息，成为合并冲突热点 |
| `## Decision` | 现在时描述「已落地」的事实，不是计划 | 目录树本身就是索引，README 是入口 |
| `## Alternatives considered` | 每个被否方案 + 为什么输（最值钱） | 3 个备选各有输的原因 |
| `## Consequences` | 决策落地后得到的好处 + 付出的代价 | 好处：不再改全局文件；代价：读者失去单页时间线 |

> 易混点（解读）：`Alternatives` 是「决策前拒绝了什么」，`Consequences` 是「决策后接受了什么代价」。后者**强制写坏处**——今天写下的代价就是未来重新评估的触发器；只写好处的决策记录是营销，不是决策。

## 三个关键设计

1. **路径编码状态**：`{生命周期}/{类别}/yyyy-mm-dd-主题.md`。类别是闭集 `feature / bug-fix / simplification / architecture / process / testing`（故意没有 `refactor`，它和 `simplification` 重叠）。
2. **强制写 Alternatives**：原文 "A decision recorded without what it beat invites re-litigation"——没记录「打败了什么」的决策，就是在邀请别人重新吵一遍。
3. **机器校验，不靠自觉**：`scripts/agent-note-tree.ts`（类别闭集）+ `verify-agent-note-format`（四段式）+ `verify-agent-note-classification`（树校验），任何一条不满足 CI 直接红。规则不靠人记得，靠脚本卡住。

## 生命周期

```
proposed(提案) → implemented(已落地) → archived(冻结)
              ↘ rejected(否决，留理由)
```

- `implemented` 要求 **keep current with what actually shipped**：代码改了路径/包名/默认值，同一 PR 同步改 Note 的事实；但**不许偷偷改写决策**，要推翻就写新 Note 并交叉链接。
- `rejected` 只留「还能阻止一个诱人错误」的否决理由，否则删掉。
- `archived` 一旦冻结永久不可改，且不当作当前行为的权威。

## 与 Postmortem 的分工

- **Agent Note** = 前瞻记录：一个刻意的设计决策 + 被否的备选。
- **Postmortem** = 后顾记录：一次失败，发生了什么、为什么每道防线没拦住。

## 可复用的结论

个人项目不必上全套脚本校验。砍到最小单元就一条：**每个非平凡决策写一行「为什么不用 X？」**——代价趋近于零，收益是三个月后的自己不用重新推演一遍。

## 来源

- `.agents/notes/README.md`、`.agents/notes/implemented/AGENTS.md`
- 真实样例：`.agents/notes/implemented/process/2026-07-19-remove-generated-agent-note-index.md`
- 仓库：https://github.com/deepseek-ai/deepseek-harness （master）
