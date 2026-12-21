---
description: Implement a feature from a request or a saved plan — branch, delegate, verify on disk, test, review once, check every acceptance criterion. Never commits; hands off to /go:ship.
argument-hint: "<request> | plan: <path to saved plan>"
---

# /go:feature — implement, verify, review

**Feature:** $ARGUMENTS

You orchestrate: plan, delegate, verify. Nothing here commits, pushes or opens a PR.

1. **Plan.**
   - `plan: <path>` → read it; it is already approved. Stop only if the file is missing or has no
     numbered acceptance criteria.
   - Otherwise check open PRs for the same work (report a match before going further), then
     present a short inline plan: scope in one line (the narrowest that satisfies the ask), the
     changes per root, numbered testable acceptance criteria, and any open questions in the same
     plain-prose message. **Wait for approval — no code before it.** A request too large or vague
     for that goes to `/go:plan` first.
2. **Branch.** Per the `safe-git` skill: never work on a protected branch. For every root that
   will change, fetch and switch to the feature branch (reuse it if it exists locally or on the
   remote, else cut it from that root's base branch in the facts block); same name in every root.
   A dirty tree is normal and carries across — stop only if git refuses the switch.
3. **Implement via `implementer`**, each brief written per the `delegation` skill and carrying the
   plan (or its path), the root, the Conventions to read first, the file set it owns, and "no git
   writes, do not revert files you did not change".
   - Plan or request asks for tests first → one `tester` writes the failing tests, then `implementer`.
   - One implementer is the default. Several in one turn only for **disjoint file sets**; any file
     two would touch (shared types, schema, migrations) belongs to one agent that goes first and
     lands it compiling.
   - **Cross-boundary work is ordered, never parallel:** provider first (the side that serves the
     API) → build it and stop if it fails → generate the spec per the `contracts` skill, saved as
     `docs/contracts/<slug>.md` unless the project's Conventions name another place → consumer,
     with that contract as its authoritative spec. A consumer never mocks an interface the
     provider does not have; a gap goes back to the provider.
   - Migrations are created the way the facts block says and are never applied to a shared
     database from here.
4. **Verify the work on disk** before depending on it: `git status --short` in each root, then
   read or grep for what each agent says it added. An agent's report is a claim, not evidence;
   nothing landed → ask it what blocked it rather than re-delegating blind.
5. **Test.** Once no agent is still writing, run `/go:test`. Red → the failing output goes back
   to the implementer that owns those files; stop and report if it is still red after one fix
   round. No test is deleted, skipped or weakened to reach green.
6. **Review once.** One read-only `reviewer` over the whole diff, asked for evidence-backed
   findings with `file:line`. Add one `security` pass in the same turn when the diff touches
   auth, permissions, payments, webhooks, uploads or secrets. Skip review for a trivial change
   (one file, under ~20 lines). Then follow the `convergence` skill: agree one fix list, fix it
   once, re-check against the list — yourself when it is short and the fixes small, else one
   `reviewer` given only the list and the fix diff. Re-run `/go:test` if code changed.
7. **Check every acceptance criterion** — one row each: ✅ with its evidence per the `evidence`
   skill (test name and result line, `file:line`, command output) or ⚠️ with why it could not be
   verified here. A criterion nobody exercised is ⚠️, not ✅.
8. **Report**, briefly: the criteria table · files changed per root · interfaces added or
   changed and the contract path · the `/go:test` table · assumptions made and anything left out.
   Next step for the user: `/go:ship`. End with:

```
### Summary
### You need to decide / do
```
