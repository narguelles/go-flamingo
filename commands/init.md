---
description: Detect the project's facts (roots, commands, branches, PR host) and write the go:facts block into CLAUDE.md after you confirm it.
argument-hint: "[path to project root] [--refresh]"
---

# /go:init — detect and record the project facts

**Args:** $ARGUMENTS

Every other `/go:*` command reads its build, test and branch facts from one marked block in the
project's `CLAUDE.md`. Propose that block from what the project itself declares. Detection is
read-only: run nothing that installs, builds or changes state, and write nothing before the user
confirms.

1. **Find the roots**, from the named path or the working directory: every directory with its own
   manifest or `.git` (workspace declarations, nested or symlinked repositories).
2. **Detect each fact, most authoritative source first:** the project's instruction and
   contributor files → CI configuration (what CI runs is the truth for Test, Lint, Typecheck and
   CI check) → task runners and manifest scripts → git and the host (default branch from
   `git symbolic-ref refs/remotes/origin/HEAD`, `org/repo` from the remote URL, protected
   branches from host settings or CI branch filters). Keep the source of each fact.
3. **Never guess.** What you cannot determine is `unknown`; what does not apply is `none`. Note
   beside a command anything that cannot run locally (needs containers, credentials, a service).
4. **Show the proposal** exactly as it will be written, then a short table of fact · source, and
   the `unknown` facts as questions answerable in one reply. With `--refresh`, or when a block
   exists, show only the lines that change, old → new. The block:

   ```markdown
   <!-- go:facts -->
   ## Project facts
   - Roots: <one line per root: relative path — what it is — stack>
   - Install: <command>
   - Build: <command>
   - Test: <command>
   - Lint: <command>
   - Typecheck: <command>
   - CI check: <command that reproduces CI locally>
   - Base branch: <branch PRs target> · Protected: <branches never committed to directly>
   - PRs: <gh | glab | other> · <org/repo per root>
   - Migrations: <how schema changes are created and applied>
   - Dev server: <command> → <url>
   - Conventions: <paths an implementer must read first>
   <!-- /go:facts -->
   ```

   Per-root differences go on the fact's line: `Test: <root>: <command> · <root>: <command>`.
5. **Wait for confirmation** and apply the user's corrections.
6. **Write it** to the `CLAUDE.md` at the project root (the workspace root when there are several
   roots): create the file if missing, append after one blank line if it has no markers, else
   replace from the opening marker to the closing marker inclusive. Never edit, reorder or
   reformat anything outside the markers.
7. **Report** the path written, the facts still `unknown`, and which commands depend on them
   (`/go:test` on Test, Lint, Typecheck and CI check; `/go:ship` on the branch and PR facts).
   Nothing is committed. Offer `/go:style` once, for compact answer-first responses.

Never put a secret, token or machine-specific absolute path in the block — it is committed and
shared.
