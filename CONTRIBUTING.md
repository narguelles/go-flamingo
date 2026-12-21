# Contributing

Thanks for helping. Go Flamingo stays useful by staying small, so most of this page is about what
not to add.

## Before you open a PR

1. Read [docs/DESIGN.md](docs/DESIGN.md). It holds the principles, the size budgets and the
   writing style every component follows.
2. Open an issue first for a new command, agent or skill. A new component has to earn its place:
   say what goes wrong without it and why an existing one cannot cover it.
3. Bug reports are the most valuable contribution. Include the command, what you expected, what
   happened, and the project's stack.

## Rules for components

| Rule | Why |
| --- | --- |
| Command ≤ 60 lines, agent ≤ 40, skill ≤ 60 (frontmatter included) | Every line is paid for in context on each use |
| Stack-neutral | No language, framework, host or tool is assumed; read the project facts instead |
| State a rule once | Refer to an agent or skill by name rather than repeating it |
| No rule Claude follows by default | Only carry what a capable model would otherwise get wrong |
| Nothing leaves the machine without approval | No new command may commit, push, post or publish on its own |
| One severity scale | Critical, Major, Minor — as defined in the design doc |
| No names, URLs, credentials or machine paths | The repository is public |

## Checking your change

```
claude plugin validate .
wc -l commands/*.md agents/*.md skills/*/SKILL.md
```

Then load your clone and run the command you changed in a real project:

```
claude --plugin-dir /path/to/go-flamingo
```

Say in the PR what you ran and what happened. "Validated, not run" is a fine thing to write — it
is the truth, and a reviewer needs to know it.

## Changing behaviour

If a change alters what a command does, update its section in [docs/commands.md](docs/commands.md)
(or [agents.md](docs/agents.md) / [skills.md](docs/skills.md)) in the same PR, and add a line to
[CHANGELOG.md](CHANGELOG.md).
