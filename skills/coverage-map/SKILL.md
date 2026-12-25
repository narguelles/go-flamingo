---
name: coverage-map
description: A persistent map of which parts of a codebase have been audited, from which angle, and with what result — used to choose what to audit next, size the work, and stop re-finding known issues. Use when starting an audit with no scope or a vague one ("audit the app", "what should we audit next"), when splitting an audit across agents, after an audit finishes, and when audits keep finding new things round after round.
---

# Coverage map

One audit cannot read a large codebase closely, so audits get repeated — and without a record,
each round re-reads what was already covered, misses what never was, and never converges. The
map is that record: a doc in the repo (default `docs/audit-coverage.md`) that audits read first
and update last.

## Shape

- **Rows** — slices one auditor can read closely: a module, or a sub-folder of a large one
  (aim for about 60–80 request handlers or the frontend equivalent). Add rows for what cuts
  across modules: notification and email senders, scheduled and background jobs, webhook
  handlers, external-provider integrations, public or token-authenticated routes, and the
  frontend grouped by domain. Give each row a short stable ID, its counts, and a **risk
  weight** — H (money, payroll, personal data, auth, tenant isolation), M, L — with the reason.
- **Columns** — the angles: Security, Leaks (rows, fields, recipients), Logic (states, money,
  dates, races), Performance, Client → server requests (names, shapes), Server → client
  responses (names, enums, units), Actions by status (buttons vs what the server accepts).
- **Cells** — pass IDs that genuinely read that row from that angle, with a defect count:
  `A1,A3(4)`. `—` means never read; `n/a` means the angle does not apply. A row only
  mentioned in passing is not read.
- Below the table: the **gap list** (never or barely read, H first), a suggested assignment for
  one wide pass (equal-sized slices per agent), and a `## Log` — one line per pass: date, ID,
  rows, findings by severity.

## Using it

1. **Build it once** before the first audit: count handlers, event handlers, endpoints, jobs,
   integrations and screens per module from the code, never from memory. Carry existing cells
   over when rebuilding; rebuild when a new module appears or a slice outgrows one auditor.
2. **No scope, or a vague one** — offer the next rows in this order: H rows with the most `—`
   cells; H rows changed since their last read; then M rows with `—`. One question, up to
   four options, the first recommended. The chosen rows are the scope.
3. **Scope given** — say which angles of its rows are covered, by which pass, and which are
   `—`. Point agents at the `—` angles first, and give them the earlier reports for those rows
   as a **known — do not report** list.
4. **Plan one wide pass, not many narrow ones.** Every angle a row lacks goes into the same
   pass; one agent per row or group of rows, disjoint, sized from the counts.
5. **After fixing**, re-check only the fix diff (`convergence`) — a fresh full audit to
   "confirm" reads new code, finds new things, and never ends.
6. **After every pass**, update the cells it read, refresh the gap list, and append to the log.
   Keep machine paths and secrets out of the map; it is committed.

## Why audits fail to converge without it

A second round finds more than the first when it reads areas nobody had opened, or looks from
an angle the first lacked; fixes made without running the code introduce defects only a
re-check of the diff catches. The map makes the first two visible up front and keeps the third
narrow.
