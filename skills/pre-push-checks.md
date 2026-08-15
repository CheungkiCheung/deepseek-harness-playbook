# pre-push-checks 推送前最小检查

> 用途：push 前只跑覆盖本次 diff 的最小检查，不全量。源自 DeepSeek Harness 的 `dsh-pre-push-checks`，已通用化。

## 核心原则

- 先确认分支和 diff 范围，再选最小测试 / 编译 / lint。
- 本地快速证据（单测 / 编译 / lint）跑完即推；CI 管全量矩阵和跨平台。
- 别「反射式」跑全套——那是浪费时间。

> 来源：`.agents/skills/dsh-pre-push-checks/SKILL.md`（deepseek-harness，MIT）
