# Command reference

Go Flamingo adds sixteen commands to Claude Code. You run each one as `/go:<name>`. Every command reads the **project facts**: a short block in your project's `CLAUDE.md` that records how the project builds, tests and ships. `/go:init` writes that block, so run it first. No command commits, pushes or publishes on its own. Only `/go:ship` does, behind one approval.

## Quick reference

| Command | What it does | Changes files? |
| --- | --- | --- |
| `/go:init` | Detects the project facts and saves them to `CLAUDE.md` | Writes one block in `CLAUDE.md` |
| `/go:style` | Turns compact, answer-first responses on or off | Writes one block in `CLAUDE.md` |
| `/go:plan` | Questions, a design, acceptance criteria and an estimate | Writes a doc (the plan, after approval) |
| `/go:research` | External research with cited sources | Writes a doc (the report) |
| `/go:feature` | Implements a feature, tests it and reviews it | Edits code |
| `/go:reimagine` | Builds design variants of a screen as an isolated demo | Writes a doc, then edits code (demo only) |
| `/go:test` | Runs the project's own test, lint and typecheck commands | Read-only |
| `/go:audit` | Ranked findings for a scope; `--fix` fixes them | Read-only; `--fix` edits code in a worktree |
| `/go:review-pr` | Reviews a PR, branch or diff commit by commit | Read-only; `--post` adds a PR comment |
| `/go:ux-audit` | Walks a user journey in the browser, then plans and fixes | Drives a browser, writes a doc, edits code |
| `/go:troubleshoot` | Finds the root cause of a bug; `--fix` fixes it | Read-only; `--fix` edits code |
| `/go:explain` | Traces code or a flow end to end | Read-only |
| `/go:ship` | Selects the work, verifies it, commits, pushes, opens the PR | Commits and pushes |
| `/go:dead-code` | Finds unused code; `--remove` deletes the safe set | Read-only; `--remove` edits code |
| `/go:document` | Writes documentation grounded in the code | Writes a doc; `--type dev` edits comments and docs in place |
| `/go:chrome-agent` | Carries out one task in the connected browser | Drives a browser |

### Commands only you can start

`/go:ship`, `/go:ux-audit` and `/go:chrome-agent` set `disable-model-invocation: true`. Claude never starts them by itself, because they push code or drive a browser. You must type them. Other commands point you to them ("Shipping is `/go:ship`") and then stop.

## Typical flows

```
New project    /go:init -> /go:style
Feature        /go:plan <request> -> /go:feature plan: docs/plans/<slug>.md -> /go:ship
Bug            /go:troubleshoot <error> -> /go:troubleshoot <error> --fix -> /go:ship
UI redesign    /go:reimagine <screen> -> /go:feature <promote the chosen variant> -> /go:ship
```

- **New project.** `/go:init` records the facts, then offers `/go:style` once.
- **Feature.** `/go:plan` saves a plan and gives you the exact next command. `/go:feature` runs `/go:test` itself and never commits. `/go:ship` runs `/go:test --ci` again before its approval gate.
- **Bug.** Diagnose first. The fix happens only when you ask for it with `--fix`.
- **UI redesign.** `/go:reimagine` only builds a demo. Promoting a variant is a separate feature.
- **Other hand-offs.** `/go:explain` ends by offering `/go:audit` or `/go:troubleshoot`. `/go:audit --fix`, `/go:dead-code --remove` and `/go:ux-audit` all end at `/go:ship`. `/go:review-pr` names `/go:test` on a checked-out branch as the way to get local proof.

## Setup

### /go:init

Detects the project facts and writes them to `CLAUDE.md` after you confirm them.
```
/go:init [path to project root] [--refresh]
```
| Option | Meaning | Default |
| --- | --- | --- |
| path | Where to start looking | The working directory |
| `--refresh` | Show only the lines that would change, old to new | Also the behaviour when a block already exists |

**What it does**
1. Finds the **roots**: each directory with its own manifest or its own repository.
2. Detects each fact from the most authoritative source first: the project's own instructions, then CI configuration, then task runners and manifest scripts, then git and the PR host.
3. Marks anything it cannot determine as `unknown`, and anything that does not apply as `none`.
4. Shows you the complete block, a table of where each fact came from, and the unknowns as questions.
5. Waits for your confirmation, then writes the block between its `go:facts` markers.

- **What you get:** a `go:facts` block in the root `CLAUDE.md` holding roots, install, build, test, lint, typecheck, CI check, base and protected branches, PR tool, migrations, dev server and conventions. The report lists the facts still unknown and the commands that depend on them.
- **It will not** install, build or run anything while detecting. It will not guess a value, write before you confirm, touch text outside the markers, write a secret or an absolute machine path, or commit.

**Example**
```
/go:init packages/api --refresh
```

### /go:style

Turns the compact response style on or off by managing a `go:style` block in `CLAUDE.md`.
```
/go:style [on|off] [--global]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `on` / `off` | Write the block, or remove it | `on` |
| `--global` | Use your own `~/.claude/CLAUDE.md`, which applies to every project | The project's root `CLAUDE.md` |

**What it does**
1. Picks the file, creating it if it is missing.
2. For `on`: shows the block and where it will go, waits for confirmation, then writes it.
3. If the file already has response-style rules, shows both and asks which should win.
4. For `off`: removes the block and its markers.

- **What you get:** responses that lead with the answer and end with a `Summary` and a `You need to decide / do` list. The style applies from the next session, or at once if you ask.
- **It will not** change anything outside the markers, or commit.

**Example**
```
/go:style off --global
```

## Plan

### /go:plan

Plans a change before you build it: questions, a design, acceptance criteria and an estimate.
```
/go:plan <request, or path to an existing plan> [--only questions|design|estimate]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--only` | Ground the request (step 1), run that one stage, then ask for approval before saving. `--only questions` stops after the questions and saves nothing | All three stages, pausing after the questions |
| a plan path | Treat the file as the design, skip steps 1–3, run only the estimate, and add it to that file on approval | — |

**What it does**
1. Reads the facts and conventions, searches the code, checks `docs/plans/` for an earlier plan, and lists open PRs. An open PR that already does this work ends the plan.
2. Asks at most five questions in one message. Each has a recommended default; reply "defaults" to accept them all. This stage is skipped when nothing is open.
3. Classifies the change by the roots it touches (a single root, or provider + consumer), then presents a design sized to the request: scope, changes per root, any API boundary, numbered **acceptance criteria** (each one checkable by observation) and open questions.
4. Estimates a size overall and per root (S: hours, M: about a day, L: several days, XL: split it) and lists the risks that would move it.
5. Asks for approval, then saves the plan. Nothing is written without approval, in any mode.

- **What you get:** `docs/plans/<slug>.md` (or wherever your project already keeps plans), and the hand-off line `/go:feature plan: docs/plans/<slug>.md`.
- **It will not** write product code, run builds, make git writes, widen the scope, save anything without approval, or start implementing.

**Examples**
```
/go:plan let customers download an invoice as a PDF
/go:plan docs/plans/invoice-pdf.md
```

### /go:research

Answers an external question (market, vendor, standards or technical) with cited sources.
```
/go:research <question> [--depth quick|deep]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--depth quick` | A handful of sources, at least one primary | Default |
| `--depth deep` | Several sources per sub-question, following references one or two hops | — |

**What it does**
1. Checks `docs/research/` for an earlier report. If one covers the question, it summarises it and asks whether a refresh is worth it.
2. Briefs one `researcher` agent with the question, the project context and the source rules.
3. Confirms the report file exists, then opens the sources for the two or three key claims.
4. Replies in 3–5 lines.

- **What you get:** `docs/research/<slug>-<YYYY-MM-DD>.md` with a short answer, findings with a confidence level and sources, open questions and a source list. Every claim carries its URL and the date it was read. The chat reply names the file and the claims that were source-checked.
- **It will not** invent or average numbers, resolve conflicting sources silently, commit, or publish. For a question about one library's current API it tells you to read its documentation instead.

**Example**
```
/go:research which card payment providers support recurring billing in our markets --depth deep
```

## Build

### /go:feature

Implements a feature from a request or a saved plan, then tests and reviews it.
```
/go:feature <request> | plan: <path to saved plan>
```

**What it does**
1. With `plan: <path>`, reads the approved plan. Otherwise it checks open PRs for the same work, shows a short inline plan and waits for approval. A large or vague request goes to `/go:plan`.
2. Switches each root that will change to a feature branch with the same name. It never works on a protected branch. Your uncommitted changes carry across.
3. Delegates the code to `implementer` agents. When the plan or request asks for tests first, a `tester` agent writes the failing tests before `implementer` starts. Work that crosses an API is ordered: the side that serves the API first, then a generated spec saved as `docs/contracts/<slug>.md` (unless your project's Conventions name another place), then the side that consumes it.
4. Checks on disk that the work landed, then runs `/go:test`. A red result gets one fix round.
5. Runs one review over the whole diff (plus a security pass when the diff touches auth, permissions, payments, webhooks, uploads or secrets), agrees one fix list and fixes it once. The re-check against that list is done by the main session when the list is short and the fixes small, otherwise by one `reviewer` given only the list and the fix diff.
6. Checks every acceptance criterion against evidence.

- **What you get:** a criteria table (each row verified with evidence, or flagged with why it could not be verified), files changed per root, interfaces changed and the contract path, the `/go:test` table and assumptions.
- **It will not** commit, push or open a PR. It will not write code before approval, apply a migration to a shared database, mock an interface that does not exist, or delete, skip or weaken a test to get a green result.

**Examples**
```
/go:feature plan: docs/plans/invoice-pdf.md
/go:feature add a "remember me" checkbox to the login page
```

### /go:reimagine

Audits the existing design system and one screen, then builds interactive design variants as a demo.
```
/go:reimagine <path to screen or component> [variants=3] [focus: ...] [--browser]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `variants=N` | How many variants to propose | 3 |
| `focus: ...` | What the variants should emphasise | — |
| `--browser` | Take screenshots of the target, its siblings and each variant | Off (code-only) |

**What it does**
1. Audits the design system as used, the target screen and two or three sibling screens. Lists every action, field and state on the target. Each must survive in every variant.
2. Writes a short design brief and shows it to you.
3. Proposes the variants, each with a text sketch. They differ in arrangement and interaction only. It asks which to build and waits.
4. Builds the chosen variants as an isolated demo with mock data and working interactions.
5. Runs `/go:test` on the demo files, then a design review and a code review.

- **What you get:** `docs/design/<slug>-brief.md`, a demo route beside the app's existing demos, and a report: how to open it, one line per variant, the missing-component list, and the sibling screens that would need the same change.
- **It will not** edit the production screen, add new colours, fonts or primitives, make live calls or writes from the demo, click anything that writes while taking screenshots, or commit.

**Example**
```
/go:reimagine src/screens/checkout variants=2 focus: fewer steps on a phone
```

## Verify

### /go:test

Runs the project's real test, lint and typecheck commands for what changed.
```
/go:test [root or path] [--ci] [--clean]
```
| Option | Meaning | Default |
| --- | --- | --- |
| root or path | What to check | Every root with changes |
| `--ci` | Also run the command that reproduces CI locally | Off |
| `--clean` | Verify the committed HEAD in a throwaway **worktree** (a second checkout of the same repository in a scratch directory), then remove it | Off |

**What it does**
1. Works out the scope from the changed and untracked files, or from the branch when the tree is clean.
2. Takes the commands from the project facts. A missing fact is detected and stated as an assumption.
3. Runs each check, scoped to the changed files where the tool allows.
4. Reads the output, not the exit code. A tool that ran zero tests or matched zero files did not pass.

- **What you get:** one row per check per root, with a result (`pass`, `n failed` or `not run`) and its **evidence line**: the tool's own summary line, or the first failure with `file:line`. Then what was checked, and what was not verified.
- **It will not** edit code, write tests, stage or commit. It never uses `git stash`. It calls a failure "pre-existing" only when the same failure is shown on the base branch.

**Example**
```
/go:test packages/web --ci
```

### /go:audit

Audits a scope and reports ranked findings. With `--fix`, it fixes them in isolation.
```
/go:audit [scope: paths, module or flow] [--focus quality|security|leaks|performance|architecture|logic | consistency|slop|design] [--depth quick|deep] [--fix]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--focus` | Which kind of issue to look for. `leaks` is data reaching the wrong reader. `consistency`, `slop` and `design` (both) audit UI code and are opt-in | The six code focuses |
| `--depth` | `quick`, or `deep` (splits the scope across read-only agents) | `quick` |
| `--fix` | Fix the findings on a new branch in a separate worktree | Off |

**What it does**
1. Reads the audit coverage map (`docs/audit-coverage.md`, built on first use) — see the `coverage-map` skill. With no scope, it offers the riskiest areas that have never been audited from some angle; with a scope, it says what is already covered and aims at the gaps.
2. Maps the scope to concrete paths and reads the project's conventions. Findings are judged against your project's rules.
3. Checks each focus, then re-reads the code behind every Critical and Major finding.
4. Reports findings ranked Critical, Major, Minor, and updates the coverage map. Then stops, unless `--fix` was given.
5. With `--fix`: creates a worktree, audits at `deep`, and shows you the findings. Your approval turns them into the agreed list.
6. Fixes the list once, runs `/go:test`, then has read-only `reviewer` agents (one per changed root, given only the fix diff and the agreed list) check only those items; a short list of small fixes it re-checks itself. At most three rounds.

- **What you get:** one line per finding (`severity file:line — issue — fix`), the areas that were checked and sound, and what was not covered. A `consistency` audit adds a table of which components do each job, and a list of close splits for you to decide. With `--fix`: a report per round with the `/go:test` evidence line, a list of newly noticed issues left alone, and the worktree path(s) and branch to pass to `/go:ship`.
- **It will not** edit, build or apply anything without `--fix`. It never commits or pushes. It does not report a finding without a concrete failure scenario, and `--fix` leaves your own checkout untouched.

**Examples**
```
/go:audit src/billing --focus security
/go:audit the payroll module --focus leaks
/go:audit the settings screens --focus design
/go:audit the checkout flow --fix
```

### /go:review-pr

Reviews a PR, a branch or a diff file commit by commit, with a security pass over the whole diff.
```
/go:review-pr <PR number or URL | branch | diff file> [--post]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--post` | Post the review as a PR comment, after showing you the exact text | Off |

**What it does**
1. Reads the PR metadata, or uses the base branch from the facts for a branch target. Fetches the head into a temporary reference. It never checks the branch out. A diff file is reviewed as one unit: its header shows only the files and size (no commits, author or CI), and there is no temporary reference.
2. Reviews each commit in order: what changed, one concrete scenario, feedback with `file:line`, and a one-line recommendation.
3. Runs a security pass over the net diff, including secrets and new or bumped dependencies.
4. Reports, then removes the temporary reference, if one was made.

- **What you get:** a chat report with the verdict first (Approve, Approve with nits, Request changes, or Blocked), one block per commit, a security section, and the review as a to-do list.
- **It will not** check out code, change your working tree, build or run anything, approve, request changes or merge on your behalf. A `--post` comment is only ever a comment, and only after your yes.

**Example**
```
/go:review-pr 214
```

### /go:ux-audit

Walks a user journey in the browser as a real user, logs findings, then plans, fixes and replays.
```
/go:ux-audit <journey and persona> [--env <name or url>] [--audit-only]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--env` | Which environment or URL to walk | The URL in the request, else your open tab, else the dev server URL from the facts |
| `--audit-only` | Stop after the findings are compiled | Off |

**What it does**
1. Connects the browser and checks the app is already running. Before a journey that writes, it states which database it will write to and what it may send, and asks for a go-ahead.
2. Walks the journey, stressing each step: empty and invalid input, Back and refresh, a failed request, the phone-width layout, the wording of every message.
3. Verifies each problem in the code, the data or the mailbox before calling it a bug. Groups the findings and appends them to the findings log.
4. For the items you pick, writes a plan and waits for approval, then runs `/go:feature` on it.
5. Replays the affected steps and marks each item fixed, unverifiable or reopened.

- **What you get:** dated findings in `docs/ux/findings.md` (or your project's own log), a plan, and a report: what changed per root, the `/go:test` evidence lines, what the replay showed, and any side effects left behind.
- **It will not** act on production, start or kill a server another session may own, reach a real person or move money without a go-ahead, or commit.

**Example**
```
/go:ux-audit "new customer signs up and sends a first invoice" --audit-only
```

## Debug and understand

### /go:troubleshoot

Finds the root cause of a bug or error, with evidence, and names who owns the fix.
```
/go:troubleshoot <error, stack trace, failing command or symptom> [--fix]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--fix` | Make the fix after you approve it | Off (diagnosis only) |

**What it does**
1. Reproduces the failure on demand, or pins it: the exact error text, where it was raised, the inputs.
2. Rules out the cheap causes and says what each check showed: a stale process or build, an unapplied migration, the wrong environment, configuration, a recent change.
3. If the cause is still unknown, launches one read-only `debugger` agent and re-checks its answer.
4. Reports the cause, the evidence, the fix and its owner, and what was not verified.
5. With `--fix`: states the fix, waits for your go-ahead, makes it, then runs `/go:test`.

- **What you get:** a four-part report: Cause, Evidence, Fix (with the root that owns it) and Not verified. With `--fix`, the original reproduction now passing, shown as a line of output.
- **It will not** edit anything without `--fix`, write to a database or shared environment, or apply a migration unasked. A fix that adds a capability is pointed to `/go:feature` instead.

**Examples**
```
/go:troubleshoot login returns 500 after the session expires
/go:troubleshoot login returns 500 after the session expires --fix
```

### /go:explain

Explains a piece of code or a flow from its entry point to its final effect.
```
/go:explain <file, symbol, route or flow in words> [--depth brief|full]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--depth brief` | Two to four sentences, then the list of hops | Default |
| `--depth full` | Adds branches and conditions, data shapes, side effects and surprises | — |

**What it does**
1. Finds the entry point across your roots. If several candidates match, it names them and takes the most likely.
2. Traces hop by hop, reading each hop to confirm it really calls the next.
3. Notes where the chain branches, and where a hop is missing (a call with no receiver, an event nothing handles).
4. Answers, and marks any hop it inferred rather than read.

- **What you get:** a numbered hop list, each line `what happens — file:line`.
- **It will not** edit, build or make git writes.

**Example**
```
/go:explain what happens when a customer pays an invoice --depth full
```

## Ship

### /go:ship

Selects the work from git status, verifies it, then commits, pushes and opens the PR.
```
/go:ship [short description or slug] [--to <branch>] [--branch <name>]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--to <branch>` | Target another branch, such as the next one in a release chain | The base branch from the facts |
| `--branch <name>` | Create or switch to that feature branch without asking. With nothing to ship, it ends there | — |

**What it does**
1. Checks the branch. With `--branch` it creates or switches to it; on a protected branch without `--branch` it stops and offers a feature branch. When the request names worktree paths (as the `/go:audit --fix` hand-off does), it works in those instead of the roots in the facts. Reports how far behind the target you are, probes for conflicts, and looks for an open PR.
2. Classifies every line of git status as in (this work) or out (unrelated); a line it cannot place stays out and is listed as unsure at the gate. Scans the selection for secrets and machine-specific paths.
3. Runs `/go:test --ci`, plus a security pass when the diff touches sensitive areas.
4. Shows everything in one message and waits: commits, files, evidence, PR title and body.
5. After your approval: stages exactly the selected files, commits, pushes and opens the PR. If a `/go:test --clean` run after the commit is red, it stops before the push and reports it; the commit stays local.

- **What you get:** a table of every PR (root, link, head and target, commits, state), the files left behind, and anything unverified. With several roots, the PRs link to each other and name the merge order.
- **It will not** stage, commit or push before the gate; only read-only checks and creating or switching a local branch happen before it. It never force-pushes, merges the PR, commits to a protected branch, opens a second PR for the same branch, resolves conflicts silently, or skips a step in a release chain.

**Examples**
```
/go:ship invoice pdf download
/go:ship --to release
```

## Maintain

### /go:dead-code

Finds unused files, exports, types, routes and handlers, and removes the safe ones on approval.
```
/go:dead-code [scope: root or path] [--remove]
```
| Option | Meaning | Default |
| --- | --- | --- |
| scope | A root or path to scan | Every root in the project facts |
| `--remove` | Remove the safe set, after you approve the exact list | Off (report only) |

**What it does**
1. Scans with the project's own tooling first, and by search where no tool exists.
2. Verifies every candidate by searching for its name across all roots, tests and configuration.
3. Classifies each as `safe` or `hold`. Hold reasons: dynamic reference, public API, work in progress, open PR, test-only, shared file. Unused routes and handlers are always `hold`.
4. Reports. With `--remove` and your approval, it deletes the safe list, runs `/go:test`, then re-scans.

- **What you get:** counts per root (`safe` files and lines against `hold`), the safe list, the hold list with a reason per item, and risks. After removal: the new counts and what became newly dead.
- **It will not** remove anything without approval of the exact list. It never touches files you already modified, schema, migrations or generated files, and it never commits.

**Example**
```
/go:dead-code packages/web --remove
```

### /go:document

Writes documentation grounded in the code: a user guide, release notes, an API reference or developer docs.
```
/go:document <feature, route, endpoint, path or range> [--type guide|release|api|dev] [--audience <who reads it>]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--type` | `guide`, `release`, `api` or `dev` | Chosen from the target: a feature gives `guide`, a range gives `release`, an endpoint gives `api`, a file or module gives `dev` |
| `--audience` | Who the document is for | — |

**What it does**
1. Traces the target in the code and collects the real labels, access rules, behaviours and limits.
2. Puts any fact it could not confirm on a **Needs confirmation** list.
3. Writes the draft (through a `writer` agent, or directly for a short document).
4. Re-checks every claim, and runs the examples or lists them as untested.

- **What you get:** draft files where your project keeps that kind of document, or in `docs/drafts/`. The report lists the paths, the Needs confirmation items and the placeholders. For `dev`, comments and in-repo docs are edited in place and no behaviour changes.
- **It will not** publish to any CMS, site, wiki or registry, commit, change behaviour, or state a number or capability the code does not hold.

**Example**
```
/go:document sending an invoice --type guide --audience account owners
```

### /go:chrome-agent

Carries out one free-text task in a web app, using the browser connected to your session.
```
/go:chrome-agent <instruction to perform in the browser> [--env <name or url>]
```
| Option | Meaning | Default |
| --- | --- | --- |
| `--env` | The environment or URL to act on | The URL in the task, else your open tab, else the dev server URL from the facts |

**What it does**
1. Loads the `browser` skill, which holds the rules below, and the browser tools. If none are connected, it stops and tells you how to connect one.
2. Restates the task, picks the target, and names up front any step that will need a hand-off or a confirmation.
3. Reads the page before every click or keystroke.
4. Hands over to you at CAPTCHAs, MFA, identity checks, e-signature, payment screens and passwords.
5. Treats an error as a finding: captures the text, console and network output, then stops.

- **What you get:** what was done, with the resulting record or page URL, every value it invented, every side effect triggered, and what you must finish by hand.
- **It will not** edit code, or act on production unless you name it in the request. It stops and confirms before anything irreversible or outward-facing beyond your instruction: sends, deletes, approvals, payments, refunds. It does not retry a failing action more than once.

**Example**
```
/go:chrome-agent create a new customer named "Test Customer" and open their first invoice --env staging
```
