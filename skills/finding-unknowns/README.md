# finding-unknowns

A model-independent agent skill that operationalizes the techniques from
**"A Field Guide to Fable: Finding Your Unknowns"** by Thariq (@trq212), Anthropic —
published 2026-07-04: https://x.com/trq212/article/2073100352921215386

The article teaches humans how to prompt a highly capable model. This skill inverts
that perspective into **agent behavior**: when the gap between the prompt (the map)
and the codebase / real constraints (the territory) is large, the agent surfaces the
unknowns and closes the gap with the cheapest artifact the user can react to —
instead of filling the gap with best-practice guesses.

All references to a specific model or vendor tooling were removed, so the skill works
with any capable coding agent (Claude, Codex, etc.).

## The framework

Unknowns are classified in four quadrants:

| Quadrant | Meaning |
|---|---|
| Known knowns | Stated in the prompt |
| Known unknowns | Flagged but undecided |
| Unknown knowns | Too obvious to write down; recognized on sight |
| Unknown unknowns | Never considered at all |

## The eight techniques

| Phase | Technique | Definition of done |
|---|---|---|
| Before | Blind Spot Pass | Impact-ranked blind spots, ending with concrete prompt/spec additions |
| Before | Brainstorm / Prototype | User reacted to 3+ cheap, wildly different options |
| Before | Interview | One question at a time; no open architecture-changing question left |
| Before | Reference | Semantics reimplemented from an example source, not a description |
| Before | Change-ordered plan | Likely-to-change decisions (data models, interfaces, UX) reviewed first |
| During | Implementation Notes | Deviations logged under "Deviations" in `implementation-notes.md`; work continued conservatively |
| After | Pitch / Explainer | One self-contained doc, demo first |
| After | Quiz | Explainer, then a quiz with no answer key; approval gated on a perfect score |

## How it triggers

- **Explicit phrases** (English or Japanese): "blindspot pass", "unknown unknowns",
  "interview me", "quiz me on this change", 「ブラインドスポット」「未知の未知」
  「インタビューして」「クイズして」「壁打ち」
- **Situationally**: vague requirements, a user new to the domain, a wide solution
  space, or a long multi-step task about to start. The agent then names the unknowns,
  offers the single best-fitting technique, asks for the user's starting point, and
  stops — it does not deliver a generic solution while "waiting for answers".
- **Deliberately silent** on small, fully specified tasks (a rename, an exact spec).

## Portability

The skill is fully self-contained: copy `SKILL.md` into any agent environment that
supports Markdown skills (or paste its body into a system prompt). If the target
environment has dedicated skills for a technique (brainstorming, interviewing,
plan-writing), the skill defers to them while still defining the required outcome.

## How it was tested

Built following a red/green testing discipline (the "superpowers" writing-skills
methodology), with the article's own techniques applied to its creation
(blindspot pass, interview, implementation notes, explainer):

1. **RED** — 5 scenarios × 2 reps run by subagents on a smaller non-flagship model
   *without* the skill. Observed failures: barreling ahead on assumptions with
   generic solutions; blind spot passes that never end in prompt improvements;
   quizzes shipped with the answer key attached and no passing gate.
2. **GREEN** — same scenarios with the skill text injected: 10/10 passed, including
   a negative control (a fully specified rename) that verified the skill stays
   silent when it should.
3. **REFACTOR** — no loopholes found requiring changes; decisions logged.

Testing on a non-flagship model doubles as evidence of model independence.

## Files

- `SKILL.md` — the skill itself (this is the only file an agent loads)
- `README.md` — this document
- `README.ja.md` — Japanese version of this document
