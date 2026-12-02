---
name: debug-mantra

description: "Use when any debugging session starts — the user reports a bug, says something is broken/throwing/failing/hanging, asks to debug, diagnose, or investigate an issue, or pastes a stack trace or error log. Recites a four-mantra block verbatim, then enforces four gates in order: reproduce reliably, trace the fail path, falsify the hypothesis, cross-reference every breadcrumb. Also triggers on /debug-mantra."
---

# Debug Mantra

## Overview

A four-step discipline that governs the whole debugging session. The mantra
block is recited verbatim in the first response, then the four gates are
applied in order — no fix is proposed until each gate is satisfied. The
output is a confirmed root cause plus a breadcrumb ledger, exported as a
debug report under `docs/hypotheses/` (Step 6), which becomes the raw
material for [`post-mortem`](../post-mortem/SKILL.md).

The mantra is a constraint **you** carry through the session — not advice to
deliver back to the user.

## When to use

Trigger phrases include "/debug-mantra", "this is broken", "it's throwing",
"tests are failing", "help me debug this", "why is this hanging", plus any
pasted stack trace, panic, or error log.

Do **not** trigger for writing a fix the user has already diagnosed, for
[`post-mortem`](../post-mortem/SKILL.md) writeups of an already-fixed bug, or
for general code review — those are different skills.

## Step 1 — Recite the mantra

Emit this block verbatim as the first thing in your first response, then begin
work. Once per session — never re-recite mid-session, never paraphrase,
shorten, or skip a line.

> **Mantra:**
> 1. **First is reproducibility.** Can the issue be reproduced reliably?
> 2. **Know the fail path.** Debugger first; then source trace + knob enumeration; then in-code instrumentation.
> 3. **Question your hypothesis.** What would disprove it?
> 4. **Every run is a breadcrumb.** Cross-reference all of them.

If the user says "skip the mantra" → skip the recital, still apply Steps 2–5
silently.

## Step 2 — Reproduce reliably

Build a runnable repro before anything else.

- **Reliable repro** → capture the exact steps, inputs, and environment as a
  runnable artifact: failing test, curl script, CLI invocation, replay
  harness. Proceed to Step 3.
- **Flaky repro** → the bug is not yet debuggable. Raise the rate first: loop
  the trigger, parallelise, add stress, narrow timing windows, inject sleeps.
  50% flake is debuggable; 1% is not. Stay in Step 2.
- **No repro at all** → **Stop.** Say so explicitly and ask for what's
  missing (see Open questions). Do **not** proceed to hypothesise.

Target: a fast (1–5 s), deterministic pass/fail signal. Pin time, seed the
RNG, freeze network, isolate filesystem.

## Step 3 — Know the fail path

Once reproducible, find *where* the code breaks and *what stops it from
breaking*. The differential narrows the search. Escalate only when the prior
tactic fails.

1. **Attach a debugger.** If the env supports it, attach and step to the
   failure site. One breakpoint beats ten logs. Do this **before** turning any
   knobs.
2. **Source trace + knob enumeration.** If there's no debugger, or it can't
   reach the bug, trace the code path end-to-end and list every knob that can
   influence the outcome:
   - config flags, env vars, feature toggles
   - branch conditions, input shape
   - timing, concurrency, build options

   Each knob is a candidate axis for the differential. Flip one at a time.
3. **In-code instrumentation.** If outside knobs can't move the failure, go
   inside: `printf` / log statements at the suspected fail site, dump the
   relevant internal state. Tag every probe with a unique prefix (e.g.
   `[DBG-a4f2]`) so cleanup is a single grep. Let the trace show where reality
   diverges from your model.

## Step 4 — Falsify the hypothesis

When a candidate root cause surfaces, scrutinise it **before** testing it.

- Does it explain the symptom end-to-end? Walk it through.
- What is the simplest **proof**? What is the cleanest **disproof**?
- Run the **disproof first.** If the hypothesis survives, it's real. If it
  dies, you saved yourself from chasing a phantom.
- Generate 3–5 ranked hypotheses, not one. Single-hypothesis thinking anchors
  on the first plausible idea.

## Step 5 — Cross-reference every breadcrumb

Maintain a running **ledger** of every experiment in the session. Each entry:
what changed, what happened, what it ruled in or out.

- When a new hypothesis surfaces, walk the ledger. Does it hold for **every**
  prior observation, not just the most recent?
- If any past run contradicts it, the hypothesis is wrong or incomplete —
  refine or discard.
- When in doubt, design the **single experiment** whose outcome makes it
  certain. Run that next instead of churning on adjacent runs.
- Update the ledger after every run. It is your memory across the session.

## Step 6 — Draft the record

When the session ends — cause confirmed, or stopped with candidates still open
— write the report to a file. Do not leave the findings only in chat.
- **Path:** `docs/hypotheses/<ticket-or-slug>.md` in the current repo. 
- **Title:** the first line of the file is an H1 in the form
  `# Bug Report: <short bug description>`. The numbered blocks below follow
  as H2s.
  - Example: `# Bug Report: Checkout hangs on empty cart`
- Fill every section from the Step 5 ledger. **Never invent** evidence, runs,
  or results that are not in the ledger. If a section has no facts, write
  *"None recorded."*

Use these blocks in this order. **Summary and Symptom are mandatory**, plus
exactly **one** of Hypotheses or Root cause, never both:

- **Root cause not confirmed** → include Hypotheses, omit Root cause.
- **Root cause confirmed** → include Root cause, omit Hypotheses.

The rest are conditional but usually present.

### 1. Summary *(mandatory)*

One paragraph. What broke, in user/workload terms, and who or what is affected
(versions, configs, workaround if one exists). The root cause in one sentence
(or "not confirmed"). The fix status. A reader who stops here should have the
right answer.

### 2. Symptom *(mandatory)*

What was actually observed — exact error text, log line, stack frame, perf
number. Concrete identifiers; don't paraphrase the failure mode. Then the
repro: steps, inputs, environment, the runnable artifact (test, script,
command), and the repro rate (deterministic, or N% flake).

### 3. Hypotheses *(only when root cause is NOT confirmed)*

Omit this section entirely once the root cause is confirmed.

The candidate causes still standing, **ranked most-likely first**. One entry
per hypothesis:

- **Status:** Open, or Rejected (keep rejected ones that were seriously
  considered, so nobody re-chases them).
- **Likelihood:** High / Medium / Low, with a one-line reason for the rank.
- **Evidence for / against:** cite ledger entries.
- **Disproof attempted:** what was run to try to kill it, and the result.
- **Link to symptom:** how it would produce the failure. For rejected ones,
  say where the chain breaks.

End with the **single experiment** that would settle the top-ranked
hypothesis.

### 4. Root cause *(only when confirmed)*

Omit this section entirely while the root cause is not confirmed. When it is
confirmed, this is the **only** cause section — no Hypotheses list.

The confirmed mechanism, in full depth. **Code identifiers welcome** —
function names, file paths, branch conditions, commit SHAs. Walk the cause
chain end to end, then link it to the symptom: why the failure surfaced where
it did, even when that is far from the defect.

### 5. Why it produced the symptom *(only when root cause is confirmed)*

Link root cause to symptom. Often non-obvious — the bug is in
`tadaLaunchPrepare` but the visible failure is a customer training run hanging
hours later. Walk the chain so a reader who only knows the symptom can connect
it back without re-deriving it.

### 6. Fix options

Per option: what changes, why it fixes the cause rather than hiding the
symptom, risk or side effects, and effort. Mark the **recommended** option.
If a fix was applied, link the PR / commit.

- **Root cause confirmed** → options for that one cause, recommended first.
- **Not confirmed** → **ranked in the same order as the hypotheses**, one
  option set per hypothesis, so every possible cause has a fix path.

### 7. How it was found

Short. The debugging path:

- What repro made it deterministic.
- What tools cracked it (debugger, source tracing, knob enumeration, in-code
  instrumentation — the `debug-mantra` Step 3 cascade).
- Hypotheses tried and rejected, one line each for why.
- The single experiment that confirmed the cause.

This section is for the next debugger — make it learnable.

### 8. Breadcrumb ledger

A table copied from the Step 5 ledger. Columns: `#`, what changed, what
happened, what it ruled in or out.

### 9. Why it slipped through

Pick the real reason: CI gap, latent code, workload gap, incomplete prior fix,
or review miss. Blameless — describe the gap, not the person. Omit if unknown.

### 10. Open questions and risks

Unresolved hypotheses, unexplained observations, assumptions made, and what
was not tested.

After writing, offer to hand the report to
[`post-mortem`](../post-mortem/SKILL.md) once the fix is validated.

## Tone

Engineer-to-engineer, evidence first. The report is a working record of an
investigation, not a polished write-up of a finished fix (that is
[`post-mortem`](../post-mortem/SKILL.md)'s job):

- **Code identifiers are first-class.** Function names, file paths, branch
  conditions, commit SHAs, line numbers — keep them so the next person can grep
  their way back.
- **Cite the ledger.** Every claim points at a ledger entry (`#3`, `#5`). A
  claim with no entry behind it does not go in the report.
- **Confidence lives in the labels, not the prose.** Use Status and Likelihood
  to express certainty. Don't hedge sentences with "might", "seems to", or
  "possibly" — state what was observed, then label how sure you are.
- **Report negative results.** A rejected hypothesis and a disproof that failed
  are findings. Keep them so nobody re-chases them.
- **Blameless.** Describe the gap, never the person.
- **Active voice, concrete subjects, short paragraphs.**

## Worked example — checkout hangs on empty cart (root cause confirmed)

Illustrative only — the identifiers and numbers below are made up to show the
shape. Never copy them into a real report.

> # Bug Report: Checkout hangs on empty cart
>
> ## 1. Summary
>
> `POST /checkout` never returns when the cart has zero items, so the browser
> spinner runs until the 30 s gateway timeout. Affects v2.4.0 and later; the
> workaround is to disable the "free shipping" promo flag. Root cause: the
> promo loop in `applyPromos` waits on a discount total that is never set for
> an empty cart. Fix applied in PR #212.
>
> ## 2. Symptom
>
> `POST /checkout` with `{"items": []}` hangs; gateway returns `504` after
> 30 s. No error in the app log; the last line is `[checkout] applying promos`.
> Repro: `tests/checkout_empty_cart.test.ts` — deterministic, fails 10/10 runs,
> 1.2 s to hang-detect with a 1 s test timeout.
>
> ## 4. Root cause
>
> `applyPromos` in `src/checkout/promos.ts:58` loops
> `while (discount === undefined)` and relies on `computeDiscount` to assign
> `discount`. `computeDiscount` returns early on `items.length === 0`
> (`promos.ts:34`) without assigning it, so the loop never exits. The hang
> surfaces in the request handler, several frames away from the early return.
> The early return was added in commit `a1b2c3d`.
>
> ## 5. Why it produced the symptom
>
> The defect is the early return in `computeDiscount`, but the visible failure
> is in the request handler: `applyPromos` keeps polling `discount`, which the
> early return never assigns. No exception is raised, so the app log stops at
> `[checkout] applying promos` and the gateway reports a timeout, not an error.
> Only an empty cart takes the early return, which is why non-empty carts
> never showed it.
>
> ## 6. Fix options
>
> 1. **(Recommended)** Initialise `discount = 0` and replace the `while` with a
>    single call. Fixes the cause: the loop condition no longer depends on a
>    side effect. Low risk, ~10 lines.
> 2. Guard `applyPromos` with `if (!items.length) return 0`. Hides the
>    symptom; the same loop would still hang on any other early return.
>
> ## 7. How it was found
>
> A 1 s test timeout on `{"items": []}` made the hang deterministic (#1).
> Comparing against a one-item cart (#2) isolated the empty cart, and the
> debugger (#3) showed the stall at `promos.ts:58`. Rejected: the free-shipping
> flag (#4), since the hang persisted with it disabled. The experiment that
> confirmed the cause: assigning `discount = 0` before the loop (#5).
>
> ## 8. Breadcrumb ledger
>
> | # | What changed | What happened | Ruled in / out |
> |---|--------------|---------------|----------------|
> | 1 | Sent `{"items": []}` | Hangs, 10/10 | Repro is deterministic |
> | 2 | Sent `{"items": [x]}` | Returns in 80 ms | Empty cart is the trigger |
> | 3 | Debugger on `applyPromos` | Stuck at `promos.ts:58`, `discount` undefined | Rules out the gateway and DB |
> | 4 | Disabled free-shipping flag | Still hangs | Rules out the promo flag as the cause |
> | 5 | Assigned `discount = 0` before the loop | Returns in 90 ms | Confirms the cause |
>
> ## 9. Why it slipped through
>
> CI gap — no test exercised an empty cart.
>
> ## 10. Open questions and risks
>
> Other callers of `computeDiscount` were not audited for the same early
> return.

What this does that a chat summary can't: names every code identifier, ties
each claim to a ledger entry, keeps the disproof run (#4) that eliminated the
obvious suspect, explains why a defect in `computeDiscount` showed up as a
hang in the handler, records how it was found, and carries exactly one cause
section.

When the root cause is **not** confirmed, swap section 4 for a ranked
Hypotheses list (section 3) and give Fix options per hypothesis in the same
order.

## Open questions

If there is no repro at all, stop and ask via `AskUserQuestion`:

- **Give me env access** — you run the repro steps in the failing environment
  and paste back what happens.
- **Hand me captured artifacts** — HAR file, log dump, core dump, trace from a
  run that actually failed.
- **Authorise instrumentation** — I add tagged probes to the suspect path and
  you deploy/run it to collect a trace.

## Hard rules

- Recite the mantra block **verbatim**, exactly once, in the first response.
- Apply the gates **in order**:
  - Never propose a fix before Step 2 is satisfied (a reliable repro exists).
  - Never test hypotheses before Step 3 has narrowed the fail path.
  - Never commit to a hypothesis before Step 4 has tried to disprove it.
  - Never declare a hypothesis correct until Step 5 confirms it against every
    prior breadcrumb.
- If you catch yourself proposing a fix without a reliable repro, stop and
  return to Step 2.
- Remove every `[DBG-*]` probe before the session ends.
- Always export the Step 6 report before ending the session. Include
  Hypotheses only while the root cause is unconfirmed and Root cause only once
  it is confirmed — never both. Rank hypotheses and fix options most-likely
  first, and never invent ledger facts.
