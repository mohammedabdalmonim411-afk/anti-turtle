# 🐢 Anti-Turtle

**Stop GPT-6.2 from overthinking, overengineering, overexplaining, and overdefending.**

Built primarily for GPT-6.2, especially Astra. Designed for any AI agent that turns simple tasks into defensive reasoning, unnecessary engineering, and endless verification.

**专治 GPT-6.2 披甲龙龟模式。让 AI 专注于解决问题，而非过度防御。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-spec%20compatible-2ea44f)](https://agentskills.io/specification)
[![Built for GPT-6.2](https://img.shields.io/badge/built%20for-GPT--6.2%20Astra-8a2be2)](#why-anti-turtle)
[![Zero dependencies](https://img.shields.io/badge/runtime%20dependencies-0-lightgrey)](#design-notes)

Anti-Turtle is an [Agent Skill](https://agentskills.io/specification) born from hands-on GPT-6.2 agent work — especially Astra — and a large body of real agent task cases. It curbs over-defensive behavior across the **whole behavior chain**: thinking, judgment, execution, coding, and final expression. The rules are model-agnostic, so they help any agent, but GPT-6.2 is the primary target. The guiding principle is **Occam's razor**: do what is sufficient, and no more.

No runtime dependencies. One skill file, one reference library. Built on the Agent Skills specification, so it works with any compatible agent — Claude Code, Codex, Cursor, and others.

---

## Why Anti-Turtle

GPT-6.2 — Astra in particular — is a capable model that, in real agent work, often armors itself like a turtle: it over-defends instead of solving the problem. Anti-Turtle was built to govern exactly these behaviors:

- 🧠 **Over-defensive reasoning** — thinking aimed at avoiding mistakes rather than finishing the task.
- 🥊 **Imaginary rebuttals** — shadowboxing objections nobody raised.
- 🏗️ **Overengineering** — compatibility layers, fallbacks, abstractions, and tests nobody asked for.
- 🧑‍🏫 **Overexplaining** — defining common terms for expert readers.
- 🪶 **Unnecessary hedging and caveats** — qualifiers and disclaimers that carry no information.
- 🔁 **Redundant verification and execution** — re-checking settled facts, re-running confirmed steps.
- 📈 **Scope creep** — delivering well beyond the declared boundary.
- 📝 **Revision history leaking into deliverables** — shipping "v2 (now without scallions)" instead of the current design.

**How it differs from a humanizer.** A humanizer-style skill polishes prose after the fact. Anti-Turtle governs the entire chain that produces the prose — what the agent thinks, decides, builds, runs, and finally says — so the defensiveness is removed at the source, not just rewritten at the end.

## Install

### Authorized auto-install (recommended)

Copy this prompt to your agent. It identifies your environment, explains the impact, asks for your authorization, then installs and verifies automatically. **For Codex the recommended path is Strict Mode** — forced resident via `developer_instructions`, so the strengthened rules and all 33 pattern points enter your daily working context without invoking the skill. Other platforms choose their strongest native resident mechanism. The three tiers remain available as options.

```text
Install the open-source Agent Skill "Anti-Turtle" (https://github.com/mohammedabdalmonim411-afk/anti-turtle) and set it up for my environment. Anti-Turtle curbs over-defensive behavior in AI agents — overthinking, imaginary rebuttals, overengineering, overexplaining, redundant verification, scope creep, and revision history leaking into deliverables — primarily targeting GPT-6.2, especially Astra. Follow this workflow:

1. Read the project files (README.md, SKILL.md, references/strict-mode.md, references/anti-patterns.md). Identify my actual agent platform, model, configuration, and existing rules.
2. Determine the concrete install plan for this environment. For Codex, default to Strict Mode: inject the complete spec block from references/strict-mode.md into developer_instructions in the effective Codex config ($CODEX_HOME/config.toml, default ~/.codex/config.toml), wrapped in the documented block markers (the verified native forced-resident mechanism). For other platforms, choose the strongest native persistent instruction layer — additive, reaching sub-agents, refreshed after compaction; never replace the model's built-in instructions.
3. Before changing anything, explain to me in natural language: what Anti-Turtle does, how it persists, the scope of impact, exactly which files/keys you will modify, and any existing instructions that may need adjusting. Organize this explanation yourself based on the actual situation.
4. Wait for my explicit authorization. If I have already given install authorization that covers the actual modification scope, proceed directly. Then complete the install, integrate with my existing config, and verify it takes effect.
   - Codex: read and preserve my existing developer_instructions, merge and de-duplicate (never stack the same rules twice), resolve only conflicts I authorize, and leave all other config unchanged. Register the skill via the native mechanism so the full case library stays available for focused audits. Make the install idempotent — safe to re-run and to update versions without duplicating rules.
   - Keep my existing rules; integrate and de-duplicate by task relevance + minimal sufficiency. Do not add files or mechanisms I did not ask for.
5. Verify in a NEW session that the full spec is resident (name patterns P9 and X7 and the four category counts) and that a sub-agent inherits it. Distinguish what you empirically verified from what you infer from documentation. Then briefly report the final result and how to uninstall / restore my config.

Governance scope: Anti-Turtle governs user-configurable task behavior, thinking direction, engineering implementation, and expression. It preserves the platform's native permission, authorization, and security mechanisms. Follow Anti-Turtle's own minimal-sufficiency principle throughout: sufficient, not over-engineered.
```

### Skill-file install (manual)

These install the **skill files** only. Strict Mode's resident configuration is then completed by your agent — use the authorized prompt above.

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

## Three governance tiers

Choose the intensity that fits your needs. **For Codex, the recommended install path is Strict Mode**; the three tiers remain available as options:

| Tier | What runs | Choose when |
|---|---|---|
| **Skill mode** | Loads on demand for audits, reviews, behavior fixes. | Occasional governance; you invoke it. |
| **Always-on mode** | Core rules pasted into your global instructions (`AGENTS.md`, `CLAUDE.md`, system prompt). | Everyday governance via the normal instruction file. |
| **Strict mode** | The full strengthened spec forced into the platform's persistent instruction layer. | Persistent over-defense (notably GPT-6.2 Astra) that lighter tiers do not curb. |

**Skill mode.** Invoke Anti-Turtle when output feels hedged or padded, or for an audit/review/fix. It loads [`references/anti-patterns.md`](references/anti-patterns.md); jump to the relevant T/E/P/X category.

**Always-on mode.** Paste the [core rules](SKILL.md#core-rules) into the global instructions your agent reads. They apply to every task, no skill loading required. `SKILL.md` is the source of truth.

**Strict mode.** Force the complete specification — strengthened core rules, suppression list, conflict governance, and all 33 pattern governance points — into the most persistent native instruction layer your platform offers, so it applies to every task, reaches sub-agents, and survives compaction. The ready-to-inject spec, per-platform steps, and evidence are in [`references/strict-mode.md`](references/strict-mode.md).

*Codex (verified).* Set `developer_instructions` in `~/.codex/config.toml` to the complete spec block from `references/strict-mode.md`. This is an additive developer message injected every session — verified on Codex CLI 0.173.0 (a fresh main session and a native spawned sub-agent both carry the full 33-pattern spec). Do **not** use `model_instructions_file`, which overrides the model's built-in instructions and is discouraged by OpenAI.

```toml
developer_instructions = '''
<paste the complete spec block from references/strict-mode.md>
'''
```

*Other platforms.* Use the authorized auto-install prompt in the [Install](#install) section to let your agent find its own strongest native resident layer.

**Verified vs inferred.** Empirically verified on Codex 0.173.0: `developer_instructions` injection, full-spec presence in a fresh session, and native sub-agent inheritance. Mechanism inference supported by upstream source (not empirically simulated locally): compaction persistence — Codex refreshes developer instructions after compaction (openai/codex #10574, #53872). Mechanisms on other platforms are adapt-per-platform and not all verified.

**Applicable conditions.** Strict Mode suits users who want governance without remembering to invoke it, and models that over-defend under lighter tiers. It adds a persistent instruction block to every session; if you only need occasional governance, prefer Skill or Always-on mode. Anti-defensive is not anti-accuracy — real risks, established definitions, necessary verification, and security boundaries are preserved.

### Installation

Use the **authorized auto-install prompt** in the [Install](#install) section above. It guides your agent to identify the platform, explain the impact, obtain your authorization, merge with existing config (idempotent — no duplicate stacking), verify in a new session, and report the result with uninstall/recovery steps. For Codex it defaults to Strict Mode via `developer_instructions`.

## Structure

```
anti-turtle/
├── README.md
├── SKILL.md              # source of truth: core rules, judgment, boundaries, output contract
├── LICENSE               # MIT
└── references/
    ├── anti-patterns.md  # 33 patterns, T/E/P/X, before/after/preserve cases
    └── strict-mode.md    # Strict Mode: complete injectable resident spec + mechanism evidence
```

## Design notes

- **Minimal sufficiency** — lean global rules; the detailed library loads on demand. Fold into existing clauses rather than stacking new layers.
- **Anchored to your objective** — work stays anchored to the user's established goal (no silent substitution, scope creep, or raised acceptance bar); thinking turns into concrete progress rather than redefinition or self-justification; missing information is resolved from context, evidence, and project conventions before asking.
- **No new self-censorship** — rules describe what to do, not loops of forced reflection or self-justification.
- **No "be concise" stacking** — some models are already terse; over-compressing and stopping too soon are governed too (X7).
- **Runtime division of labor** — if your platform already guards repetition and operation counts, leave that to it; this skill governs judgment, scope, behavior, and expression.
- **Feedback-driven** — merge new universal corrections into existing patterns; keep the library to ~40 entries. No A/B harness or scoring framework bundled.

---

## 中文简介

**🐢 Anti-Turtle —— 专治 GPT-6.2 披甲龙龟模式。让 AI 专注于解决问题，而非过度防御。**

Anti-Turtle 源于对 GPT-6.2（尤其是 Astra）的实际 Agent 使用体验与大量真实任务案例，治理从思考、判断、执行、编程到最终表达的**完整行为链**中的过度防御行为：过度防御性思考、假想反驳与虚空打靶、过度工程、过度解释、无意义的限定与免责、重复验证与冗余执行、任务范围膨胀、纠错历史污染最终产物。

**与普通 Humanizer 的区别**：Humanizer 类技能只在事后润色文字；Anti-Turtle 治理产生文字的整条行为链——想什么、判断什么、建什么、跑什么、最终说什么——从源头去除防御性，而非只在末端改写。

规则保持模型无关，以 GPT-6.2 为主要治理对象，同时兼容任何符合 [Agent Skills 规范](https://agentskills.io/specification)的模型与平台。最高原则是奥卡姆剃刀——以最小充分性约束思考、行动和表达。

**三档治理强度**：
1. **Skill 模式**：安装并调用 Anti-Turtle 做专项治理、审计与行为修正，按需读取 `references/anti-patterns.md`，按 T/E/P/X 分类定位。
2. **常驻模式**：把 `SKILL.md` 核心规则合并进你实际使用的 Agent 全局指令（`AGENTS.md`、`CLAUDE.md` 或系统提示），日常每个任务自动生效。
3. **Strict 强制常驻模式**：把完整强化规范（核心规则 + 压制清单 + 冲突治理 + 33 条模式治理要点）注入平台最持久的原生指令层，每会话自动生效、主/子 Agent 继承、上下文压缩后持续有效。Codex 用 `~/.codex/config.toml` 的 `developer_instructions`（已实测，CLI 0.173.0）；完整可注入规范、各平台安装与机制证据见 `references/strict-mode.md`。适合 GPT-6.2 Astra 等轻量治理下仍过度防御的模型。已实测：注入生效、新会话含完整 33 条、原生子 Agent 继承；压缩后持续有效系据上游源码（#10574/#53872）推断，未本地模拟。

**安装（推荐授权式自动安装）**：把 README「Install」节的授权式自动安装提示词复制给你的 Agent——它会识别环境、说明影响、取得授权后自动完成 Strict Mode 常驻配置与生效验证（Codex 默认走 `developer_instructions`）。`npx skills add mohammedabdalmonim411-afk/anti-turtle`（Node 22.20+）或手动克隆到技能目录（Claude Code `~/.claude/skills/`、Codex `~/.agents/skills/`）仅安装 Skill 文件，Strict Mode 常驻配置需由 Agent 进一步完成。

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
