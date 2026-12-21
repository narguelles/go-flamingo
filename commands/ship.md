---
description: Select the work from git status, verify it, then commit, push and open the PR behind one approval gate. --to targets another branch; --branch only creates or switches the branch.
argument-hint: "[short description or slug] [--to <branch>] [--branch <name>]"
disable-model-invocation: true
---

# /go:ship — select, verify, commit, PR

**Request:** $ARGUMENTS

Follow the `safe-git` skill throughout. Before the gate in step 5 only read-only checks and
creating or switching a local branch happen; the gate covers the commit and everything that leaves
the machine (push, PR). Never force-push, never merge the PR yourself, never commit to a protected
branch. Base branch, protected branches and the PR tool come from the `go:facts` block; `--to
<branch>` replaces the PR target (for example the next branch in a release chain). A multi-repo
project runs every step per root that has changes. When the request names worktree paths (as the
`/go:audit --fix` hand-off does), work in those instead of the Roots in the facts block.

1. **Branch.** Fetch. With `--branch <name>`: create or switch to it without asking (reuse local
   or remote if it exists, else cut it from the base branch; same name in every root). On a
   protected branch without `--branch`: stop and offer a feature branch. Uncommitted changes carry
   across; stop only if git refuses. `--branch` with nothing to ship ends here, reporting branch,
   base and short SHA. Branch creation never pushes.
2. **Pre-flight.** Report how far the branch is behind the target and probe for conflicts
   (`git merge-tree`); conflicts are reported, never resolved silently. Check for an **already-open
   PR** from this branch — if there is one, the push updates it; never open a second.
3. **Select files from `git status --short`** — never a hand-typed list, never `git add -A`.
   Classify **every** line, untracked included: in (this work) or out (unrelated; other sessions'
   work in the tree is normal — select, don't stop). An untracked file the change imports is in.
   For each symbol the change removed or renamed, grep for remaining uses: each is in the
   selection or a blocker. A line you cannot place stays out and is listed as unsure in the gate.
   Record the left-behind count. Scan the selection for secrets and machine-specific paths.
4. **Verify the selection.** Start these in one turn:
   - `/go:test --ci` — its evidence table is required. Red → stop and show it. When untracked or
     left-behind files could mask a gap, also run `/go:test --clean` after the commit and before
     the push; red there → stop before the push and report it — the commit stays local.
   - One read-only `security` pass on the selected diff when it touches auth, permissions,
     payments, webhooks, uploads or secrets; otherwise say it was skipped and why.
   - If the selection carries migrations, compare them with the target branch and report any that
     exist on one side only.
5. **Approval gate — the only one.** One message, per root: branch → target · the commits
   (message each, Conventional Commits, body explains the cause) · selected files and the
   left-behind count · the `/go:test` evidence · security result · PR title and full body.
   **Stop and wait for explicit approval.** It covers everything below; do not re-ask. Anything
   that blocks afterwards is a fact reported with the next action.
6. **Commit, push, PR.** Stage exactly the selected paths, commit, then `git push -u origin
   <branch>` (a rejected push means the remote moved: fetch, report, do not force). Confirm
   `git log --oneline <target>..HEAD` holds only this work. Open the PR with the tool from the
   facts block, or report the existing one as updated. Several roots → open each, then edit the
   bodies so every PR links its companions and names the merge order (provider before consumer).
7. **`--to` a branch further up a release chain:** if the work has not reached the branch before
   it, report that and stop — never bypass a step. Show what the PR would carry beyond this work;
   other unreleased commits are listed for the user to decide, not shipped silently.

**PR body:** Problem (symptom, error text if known) · Change (the cause addressed) · Testing (what
ran, with evidence lines, and what was **not** verified) · interfaces or migrations affected ·
companion PR links. Never call a fix verified on a build or typecheck alone.

**Report:** a table of every PR (root · link · head → target · commits · state), then files left
behind, anything unverified, and `### Summary` / `### You need to decide / do`.
