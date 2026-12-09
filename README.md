# Anti-Turtle

**Govern over-defensive behavior in AI agents — with Occam's razor and minimal sufficiency.**

Anti-Turtle is a platform-agnostic [Agent Skill](https://agentskills.io/specification) that governs over-defensive behavior across the full chain from task understanding to final delivery: hypothetical rebuttals, unsolicited caveats, redundant re-verification, scope creep, over-engineering, process-trace pollution, and over-explanation. It keeps thinking resources on solving real problems, finding substantive errors, and achieving the task goal. Zero runtime dependencies.

> 治理 AI Agent 的过度防御行为——以奥卡姆剃刀与最小充分性为最高原则。

---

## 中文简介

**项目定位**：Anti-Turtle 是一个跨平台、零运行依赖的 Agent Skill，治理 AI Agent 在思考、判断、编程、执行、表达及最终产物中的过度防御行为：假想反驳、无端限定、重复验证、范围扩张、过度工程、过程留痕污染、过度解释。核心原则是奥卡姆剃刀——以最小充分性约束思考、行动和表达，分析深度由任务复杂度决定。

**两种使用方式**：
1. **常驻模式**：将 `SKILL.md` 中的「Core behavior rules」合并到你实际使用的 Agent 全局指令（如 `AGENTS.md`、`CLAUDE.md` 或系统提示），日常每个任务自动生效。
2. **Skill 模式**：安装并调用 Anti-Turtle，进行专项治理、审计与行为修正；按需读取 `references/anti-patterns.md`，按 T/E/P/X 分类定位条目。

**治理案例（改写前 → 改写后）**：
- 核实类任务：「我先核对词表，再查资料，再判断纳入，最后更新记录……已核对、已确认、核对通过：文件包含三个候选词。」→「已核实，代码与正文均包含三个候选词。」
- 过度工程：把筛选任务做成「平台词 AND 报酬词必须同笔命中」的机械联立条件，两类客群跑出 0 → 判断标准以实际任务目标为准。
- 历史污染产物：用户否决葱花后写「番茄炒蛋（无葱花版本）」并解释为何无葱花 → 产物只体现当前正确设计。
- 范围扩张：交付生产整改代码时附带测试代码、初始化脚本、操作说明 → 只交付任务声明的产物。

**安装**：将 `anti-turtle/` 目录复制或符号链接到你的 Agent 技能目录（见下方 Installation）。无需任何运行时依赖或脚本。

**模式库**：33 条，四类——T 防御性思考（6）/ E 防御性表达（11）/ P 过度工程（9）/ X 防御性执行（7）。每条含名称、行为特征、中英文识别线索、改写前/改写后/保留三段式案例、来源；案例标注真实/改编/合成。词语命中仅作线索，判断依据任务语境与实际行为。

---

## What it governs

| Category | Examples |
|---|---|
| **T** Defensive thinking | hypothetical-misuse splits, void-target rebuttals, infinite-evidence pursuit, unrelated-risk scanning, concept-analysis inflation, error-avoidance goal displacement |
| **E** Defensive expression | negative-contrast openings, cutting qualifiers, rigor markers, vague weakening, attention-gilding clichés, goal displacement, common-sense explanation, confirmation stacking, process-first narration, disclaimer tails |
| **P** Over-engineering | hypothetical compatibility/fallback/extension points, redundant validation, swallowed exceptions, unnecessary abstraction, reinventing the wheel, unrequested tests, drive-by refactoring, over-strict judgment criteria |
| **X** Defensive execution | re-verifying confirmed items, self-added acceptance criteria, process-trace appending, scope creep, post-completion work-seeking, history polluting deliverables, premature exit & false blocking |

**Judgment principle**: choose the minimally sufficient implementation path according to the task goal, the actual scenario, and existing project requirements. Words and sentence patterns are identification clues only — a hit does not automatically mark behavior defensive. Each pattern carries a *preserve* boundary so anti-defensiveness never becomes anti-accuracy: real risks, established business definitions, necessary verification, error handling, and security boundaries are kept.

## Installation

Clone and place the `anti-turtle/` directory into your agent's skills location:

```bash
git clone https://github.com/mohammedabdalmonim411-afk/anti-turtle.git
# Copy or symlink the anti-turtle/ directory into your skills directory, e.g.:
#   Claude Code:  ~/.claude/skills/anti-turtle
#   Codex:        ~/.codex/skills/anti-turtle
#   Any Agent Skills compatible platform: its skills directory
```

The skill follows the [Agent Skills specification](https://agentskills.io/specification): `SKILL.md` (metadata + instructions) and `references/anti-patterns.md` (on-demand library). No scripts, no runtime dependencies.

## Usage

### Resident mode (daily governance)

Copy the **Core behavior rules** section from [`SKILL.md`](SKILL.md) into the global instructions your agent actually uses (`AGENTS.md`, `CLAUDE.md`, or a system prompt). The rules then apply to every task without loading the skill. `SKILL.md` is the source of truth for these rules.

### Skill mode (dedicated governance)

Invoke Anti-Turtle when the user reports defensive output, or for dedicated audit, review, and behavior correction. The skill loads [`references/anti-patterns.md`](references/anti-patterns.md); locate entries by T / E / P / X category rather than reading end to end.

### Output contract

Output adapts to task type: verification → report the result directly; Q&A → answer directly; complex analysis/research/audit → sufficient depth, sharp conclusions, complete evidence; business documents → domain rules and reader needs; code delivery → actual changes and necessary verification; long tasks → substantive progress and items needing user action.

## Use scenarios

- Reviewing agent output that feels hedged, over-cautious, or padded.
- Auditing a codebase or deliverable for over-engineering and scope creep.
- Correcting an agent that re-verifies settled facts, appends process traces, or keeps working after acceptance.
- Tuning global agent instructions toward minimal sufficiency without losing accuracy.

## Structure

```
anti-turtle/
├── README.md
├── SKILL.md              # source of truth: core rules + judgment + boundaries + output contract
├── LICENSE               # MIT
└── references/
    └── anti-patterns.md  # 33 patterns, T/E/P/X, before/after/preserve cases
```

## Design notes

- **Minimal sufficiency**: global rules stay lean; the detailed library loads on demand. Prefer integrating existing clauses over stacking new layers.
- **No new self-censorship**: rules describe expected behavior directly; they do not impose forced reflection or self-justification loops.
- **No "be concise" stacking**: some models are already concise by default; over-compression, premature stopping, and false blocking are equally governed (X7).
- **Runtime division**: if your platform provides repetition-control or operation-counting mechanisms, leave mechanical counting to them; this skill governs judgment, scope, behavior, and expression.
- **Feedback-driven maintenance**: merge new universal corrections into existing patterns; keep the library ≤ ~40 entries. No A/B framework or quantitative scoring harness is bundled.

## References & acknowledgments

Patterns are independently written, informed by the public works below. Short quotes are attributed; MIT copyright and permission notices are retained here per their license terms.

| Project | License | Copyright | Reuse |
|---|---|---|---|
| [blader/humanizer](https://github.com/blader/humanizer) | MIT | © 2025 Siqi Chen | structural-habit organization, English clues (ideas / short quotes) |
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | MIT | © 2026 歸藏 | before/after/preserve format; §5 hypothetical-enemy, §9 hedge stacking, §25 previous-draft (ideas / short quotes) |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | MIT | © 2025 Hardik Pandya | "trust readers", "not X, it's Y" (short quotes) |
| [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) | MIT | © 2026 MrGeDiao | editing boundaries, evaluation engineering (ideas) |
| [Small-tailqwq/codex-agents-lab](https://github.com/Small-tailqwq/codex-agents-lab) | MIT | © 2026 Small-tailqwq | minimal-change rules, "report adjacent problems" (short quotes) |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | no root LICENSE file (frontmatter self-declares MIT) | — | ideas referenced with attribution; no substantial text copied |
| [kenvix blog](https://kenvix.com/post/codex-prompt/) | no license declared | — | concepts and cases attributed with link; short quotes |
| [Hyacehila/humanizer-zh-next](https://github.com/Hyacehila/humanizer-zh-next) | MIT | © Hyacehila | optional companion reference |

**Research & official sources**: [OES paper (arXiv:2612.04613)](https://arxiv.org/abs/2612.04613), [The Danger of Overthinking (arXiv:2502.08235)](https://arxiv.org/abs/2502.08235), [Lin et al. 2022, Teaching Models to Express Their Uncertainty in Words (OpenAI)](https://openai.com/index/teaching-models-to-express-their-uncertainty-in-words/), [Using GPT-6.2 (OpenAI)](https://developers.openai.com/api/docs/guides/latest-model).

**Community feedback**: Theo Browne open letter (2026-11-17), Every *Vibe Check* (2026-11-17), OpenAI Community threads 1420522 / 1350691.

Optional companions (not dependencies): [shuorenhua](https://github.com/MrGeDiao/shuorenhua) (Chinese text rewriting), [humanizer](https://github.com/blader/humanizer) (English).

## License

[MIT](LICENSE) © 2026 anti-turtle contributors. Third-party components retain their own licenses and copyright notices as listed above.
