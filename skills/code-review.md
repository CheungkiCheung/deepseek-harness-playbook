# code-review 代码评审清单

> 用途：评审 PR / 改动时加载。源自 DeepSeek Harness 的 `dsh-code-review`，已通用化。

## 核心原则

- 重**正确性、生命周期、并发、安全、被破坏的必需行为**，轻代码风格。
- **一个实锤 blocker 胜过一堆吹毛求疵的 nit。**
- 每个新注册的资源都要有清理路径（连接、线程、定时器、文件句柄的 close/dispose）。
- 接口契约两端都要追踪：错误、取消、所有权、清理时机。
- 别让「只有一个内部调用方」的新公开方法膨胀接口——应改成私有能力闭包。
- 测试要 fail 在目标回归上、验证外部状态，而不是复述实现。

## 报告格式

缺陷 + 位置 + 影响 + 证据；分开 blocker 和 suggestions。

> 来源：`.agents/skills/dsh-code-review/SKILL.md`（deepseek-harness，MIT）
