# 04 · 复盘：Postmortem 写「为什么防线没拦住」

> **一句话**：postmortem 不是给 bug 收尸，是给**流程**做尸检。重点不是「一行修复」，而是「为什么每道防线都没拦住」，然后用 Guardrails 改流程，让这类 bug 下次直接 fail 在测试里。

## 什么时候写：三条件同时满足

原文（`docs/postmortem/README.md`）：bug 要 **subtle（机制不显然）** + **systemic（流程/工具缺口）** + **costly to rediscover（真花了调试时间）**。

- subtle：一个细心的工程师会重新艰难推演一遍才懂。
- systemic：原因是测试/工具/约定的缺口，不是一次性 typo。
- costly：这次花了调试时间，下次还会再花。

## 格式：五段，第一段 30 秒必须读完

```
Executive summary  ← 30 秒读完：发生了什么、根因一句话、为什么没拦住、持久教训
Summary / Impact / Timeline
Root cause          ← 根因，逐条
Guardrails          ← 具体护栏（测试、规则、ADR）
```

## 真实例子 0001：178 个测试全绿，生产一秒崩

原文（`docs/postmortem/0001-acp-default-export-drops-inject.md`）摘要：

> "178 个绿色单元测试 + 100% 行覆盖率，但 bridge 在生产里**完全不能用**。"

ACP 让 Zed 编辑器一连接就崩，两个**独立的 bug 藏在同一条错误串后面**：

- **根因 1**：插件末尾多了 `export default apply`。Loader 的 `unwrapExports` 优先取 `.default`，拿到裸函数后把并列命名导出的 `inject`/`name`/`Config` 全丢了，插件在没有注入任何服务的 fiber 里启动，第一行 `ctx.agents` 抛错。
- **根因 2**：修掉 1 后 `session/load` 还崩——真正的 Cordis shadow 机制：故意不注入的可选服务，经 traceable proxy 跨 fiber 边界读取时，shadow 让查找从错误 fiber 起点开始。

**为什么 178 个测试一个都没拦住**：每个测试都是「手工挂载插件」，没走「cordis.yml → Loader」的真实加载路径。**覆盖率 ≠ 正确性。**

**Guardrails（改流程不是改 bug）**：加 keyless 真实 Loader 覆盖 + 插件导出规范，让这类 bug 下次直接 fail 在测试里。

## 与 Agent Note 的分工

- **Agent Note** = 前瞻记录：一个刻意的设计决策 + 被否的备选。
- **Postmortem** = 后顾记录：一次失败，发生了什么、为什么每道防线没拦住、加了什么护栏。

## 可复用的结论

1. 单测全绿 ≠ 能用。要测「真实入口路径」（真实 Loader/bin/子进程），而不是手工挂载。
2. 出 bug 时，问的不是「怎么修」，是「这个 bug 类下次会在哪一步被拦住」，然后把答案写成一条护栏（测试/规则/约定）。

## 来源

- `docs/postmortem/README.md`、`docs/postmortem/0001-acp-default-export-drops-inject.md`
- 其余三篇：`0002-js-expression-disabled-filesystem-tools.md`、`0003-web-agent-gui-feedback-loop.md`、`0004-landlock-partial-notice-misclassified-child-failures.md`
- 仓库：https://github.com/deepseek-ai/deepseek-harness （master）
