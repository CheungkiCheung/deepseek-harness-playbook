# 01 · 底座：vendor Cordis，而不是发明插件内核

> **一句话**：DeepSeek Harness 的插件内核不是 DeepSeek 写的，是 fork + vendor + 改名发布 Cordis 得来的。它把「发明插件内核」这个错误战场，换成了「在成熟骨架上解决 agent 特有诉求」。

## 先钉三个词

- **vendor**：把第三方源码**复制进自己仓库**，而不是 `npm install` 引用（Go 语言 `vendor/` 目录传统）。
- **peer dependency（对等依赖）**：包声明「我用 cordis 某版本」但不自己安装，要求宿主来装。DSH 的几百个 `dsh-*` 包全部 peer-depend cordis。
- **squat the registry（占坑 npm）**：用上游正式包名发布自己的修改版 = 抢占原作者在 npm 的名字。所以 DeepSeek 改名 `@deepseek-ai/cordis` 发在自己 scope 下。

> 解读：这三个词是理解「为什么 vendor」的前置，原文见 `docs/rescope.md` 与 `vendor/README.md`。

## vendor 了哪些包（9 个）

| vendor 目录 | 上游 | 作用 |
|---|---|---|
| `cordis` | cordiverse/cordis | 框架核心：`Context`/`Service`/`Fiber`/事件 |
| `cosmokit` | cosmokit | 框架与 schemastery 共用的工具库 |
| `schemastery` | schemastery | 配置 schema 系统（每个插件 Config 背后） |
| `loader` | @cordisjs/plugin-loader | cordis.yml 加载、插件解析 |
| `include` | @cordisjs/plugin-include | 配置 include 与 patch overlay（DSH 分层 patch 靠它） |
| `group` | @cordisjs/plugin-group | 嵌套插件组 |
| `timer` | @cordisjs/plugin-timer | dispose 时自动清理的定时器 |
| `hmr` | @cordisjs/plugin-hmr | 插件与配置热更新 |
| `logger-console` | @cordisjs/plugin-logger-console | 控制台日志导出器 |

> 原文：`vendor/README.md` 的 manifest 表。上游一栏有的指向 `cordiverse/cordis`（原作者），有的指向 `deepseek-harness/cordis`（DeepSeek 自己的 fork）——准确说是 **fork + vendor + 改名发布**，不是简单复制。

## 为什么 vendor：auditable / patchable / pinned

`vendor/README.md` 原文：

> "so that the harness fully owns its framework layer (auditable, patchable, pinned)."

- **auditable 可审计**：框架源码就在仓库里，出问题直接翻。
- **patchable 可打补丁**：能改框架本身，不等上游发版。
- **pinned 钉死**：commit hash 锁死，不被 npm 语义化版本悄悄升级坑到。

改名发布的原因（`docs/rescope.md` 原文）：几百个包都要 peer-depend cordis，公开发布时它们要能解析 cordis；与其指向原作者没带修改的版本，不如发布自己 fork 的版本；但为了不抢上游名字，改 `@deepseek-ai/*` scope。

## 关键：vendor 之后他们改了一大堆（18 条本地修改）

这证明 vendor 不是「拿来就用」，而是「接管 + 修 bug + 补语义」。`vendor/README.md` 的 Local modifications 清单有 18 条，四条代表：

1. 修 cordis 自己的 3 个**重入 dispose 漏洞**（`fiber.ts` 生命周期 bug）。
2. 修 include 的 **patch 语义**：上游 `insert` 插入的新行，后面的 patch 配不到它（id 索引建太早）——DSH 的分层启动严重依赖「先插后配」。
3. 修一个**「退出码 13、零诊断」的死锁**：HMR 初始扫描把 boot 刚消费的文件重新 announce，导致 include 初始 apply 中途被刷新，回滚 dispose 掉 HMR，HMR teardown 又等那个排队的刷新——死锁。
4. **事务化配置协调**：先验证候选、克隆上打补丁、协调树、成功才提交（上游非原子）。

> 解读：DeepSeek 省下的时间不是「不写框架」，而是把写框架的时间换成「在成熟框架里修它自己都没踩过的坑」。这些坑全是 agent harness 特有诉求逼出来的：热更新、分层 patch、可 dump 配置、事务化重载。

## Cordis 是什么：论文标题就是答案

Cordis 有一篇论文 [_A Programming Paradigm for Spatiotemporal Composability_](https://github.com/cordiverse/paper)，标题里的生造词拆成两个正交维度：

- **时间维（temporal）= 可逆**：组件卸载时能完全撤销副作用（论文的 *revertible effects*）。
- **空间维（spatial）= 依赖**：组件能声明并响应式管理依赖（论文的 *reactive coeffects*）。

> 解读：**核心是「可组合性」，不是「能插插件」**——可替换（模型/工具/存储/agent loop 都从配置换）、可扩展（新能力=新插件挂旁边）、可热更可回滚（卸载即还原）。关键限定词是**没有特权内核**：连 agent loop、会话日志、加载器、事件分发本身都是可替换插件，区别于 Spring 那种「核心写死、只留插件接口」。

## 可复用的结论

1. 做一个可扩展的 agent 系统，最稀缺的不是代码，是「可组合的插件内核 + 依赖注入 + 类型化事件 + 可逆副作用」这套抽象——**认领成熟框架，别自研**。
2. vendor 的代价是**把框架维护责任接过来一部分**：要维护 divergence log、上游每次发版手动 sync。适合「框架就是产品命脉、且团队能改框架」的场景；小团队或插件少，老老实实 `npm install` 更省。

## 来源

- `vendor/README.md`、`docs/rescope.md`
- [cordiverse/paper](https://github.com/cordiverse/paper)
- 仓库：https://github.com/deepseek-ai/deepseek-harness （master）
