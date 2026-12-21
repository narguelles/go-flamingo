---
name: convergence
description: The agreed-list method for turning review findings into fixes without looping. Use when acting on a code review, audit, PR review or QA findings; when about to re-review after fixing; when a review keeps producing new findings; or when the user says "fix the review comments", "address the findings" or "review it again".
---

# Convergence

Fix → re-review → fix loops never end: every fresh review finds something new, and each fix
adds surface for the next. Converge on one list instead.

## Method

1. **One exhaustive review.** Run it once, at the end of the work, over the whole change.
   Ask for everything in one pass, ranked Critical / Major / Minor, each with `file:line`
   and the failure it causes. Parallel reviewers by area are fine; a second pass is not.
2. **Triage it yourself.** For every Critical and Major, open the code and trace the
   failure. Keep what you can reproduce or trace to a concrete path; drop what you cannot,
   and say how many you dropped and why. Reviewers are confidently wrong often enough that
   an untriaged list wastes a round.
3. **Agree the must-fix list.** Number it. Each item: the problem, the intended fix, the
   files. Minor items are fixed only if trivial and in files already being touched;
   otherwise they go on the leave list. The user signs off the list when it is their call:
   a fix that changes behaviour users see, needs a product decision, repairs data, or
   reaches outside the change. Purely technical lists need no sign-off.
4. **Fix once.** Every item on the list in one pass. No opportunistic extras — they are
   unreviewed changes.
5. **Re-check only the list.** The re-check reads the fix diff and answers, per item:
   **fixed**, **not fixed**, or **regressed** (the fix broke something in the code it
   touched). It is not a fresh hunt. Re-check yourself when the list is short and the fixes
   are small; brief a `reviewer` with only the numbered list and the fix diff when it is
   long, risky or spans roots. Run the project's checks per the `evidence` skill at the
   same point.
6. **Next round = only "not fixed" and "regressed"**, each verified by you first.

## The leave list

Anything new that surfaces after the list is agreed — pre-existing issues, adjacent smells,
nice-to-haves — goes to a separate leave list with one line of reason each. It is reported
at the end and never extends the loop. The exception is a new Critical caused by the fixes
themselves: that is a regression and belongs on the list.

## Hard stops — stop and ask the user

- **The same finding returns after its fix.** The fix or the finding is misunderstood;
  another attempt will not settle it.
- **The list has not shrunk for two rounds.**
- **Three rounds reached** with anything still open.
- A fix turns out to need a product decision, data repair, or anything outward-facing.

When stopping, give the open items, what was tried for each, and the choice you need.

## Done

Every list item is verified fixed, the checks are green with their evidence lines, and the
report states: rounds run, what each round fixed, items dropped in triage, and the leave
list.
