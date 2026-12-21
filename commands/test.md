---
description: Run the project's real test, lint and typecheck commands for what changed and report each result with its evidence line. --ci runs the CI-equivalent check; --clean verifies committed HEAD in a throwaway worktree.
argument-hint: "[root or path] [--ci] [--clean]"
---

# /go:test — verify what changed

**Args:** $ARGUMENTS

Runs existing checks only: it never edits code, writes tests, stages or commits. Other commands
call it as their gate, so a check is green only with its evidence quoted, per the `evidence` skill.

1. **Scope.** A root or path argument names it. Otherwise `git status --porcelain` in each root
   from the facts block; a root with output is in scope, and the changed files are
   `git diff --name-only --diff-filter=d HEAD` plus untracked files. If the tree is clean but the
   branch is ahead, use `git diff --name-only <base>...HEAD`. Nothing changed anywhere → say so
   and stop.
2. **Commands.** Take Test, Lint and Typecheck for each in-scope root from the `go:facts` block.
   A missing fact is detected (CI config, task runner, manifest scripts), stated in one line as an
   assumption, and `/go:init` suggested — never run an invented command silently. A fact marked
   `unknown` or "cannot run locally" becomes a `not run` row, not a guess.
3. **Run, scoped where the tool allows.** Lint only the changed files; run tests for the changed
   package or path when the runner supports it; typecheck is usually whole-project — run it whole.
   Start only when no sub-agent can still be writing (a build that races an edit reports stale
   results). Independent checks start in one turn; anything long runs in the background and you
   act on its completion — no sleep or polling loops. Send long output to a scratch file and read
   it.
4. **Read the output, not the exit code.** Quote the runner's own summary line (counts passed /
   failed / skipped). A tool that printed usage text, matched zero files, or ran zero tests did
   not pass — report `not run`. Skipped tests are counted and named, not folded into "passed".
5. **`--ci`.** Also run the CI check fact — the command that reproduces CI locally (a clean,
   non-incremental build; warnings as errors if CI does that). No such fact → read the CI config,
   run the same steps it runs, and say which steps could not run here.
6. **`--clean`.** Local checks see untracked and ignored files that a fresh checkout will not
   have. Verify the **committed HEAD** in a throwaway worktree — never `git stash`, which hides
   other sessions' uncommitted work:
   - `git worktree add --detach <scratch dir> HEAD` (remove a leftover one first);
   - run Install, then Build or the CI check there, in the background, output to a file;
   - **always**, pass or fail: `git worktree remove --force <scratch dir>`.

   A missing-file failure → check `git status --short` and `git check-ignore -v <path>` in the
   real tree and list **every** file HEAD lacks, not just the first.
7. **Report** one row per check per root, then one line naming what was gated (roots, HEAD sha,
   working tree or clean checkout):

   | Root | Check | Result | Evidence |
   | --- | --- | --- | --- |
   | `<root>` | test / lint / typecheck / ci / clean | pass · n failed · not run | the summary line, or first failure with `file:line` |

   State what was **not** verified (checks that cannot run locally, scopes skipped).

**A failure is "pre-existing" only when shown to fail on the base branch too** — the same test
failing in a worktree of the base commit, or the base branch's own CI run. Otherwise it is
attributed to the change. Fixing is the caller's or the user's decision: list each red under
`### You need to decide / do`, after `### Summary`.
