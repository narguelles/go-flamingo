---
name: hunt-checklists
description: Three checklists of non-obvious defects to hunt for — implicit states, logic errors and security holes. Use when auditing or reviewing code, doing a security or logic pass on a diff or PR, looking for edge cases before shipping, briefing a review or security agent, or when the change touches status machines, money, dates, background jobs, webhooks, permissions or multi-tenant data.
---

# Hunt checklists

Apply every item to the scope; for each, grep as described and answer the question with a
`file:line` or "checked, none". When briefing an agent, give it this skill by name — never
retype the lists from memory. A finding needs a concrete path to the failure (the input or
sequence, and what goes wrong) and a rank: Critical / Major / Minor.

## Implicit states — states the code reaches but never names or handles

- **Status filters that skip a status.** A job or query selects one status ("active"), so
  rows that are paused, reinstated, scheduled or ending never expire, bill or close. Grep
  every comparison and filter on the status field in the area; list the enum's values and
  ask which each filter leaves out, and whether that is intended.
- **Restore-to-previous.** Cancel, undo and reinstate paths that restore a stored "status
  before" as-is: a cancelled not-yet-started row comes back as not-yet-started and a
  date-driven job then activates it. Is the restored status still valid today?
- **Null vs default.** A null end date means "no end", so a final-period calculation covers
  a full period. A zero or empty id slips past a null check. A nullable column added later
  is null on every existing row — which code reads that null as "not done" and re-runs
  history?
- **Siblings and cascades.** Terminate, cancel, re-date or extend on the parent record that
  leaves child or sibling records (memberships, schedules, documents, charges) in the old
  state. For each state-changing command, list what else holds a copy of that state.
- **Ordering and replay.** Event and webhook handlers that overwrite state without checking
  the event is newer, or belongs to the current attempt rather than a superseded one.
  Duplicate deliveries. Events marked processed before their work commits, or never marked.
- **Two writes, no sweeper.** A row saved and a job queued, or two systems updated, as
  separate writes. If the second fails, what picks the row up again? If nothing, it is
  stuck silently.
- **UI vs backend state.** Buttons offered for states the backend refuses; backend guards
  weaker than the UI implies; steps reachable by URL or direct call that skip earlier ones.
- **Draft vs released.** Anything sent, signed, published, charged or completed while still
  a draft; automation that advances a draft a person never released.

## Logic errors

- **Currency direction and units.** Which currency is each amount in? Is the rate A-per-B
  or B-per-A, and applied the right way round? Fees applied once, in the right currency,
  before or after conversion? Minor units, and currencies with no minor unit. Work concrete
  numbers for same-currency, converted, and third-currency cases.
- **Periods, dates and time zones.** Off-by-one at boundaries (inclusive vs exclusive end);
  the first and last partial period; the rate "then" vs "now"; proration basis (fixed-length
  month vs actual days); UTC vs local "today" in pickers, validators and scheduled jobs;
  date-only values shifted by a zone conversion.
- **Double or zero processing.** The same item included in two runs, items falling between
  two runs, a rebuild-in-place wiping a previously generated amount, duplicates for one
  period on retry. What makes each operation idempotent?
- **Races and lock order.** Read-then-write on the same row with no lock or version check
  (a manual action vs its automated twin; approve vs reject; reconcile vs submit). Locks
  taken in different orders on two paths. Locks held across external calls or not released
  on exception.
- **Fail-open defaults.** Auth helpers, feature flags or config that allow when the value
  is missing; an empty or null filter that returns everything; a catch block that continues
  as if the check passed.
- **Collections that assume one.** "Single", "first", or keyed-map construction over data
  that can hold two rows — it throws for the whole batch, or silently picks the wrong one.
  What guarantees uniqueness: a constraint, or hope?
- **Silent failures.** Exceptions only logged in after-commit handlers; jobs reporting
  success having done nothing; a balance or precondition check that returns early with a
  success status; success messages shown when the server refused.

## Security holes

- **Tenant isolation / IDOR.** Is every load-by-id also filtered by the caller's tenant or
  owner — on reads, writes, exports and file downloads? Is a tenant id in the route or body
  compared with the caller's, or trusted? Guessable sequential ids? A user or scope id
  accepted from the request body? A nullable comparison that matches every null row?
- **Authorization.** Endpoints with no permission check; row-level checks skipped on some
  commands of a resource; a weaker permission guarding a route that returns the stronger
  permission's data; roles able to grant what their editor lacks; editing your own role;
  one user type reaching another's routes.
- **Anonymous and test surfaces.** Grep for anonymous-access markers, test, debug and seed
  routes reachable outside local, system-wide jobs any signed-in user can trigger, internal
  routes gated by email domain or a client-side flag alone.
- **Webhooks.** Signature verified before any write? Secret in the query string (it gets
  logged)? Timestamp tolerance, dedupe and replay protection? Fail-open when the signing
  key is unset?
- **Stored XSS / HTML.** Raw-HTML rendering of stored or user-supplied content; is it
  sanitised on write, on read, or neither? Rich text, file names, email templates, exported
  spreadsheets (formula injection), SVG uploads.
- **Secrets in logs or responses.** Tokens, keys, full payment or identity details written
  to logs, error bodies, URLs or analytics; over-wide response objects returning fields the
  caller should not see; stack traces returned to clients.
- **Money and quantity manipulation.** Client-supplied prices, totals, rates, quantities or
  currency trusted by the server; negative or zero amounts; rounding that can be farmed;
  limits enforced only in the UI; a request replayed to the payment provider.
