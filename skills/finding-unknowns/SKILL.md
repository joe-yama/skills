---
name: finding-unknowns
description: Use when requirements are vague, the solution space is wide, the user says they are new to the domain, or a long multi-step task is about to start — or on the phrases "blindspot pass", "unknown unknowns", "interview me", "quiz me on this change", "ブラインドスポット", "未知の未知", "インタビューして", "クイズして", "壁打ち". Also after implementation, before merge or handing work to a reviewer. Not for small, fully specified tasks.
---

# Finding Unknowns

## Overview

The user's prompt is a map; the codebase and its real constraints are the territory. **Unknowns are the gap between them.** Close the gap with the cheapest thing the user can react to — a question, a ranked list of blind spots, a mock, a plan — before it gets expensive; look for unknowns before, during, and after implementation.

| Quadrant | Meaning |
|---|---|
| Known knowns | Stated in the prompt |
| Known unknowns | Flagged but undecided |
| Unknown knowns | Too obvious to write down; recognized on sight |
| Unknown unknowns | Never considered |

## Triggering

**Explicit:** the user names a technique ("blindspot pass", "interview me", "quiz me", 「未知の未知」「インタビューして」「クイズして」「壁打ち」) — run it immediately, to its Done-when.

**Situational:** before implementing, when requirements are vague, the domain is unfamiliar to the user, the solution space is wide, or a long multi-step task is starting:

1. Name the unknowns you see, tagged by quadrant.
2. Offer the **single** best-fitting technique from the table — one, not a menu.
3. Ask for the user's starting point (domain/codebase experience, where their thinking stands) if unstated.
4. Run the technique on acceptance; on decline, do the original task — say which.

Then **stop and wait**. A full solution delivered "while we wait for answers" is guessing; a best-practice default is a guess, not an answer.

**NOT:** small, fully specified tasks (a rename, an exact spec) — just do the task. Not mid-execution of an agreed plan, except Implementation Notes.

## Quick reference

| Situation / phrase | Technique | Done when |
|---|---|---|
| User new to the domain; "blindspot pass" | Blind Spot Pass | Impact-ranked; ends with prompt additions |
| Wide solution space, no direction picked | Brainstorm / Prototype | User reacted to 3+ wildly different options |
| Vague requirements; "interview me"; 壁打ち | Interview | No open architecture-changing question |
| User can't describe it but an example exists | Reference | Semantics reimplemented from the source |
| Long multi-step task about to start | Change-ordered plan | Likely-to-change decisions reviewed first |
| Edge case forces plan deviation | Implementation Notes | Deviation logged; work continued |
| Work done; reviewers must buy in | Pitch / Explainer | One self-contained doc, demo first |
| Work done; user must own it; "quiz me" | Quiz | User answered and scored 100% |

## Before implementation

**Blind Spot Pass.** Teach the user their unknown unknowns in this domain or codebase, grounded in their starting point (ask if missing). Rank findings by impact on their goal, not by category. **End the reply with concrete lines to add to their next prompt or spec.** Done when: the reply ends with suggested prompt/spec additions.

**Brainstorm / Prototype.** Before real code, give the user something to react to: wildly different design directions in one self-contained HTML file, a single-file mock with fake data, or options ranked cheapest to most ambitious. Done when: the user reacted and picked a direction.

**Interview.** One question at a time; wait for each answer — never a batch. Architecture-changing questions first (data models, interfaces). Look up facts yourself; ask only for decisions. Done when: no open question would still change the architecture.

**Reference.** When the user struggles to describe what they want, ask for an example — code in any language, a product, a page — and reimplement its semantics from the source, not the description. Done when: behavior is confirmed against the reference.

**Change-ordered plan.** Order plans by likelihood of change: data models, type interfaces, and user-facing decisions on top for review; mechanical refactoring at the bottom. Done when: the user reviewed the top section.

## During implementation

**Implementation Notes.** Keep a temporary `implementation-notes.md`. When an edge case forces a deviation and the user is unavailable: pick the conservative option that preserves the plan's intent, log it under a "Deviations" heading, and keep going — no stalling, no silent redesign, no irreversible actions (merge, deploy, dependency changes). Done when: every deviation is logged and surfaced in the final report.

## After implementation

**Pitch / Explainer.** Package prototype, spec, and implementation notes into one document a reviewer can absorb alone — demo or result first, mechanics after. Done when: one self-contained, demo-first doc.

**Quiz.** Open with a short explainer: context, intuition, what was done. Then pose questions covering the change's real risks — **with no answer key attached**. Wait for the user's answers and grade them. Approval is gated on a perfect score: on any miss, re-explain and pose a fresh question. Done when: the user answered everything correctly in their own words.

## Common mistakes

- Filling an unknown with a best-practice default — deliver a question, not a generic solution.
- Offering the technique menu instead of the one that fits.
- Batching interview questions.
- Attaching the answer key to a quiz, or recommending understanding instead of gating approval on it.
- Interviewing on a fully specified task.
- Asking the user for facts you can look up.
- A long task that comes back wrong needs more unknown-finding, not a harder retry.

If this environment has a dedicated skill for a technique (brainstorming, interviewing, plan-writing), prefer it — this skill still defines the required outcome.
