# prose-standard 文案与注释标准 + 无思维链泄漏

> 用途：写 / 审文档、注释、JSDoc、提示词、错误信息时加载。源自 DeepSeek Harness 的 `dsh-prose-standard` 与 `dsh-trim-cot-leakage`，已通用化。

## 核心原则

- **写够「契约」**（调用方依赖的义务、不变式、前后置条件），删掉过程、重复、装饰。
- 注释只写代码表达不了的**非显然契约**，不重复代码本身。
- **The one test**：一个站在最终状态、没有你对话上下文的读者，能不能解析每个引用、验证每句？不能 → 删或重写。

## 8 类思维链泄漏（过程残留）要删

1. 死会话引用：`(决策N)`、`§4.7`
2. PR 视角：`this PR adds`、`下一个 PR`
3. 改动叙述：`used to`、`之前是`、`不再`
4. 评审对话：`Rejected in review`、`v5 版`
5. 自证清白：`这个转换是安全的——它只是…`
6. 过程转录：`先 X 再 Y`、测试走查
7. 犹豫残留：`probably fine for now`、`应该够了`
8. 语言串味：中英混排、`---- 分隔 ----`

## 分界

学习笔记留推理路径（私人记忆）；交付产物删过程（给未来读者）。

> 来源：`.agents/skills/dsh-prose-standard/SKILL.md`、`.agents/skills/dsh-trim-cot-leakage/SKILL.md`（deepseek-harness，MIT）
