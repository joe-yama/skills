# executing-long-horizon-tasks

A model-agnostic Agent Skill that teaches AI coding agents the execution
discipline needed for complex, long-horizon tasks: task decomposition,
step-by-step self-verification, next-action decisions, and multi-file /
subagent workflows.

It was written to transfer the working discipline of a frontier model
(Claude Fable 5) to lower-tier models (e.g. Claude Opus), but contains no
model- or harness-specific vocabulary: any agent that can read files, search,
edit, and run commands can follow it.

> 日本語版は [README.ja.md](README.ja.md) を参照してください。この英語版が正本です。
> (Japanese version: see README.ja.md. This English file is canonical.)

## Contents

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — deliberately a single self-contained file, so it can be dropped into any harness |
| `README.md` / `README.ja.md` | This documentation, for human readers. Not loaded as skill content |

## What the skill covers

| Topic | Sections |
|---|---|
| Decomposing long-horizon tasks | The Operating Loop; Phase 1: Orient and Decompose (checkable definition of done, scout-before-plan, verification-boundary milestones, risk front-loading, externalized plans, the batch pattern for N-site changes) |
| Step-by-step self-verification | Phase 3: Verify Before You Report (evidence rule, verification layers, predict-then-check, reproduce-first bug fixing, hostile diff review, self-refutation); Phase 4: Report |
| Next-action decisions & failure modes | Deciding the Next Action (block classification, two-strike rule, escalating instrumentation); Common Failure Modes; Red Flags; Common Rationalizations |
| Multi-file coding & agentic workflows | Phase 2: Multi-File Discipline (dependency-ordered edits, keeping the build green, string-level reference searches); Delegating to Subagents |

Plus three worked examples (a 40-site API migration, an urgent bug fix, a
multi-file feature with subagent delegation) and per-stage checklists.

The skill rests on two laws stated in its Overview; everything else is those
laws applied to specific situations:

1. Never claim what you did not observe; never build on what you did not verify.
2. Externalize state — the written plan is ground truth, not memory.

## How it was validated

Built with the RED-GREEN-REFACTOR methodology for skills (see the
`writing-skills` skill): baseline behavior was measured *before* the skill was
written, on 2026-07-11, using Claude Opus subagents given small trapped
fixture projects.

- **RED (baseline, no skill):** under urgency framing ("production is down,
  don't gold-plate"), the baseline agent fixed a bug's root cause correctly
  but **never ran the project's documented test suite** before declaring the
  system restored (physically confirmed: no test bytecode cache was created).
  A second scenario (a rename with a config-string dynamic reference and a
  misleading first-run error) passed at baseline.
- **GREEN (same prompts, skill injected):** the agent established a red
  baseline first, fixed the root cause, ran the full suite before reporting,
  and produced an evidence-mapped report. No degradation on the scenario that
  already passed.
- **REFACTOR:** no new loopholes were observed; the only change was aligning
  one section's representation with the exact prose that was tested.

Counters to the observed baseline failure are baked into the skill
("Urgency is not an exemption", "One successful run of the entry point is not
verification", and the corresponding Rationalization-table rows).

## Installation and usage

- **Claude Code:** place this directory under `~/.claude/skills/` (personal)
  or `<project>/.claude/skills/` (project). It is auto-discovered; the
  description triggers it on multi-step / multi-file work.
- **Any other harness or model:** inject the body of `SKILL.md` into the
  agent's system or task prompt (e.g. wrapped in a `<skill>` block). This is
  exactly how it was tested.

## Maintenance

- Follow the `writing-skills` iron law: **no edits without a failing test.**
  After any substantive change, re-run pressure scenarios on the target-tier
  model and compare against the rubric before shipping the edit.
- Keep the frontmatter `description` trigger-only (no workflow summary) —
  agents may otherwise follow the description instead of reading the body.
- Keep `SKILL.md` self-contained; portability is a design requirement.
