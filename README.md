# DeepSeek Harness Playbook

English | [中文](README.zh.md)

> **TL;DR** — DeepSeek Harness went from 0 to 1 in about two months not because the code was written fast, but because of a repeatable engineering method: **adopt** a mature plugin kernel (vendor Cordis) instead of reinventing one, **record** every decision with its rejected alternatives (Agent Notes), **externalize** engineering judgment into skills, and **turn** bugs into process fixes (postmortems). This repo reconstructs that method from the source — ~8,600 files, 2,124 Agent Notes, 11 dev skills, 4 postmortems — and distills it into copy-paste checklists.

> **These aren't invented best practices.** The `skills/` here are distilled from `.agents/skills/` — the skills DeepSeek's development workflow **actually used to build the harness itself** (code review, prose standards, chain-of-thought-leakage trimming, and more). They shipped in the repo, not in a blog post: you can read the originals and copy them directly.

## The method: a four-layer loop

| Layer | Action | In one sentence | Evidence |
|---|---|---|---|
| [01 Foundation](playbook/01-底座-vendor-cordis.md) | Adopt | Don't reinvent a plugin kernel — vendor a mature one (Cordis) | `vendor/` + `docs/rescope.md` |
| [02 Decisions](playbook/02-决策记录-agent-notes.md) | Record | Every non-trivial change ships an Agent Note with rejected alternatives | `.agents/notes/` |
| [03 Execution](playbook/03-动作固化-skills.md) | Codify | Externalize engineering judgment into skills; watch for chain-of-thought leakage | `.agents/skills/` |
| [04 Retrospectives](playbook/04-复盘-postmortem.md) | Attribute | Postmortems ask "why did the guardrails miss it?" and fix the process | `docs/postmortem/` |

## Layout

```
playbook/   The four layers, reconstructed with source citations
skills/     Five reusable checklists distilled from DeepSeek's dev skills
LICENSE     MIT
```

> **Note on language**: the `playbook/` and `skills/` contents are currently authored in Chinese (the reconstruction was written in Chinese). English translations of those pages are planned; the README itself is fully bilingual.

## Evidence boundary (please read)

This repo strictly separates two kinds of content:

- **Source citations**: direct quotes from DeepSeek Harness's `docs/`, `.agents/`, `vendor/`, each with its path.
- **Reconstructor's reading**: engineering synthesis, translation, and inference, marked as such — **not official DeepSeek conclusions**.

If you cite this repo, keep the same distinction. Treating the reconstructor's inference as an official conclusion is exactly the anti-pattern this playbook teaches against.

## Quick start

- To understand the method: start at `playbook/01-底座-vendor-cordis.md`.
- To grab ready-to-use tools: see the five checklists in `skills/`.
- To verify details: every file ends with the original path inside DeepSeek Harness.

## License & source

- This repo: MIT License (see [LICENSE](LICENSE)).
- All reconstructed content derives from [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (MIT, Copyright © 2026 DeepSeek).
