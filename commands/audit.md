---
description: Audit a scope for quality, security, data-leak, performance, architecture or logic issues, or (opt-in) UI consistency and AI-looking design — read-only ranked findings by default; --fix isolates, fixes once and converges on an agreed list.
argument-hint: "[scope: paths, module or flow — omit to pick from the coverage map] [--focus quality|security|leaks|performance|architecture|logic | consistency|slop|design] [--depth quick|deep] [--fix]"
---

# /go:audit — ranked findings; `--fix` to fix and converge

**Scope:** $ARGUMENTS

Without `--fix` nothing is edited, built or applied. Neither mode commits or pushes. `--depth`
defaults to `quick`, `--focus` to the six code focuses; `consistency`, `slop` and `design` (both)
are opt-in and cover UI code only.

## Read-only audit

1. **Scope.** Read the coverage map per the `coverage-map` skill (build it if missing). No scope
   given: offer its next rows; given: say which angles are covered and aim agents at the gaps.
   State the concrete paths in one line. Read the Conventions paths first — findings are judged
   against the project's own rules, not generic taste.
2. **Check, per focus.**
   - `logic`, `security` — apply the `hunt-checklists` skill in full; never retype it from memory.
   - `leaks` — apply the `data-leaks` skill: who reads which rows and fields, who is sent what.
   - `quality` — project conventions, duplication, dead branches, swallowed errors.
   - `performance` — repeated or unbounded queries and loops, missing pagination or caching,
     request waterfalls, work done in memory that the data store should do.
   - `architecture` — layer and module boundaries, dependency direction, misplaced logic.
   - `consistency` — the `ui-consistency` skill's product-wide census; `slop` — the `ui-slop`
     and `ui-baseline` skills. Consistency adds a census table and an **Owner must pick** list.
3. **Run.** Quick and one area: do it yourself — search, then read the hits. Deep, or several
   areas: split into 2–5 **disjoint** areas and launch one read-only agent per area in a single
   turn (`security` for a security-only area, `architect` for architecture, otherwise
   `reviewer`), briefed per the `delegation` skill. Each returns per finding: severity,
   `file:line`, a concrete failure scenario, the fix, and what it could not verify.
4. **Verify.** Re-read the cited code yourself for **every Critical and Major**. Drop or downgrade
   what you cannot reproduce, and say which. A finding with no concrete scenario is not reported.
5. **Report**, ranked Critical → Major → Minor, one line each — `<severity> <file:line> —
   <issue> — <fix>` — then **Checked and sound:** areas where nothing was found, and **Not
   covered:** what was left out. Update the coverage map. Offer `--fix`; fix nothing here.

## With `--fix`

1. **Isolate.** Create a git worktree on a new branch from the base branch (per the `safe-git`
   skill) and work only there, by its absolute path — the user's checkout stays untouched. Set up
   what a fresh worktree lacks (Install, untracked local config) and say what you copied.
2. **Audit** as above, at `--depth deep`.
3. **Gate.** Present the findings one line each, with a recommended default for every open
   question. The user's approval turns them into the **agreed list** — the definition of done.
4. **Fix once.** Delegate to `implementer`: one agent unless file sets are disjoint, then one per
   set, launched in one turn, each brief naming the files the others own. Tests come with each fix.
5. **Check.** When every agent has finished and the changes on disk match the briefs, run
   `/go:test` against the worktree. Never move on while red.
6. **Converge** per the `convergence` skill. Launch `reviewer` agents in one turn — one per
   changed root, read-only, given only the fix diff and the agreed list (a short list of small
   fixes you re-check yourself). Per item: fixed, not fixed, or regressed. No fresh hunt; new issues
   go on a **leave** list with a reason. Only items you confirm as open form the next round. Cap: 3 rounds.
7. **Stop and ask** if round 3 ends with anything open, an item returns after its fix, or a fix
   needs a product decision, a data repair or anything outward-facing.
8. **Hand off.** Report each round (what was fixed, the `/go:test` evidence line), the leave
   list, and what was not verified. Give the worktree path(s) and branch, and tell the user to
   pass them to `/go:ship`, which then ships from there. End with the Summary / decide block.
