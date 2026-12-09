# 🐢 Anti-Turtle

**Stop AI agents from overthinking, overengineering, overexplaining, and overdefending.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-spec%20compatible-2ea44f)](https://agentskills.io/specification)
[![Zero dependencies](https://img.shields.io/badge/runtime%20dependencies-0-lightgrey)](#design-notes)

Anti-Turtle is a platform-agnostic [Agent Skill](https://agentskills.io/specification) that curbs defensive behavior across the whole workflow — from understanding a task to delivering the result. It keeps the agent's effort on solving the actual problem, catching real errors, and getting the task done, guided by **Occam's razor**: do what is sufficient, and no more.

No runtime dependencies. One skill file, one reference library. Works with Claude Code, Codex, Cursor, and [75+ other agents](https://github.com/vercel-labs/skills/blob/HEAD/docs/agents.md).

---

## The problem

You ask for a small fix. The agent comes back with a compatibility layer, three new test files, a refactor of neighboring code, and a paragraph explaining why it *didn't* do the thing you didn't ask for. Sound familiar?

Over-defensive agents tend to:

- 🔁 **Re-check settled facts** — "let me verify once more" long after the answer is confirmed.
- 🏗️ **Overengineer** — fallbacks for impossible cases, abstractions for imaginary futures, tests nobody asked for.
- 🪶 **Over-hedge** — "it's worth noting that, strictly speaking, this may possibly..." instead of a plain answer.
- 🧑‍🏫 **Over-explain** — defining common terms for expert readers.
- 📝 **Leak process into the product** — shipping "v2 (now without scallions)" instead of just the current recipe.
- 🛑 **Quit early or never stop** — crying "blocked" on trivia, or keeps polishing after the task is accepted.

Anti-Turtle names these patterns, gives each a before/after example and a *preserve* boundary, and turns them into a small set of rules you can run every day.

## Quick install

**With the [Skills CLI](https://github.com/vercel-labs/skills)** (Node.js 22.20+):

```bash
npx skills add mohammedabdalmonim411-afk/anti-turtle
```

Add `-g` to install across all projects, or `-a claude-code` / `-a codex` to target one agent. The CLI places the skill in the right directory for each platform automatically.

**Manually** — clone into your agent's skills directory:

```bash
# Claude Code (user-wide)
git clone https://github.com/mohammedabdalmonim411-afk/anti-turtle.git ~/.claude/skills/anti-turtle

# Codex (user-wide)
git clone https://github.com/mohammedabdalmonim411-afk/anti-turtle.git ~/.agents/skills/anti-turtle
```

| Platform | User-wide | Per-project |
|---|---|---|
| Claude Code | `~/.claude/skills/anti-turtle` | `.claude/skills/anti-turtle` |
| Codex | `~/.agents/skills/anti-turtle` | `.agents/skills/anti-turtle` |
| Other Agent Skills platforms | their skills directory | `.agents/skills/anti-turtle` |

The skill is just a directory with `SKILL.md` at its root — copy or symlink it wherever your agent reads skills.

## Before / after

**Verification task** — stop re-checking and narrating:

> ❌ "I first checked the word list, then looked up sources, then decided on inclusion, then updated the record. Verified, confirmed, check passed: the file contains the three keywords."
>
> ✅ "Verified — the code and the document both contain the three candidate keywords."

**Over-engineering** — let criteria follow the goal:

> ❌ A screening task built as "platform keyword AND remuneration keyword must co-occur," returning zero results for two groups.
>
> ✅ Criteria set by the task goal: for high recall, include when the evidence reasonably indicates membership; exclude only when it clearly does not belong.

**History in the product** — ship the current design:

> ❌ After the user rejects scallions: "Tomato and egg (scallion-free version)" — with a note on why there are no scallions.
>
> ✅ Just the current recipe. Correction traces stay in the conversation.

**Scope creep** — deliver what was declared:

> ❌ A production fix shipped with test code, an initialization script, and an operations guide.
>
> ✅ Only the production fix the task asked for.

## What it governs

33 patterns in four categories, each with Chinese and English clues, a before/after case, and a *preserve* note marking legitimate use:

| | Category | Examples |
|---|---|---|
| **T** | Defensive thinking | imaginary-misuse splits, shadowboxing, chasing endless evidence, scanning for unrelated risks, concept-splitting inflation, swapping the goal for "avoid mistakes" |
| **E** | Defensive expression | negative-contrast openings, severing qualifiers, rigor markers, vague hedging, signposting filler, goal swapping, explaining common knowledge, stacked confirmations, process-first narration, disclaimer tails |
| **P** | Over-engineering | imaginary compatibility/fallback/extension points, redundant validation, swallowed exceptions, unnecessary abstraction, reinventing the wheel, unrequested tests, drive-by refactoring, over-strict criteria |
| **X** | Defensive execution | re-checking settled facts, self-imposed acceptance criteria, appended process notes, scope creep, working after "done", history leaking into deliverables, quitting early / crying "blocked" |

**The judgment principle**: pick the simplest implementation that fully satisfies the task goal, the real-world scenario, and the project's conventions. A word match is only a clue — context and actual behavior decide.

**Anti-defensive is not anti-accuracy.** Real risks, established business definitions, necessary verification, error handling, and security boundaries are kept. The library even includes its own reverse failure mode (X7): quitting early, crying "blocked," and over-compressing until meaning is lost.

## Two ways to use it

**1. Resident mode — everyday governance.** Paste the [core rules](SKILL.md#core-rules) from `SKILL.md` into the global instructions your agent reads (`AGENTS.md`, `CLAUDE.md`, or a system prompt). They apply to every task, no skill loading required. `SKILL.md` is the source of truth.

**2. Skill mode — focused work.** Invoke Anti-Turtle when output feels hedged or padded, or for an audit, review, or behavior fix. It loads [`references/anti-patterns.md`](references/anti-patterns.md); jump to the relevant T / E / P / X category rather than reading end to end.

## Structure

```
anti-turtle/
├── README.md
├── SKILL.md              # source of truth: core rules, judgment, boundaries, output contract
├── LICENSE               # MIT
└── references/
    └── anti-patterns.md  # 33 patterns, T/E/P/X, before/after/preserve cases
```

## Design notes

- **Minimal sufficiency** — lean global rules; the detailed library loads on demand. Fold into existing clauses rather than stacking new layers.
- **No new self-censorship** — rules describe what to do, not loops of forced reflection or self-justification.
- **No "be concise" stacking** — some models are already terse; over-compressing and stopping too soon are governed too (X7).
- **Runtime division of labor** — if your platform already guards repetition and operation counts, leave that to it; this skill governs judgment, scope, behavior, and expression.
- **Feedback-driven** — merge new universal corrections into existing patterns; keep the library to ~40 entries. No A/B harness or scoring framework bundled.

---

## 中文简介

**🐢 Anti-Turtle —— 让 AI Agent 不再过度思考、过度工程、过度解释、过度防御。**

Anti-Turtle 是一个跨平台、零运行依赖的 [Agent Skill](https://agentskills.io/specification)，治理 AI Agent 从任务理解到最终交付全过程中的过度防御行为：假想反驳、无端限定、重复验证、范围扩张、过度工程、过程留痕污染、过度解释。最高原则是奥卡姆剃刀——以最小充分性约束思考、行动和表达，分析深度由任务复杂度决定。

**典型痛点**：让它改一个小功能，回来却带着兼容层、三个新测试文件、相邻代码重构，以及一段解释它为什么没做你没要求的事。

**两种用法**：
1. **常驻模式**：把 `SKILL.md` 的核心规则合并进你实际使用的 Agent 全局指令（`AGENTS.md`、`CLAUDE.md` 或系统提示），日常每个任务自动生效。
2. **Skill 模式**：安装并调用 Anti-Turtle 做专项治理、审计与行为修正，按需读取 `references/anti-patterns.md`，按 T/E/P/X 分类定位。

**快速安装**：`npx skills add mohammedabdalmonim411-afk/anti-turtle`（Node 22.20+，`-g` 全局、`-a claude-code/codex` 选平台）；或手动克隆到技能目录（Claude Code `~/.claude/skills/`、Codex `~/.agents/skills/`）。

**模式库**：33 条，四类——T 防御性思考（6）/ E 防御性表达（11）/ P 过度工程（9）/ X 防御性执行（7）。每条含中英文识别线索、改写前/后/保留三段式案例与来源，标注真实/改编/合成。词语命中仅作线索，判断依据任务语境与实际行为。**反防御不反准确性**：真实风险、既定业务口径、必要验证、错误处理与安全边界照常保留。

---

## References & acknowledgments

The rules and patterns are **original work**. They were informed by the public projects and sources below. Short quotations are attributed; MIT-licensed sources retain their copyright notices. Projects without a license file are referenced for **ideas only**, with attribution and a link — no text is copied from them.

| Project | License | Copyright | What we drew on |
|---|---|---|---|
| [blader/humanizer](https://github.com/blader/humanizer) | MIT | © 2025 Siqi Chen | structural-habit organization, English clues (ideas / short quotes) |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | MIT | © 2026 歸藏 | before/after/preserve format; §5 imaginary opponents, §9 stacked hedges, §25 previous-draft (ideas / short quotes) |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | MIT | © 2025 Hardik Pandya | "trust the reader", "not X, it's Y" (short quotes) |
| [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) | MIT | © 2026 MrGeDiao | editing boundaries, evaluation engineering (ideas) |
| [Small-tailqwq/codex-agents-lab](https://github.com/Small-tailqwq/codex-agents-lab) | MIT | © 2026 Small-tailqwq | minimal-change rules, "report neighboring problems" (short quotes) |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | no root LICENSE file (frontmatter self-declares MIT) | — | ideas only, attributed; no text copied |
| [kenvix blog](https://kenvix.com/post/codex-prompt/) | no license declared | — | concepts and cases attributed with a link; short quotes |
| [Hyacehila/humanizer-zh-next](https://github.com/Hyacehila/humanizer-zh-next) | MIT | the humanizer-zh-next authors | optional companion reference |

**Research & official sources**: [Over-Engineering Score (arXiv:2612.04613)](https://arxiv.org/abs/2612.04613) · [The Danger of Overthinking (arXiv:2502.08235)](https://arxiv.org/abs/2502.08235) · [Lin et al. 2022, Teaching Models to Express Their Uncertainty in Words (OpenAI)](https://openai.com/index/teaching-models-to-express-their-uncertainty-in-words/) · [Using GPT-6.2 (OpenAI)](https://developers.openai.com/api/docs/guides/latest-model).

**Community feedback**: Theo Browne's open letter (2026-11-17), Every's *Vibe Check* (2026-11-17), OpenAI Community threads 1420522 / 1350691.

**Tooling**: installation via the [Skills CLI](https://github.com/vercel-labs/skills) (MIT, © Vercel Labs); format per the [Agent Skills specification](https://agentskills.io/specification).

Optional companions, not dependencies: [shuorenhua](https://github.com/MrGeDiao/shuorenhua) (Chinese prose rewriting), [humanizer](https://github.com/blader/humanizer) (English).

## License

[MIT](LICENSE) © 2026 anti-turtle contributors. Third-party components keep their own licenses and copyright notices as listed above.
