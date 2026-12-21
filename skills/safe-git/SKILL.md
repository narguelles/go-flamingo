---
name: safe-git
description: Rules for staging, committing, pushing and opening PRs without losing or leaking work. Use before any git write — "commit", "push", "ship", "open a PR", "stage", "rebase", "cherry-pick", "promote", "revert", "clean up the tree" — and whenever the working tree is dirty with files that may not be yours.
---

# Safe git

## Selecting what goes in

1. **Stage from `git status`, never from memory.** Run it, then classify every line: in
   this change / unrelated / unsure. A hand-picked list of "the files I edited" misses the
   untracked file the change imports and the call site of a symbol you renamed — both build
   locally and break CI.
2. **Untracked files count.** For each one, ask whether a staged file imports, references
   or registers it. If yes, it ships with the change.
3. **Unrelated dirty files are normal** — other sessions and the user work in the same
   checkout. Deselect them and carry on; do not stop, stash or "tidy" them. Ask only about
   the unsure ones, all in one message.
4. **Stage by explicit path.** Never `git add -A` or `git add .` in a shared checkout.
5. **Check whether it already shipped.** Before calling local changes "unshipped work" or
   "entangled", fetch and diff them against the remote base. A dirty tree can duplicate
   something already merged from another branch or session.

## Branches

- **Never commit on a protected branch** (see the `Protected` fact). On one → create a
  branch first, from the project's base branch.
- Resolve the PR target from the project facts every time; do not assume `main`.
- **Check for an existing PR** for the branch before creating one; update it instead.

## Never destroy other people's state

- **Never force-push a shared or someone else's branch.** Fetch first — it may have moved.
  Fixes to a teammate's PR go as a new commit or a PR into their branch. `--force-with-lease`
  on your own unshared branch is allowed, but only inside the approved gate.
- **No `git stash`, `reset --hard`, `checkout -- <file>`, `restore` or `clean` in a shared
  checkout.** Each silently discards or hides uncommitted work that is not yours. To get a
  clean tree — to verify a commit, test another branch, reproduce on base — add a worktree.
- Reverting your own edits means editing them back, not restoring the file to `HEAD`.
- Never skip hooks (`--no-verify`) or rewrite published history unless the user asked for
  exactly that.

## Mechanics

- **Messages via files.** Write the commit message or PR body to a temp file and pass it
  (`git commit -F`, `--body-file`). Shell substitution and heredocs mangle backticks and
  `$`, can execute text that merely mentions a command, and trigger approval prompts.
- Verify first: the project's checks pass with evidence lines (the `evidence` skill) on
  the tree being committed — the staged set, not the dirty tree around it.

## Approval

**One gate.** Before anything leaves the machine, show once: branch and target, the staged
file list, files deliberately left out, the commit message, the check results, and the PR
title. On approval, do all of it — commit, push, PR — without asking again per step.

After approval, blockers are reported as facts with the next action ("push rejected: remote
moved; rebased and re-ran checks"), not as fresh permission requests. Stop only for
something outside what was approved: a different target, a force-push, files not in the
shown list, or a conflict whose resolution changes behaviour.
