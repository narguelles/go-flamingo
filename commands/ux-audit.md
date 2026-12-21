---
description: Walk a user journey in the browser as a real user, log verified UX findings, plan the fixes, then implement on approval and replay the journey to prove them.
argument-hint: "<journey and persona, e.g. 'new customer signs up and sends a first invoice'> [--env <name or url>] [--audit-only]"
disable-model-invocation: true
---

# /go:ux-audit — walk it as the user → findings → plan → fix → replay

**Journey:** $ARGUMENTS

Running this is the user's opt-in to browser automation. Load the `browser` skill first: its
rules for connecting, choosing the environment, hand-offs and stopping apply to every step here.

## 1. Set up
1. Connect and pick the environment (`--env`, else per the `browser` skill). Check the app and
   its API are already running.
2. Before a journey that writes, state which database and environment it will write to and what
   it may send (email, messages, webhooks, charges). Get a go-ahead for anything that reaches a
   real person or moves money, and note what to clean up afterwards.
3. Read the findings log, `docs/ux/findings.md` (or the project's own), so known items are not
   re-reported. Append to it; never fork it.

## 2. Walk the journey
Take the persona's view: someone who knows nothing about the system's internals.
- Stress each step: empty submits, invalid and boundary values, mismatched confirmations, Back
  and refresh mid-flow, a slow or failed request, the phone-width layout, the wording of every
  message and email the step produces.
- Record each friction point as you hit it: exact copy, URL, screenshot, console or network
  output, who is affected and how badly.
- **Verify before calling it a bug** — in the code, the data or the mailbox. Not bugs: dev-mode
  slowness and overlays, effects of jobs that do not run locally, actions hidden because the
  test account lacks the role. Retract any earlier claim that turns out wrong.
- One short line to the user every few steps and at every hand-off.

## 3. Compile
Group findings **Blocker → Where users get stuck → Friction and polish**, one line each, plus
what works well, ranked by user impact. Append them to the log, dated and open. Show the short
version. `--audit-only` stops here.

## 4. Plan
For the items the user picks, map each to `file:line` (read-only agents in one turn, one per
root, per the `delegation` skill), then write a plan in the `/go:plan` format: scope per item,
slices, and **numbered acceptance criteria that the replay in step 6 can observe**. Present it
with a recommended default for every real decision and wait. On approval save it to
`docs/plans/ux-<slug>.md`.

## 5. Implement
Run `/go:feature plan: <path>`; it owns branching, delegation, `/go:test`, review and the fix-once
loop. Nothing is committed.

## 6. Replay as the user
Restart only a server you started, then replay the affected steps. Mark each acceptance criterion
and log item fixed (one-line result), unverifiable (with the reason), or reopened.

## Report

What changed per root · the `/go:test` evidence lines · what the replay showed · side effects left
behind · plan and log paths · the Summary / "You need to decide / do" block. Shipping is `/go:ship`.
