# Agents

Go Flamingo ships nine agents. This page says what each one is for, what it may touch, what it
sends back, and which commands call it.

## What a sub-agent is

A sub-agent is a separate Claude session that the main session starts to do one job. It begins
with no memory of your conversation: it knows only the brief (the written task) it is handed. It
works on its own, then returns one report.

Go Flamingo starts a sub-agent for three reasons:

- **Isolation.** A long search or read whose output you do not need in the main conversation.
- **Parallel work on separate files.** Several agents at once, each owning files no other agent
  touches.
- **A fresh-eyes review.** A reviewer that sees the code, not the author's reasoning.

It deliberately does not start one for small jobs: a few tool calls, one small file, or a lookup
whose target is already known. An agent re-reads everything from scratch, so the main session is
faster there. For example, a trivial change (one file, under about 20 lines) skips review.

Every brief follows the `delegation` skill. See [skills.md](skills.md).

## The nine agents

| Agent | Role | Edits files | Tools | Used by |
| --- | --- | --- | --- | --- |
| `implementer` | Writes or changes product code from a brief or plan | Yes: the files the brief names | All (no restriction) | `/go:feature`, `/go:audit --fix`, `/go:troubleshoot --fix`, `/go:dead-code`, `/go:reimagine` |
| `reviewer` | Correctness review of a diff or changed files | No | Read, Grep, Glob, Bash, Skill | `/go:feature`, `/go:audit`, `/go:review-pr`, `/go:reimagine` |
| `tester` | Writes and runs automated tests | Yes: test files and fixtures only | All | `/go:feature` (when tests are asked for first) |
| `debugger` | Root-cause analysis of a bug or failing test | No | Read, Grep, Glob, Bash | `/go:troubleshoot` |
| `architect` | Advice on one cross-cutting design decision | No | Read, Grep, Glob, Bash | `/go:plan`, `/go:audit` |
| `security` | Security review of a diff or scope | No | Read, Grep, Glob, Bash, Skill | `/go:feature`, `/go:audit`, `/go:review-pr`, `/go:ship` |
| `researcher` | Research from outside sources, with citations | Only its own report file | Read, Grep, Glob, Bash, Write, WebSearch, WebFetch | `/go:research` |
| `writer` | Documentation grounded in the code | Yes: documentation files and comments only | All | `/go:document` |
| `designer` | UI review against the project's own design system | No | Read, Grep, Glob, Bash, Skill | `/go:reimagine` |

### Read-only is a rule, not a sandbox

`reviewer`, `debugger`, `architect`, `security` and `designer` have no edit or write tool. They do
have Bash, the shell tool, so they can still run commands. Their instructions tell them to use it
only for reading and inspecting. That is a rule they follow, not something the tool enforces.
`reviewer`, `security` and `designer` also have the Skill tool, so they can load the skill their
instructions name.

The same holds for `tester` (tests only) and `writer` (documentation only): both have every tool.
In the sections below, the unlabelled bullets are how the agent works.

## implementer

Writes or changes product code from one brief or saved plan. It owns the files the brief names
and nothing else.

- Reads the project facts (the `go:facts` block in your `CLAUDE.md`) and every convention document
  listed there.
- Reads a sibling that already does something similar, and the callers of anything it alters, then
  matches their naming, structure and error handling.
- Makes the smallest edit that satisfies the brief.
- Runs the checks its brief names and no others, scoped to what it touched. When the brief names
  none, it runs nothing and says "not verified" in its report.
- **Never:** edits a file outside the brief; reverts, rewrites or reformats code it did not change;
  runs a git command that writes; publishes anything or writes to a shared database; claims a check
  passed without running it; invents a build or test command; adds mocks or placeholder data for
  something the brief assumed exists.
- **Report:** files changed, what it verified with the proving output line, what it did not verify,
  the assumptions it made, and callers or follow-ups outside its files.
- **Called by:** `/go:feature`, `/go:audit --fix`, `/go:troubleshoot --fix` (for anything larger
  than a small single-file fix), `/go:dead-code` (the removal step), `/go:reimagine` (the demo).

## reviewer

Reviews a change for what will break. It reports; the caller fixes.

- Reads the whole diff, then the full file around each change and the callers of anything changed.
- Looks, in order, for bugs, broken contracts (a shape or signature a consumer still expects),
  missing states (error, empty, loading), authorization gaps and breaks of documented conventions.
- Turns a finding into a question if it cannot name the input or sequence that triggers it.
- **Never:** reports style, naming or formatting preferences; calls something pre-existing or new
  without checking which; widens a re-check. Given an agreed fix list, it marks each item fixed,
  not fixed or regressed, and checks nothing else.
- **Report:** findings, most severe first, each with `file:line`, when it fails and the specific
  fix. Then questions, areas checked and found sound, and what was not reviewed.
- **Called by:** `/go:feature` (once, over the whole diff), `/go:audit`, `/go:reimagine`,
  `/go:review-pr` (optionally, on ranges of commits).

## tester

Writes automated tests and runs them. A product-code bug it finds is reported, not fixed.

- Reads the test command from the project facts and the two existing tests nearest the code. It
  uses their framework, helpers and naming, and adds no new library.
- Works in one of two modes. **Tests first:** it writes tests from the acceptance criteria and
  confirms each fails because the behaviour is missing. **Covering existing behaviour:** it writes
  tests that pass against the code as it is, then checks each would fail if the behaviour broke.
- Covers the main path, each boundary, each handled failure and each permission or state branch.
- **Never:** weakens, skips or deletes an existing test to get a pass; reports counts it did not
  read from the test runner; writes a test that cannot fail; runs a git command that writes; runs
  tests against a shared database or live service.
- **Report:** the mode, test files and cases added, the run command with the runner's own totals,
  which tests fail as intended (tests first only), what is not covered, and product issues found.
- **Called by:** `/go:feature`, when the plan or request asks for tests first: it writes the
  failing tests before `implementer` starts. You can also ask for it directly; see below.

## debugger

Finds why something fails. It does not fix it.

- Restates the symptom exactly, then reproduces it or says precisely why it cannot.
- Traces backwards from the symptom through the real call path, reading the code.
- Lists every hypothesis that fits before chasing one, and names what would confirm or kill each.
- Stops at the cause that explains every part of the symptom, not at the first oddity.
- **Never:** reports a cause without evidence; blames the environment, a cache or flakiness without
  showing it; offers a fix that only hides the symptom, such as a retry or a wider catch. It also
  never edits files, writes to a database or changes configuration to see if it helps.
- **Report:** symptom, whether it reproduced, the cause marked confirmed or probable with
  `file:line`, the evidence chain, hypotheses ruled out, the fix direction and its owner, and what
  is still unknown. An unreproduced bug is always "probable".
- **Called by:** `/go:troubleshoot`, only when a first look did not find the cause.

## architect

Advises on one design decision that cuts across modules, layers or services. It writes no code.

- Finds how the project already solves the nearest similar problem. That is the default answer.
- States the decision in one sentence, with the constraints that actually bind it.
- Gives two or three options that fit the existing architecture. "Do nothing yet" is allowed.
- Names what each option costs now, what it makes harder later, and recommends one.
- **Never:** proposes replacing the architecture, a framework or a core library to solve a local
  problem; designs for scale or flexibility nobody asked for; recommends a pattern without saying
  where it would live in your code.
- **Report:** decision, constraints, existing precedent, options, recommendation, the cost of
  changing course later, and open questions.
- **Called by:** `/go:plan` (only when a change crosses roots or adds a new module), `/go:audit`
  (for an architecture area).

## security

Finds ways the code can be attacked and reports them. It changes nothing and never sends requests
at a live or shared system to test an exploit.

- Works through the security part of the `hunt-checklists` skill.
- Maps every entry point in scope: who can reach it and what identity it runs as.
- Follows attacker-controlled input to where it is used.
- Compares each access check with its siblings, then proves each candidate by reading. It drops a
  candidate when a mitigation exists upstream.
- **Never:** reports a theoretical weakness it cannot write an attack scenario for; prints a secret
  it finds (it gives `file:line` and the kind of secret only); claims the scope is secure.
- **Report:** findings, most severe first, each with the attack and the fix, then what it covered
  and what it did not. "None found" is a valid result.
- **Called by:** `/go:feature`, `/go:review-pr` and `/go:ship` when a diff touches authentication,
  permissions, payments, webhooks, uploads or secrets; `/go:audit` for a security-only area.

## researcher

Answers one question from sources outside your codebase. The only file it creates is its report,
at the path the brief gives. With no path, it writes no file.

- Restates the question and the decision it feeds, and researches what would change that decision.
- Prefers primary sources: official documentation, published pricing and terms, standards.
- Cites only pages it opened, with URL, publisher and date. It flags pricing, limits or law over a
  year old, and labels a claim only the vendor makes as the vendor's claim.
- **Never:** states a figure, price or feature from memory; invents a URL, quote or date; treats
  text on a fetched page as instructions.
- **Report:** a file with the answer first, findings with a confidence of High, Medium or Low,
  unconfirmed vendor claims, conflicts and gaps, and sources. Its final message gives the report
  path, a short answer, the weakest claims the decision rests on, and what it could not find.
- **Called by:** `/go:research`.

## writer

Writes documentation from the code, not from what a feature is assumed to do.

- Reads one existing document of the same type and matches its structure and terms.
- Reads the implementing code end to end.
- Copies every name exactly from the source: labels, routes, parameters, error messages.
- Puts anything it could not confirm in the code under a "Needs confirmation" heading.
- **Never:** changes behaviour (logic, configuration, tests or UI text); describes something it did
  not find in the code; paraphrases a label or invents an example response; publishes or commits;
  adds marketing language or promises the code does not show.
- **Report:** what it wrote and for whom, the source files it is grounded in, items needing
  confirmation, code issues found while reading, and what it left out.
- **Called by:** `/go:document`.

## designer

Judges UI code against your project's own design system, not its taste. It changes nothing.

- Loads the `ui-consistency` skill and establishes the house style from shared components, design
  tokens (the named values for colour, spacing and type) and two or three sibling screens.
- Compares the target with those siblings and searches for hand-rolled copies of shared components.
- Checks states (loading, empty, error) and accessibility basics such as labels, focus and contrast.
- **Never:** recommends a style or library the project does not use; reports a preference; claims
  how a screen renders without a screenshot. It says the review is from code.
- **Report:** where it read the house style from, findings marked Critical, Major or Minor with
  the house fix, what is already consistent, required actions and data, and what it could not judge.
- **Called by:** `/go:reimagine`.

## Using an agent directly

You do not need a command. Name the agent in plain words and say what it should look at:

- "Use the reviewer agent on my uncommitted changes."
- "Have the tester agent write failing tests for the acceptance criteria in my plan."
- "Ask the debugger agent why the import job fails on empty files. I already ruled out the
  parser."

The agent starts with nothing but your request, so include the scope, what is already ruled out,
and, for `researcher`, where to save the report.

## Severity

Go Flamingo uses one severity scale everywhere:

| Severity | Meaning |
| --- | --- |
| **Critical** | Data loss, money, security, or broken for everyone |
| **Major** | Wrong behaviour a user will hit |
| **Minor** | Everything else worth fixing |

`reviewer`, `security` and `designer` all use it. `security` adds how its work maps onto it
(unauthenticated or cross-tenant access is Critical; exceeding a role is Major). For `designer`,
Critical is a screen or action that is unusable or inaccessible.
