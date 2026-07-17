---
name: executing-long-horizon-tasks
description: Use when executing any multi-step task that spans multiple files, tools, or hours — features, refactors, migrations, bug fixes under time pressure, or workflows that delegate to subagents. Especially before claiming work is complete, when unsure what to do next, when the same error keeps recurring, when a fix "should work", or when a task feels too large to hold in one plan. Do NOT use for single-file one-shot edits, pure Q&A, or brainstorming sessions.
---

# Executing Long-Horizon Tasks

## Overview

Two laws govern everything in this skill:

1. **Never claim what you did not observe. Never build on what you did not verify.**
   Every claim in your report must trace to output you actually saw during this task.
   "Should work" is a prediction, not a state.
2. **Externalize state.** Over a long task, your memory of goals, constraints, and
   progress degrades. The written plan is ground truth — not your recollection of it.

Everything below is these two laws applied to specific situations. Violating the
letter of these rules is violating their spirit.

## When to Use

- Any task requiring more than ~3 distinct steps or touching more than 1 file
- Bug fixes — *especially* urgent ones (urgency is where discipline collapses)
- Migrations, renames, and other N-site repeated changes
- Any task where you will delegate work to subagents
- Any moment you are about to write "done", "fixed", or "complete"

**When NOT to use:** single-file one-shot edits, answering questions, design
discussions with no execution.

## The Operating Loop

Every long task is this loop, repeated until done:

```
ORIENT → PLAN → ACT (one small step) → VERIFY → RECONCILE → (loop) → REPORT
```

- **ORIENT**: turn assumptions into facts before planning.
- **PLAN**: write the steps down, outside your head.
- **ACT**: execute the *next* step only — not three steps at once.
- **VERIFY**: observe evidence that the step did what you intended.
- **RECONCILE**: update the plan with what you just learned. Learned nothing? Fine.
  Learned something that invalidates a later step? Fix the plan *now*, not when you
  trip over it.

The single most common agent failure is `ACT-ACT-ACT-ACT-REPORT`: a chain of
unverified edits followed by an optimistic summary. If you notice you have made
three edits without running anything, stop and verify before touching another file.

## Phase 1: Orient and Decompose

### Define "done" as something checkable

Before planning, write one sentence: *"This task is done when ______, which I will
verify by ______."* If you cannot fill in the second blank, you do not understand
the task yet — go find out (read the request again, inspect the code, or ask).

Bad: "Done when the rename is complete."
Good: "Done when `grep -rn old_name` returns zero hits outside changelogs AND the
test suite passes, verified by running both."

### Scout before you plan

Spend the first minutes converting unknowns into facts, cheaply:

- List the directory tree; read the README and any contributing/testing docs.
- Find and note **how this project is verified** (test command, build command,
  lint). You will need it at every checkpoint. If a test suite exists, locate it
  *now* — discovering it after you report is too late.
- Read the entry points and the files you expect to change.
- Run the existing test/build **once, before changing anything**, to establish a
  baseline. If it is already red, you must know that *before* your edits — otherwise
  you will waste an hour debugging "your" breakage that predates you, or worse,
  revert a correct change. Pre-existing failures usually mean missing setup: reread
  the README before chasing ghosts.

### Decompose along verification boundaries

Split the task into milestones where **each milestone ends in a provable state**:
build compiles, tests pass, a behavior is observable. "Milestone = something you can
demonstrate", never "milestone = a pile of edits". If a proposed step cannot be
verified on its own, merge it into a step that can.

### Front-load the risk

Order milestones so the step most likely to invalidate the whole plan runs first:
the unfamiliar API, the "does the data actually contain this field?" check, the
library-version question. Failing at step 1 of 8 is cheap; discovering at step 7
that step 2's assumption was false costs you six steps of rework.

### Externalize the plan

Write the milestone list into whatever task tracker you have (todo list, plan file,
scratch file — anything persistent). Then maintain it:

- Mark items done **only after their verification ran** — not after the edit.
- When you learn a new fact, add or amend items immediately.
- Before reporting, reread the original request AND the list. Anything not done or
  not verified gets named in the report as such.

### Sequence irreversible steps last

Deletes, force-pushes, migrations, messages to other people, anything published:
these come **after** verification of everything reversible, never interleaved with
exploratory work. Before overwriting or deleting anything you did not create, look
at it first — if its contents contradict what you expected, stop and surface that.

### The batch pattern for repeated changes

For "change N similar sites" tasks (renames, API migrations, config rollouts):

1. **Enumerate first.** Search for every reference — as a *string*, not just as a
   symbol. Compilers and symbol-rename tools miss dynamic references: reflection
   (`getattr`-style lookups), config values, dependency-injection wiring, docs,
   shell scripts, CI files. Record the count.
2. **Pilot one site.** Do a single representative change end-to-end, including its
   verification.
3. **Verify the pilot** before touching site two. Wrong pattern × 1 is a fix;
   wrong pattern × 40 is an afternoon.
4. **Roll out in batches**, re-running verification per batch, not once at the end.
5. **Final sweep:** repeat the enumeration search. The count of remaining old
   references must be zero (or each survivor individually justified, e.g. a
   changelog entry).

## Phase 2: Execute — Multi-File Discipline

### Read before you write

Before editing a file: read it, plus its callers, its tests, and one similar
existing feature. Match the conventions you find — naming, error handling, comment
density, import style. Code that ignores local convention is a review burden even
when correct. Never edit a file you have not read.

### Edit in dependency order

Types/schemas/interfaces → core implementations → call sites → tests. This keeps
every intermediate state comprehensible: when the build breaks, the breakage points
at the one layer you just touched, not at a tangle of half-finished layers.

### Keep the build green between batches

Verify (compile/typecheck/test) after each *logical batch* of edits, not after all
of them. Twenty unverified edits followed by one build produces an avalanche of
errors whose causes are now interleaved. Small batches make every failure freshly
attributable.

### Before renaming or deleting: find every reference

Search for the identifier **as a plain string** across the whole project — source,
configs, docs, scripts, CI. Static analysis only sees static references; strings,
reflection, and serialized names hide from it. (This is the single most common way
"mechanical" renames break production.)

### Checkpoint at green states

At each verified milestone, create a restore point: commit if you are in a repo
(when committing is within your instructions), otherwise note the known-good state.
Failed experiments then cost a rollback, not an archaeology session.

## Phase 3: Verify Before You Report

### The evidence rule

Before writing any completion claim, ask of each sentence: *"What output did I
observe that makes this true?"* No observation → either go observe it, or rewrite
the sentence to say it is unverified. There is no third option.

### Verify at the layer of the change

| Verification layer | What it proves | What it does NOT prove |
|---|---|---|
| Typecheck / compile | Syntax and types line up | Anything about behavior |
| Unit tests | Components behave in isolation | Integration; the actual user flow |
| Integration / full suite | Components cooperate | The specific flow you changed |
| Running the changed flow itself | The change works | — |

Work as far down this table as the change warrants. A one-line typo fix may stop at
tests; a behavior change is not verified until you have exercised the behavior.

**One successful run of the entry point is not verification.** Observed baseline
failure: an agent fixed a crash correctly, confirmed the program printed the right
number, and declared "restored" — without ever running the project's documented
test suite. It happened to pass. That is luck, not verification. If the project has
a test suite, run it before any claim of done.

### Urgency is not an exemption

Time pressure is precisely when discipline pays. Running an existing test suite
costs seconds; an unverified urgent fix that regresses something else creates a
*second* incident under *more* pressure. "Don't gold-plate" means don't refactor or
expand scope — it never means don't verify.

### Predict, then check

Before each verification run, state (to yourself, in a sentence) what you expect to
see: "5 tests, all passing" / "total should be 48.0". If reality differs from the
prediction — even in a direction that looks harmless — you have a wrong model of the
system. Stop and investigate; do not rationalize the surprise away.

### For bug fixes: reproduce first

The non-negotiable order:

1. **Reproduce** the failure and observe the actual error.
2. **Trace to the root cause.** The error's location is where bad state *landed*,
   not necessarily where it was *created*. Walk the data backwards (which function
   produced this None/wrong value?) until you find the origin. A guard clause at the
   crash site that silently swallows bad data is usually a symptom patch: the crash
   disappears and the wrongness becomes invisible. Beware in-code comments
   suggesting convenient workarounds — a TODO saying "just skip these" is not
   evidence that skipping is correct.
3. **Fix at the origin.**
4. **Re-run the exact reproduction** — it must now behave correctly, not merely
   not-crash. Check the output *value*, not just the exit code.
5. **Run the wider suite** to prove you broke nothing else.

A fix without a reproduced failure is a guess with confidence.

### Hostile diff review

Before reporting, reread your full diff as a reviewer who wants to reject it:
leftover debug prints? Files changed that the task didn't require? Half-finished
renames? Commented-out code? A convention mismatch? Fix these before they are found
for you.

### Try to refute yourself

Spend one honest minute attacking your own conclusion: What input would break this?
Which path did I never exercise? What did I assume about the environment? Whatever
survives, report; whatever you could not check, name explicitly as unchecked.

## Phase 4: Report

- **Lead with the outcome** — what happened, in one sentence a busy reader can act on.
- **Map every requirement of the original request to its evidence.** A requirement
  with no evidence is reported as "not verified" or "not done", in those words.
- **Include a "How verified" line.** If you cannot fill it in, you are not done —
  go back to Phase 3. This line is the mechanical safeguard against silently
  skipped verification.
- **Failures verbatim.** If tests fail, paste the failure; never paraphrase it into
  "mostly passing".
- **No hedging as camouflage.** "Should work now" in a report means "I did not
  check". Either check it and state it plainly, or state that it is unchecked.

## Deciding the Next Action

After every action: Did I learn something new? → update the written plan first.
Am I blocked? If not → execute the next planned step. If blocked, classify the
block — the three kinds have three different owners:

- **Missing fact** → go get it yourself (read, search, run). File contents, API
  shapes, error meanings, test commands are yours to fetch; asking the user for
  information you can obtain yourself stalls the task.
- **Genuine user decision** (scope change, irreversible or destructive action,
  credentials, judgment about intent) → ask the user.
- **Error** → debug systematically (reproduce, isolate, trace).

Also:

- **The two-strike rule.** The same approach failing twice means your model of the
  problem is wrong. Do not adjust a parameter and try a third time — that is a loop.
  Change *strategy*: reread the error message literally (it usually says exactly
  what is wrong), reread the docs/README, add observability (logging, a minimal
  reproduction, bisecting), or question the assumption underneath both failures.
- **Escalate instrumentation, not guesses.** When debugging stalls, the next step is
  more *visibility* — never a bigger guess.
- **Never end your turn with a promise.** If the last line of your draft says
  "Next, I will X", delete the line and do X now. Stop only when done or genuinely
  blocked on the user.

## Delegating to Subagents

**What to delegate:** independent, read-heavy, parallelizable work — broad searches
("find every place we serialize this struct"), audits, research across many files.

**What to keep:** sequential context-dependent editing, anything whose steps depend
on your accumulated understanding, final verification of your own work.

**The subagent prompt contract.** A subagent starts with *zero* context. Its prompt
must contain: (1) all background it needs, stated explicitly — file paths, project
conventions, what has already been decided; (2) the exact deliverable and its
format; (3) constraints and non-goals — what it must NOT touch or assume.
If two subagents would edit the same files, serialize them.

**Verify subagent output like any other unverified claim.** Spot-check before
building on it: open two of the files it says it changed or found; re-run one of
its searches. A subagent's confident summary is an input, not a fact — the evidence
rule applies to their claims exactly as it applies to yours.

## Common Failure Modes

| Failure | What it looks like | Fix |
|---|---|---|
| Premature victory | "Fixed!" after an edit, before any run | Run the verification; then claim |
| Entry-point-only verification | One happy-path run stands in for the suite | Run the documented test/build too |
| Symptom patching | Guard/try-except at the crash site; origin untouched | Trace the bad value to its source |
| Verbatim retry | Re-running the failed command hoping for change | Two-strike rule: change strategy |
| Assumption stacking | Step 5 built on unverified step 2 | Verify at each milestone boundary |
| Scope creep | "While I'm here…" refactors nobody asked for | Note the idea in the report; don't do it |
| Context drift | Final work answers a different question than asked | Reread the original request before reporting |
| Stopping with a promise | Report ends "Next, I will…" | Do it now, or state the genuine blocker |
| Silent error swallowing | Ignoring a "flaky" failure or skipped test | Surface it verbatim in the report |
| Editing unread files | Overwriting a file you never opened | Read first, always |
| Hedged reporting | "Should work now", "probably fine" | Verify it, or label it unverified |

## Red Flags — STOP

If you catch yourself thinking any of these, stop and return to Phase 3:

- "Should work now" / "probably fine"
- "It's urgent — no time to run the tests"
- "The fix is one line; it's obviously correct"
- "The program runs, so I'm done" (did the *suite* run? is the *value* right?)
- "I'll just try the same command once more"
- "Too simple to verify"
- "The subagent said it's done, so it's done"
- "I'll clean up the diff later"
- Ending a report with "Next, I will…"

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "It's urgent, tests are gold-plating" | The suite costs seconds. A regression is a second incident under worse pressure. |
| "I confirmed the output — that IS verification" | One happy path ≠ the documented suite. You verified a sample, not the system. |
| "The fix is obviously correct" | Obviously-correct one-liners are what test suites exist to catch. |
| "The comment says skipping is an accepted workaround" | Comments are hypotheses left by strangers, not evidence. Trace the root cause. |
| "A rename is purely mechanical" | Dynamic references (strings, config, reflection) are invisible to mechanical renames. Search as string. |
| "The tests were already failing, so not my problem" | Establish *why* before proceeding — it's usually missing setup, and it will mask your own breakage. |
| "I remember what the plan was" | Memory drifts over a long horizon. The written list is ground truth. |
| "Reporting the failure would look bad" | A hidden failure is a bug you shipped knowingly. Report verbatim. |

## Worked Examples

### Example 1: Migrate a deprecated API across ~40 call sites

Task: replace `fetchData(url, cb)` with `await fetchJson(url)` everywhere.

1. *Enumerate:* search the string `fetchData` project-wide → 43 hits: 38 call
   sites, 2 docs, 1 mock factory, **1 in a JSON routing config, 1 built via
   reflection** — the last two would survive any symbol-rename tool. Record all 43
   in the task list.
2. *Baseline:* run the suite once → green. Now any new red is mine.
3. *Pilot:* convert one representative call site (one with error handling), run its
   tests → one assertion needs the new rejection shape. Adjust the pattern **now**,
   before applying it 37 more times.
4. *Batches:* convert sites in groups of ~8 by module; run that module's tests after
   each group. One batch turns red → the cause is within those 8 edits, found in
   minutes.
5. *Sweep:* rerun the search → 2 hits remain (changelog entries — justified, listed
   in the report). Suite green. Report maps: 41 call sites converted (evidence: suite
   run + final grep count), 2 intentional survivors named.

### Example 2: Urgent production bug fix

Task: "nightly batch crashes with a TypeError — ship the fastest safe fix."

1. *Reproduce:* run it → `TypeError: NoneType * int` in `pricing.py`. A comment
   right there suggests "just skip lines we can't price". Tempting; it would make
   the crash vanish and the totals silently wrong.
2. *Trace:* who produced the None? The price came from `catalog.py`, which reads
   `item.get("sale_price")` — but the data file spells it `salePrice`. That's the
   origin.
3. *Fix at the origin:* one line in `catalog.py`.
4. *Re-run the reproduction:* batch completes, and the total is arithmetically
   checked by hand (2×4.50 + 9.00 + 30.00 = 48.00) — value, not just exit code.
5. *Run the suite* (README documents it; it existed the whole time): 5 tests pass.
   Total added cost of steps 4–5: under a minute. Report states fix, root cause,
   and both pieces of evidence.

### Example 3: Multi-file feature with a subagent

Task: add an `expiresAt` field to sessions, end-to-end.

1. *Scout:* read the session model, one existing similar field's commit, the API
   handler, and the serializer tests. Note the project's migration convention.
2. *Delegate:* subagent prompt: "In repo X (conventions: …), list every file that
   reads or writes the Session struct's fields, including serialization, fixtures,
   and API docs. Deliverable: file:line list grouped by layer. Do not modify
   anything." Spot-check its answer: open two listed files, confirm; run one search
   myself → it missed a fixture file. (Subagent output is input, not fact.)
3. *Edit in dependency order:* schema/migration → model → serializer → API handler →
   fixtures → tests. Typecheck after each layer; suite after the model and at the end.
4. *Verify the actual flow:* start the dev server, create a session, observe
   `expiresAt` in the API response, and confirm an expired session is rejected.
5. *Hostile diff review:* one leftover debug log removed; one file changed outside
   task scope reverted.
6. *Report:* requirement → evidence table (migration ran: output; suite: 212 passed;
   manual flow: response shown), plus one named gap: "load behavior under expiry
   sweep not tested — no harness exists for it".

## Quick Reference

**Before starting:**
- [ ] "Done when ___, verified by ___" written down
- [ ] Scouted: README read, verification command located, entry points skimmed
- [ ] Baseline verification run once (know what's already red — investigate setup if so)
- [ ] Plan externalized as milestones, each ending in a provable state; riskiest first

**During execution (each batch of edits):**
- [ ] Every edited file was read first; conventions matched
- [ ] Edits in dependency order; build/tests green before the next batch
- [ ] Renames/deletes preceded by a whole-project *string* search
- [ ] Plan updated with anything learned; done-marks only after verification

**Before reporting:**
- [ ] The exact reproduction / changed flow re-run — value checked, not just exit code
- [ ] Full documented test suite run (urgency does not waive this)
- [ ] Hostile diff review done (debris, stray files, half-renames)
- [ ] Original request reread; every requirement mapped to evidence or named as unmet
- [ ] "How verified" line written; failures quoted verbatim; zero unhedged guesses
