# 🦩 Go Flamingo

**Stand steady. Ship clean.**

Go Flamingo is a compact plugin for [Claude Code](https://claude.com/claude-code): sixteen
commands, nine agents and twelve skills for everyday software work on any stack. Plan, build, test,
audit, debug, review and ship — with evidence, not claims.

Like its namesake, it balances on very little. Every command fits on one screen, nothing restates
what Claude already does by default, and no command assumes a language, framework or host.

`v0.1.0` · MIT · [Getting started](docs/getting-started.md) · [Commands](docs/commands.md) ·
[Agents](docs/agents.md) · [Skills](docs/skills.md) · [Design](docs/DESIGN.md)

---

## Why

Working with a coding agent goes wrong in a few predictable ways. Go Flamingo is built around
them:

| What goes wrong | What Go Flamingo does |
| --- | --- |
| "All tests pass" — but nothing ran, or the wrong thing ran | Every claim needs its **evidence line**: the real output that proves it, plus what was not verified |
| The agent guesses your build or test command | `/go:init` records your project's real commands once; every other command reads them |
| Review → fix → review → fix, forever | One agreed fix list, fixed once, re-checked against that list, capped at three rounds |
| A commit or push you did not ask for | Nothing leaves your machine without approval — one gate, in `/go:ship` |
| Sub-agents overwrite each other, or report work they did not do | Briefs name the files each agent owns, ban git writes, and results are verified on disk |
| A restyle that drops a button, or a UI that looks machine-made | The existing design system and every action on the screen are audited before any variant |
| Long answers you have to dig through | `/go:style` makes every reply lead with the answer and end with a summary and a to-do list |

## Install

```
/plugin marketplace add narguelles/go-flamingo
/plugin install go@go-flamingo
```

To try it from a local clone without installing:

```
claude --plugin-dir /path/to/go-flamingo
```

## Quick start

```
/go:init          # detect how this project builds, tests and ships; confirm; save to CLAUDE.md
/go:style         # optional: compact, answer-first responses

/go:plan add CSV export to the invoices list
/go:feature plan: docs/plans/invoice-csv-export.md
/go:test
/go:ship
```

`/go:init` is the only setup. It reads your manifests, task runner and CI configuration, shows you
what it found, and writes a short **project facts** block into your `CLAUDE.md`. Anything it
cannot determine is marked `unknown` rather than guessed. See
[Getting started](docs/getting-started.md).

## Commands

| Stage | Command | Does |
| --- | --- | --- |
| Setup | `/go:init` | Detect the project facts and save them to `CLAUDE.md` |
| | `/go:style` | Turn compact, answer-first responses on or off |
| Plan | `/go:plan` | Questions → design → acceptance criteria → estimate |
| | `/go:research` | External research with cited, dated sources, saved as a report |
| Build | `/go:feature` | Implement from a request or a saved plan; test; review; never commits |
| | `/go:reimagine` | Audit the design system, then build demo UI variants that match it |
| Verify | `/go:test` | Run the project's real checks for what changed and show the proof |
| | `/go:audit` | Read-only ranked findings, incl. data leaks and (opt-in) UI consistency and slop; `--fix` to fix them against an agreed list |
| | `/go:review-pr` | Review a PR commit by commit, plus a security pass |
| | `/go:ux-audit` | Walk a user journey in the browser; findings → plan → fix → replay |
| Debug | `/go:troubleshoot` | Reproduce a bug and find the root cause; `--fix` to fix it |
| | `/go:explain` | Trace code or a flow end to end with `file:line` |
| Ship | `/go:ship` | Select, verify, commit and open the PR behind one approval gate |
| Maintain | `/go:dead-code` | Find unused code; remove the safe set on approval |
| | `/go:document` | Guides, release notes, API and developer docs grounded in the code |
| | `/go:chrome-agent` | Carry out one free-text task in the connected browser |

`/go:ship`, `/go:ux-audit` and `/go:chrome-agent` push or drive a browser, so only you can start
them — Claude never runs them on its own. Full reference: [docs/commands.md](docs/commands.md).

## Agents

| Agent | Role | Edits files |
| --- | --- | --- |
| `implementer` | Writes or changes product code from a brief or plan | Yes |
| `tester` | Writes tests, before or after the implementation | Tests only |
| `writer` | Writes documentation grounded in the code | Docs only |
| `reviewer` | Correctness review of a diff | No |
| `security` | Security review of a diff or scope | No |
| `debugger` | Root-cause analysis when the cause is unknown | No |
| `architect` | Design advice for decisions that cut across modules | No |
| `designer` | UI review against the project's own design system | No |
| `researcher` | External web research | Its report only |

The read-only agents are read-only by instruction, not by sandbox: they can still run shell
commands. Details: [docs/agents.md](docs/agents.md).

## Skills

Skills load on their own when the situation matches — there is nothing to invoke.

| Skill | Carries |
| --- | --- |
| `evidence` | What counts as proof before saying something works |
| `delegation` | How to brief and supervise sub-agents |
| `convergence` | Turning review findings into fixes without looping |
| `hunt-checklists` | Implicit states, logic errors and security holes to look for |
| `data-leaks` | Data reaching the wrong reader: rows, fields, caches, recipients, links |
| `safe-git` | Staging, committing and pushing without losing or leaking work |
| `contracts` | Keeping an API and its client in step |
| `ui-consistency` | Auditing a design system and finding the same job done two ways |
| `ui-slop` | Spotting generic AI-looking UI and copy |
| `ui-baseline` | Checkable interface rules drawn from Apple's Human Interface Guidelines |
| `browser` | Driving a real browser safely: environments, hand-offs, when to stop |
| `coverage-map` | A record of what has been audited, so the next audit starts where the last stopped |

Details: [docs/skills.md](docs/skills.md).

## Response style

`/go:style` adds a short block to your `CLAUDE.md` that makes every response lead with the answer,
cut the padding, and end the same way:

```
### Summary
<what happened — 1–3 lines>

### You need to decide / do
<numbered list of what is yours to decide or act on>
```

`/go:style off` removes it; `--global` applies it to all your projects.

## Principles

How the flock flies:

- **Compact.** Context is paid for on every use. Commands are capped at 60 lines, agents at 40,
  skills at 60.
- **Evidence over claims.** Nothing is "green" without the line that proves it.
- **Stack-neutral.** Your project's own commands and conventions, never invented ones.
- **Nothing leaves your machine without approval.** One gate, in `/go:ship`.
- **Delegate deliberately.** Sub-agents for isolation, parallel work and fresh eyes — not for
  small jobs.
- **Converge.** One agreed fix list, fixed once — no endless review loops.

The full design is in [docs/DESIGN.md](docs/DESIGN.md).

## What it does not do

- It does not replace your project's own instructions; it reads them. Where your `CLAUDE.md`
  and a command disagree, your `CLAUDE.md` wins.
- It ships no hooks and changes no settings. The only files it writes outside your code are the
  two marked blocks in `CLAUDE.md`, the audit coverage map `/go:audit` keeps, and the plans,
  reports and drafts you ask for.
- It is not tied to a language, test runner, git host or browser tool.

## Documentation

| Doc | For |
| --- | --- |
| [Getting started](docs/getting-started.md) | Install, first run, the project facts block, a first feature end to end |
| [Commands](docs/commands.md) | Every command: usage, options, what it does, what it will not do |
| [Agents](docs/agents.md) | The nine agents and when each is used |
| [Skills](docs/skills.md) | The twelve skills and the mistakes they prevent |
| [Design](docs/DESIGN.md) | Principles, size budgets and the rules for contributing a component |
| [Contributing](CONTRIBUTING.md) | How to propose or change a command, agent or skill |
| [Changelog](CHANGELOG.md) | What changed in each version |

## Status

`v0.1.0` is the first release. The command, agent and skill definitions pass
`claude plugin validate`; real-project use is early, so expect rough edges and please report them.

## License

[MIT](LICENSE)
