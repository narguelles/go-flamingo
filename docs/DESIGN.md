# Design

Go Flamingo (plugin name `go`, so commands are `/go:<name>`) is a Claude Code plugin: a small set of commands, agents and skills for everyday software
work on any stack. It is deliberately small.

## Principles

1. **Compact.** Every line a command, agent or skill carries is paid for in context on each use.
   Budgets: command ≤ 60 lines, agent ≤ 40, skill ≤ 60 (`hunt-checklists` ≤ 95 — the checklists
   are the product). State a rule once; never restate what
   Claude already does well by default.
2. **Evidence over claims.** Nothing is "done", "green" or "fixed" without the line of output that
   proves it. Say what was not verified.
3. **Stack-neutral.** No language, framework, host or tool is assumed. Commands read the project's
   own facts (below) and its own instructions; they never invent a build or test command.
4. **Nothing leaves the machine without approval.** No command commits, pushes, opens a PR,
   publishes or writes to a shared database on its own. `/go:ship` has exactly one approval gate.
5. **Delegate deliberately.** Sub-agents are for isolation, parallel work on disjoint files, and
   fresh-eyes review — not for small jobs. Every brief follows the `delegation` skill.
6. **Converge.** Reviews produce one agreed fix list, fixed once, re-checked against that list. No
   open-ended fix → re-review loops.

## Project facts

Commands need a few facts about the project. They live in a marked block in the project's
`CLAUDE.md`, written by `/go:init` (after showing it to the user) and always in context:

```markdown
<!-- go:facts -->
## Project facts
- Roots: <one line per repo or package: path — what it is — stack>
- Install: <command>
- Build: <command>
- Test: <command>            (unit; note anything that cannot run locally)
- Lint: <command>
- Typecheck: <command>
- CI check: <command that reproduces CI locally, if any>
- Base branch: <branch PRs target> · Protected: <branches never committed to directly>
- PRs: <gh | glab | other> · <org/repo per root>
- Migrations: <how schema changes are created and applied, or "none">
- Dev server: <command> → <url>
- Conventions: <paths to docs/skills an implementer must read first>
<!-- /go:facts -->
```

A command that needs a fact the block lacks detects it (manifest scripts, CI config, task
runner, default branch), states what it assumed in one line, and suggests `/go:init`. It never
guesses silently and never runs a command it had to invent without saying so.

## Response style

The compact response style is opt-in and also lives in `CLAUDE.md`, in a `go:style` block written
by `/go:style`. It must be in context on every turn, which a skill loaded on demand cannot
guarantee. The block's text is defined once, in `commands/style.md`.

## Components

Commands (`commands/<name>.md` → `/go:<name>`):

| Command | Does |
| --- | --- |
| `init` | Detect the project facts and write the `go:facts` block |
| `style` | Write or remove the `go:style` block: compact, answer-first responses with a closing summary |
| `plan` | Questions → design → estimate; saves a plan with numbered acceptance criteria |
| `feature` | Implement from a request or a saved plan; verify; review; never commits |
| `test` | Run the project's real checks for what changed; report evidence |
| `audit` | Read-only ranked findings (quality, security, performance, architecture, logic); `--fix` |
| `troubleshoot` | Reproduce → root cause with evidence → fix owner; `--fix` |
| `explain` | Trace code or a flow end to end with `file:line` |
| `review-pr` | Review a PR or diff commit by commit, plus a security pass |
| `ship` | Select, verify, commit, PR — one approval gate; `--to <branch>` |
| `research` | External research with cited sources, saved as a report |
| `document` | Docs grounded in the code: user guide, release notes, API reference, dev docs |
| `dead-code` | Find unused code, classify safe vs hold, remove on approval |
| `reimagine` | Audit the existing design system, then build UI variants that match it |
| `ux-audit` | Walk a journey in the browser as a user; findings → plan → fix → replay |
| `chrome-agent` | Carry out one free-text task in the connected browser |

Agents (`agents/<name>.md`): `implementer`, `reviewer`, `tester`, `debugger`, `architect`,
`security`, `researcher`, `writer`, `designer`. Read-only unless stated: only `implementer`,
`tester` and `writer` edit files; `researcher` writes its report file and nothing else.

Severity is one scale everywhere: **Critical** (data loss, money, security, or broken for
everyone), **Major** (wrong behaviour a user will hit), **Minor** (everything else worth fixing).

Skills (`skills/<name>/SKILL.md`, loaded on demand by description):

| Skill | Carries |
| --- | --- |
| `evidence` | What counts as proof for build, test, lint, UI and "pre-existing failure" claims |
| `delegation` | How to brief sub-agents: scope, disjoint files, bans, verifying their work on disk |
| `convergence` | The agreed-list review method and its stop conditions |
| `hunt-checklists` | Implicit states, logic errors and security holes to look for |
| `data-leaks` | Data reaching the wrong reader: rows, fields, caches, recipients, links, side channels |
| `safe-git` | Staging from status, protected branches, never force over others' work, one gate |
| `contracts` | Keeping two sides of an API in step: generated spec, envelope, enums, status codes |
| `ui-consistency` | Auditing an existing design system; the census of one job done two ways |
| `ui-slop` | What makes UI and copy generic: four tests, six families of tells |
| `ui-baseline` | Checkable interface rules drawn from Apple's Human Interface Guidelines; project rules win |
| `browser` | Driving a real browser: opt-in, environment, hand-offs, stop conditions, report |
| `coverage-map` | The audit coverage map: rows by risk, columns by angle, gaps first, one wide pass |

## Writing style

Frontmatter: commands have `description` and `argument-hint` (`ship`, `ux-audit` and
`chrome-agent` also set `disable-model-invocation`: they push or drive a browser, so only the
user starts them); agents have `name`, `description`,
`tools` (omit for all tools); skills have `name` and `description`. Bodies are plain imperative
prose with numbered steps: what to do, the non-obvious reason, what done looks like. Refer to
agents and skills by name rather than repeating them. Long reports end with:

```
### Summary
### You need to decide / do
```

No project names, people, URLs, credentials or machine paths anywhere in this repository.
