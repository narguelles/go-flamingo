---
name: evidence
description: What counts as proof before claiming something works. Use before saying "done", "fixed", "green", "passing", "builds", "clean", "verified" or "pre-existing failure"; when reporting build, test, lint, typecheck or UI results; and when summarising work a sub-agent or background job ran.
---

# Evidence

A claim without the line of output that proves it is a guess. Quote the line; if you cannot,
say "not verified".

## What each claim needs

| Claim | Proof | Not proof |
| --- | --- | --- |
| Tests pass | The runner's counts line (passed / failed / skipped), per project | "Tests ran", exit code 0, a count from an earlier run |
| It builds | The tool's own success line | Exit code 0 |
| Lint / typecheck clean | Proof the tool ran on the files — a file or error count, ideally machine-readable output | Empty output, exit code 0 |
| UI change is in the code | The final file state re-read | The edit call succeeding |
| UI renders as intended | A screenshot or a run of the place the user pointed at — never claim a visual result from code alone | Re-reading the file |
| Failure is pre-existing | The same failure reproduced on the base branch or an untouched checkout | "My diff doesn't touch that file" |
| Bug is fixed | The reproduction re-run and now passing | The code "looking right" |

## Traps

1. **Exit code 0 lies.** Wrapper scripts, task runners, pipes (`cmd | tail` returns the pipe's
   status) and background runners report 0 after a failed build. Read the output for the
   success line.
2. **A tool that did nothing also exits 0.** It printed its help text, matched no files, or
   ran in the wrong directory. An unknown formatter or flag can fail silently behind
   `|| echo clean`. Prefer JSON or another machine-readable format and check that it lists
   the files you changed.
3. **Local is not a clean checkout.** A typecheck or build that passes locally may depend on
   generated, gitignored or untracked files that CI will not have. If such files exist, say
   so, or prove it from a fresh checkout or worktree at the commit.
4. **A partial count is not a pass.** After a timeout, crash or hang, "412 passed" means "412
   passed before it died". Re-run the unfinished part alone and name what hung.
5. **Stale results.** A build that raced with edits, or a result from before the last change,
   proves nothing about the current tree. Re-run after the final edit.
6. **A running process may predate your change.** A dev server or API started earlier serves
   old code; check that it restarted before trusting a response from it.
7. **CI may be stricter.** Warnings-as-errors, release configuration and a clean install
   differ from a local debug build. Use the project's `CI check` fact when one exists.
8. **Status codes are not behaviour.** To prove a negative (access denied, nothing written),
   check the response body or the stored state, not only the status.
9. **Reports are not results.** A sub-agent saying "all tests pass" is a claim; apply this
   table to its output, not its summary.

## Reporting

- Quote the proving line verbatim, with the command that produced it.
- Give real numbers ("214 passed, 0 failed, 3 skipped"), never "all green".
- Always end with **Not verified:** — each thing you did not check and why (cannot run
  locally, needs credentials, needs a browser, out of scope). An empty list is stated as
  "nothing".
- If something is red, say what is red and whether it is yours — with base-branch proof
  before calling it pre-existing.
