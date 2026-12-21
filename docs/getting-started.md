# Getting started

This guide takes you from install to a first shipped change. It assumes you already use
[Claude Code](https://claude.com/claude-code) in a project with git.

## 1. Install

```
/plugin marketplace add narguelles/go-flamingo
/plugin install go@go-flamingo
```

Or load it from a local clone for one session, without installing:

```
claude --plugin-dir /path/to/go-flamingo
```

Type `/go:` in Claude Code. If the sixteen commands appear, it is installed.

## 2. Record your project facts

```
/go:init
```

Go Flamingo never assumes how your project builds or tests. `/go:init` finds out, in this order:
your own instruction files, your CI configuration, your task runner and manifest scripts, then
git. It runs nothing that installs, builds or changes state.

It then shows you the block it wants to save, and where each fact came from. Nothing is written
until you confirm. The result is a marked block in your project's `CLAUDE.md`:

```markdown
<!-- go:facts -->
## Project facts
- Roots: . — web app — TypeScript, React
- Install: npm ci
- Build: npm run build
- Test: npm test                      (integration tests need the local database)
- Lint: npm run lint
- Typecheck: npm run typecheck
- CI check: npm run ci
- Base branch: main · Protected: main, release
- PRs: gh · example-org/example-app
- Migrations: none
- Dev server: npm run dev → http://localhost:3000
- Conventions: CONTRIBUTING.md, docs/architecture.md
<!-- /go:facts -->
```

Things to know:

- **`unknown` means it could not tell.** It never fills in a plausible guess. Answer the unknowns
  in your reply, or edit the block by hand later — it is ordinary text.
- **`none` means the fact does not apply** to this project.
- **Only the block is touched.** Everything else in your `CLAUDE.md` is left exactly as it is.
- **Projects with several repos or packages** get one block, in the top-level `CLAUDE.md`, with
  per-root differences on each line.
- **Commit it.** The block holds no secrets and no machine-specific paths, so your team shares it.
- **When your scripts change**, run `/go:init --refresh`. It shows only the lines that changed.

If you skip this step the other commands still work: they detect what they need, tell you in one
line what they assumed, and suggest `/go:init`.

## 3. Optional: compact responses

```
/go:style
```

This adds a second marked block to `CLAUDE.md`. From then on, responses lead with the answer, cut
background and repeated context, state findings one line each, and end any longer reply with:

```
### Summary
<what happened — 1–3 lines>

### You need to decide / do
<numbered list of what is yours to decide or act on>
```

Use `/go:style --global` to apply it to every project, and `/go:style off` to remove it.

## 4. A first feature, end to end

**Plan it.**

```
/go:plan let customers download their invoices as CSV
```

It reads the existing code first, asks at most five questions in one message (each with a
recommended default), then proposes a design with numbered acceptance criteria and an estimate.
On your approval it saves the plan under `docs/plans/`.

**Build it.**

```
/go:feature plan: docs/plans/invoice-csv-export.md
```

It creates a branch from your base branch, implements the plan, runs your real checks, has the
change reviewed once, fixes what the review found, and checks every acceptance criterion with
evidence. It does **not** commit.

For a small change you can skip the plan: `/go:feature add a "copy link" button to the share
dialog`. It writes a short plan inline and asks before building.

**Check it yourself, any time.**

```
/go:test
```

It runs your test, lint and typecheck commands for what changed and reports each with the line of
output that proves the result. `--ci` runs your CI-equivalent check. `--clean` checks the
committed code in a separate copy, which catches "works on my machine" gaps from untracked files.

**Ship it.**

```
/go:ship
```

It selects the files that belong to the change, verifies them, and then stops at **one approval
gate** showing the commits, files, target branch and PR text. After you approve, it commits,
pushes and opens the PR without asking again. It never force-pushes and never merges the PR.

## 5. Other things to try

| You want to… | Run |
| --- | --- |
| Understand how something works | `/go:explain how a password reset email gets sent` |
| Find the cause of a bug | `/go:troubleshoot <paste the error>` |
| Look for problems in a module | `/go:audit src/billing --focus security` |
| Review a teammate's PR | `/go:review-pr 128` |
| Redesign a screen without breaking it | `/go:reimagine src/pages/Settings.tsx` |
| Compare vendors or approaches | `/go:research which queue fits a 10k jobs/day workload` |
| Write the release notes | `/go:document last two weeks --type release` |
| Remove unused code | `/go:dead-code` |

The full reference is in [commands.md](commands.md).

## How it behaves

- **It reads before it writes.** Commands ground themselves in your code and your instructions.
- **It shows proof.** "Passing" comes with the counts line. What could not be verified is listed.
- **It stops for you once.** Nothing is committed, pushed, posted or published without a go-ahead,
  and you are not re-asked after giving it.
- **It stays in scope.** A request is not widened into a bigger one.
- **Your rules win.** Where your `CLAUDE.md` and a command disagree, your `CLAUDE.md` is followed.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `/go:` shows no commands | The plugin is not installed or not enabled — check `/plugin` |
| A command says it "assumed" a build or test command | No project facts block yet — run `/go:init` |
| `/go:test` reports a check as `not run` | That fact is `unknown` in the block — fill it in |
| Responses are still long after `/go:style` | The block applies from the next session; or another style rule in your `CLAUDE.md` conflicts |
| `/go:ship` stops immediately | You are on a protected branch — let it create a branch, or pass `--branch <name>` |
| `/go:ux-audit` or `/go:chrome-agent` cannot start | No browser tool is connected to the session |

## Uninstall

```
/plugin uninstall go@go-flamingo
```

Then delete the `go:facts` and `go:style` blocks from your `CLAUDE.md` if you no longer want them
(`/go:style off` removes the second one for you).
