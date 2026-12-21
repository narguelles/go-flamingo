---
description: Plan a change before building it — questions, a design sized to the request, numbered acceptance criteria and an estimate. Read-only until approved; hands off to /go:feature.
argument-hint: "<request, or path to an existing plan> [--only questions|design|estimate]"
---

# /go:plan — questions → design → estimate

**Request:** $ARGUMENTS

You plan; you write no product code, run no builds and make no git writes. The only file this
command ever writes is the plan, and in every mode only after the user approves (step 5).
- Default: steps 1–6, pausing after the questions.
- `--only <stage>`: step 1, then that stage alone, then step 5 (`--only questions` ends unsaved).
- The argument is an existing plan path: read it as the design, skip steps 1–3, run the estimate
  (step 4), and on approval add it to that file.

1. **Ground it first**, so no question asks what the code already answers:
   - Read the `go:facts` block and the Conventions it lists. Search each root for the request's
     terms; name the modules, data model and interfaces involved, and whether this extends
     something or is new. Do not assume an interface exists — find it or call it missing.
   - Skim `docs/plans/` for an earlier plan on the same ground.
   - List open PRs with the PR tool from the facts block and scan titles and branches. An open PR
     that already does this ends the plan: report it and stop.
2. **Questions** — one plain-prose message, not an option picker:
   - two or three lines on what exists and the gap the request fills;
   - **at most 5** numbered questions, each with a **recommended default** the user can accept by
     replying "defaults". Ask only what changes the design: who it is for, the smallest useful
     version, what is out of scope, data or money at risk, whether tests are wanted.

   Stop and wait. Skip this stage when the request and the code leave nothing open. A second round
   only if an answer opened a genuinely new gap.
3. **Design — sized to the request.** Classify it first by the roots it touches: single root, or
   provider + consumer. The smallest change that achieves the ask wins; never widen scope — list
   anything adjacent you noticed under "Out of scope" instead of designing it.
   Spawn one `architect` only when the change crosses roots or introduces a new module; otherwise
   design it yourself. Present:
   - **Problem / user** — one line each. **In scope / out of scope** — bullets.
   - **Changes per root** — files or modules touched, data model and migration, interfaces added
     or changed, in existing project patterns (name the file each pattern is copied from).
   - **Boundary** — for work that crosses an API: which side provides, which consumes, and the
     request/response shapes, per the `contracts` skill.
   - **Acceptance criteria** — numbered, each testable by observation: a command prints X, an
     endpoint returns Y, a screen shows Z, a named test asserts W. "Works correctly" is not one.
   - **Open questions** — genuine gaps only, with the default you will use if unanswered.
4. **Estimate.** One size for the whole and one per root (S: hours · M: about a day · L: several
   days · XL: split it), at AI-assisted pace, and say what the bottleneck is — usually review, CI
   time or data care, not typing. Then the **risks that would move it**, one line each: what the
   risk is, what it would cost, how to find out early. State what the estimate excludes.
5. **Approval, then save.** Ask for approval or changes. On approval write
   `docs/plans/<slug>.md` (slug: short kebab-case of the request; use the Conventions location if
   the project already keeps plans elsewhere) containing the design, the answered questions, the
   acceptance criteria and the estimate — whatever this run produced. Unapproved, nothing is written.
6. **Hand off:** `/go:feature plan: docs/plans/<slug>.md`. Do not start implementing.

Reply shape: lead with the classification and size in one line, then the design. End with:

```
### Summary
### You need to decide / do
```
