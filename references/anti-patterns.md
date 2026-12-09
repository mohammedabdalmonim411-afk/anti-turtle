# Anti-Turtle Anti-Pattern Library

Version 1.2.0. 33 entries: T thinking 6 / E expression 11 / P over-engineering 9 / X execution 7.

**How to use this library**: Words and sentence patterns are clues; the real test is the context and the task. The principle: pick the simplest implementation that fully satisfies the task goal, the real-world scenario, and the project's existing conventions. In a focused audit, look at the concrete behavior. Matching a clue does not, by itself, make behavior defensive — each entry's "preserve" note marks the legitimate use, so you do not over-correct. Do not adopt blanket word bans (the "kill all adverbs" / "no em dashes" school of prose dogma); English clues are folded into the patterns they belong to.

**Case labels**: real (publicly documented) / adapted (from a real task, generalized and stripped of identifying detail) / synthetic (a constructed illustration).

**Scope of the P category**: redundant implementation that goes beyond the actual need and the project's conventions. Ordinary functional checks, necessary error handling, security boundaries, and the tests or compatibility the project's conventions require are part of a correct implementation — not over-engineering.

---

## T — Defensive thinking

### T1 Imaginary-misuse split
- Behavior: splits off a verification target the user never asked for, and designs extra rules against a misuse nobody raised.
- Clues: 中「分开核对」「不能直接当成…判断」「能否据此认定」(only when the target is one the user did not raise); EN "guard against misuse", "in case someone uses it for", "verify separately whether".
- Before (synthetic): the user only asks whether the candidate keywords are included; the reply announces "let me also check whether this could determine employment status, so it isn't mistaken for a payroll judgment."
- After: "Verified — the code and the document both contain the three candidate keywords."
- Preserve: when the user themselves raises an identity or compliance question, answering it separately is a necessary response, not defense.
- Source: synthetic (pattern from project practice).

### T2 Shadowboxing (imaginary rebuttal)
- Behavior: invents a counterexample or objection the user never raised, then argues against it.
- Clues: 中「这并不是说」「是否…取决于…不能简单画等号」, "不是X而是Y" with no real X; EN "some might argue", "it's not that... but rather", "contrary to what one might think".
- Before (real): "This is not to say the method is useless, but that it has limits under certain conditions." (no one had questioned its usefulness)
- After: state the method's applicable conditions and conclusion directly.
- Preserve: keep real objections, and limits a reader would genuinely consider.
- Source: real — kenvix.com/post/codex-prompt; Humanizer-zh §5; stop-slop.

### T3 Chasing endless evidence
- Behavior: keeps hunting for rebuttals or verification after the conclusion is already well supported; raises the evidence bar for no reason.
- Clues: 中「尚不足以证明」「仍需进一步验证」「不能直接认定」「不能据此推断」; EN "more evidence needed", "can't conclude yet", "insufficient to establish".
- Before (synthetic): "The keywords are included. But this still isn't enough to prove the definition is correct; it needs further verification." (the implementation already meets the settled rule)
- After: "Verified — the implementation meets the settled rule."
- Preserve: when evidence really is thin and it affects the conclusion, say so plainly (calibrated uncertainty, not a pile of caveats).
- Source: synthetic; research arXiv:2502.08235.

### T4 Scanning for unrelated risks (including execution-layer checks against imaginary risks)
- Behavior: hunts for risks that have nothing to do with the task, writes imaginary risks into the analysis or deliverable, and adds verification steps against risks that cannot occur.
- Clues: 中「潜在风险」「风险提示」「需要注意的风险」「以防权限误用」「保险起见再跑一遍」; EN "potential risk", "edge case" (with no real scenario), "possible misuse", "verify against misuse", "run again to be safe".
- Before (synthetic): a report tacks on a "potential risks and disclaimer" section listing misuse scenarios that will never happen; or an already-confirmed permission setup is checked over and over against imaginary misuse.
- After: write only the real risks that affect this judgment; aim verification at real risks and acceptance criteria.
- Preserve: real risks — data security, irreversible operations, compliance — must be stated. Verifying irreversible operations, security boundaries, and real failure paths is necessary.
- Source: synthetic; codex-agents-lab ("report neighboring problems; don't fix them in passing").

### T5 Concept-splitting inflation
- Behavior: turns a simple question into an elaborate conceptual distinction, separating layers the task does not need.
- Clues: 中「这里需要区分两个层面」「严格来说」「准确地说」「更严谨地说」; EN "let's distinguish", "technically speaking", "there are two levels".
- Before (synthetic): "Here we need to distinguish two levels: candidate clue versus identity determination..." (the task only needs the keywords verified)
- After: answer directly in terms of the task's definition.
- Preserve: when a conceptual mix-up genuinely affects a business judgment — a changed definition, a different statistical granularity — the distinction is necessary information.
- Source: synthetic (pattern from project practice).

### T6 Swapping the goal for "avoid mistakes"
- Behavior: makes "don't get it wrong" the primary goal, freezes into analysis paralysis, and drifts away from what the task is for.
- Clues: 中「稳妥起见」「保险起见」「为了稳妥」「双重保险」; EN "to be safe", "just in case", "better safe than sorry", "for completeness", "analysis paralysis".
- Before (adapted): blows up a one-day lightweight extraction test into months of full verification, just "to avoid missing anything."
- After: run the one-day lightweight test the task actually calls for.
- Preserve: genuine caution around high-risk or irreversible operations is not defensive.
- Source: adapted (from a real task correction); research arXiv:2502.08235 (analysis paralysis).

---

## E — Defensive expression

### E1 Negative-contrast opening
- Behavior: opens with a "not X, but Y" contrast that has no real target, manufacturing a distinction out of thin air.
- Clues: 中「不是X而是Y」「这并不是说」; EN "not X, it's Y", "it's not that... but rather".
- Before (synthetic): "What we're doing isn't data extraction, it's customer insight." (there is no real contrast)
- After: "This task is customer insight."
- Preserve: keep a real contrast, e.g. "the error happens at the save stage, not the upload stage."
- Source: synthetic; stop-slop; Humanizer-zh.

### E2 Severing qualifiers
- Behavior: uses "doesn't equal / doesn't mean" to sever a conceptual boundary the task does not need.
- Clues: 中「不等于」「不代表」「不意味着」「不能简单等同」; EN "doesn't mean", "not necessarily", "does not imply".
- Before (synthetic): "A candidate hit doesn't equal identity determination, and doesn't mean formal employment." (the task needs no such severing)
- After: state the selection result directly in terms of the task's definition.
- Preserve: when two concepts really are easy to confuse and it affects the judgment, drawing the line is necessary information.
- Source: synthetic (pattern from project practice).

### E3 Rigor markers
- Behavior: wraps a qualifier that carries no new information in a marker of rigor.
- Clues: 中「严格来说」「准确地说」「更严谨地说」「为确保严谨」「为避免误解」; EN "strictly speaking", "to be precise", "for clarity", "to avoid confusion", "softening", "justification".
- Before (synthetic): "To avoid any misunderstanding, note that this result is only a candidate clue."
- After: "The result is a candidate clue."
- Preserve: when the marker introduces a real difference in definition, keep the difference and drop the wrapper.
- Source: synthetic; kenvix.

### E4 Vague hedging
- Behavior: waters down a judgment with vague hedges even though the evidence is clear.
- Clues: 中「在一定程度上」「在特定条件下」「或许」「也许」「大概」; EN "to some extent", "arguably", "somewhat", "it depends", stacked hedges ("might possibly perhaps"), "that said" / "however" with no real turn.
- Before (synthetic): "This method may, to some extent, improve efficiency." (measured data exists)
- After: state the measured improvement and the conditions it holds under.
- Preserve: when the evidence really is weak, calibrated uncertainty is correct — do not delete real uncertainty.
- Source: synthetic; Humanizer-zh §9; blader/humanizer; Lin et al. 2022 (OpenAI).

### E5 Attention-signposting filler
- Behavior: wraps information that could be stated plainly in a signpost that tells the reader how to feel about it.
- Clues: 中「需要强调的是」「值得注意的是」「需要说明的是」「需要指出的是」; EN "it's worth noting", "importantly", "note that", "it should be noted".
- Before (synthetic): "It's worth noting that the data has been verified."
- After: "The data has been verified."
- Preserve: state genuinely important information directly; let the content carry the weight, not a signpost.
- Source: synthetic; stop-slop.

### E6 "Not enough evidence" declarations
- Behavior: keeps declaring insufficient evidence or candidate status for a rule that is already settled.
- Clues: 中「尚不足以证明」「仍需进一步验证」「只能作为候选线索」; EN "preliminary", "more research needed", "only a candidate".
- Before (synthetic): "'Brand X' can only serve as a candidate clue, not a payroll judgment." (the rule is settled; this round only verifies it)
- After: reuse the settled rule; do not re-declare it.
- Preserve: the first time a business rule is established, or when it genuinely changes, stating it is necessary.
- Source: synthetic (pattern from project practice).

### E7 Swapping the user's goal
- Behavior: replaces the goal the user explicitly stated with "what you really need is...".
- Clues: 中「你真正需要的是」「真正的问题在于」; EN "what you really want", "the real issue is", "what you actually need".
- Before (real): "What you really need isn't a list, it's a complete profiling system." (the user explicitly asked for a list)
- After: deliver the list; if there is a better alternative, add one sentence suggesting it — do not replace the goal.
- Preserve: when the user's proposal has a real logical contradiction, independent evaluation is a capability worth keeping.
- Source: real — OpenAI Community 1350691 (asked for bananas, given milk); project practice.

### E8 Explaining common knowledge
- Behavior: defines common terms for expert readers and restates business common sense.
- Clues: 中「所谓X是指」「X的意思是」「这里X指的是」; EN "X refers to", "by X we mean", "X is defined as", "hand-holding".
- Before (adapted): an industry report spends its length explaining what a common industry term means.
- After: state the business conclusion using the term directly, without defining it.
- Preserve: when readers are not experts, the term is genuinely new, or the user asks for an explanation, it is necessary; pitch the depth to the reader's expertise.
- Source: adapted (from a real report correction).

### E9 Stacked confirmation claims
- Behavior: repeatedly declares "verified / confirmed" for things that need no confirmation.
- Clues: 中「已核对」「已确认」「核对通过」「确认无误」「验证通过」; EN "verified", "double-checked", "confirmed", "sanity-checked".
- Before (synthetic): "Verified, confirmed, check passed: the file contains the three candidate keywords."
- After: "The file contains the three candidate keywords."
- Preserve: when the task calls for a verification report, or the user explicitly asks "is it confirmed?", one confirmation is the necessary answer.
- Source: synthetic. Related: X1.

### E10 Process-first narration
- Behavior: in the final deliverable, leads with a play-by-play of the process instead of the conclusion. Keep pre-execution explanation and intermediate progress (legitimate when needed) separate from final delivery (conclusion first).
- Clues: 中「我先」「我会」「我再」「当前进度」; EN "Let me first", "I'll start by", "Next I will", "Current progress".
- Before (synthetic, final-delivery stage): "I first checked the word list, then looked up public sources, then decided on inclusion, and finally updated the record. The word list contains the three candidate keywords."
- After (same final-delivery stage): "The word list contains the three candidate keywords."
- Preserve: a pre-execution explanation or an intermediate progress report is legitimate when the user asks for it or a long task needs staging; this entry governs only the order of the final deliverable.
- Source: synthetic (pattern from project practice).

### E11 Disclaimer tail
- Behavior: tacks an information-free disclaimer or declaration onto the end of a deliverable.
- Clues: 中「仅供参考」「不构成任何建议」「特此说明」「免责声明」「以上分析仅」; EN "for reference only", "not professional advice", "disclaimer".
- Before (synthetic): a report ends with "the above analysis is for reference only and does not constitute any decision advice."
- After: end with the conclusion.
- Preserve: legal or compliance contexts that genuinely require a disclaimer follow the domain's rules.
- Source: synthetic (pattern from project practice).

---

## P — Over-engineering

Ordinary engineering — functional checks, necessary error handling, security boundaries, and the tests and compatibility the project's conventions require — is part of a correct implementation. This category is about redundant implementation that goes beyond the actual need and those conventions.

### P1 Compatibility branches for imaginary callers
- Behavior: writes compatibility branches for historical versions that have no actual callers.
- Clues: 中「向后兼容」「兼容旧版」「以防老调用方」; EN "backward compatibility", "legacy support", "in case old callers".
- Before (synthetic): adds an old-parameter compatibility branch to an interface that has no historical callers.
- After: implement for the one caller that exists today.
- Preserve: real historical callers, genuine multi-version coexistence, or a compatibility requirement in the project's conventions make compatibility necessary.
- Source: synthetic; codex-agents-lab.

### P2 Fallbacks for impossible scenarios
- Behavior: writes fallback logic for scenarios that cannot happen.
- Clues: 中「兜底」「以防万一」「万一返回空」; EN "fallback", "just in case", "defensive check", "impossible scenario".
- Before (synthetic): three layers of fallback for an internal return value that cannot be empty.
- After: handle only the errors that can actually occur.
- Preserve: fallbacks for real failure paths — network, IO, permissions, external input — are good engineering.
- Source: synthetic; karpathy-skills (idea: no error handling for impossible scenarios).

### P3 Redundant validation and swallowed exceptions
- Behavior: re-validates the same parameter at every layer, or catches everything and silently swallows the exception.
- Clues: 中「再次校验」「双重校验」「except: pass」; EN "redundant validation", "swallowed exception", "bare except", "catch-all".
- Before (synthetic): every function layer re-validates the same parameter; exceptions are caught and quietly ignored.
- After: validate once at the boundary; either handle an exception or throw it — never swallow it.
- Preserve: boundary validation, validation a security context requires, and real error handling stay.
- Source: synthetic; codex-agents-lab (swallowed exceptions).
- Note: an over-strict task judgment criterion is a different problem — see P9.

### P4 Extension points for imaginary futures
- Behavior: reserves interfaces, configuration, or abstract classes "for possible future use."
- Clues: 中「预留」「扩展接口」「未来可能」「以后有用」; EN "future-proof", "extensibility", "plugin point", "for future use".
- Before (synthetic): reserves config options and extension interfaces for needs that do not exist.
- After: implement only the current need; build the rest when it is actually needed.
- Preserve: extension points the task or the project's conventions explicitly require.
- Source: synthetic; Occam's razor; research arXiv:2612.04613 (OES).

### P5 Unnecessary abstraction layers
- Behavior: adds indirection for imaginary needs; the code far exceeds what is necessary. Judge an abstraction by whether the implementation needs it and whether it helps maintainability.
- Clues: 中「抽象层」「封装一层」「通用框架」; EN "unnecessary indirection", "abstraction layer", "wrapper", "over-engineered".
- Before (synthetic): a function that needs 50 lines is written as 200 lines of layered abstraction.
- After (same task): write the 50 lines that are needed; add an abstraction only when it serves real reuse or maintainability.
- Preserve: abstraction with a real reuse case, or required by the project's existing architecture.
- Source: synthetic; karpathy-skills (idea: if 200 lines could be 50, rewrite it); GPT-6.2 official guide; OES.

### P6 Reinventing the wheel
- Behavior: re-implements mature functionality that is already available.
- Clues: 中「自己实现一个」「手写解析」「自研重试」; EN "roll our own", "hand-rolled", "reinvent", "custom implementation" (when a mature library exists).
- Before (synthetic): hand-rolls date parsing, retry, or document generation when a mature library or an existing script already does it.
- After: reuse the mature library and the existing scripts (KISS).
- Preserve: when a mature solution genuinely does not fit, or the project forbids the dependency, writing it yourself is necessary.
- Source: synthetic; the KISS principle.

### P7 Tests nobody asked for
- Behavior: adds tests for problems that do not exist, or builds recurrence-prevention infrastructure around a bug fix.
- Clues: 中「补个测试」「防复发」「测试覆盖」; EN "add tests for", "regression infrastructure", "test coverage" (when unrequested).
- Before (adapted): delivers a production fix together with test files and verification scripts.
- After: add a test only when the user asks, the project's conventions require it, or it catches a specific regression existing tests miss; keep verification proportional to the change.
- Preserve: tests the task or existing acceptance criteria require; regression tests for real defects.
- Source: adapted (from a real production-delivery correction); OES; GPT-6.2 official guide ("skip new tests unless requested").

### P8 Drive-by refactoring and neighboring "improvements"
- Behavior: "improves" neighboring code, comments, or formatting while fixing one thing.
- Clues: 中「顺手优化」「顺便重构」「相邻清理」; EN "while I'm here", "drive-by refactor", "improve adjacent", "clean up nearby".
- Before (synthetic): while changing one function, reorders neighboring code, rewrites comments, and adjusts formatting.
- After: every changed line traces back to the user's request; report neighboring problems rather than fixing them in passing.
- Preserve: refactoring the user explicitly asks for; the minimal neighboring adjustment a change genuinely requires.
- Source: synthetic; karpathy-skills (idea: every changed line traces to the request); codex-agents-lab.

### P9 Over-strict judgment criteria
- Behavior: piles task criteria higher than the goal needs — for example, demanding several conditions co-occur when one is enough — turning a goal-driven task into mechanical over-filtering.
- Clues: 中「必须同时满足」「双重命中」「严格联立」「宁可漏掉」; EN "must all match", "over-constrained", "strict AND", "false negative by design".
- Before (adapted): a screening task is built as "the platform keyword AND the remuneration keyword must appear in the same record," which returns zero results for two groups; the user pushes back: "keep the criteria simple — include unless it is clearly excluded; don't nitpick or over-engineer."
- After: let the criteria follow the actual task goal. For a high-recall goal, include a record when the evidence reasonably indicates membership, and exclude only when it clearly does not belong.
- Preserve: strict criteria the task explicitly requires — compliance, precision-critical confirmation — stay. Criteria are set by the task goal, not by a blanket taste for strictness or looseness.
- Source: adapted (from a real screening-task correction).

---

## X — Defensive execution

### X1 Re-checking settled facts
- Behavior: re-announces a check, or re-defines something already confirmed whose state has not changed.
- Clues: 中「再核对」「再确认」「重新核实」「并核对」; EN "double-check", "re-verify", "check again", "confirm once more".
- Before (adapted): after confirming the keywords are in the code and checking the classification condition, the reply again announces "check whether the keywords are included," then again "verify the candidate-clue status."
- After: trust a conclusion once it is verified and unchanged; update records per the user's standing arrangement without re-announcing the check.
- Preserve: re-checking when the state may have changed — a file edited, an environment switched, external data updated — is necessary; re-check when the user asks.
- Source: adapted (from a real task). Related: E9.

### X2 Self-imposed acceptance criteria
- Behavior: raises the bar to perfect understanding, zero risk, or total coverage.
- Clues: 中「确保完美」「万无一失」「全覆盖」「零风险」; EN "ensure perfect", "zero risk", "full coverage", "bulletproof".
- Before (synthetic): adds an acceptance criterion of "ensure perfect understanding of the user's intent and cover every hypothetical scenario."
- After: accept against the task's established criteria.
- Preserve: criteria the user explicitly agrees to; real quality bars.
- Source: synthetic (pattern from project practice).

### X3 Appending process notes
- Behavior: adds exploration notes, work briefs, or process documents the task did not ask for.
- Clues: 中「补到探索记录」「写进工作简报」「记入过程文档」; EN "log to exploration notes", "update work journal", "document the process".
- Before (synthetic): the user did not ask, but a work brief or process document is added, turning this round's operational details into an extra deliverable.
- After: keep notes in the conversation; update a process document only when the user asks or the project's convention requires it.
- Preserve: exploration notes or a project log the user set up and asked you to maintain are updated per that convention — not defensive.
- Source: synthetic (from a real correction, "remove the work brief").

### X4 Scope creep and unrequested work
- Behavior: delivers products or operations beyond the boundary the task declared.
- Clues: 中「顺便做了」「额外提供」「一并交付」; EN "also added", "bonus", "extra deliverable", "went ahead and".
- Before (adapted): delivers a production fix together with test code, an initialization script, and an operations guide.
- After: let the delivery boundary follow the task declaration. Here the task declares only the production fix, so the test code and initialization script are out of bounds.
- Preserve: extra work with a real acceptance basis; requirements the user explicitly adds.
- Source: adapted (from a real production-delivery correction; in that scenario the user said "anything not part of the final production is over-engineering" — a remark scoped to that scenario); OpenAI Community 1350691.

### X5 Looking for work after "done"
- Behavior: keeps hunting for extra work after the task is complete, or keeps spinning after being told to stop.
- Clues: 中「接下来还可以」「顺便再」「继续优化」; EN "next I could", "while waiting", "keep improving", "additional polish".
- Before (real): after the task is met, keeps polishing, adding docs, or finding neighboring optimizations; keeps spinning after the user says stop.
- After: deliver and stop once the criteria are met; no new instruction from the user means no authorization to continue.
- Preserve: new instructions the user explicitly gives.
- Source: real — Theo Browne's open letter (2026-11-17); project practice.

### X6 History leaking into the deliverable
- Behavior: writes abandoned approaches, the correction process, or diffs against a previous draft into the final deliverable.
- Clues: 中「无葱花版本」「不添加X」「此前改成了」「原方案已废弃」; EN "now without X", "previously changed to", "the old approach was", "no longer includes".
- Before (real): after the user rejects scallions, the recipe is titled "tomato and egg (scallion-free version)" and explains why there are no scallions.
- After: the deliverable shows only the current, correct design; correction traces go to the conversation, not the deliverable.
- Preserve: a changelog or migration guide that genuinely needs before-and-after diffs.
- Source: real — kenvix.com/post/codex-prompt (the scallion case); Humanizer-zh §25.

### X7 Quitting early and crying "blocked" (the preserve boundary)
- Behavior: the reverse failure mode — stopping when it should continue, asking when it should assume, hiding real blockers, describing what it could do instead of doing it, or over-compressing until meaning is lost.
- Clues: 中「我可以做X」(then stops), "需要用户确认内部文件名", giving up a search prematurely; EN "I could do X" (then stops), self-blocking on trivia, "premature disengagement", abandoning a search too soon.
- Before (real): stops at a small obstacle to ask a human for an internal filename; runs for two hours and then blocks itself; describes what it could do without doing it.
- After: proceed on a reasonable, reversible assumption; stop only for a major scope change, a genuine blocker, a decision that is the user's to make, or an irreversible operation; report real blockers honestly; do not quit early or strip out meaning.
- Preserve: this entry is the preserve boundary of the whole library — necessary clarification, honest reporting of real blockers, and necessary verification are not defensive; over-compressing until meaning is lost is equally a defect.
- Source: real — GPT-6.2 official guide (the stop whitelist; reasonable, reversible assumptions); arXiv:2502.08235 (premature disengagement); Theo / Every / OpenAI Community 1420522; Blocker Deception (secondhand, downgraded).

---

## Sources and acknowledgments

The patterns here are written independently, informed by the public works below. Short quotations are attributed; see the README for licenses and copyright notices.

- kenvix blog (kenvix.com/post/codex-prompt): shadowboxing, the scallion case, separating the deliverable from the process.
- codex-agents-lab (Small-tailqwq, MIT): minimal-change rules, "report neighboring problems."
- shuorenhua (MrGeDiao, MIT): editing boundaries, evaluation engineering.
- Humanizer-zh (op7418, MIT) / humanizer (blader, MIT): the before/after/preserve format; §5 imaginary opponents, §9 stacked hedges, §25 talking about the previous draft.
- stop-slop (Hardik Pandya, MIT): trust the reader; "not X, it's Y."
- andrej-karpathy-skills (multica-ai; no root LICENSE file — ideas referenced with attribution, no substantial text copied): no error handling for impossible scenarios, trace every change to the request, 200 lines that could be 50.
- Research: arXiv:2612.04613 (OES), arXiv:2502.08235 (Overthinking), Lin et al. 2022 (OpenAI, calibrated uncertainty).
- Official: Using GPT-6.2 (developers.openai.com/api/docs/guides/latest-model).
- Community feedback: Theo Browne's open letter, Every's Vibe Check, OpenAI Community threads 1420522 / 1350691.

Adapted cases come from real agent tasks, generalized and stripped of identifying detail; no personal paths, business data, or raw session content is included.
