---
description: Diagnose a bug or error — reproduce it, find the root cause with evidence, name who owns the fix. Diagnosis only unless --fix.
argument-hint: "<error, stack trace, failing command or symptom> [--fix]"
---

# /go:troubleshoot — diagnose first, fix only with `--fix`

**Issue:** $ARGUMENTS (or the error in the preceding message)

Without `--fix` nothing is edited. Reads only: no writes to any database or shared environment.

## 1. Reproduce or pin it

Get the failure to happen on demand — the failing command, request or test — and keep its exact
output. If it cannot be reproduced here, pin it instead: the exact error text, where it was
raised (`file:line`), the inputs and the environment it occurred in. A diagnosis of a failure
you have neither reproduced nor pinned is a guess; say so if that is all you have.

## 2. Rule out the cheap causes

Check these before reading deeply, and say what each check showed:

- **Stale process or build** — a running server or build output older than the source; a cached
  or incremental artefact. A route or symbol that exists in source but not at runtime is this.
- **Unapplied migration** — the schema the code expects versus the one the database has (see
  Migrations in the project facts). Offer to apply; do not apply unasked.
- **Wrong environment** — the branch, working directory, target host or database is not the one
  assumed; a dependency install that does not match the lockfile.
- **Config** — a missing or changed variable, flag, secret or permission entry.
- **Recent change** — the log and uncommitted changes for the failing paths.

For a build or type error, read the first real error, not the cascade after it. Otherwise trace
the failing path hop by hop, as `/go:explain` does, comparing each hop with the symptom.

## 3. If the cause is still unknown

Launch **one** read-only `debugger`, briefed per the `delegation` skill with: the reproduction or
pinned failure, the roots, what you have ruled out and why. Ask for the cause with `file:line`
evidence and one falsifiable check. Run that check and re-read the cited code yourself before
reporting it — an agent handed a hypothesis tends to confirm it.

## 4. Report

- **Cause** — one or two lines with `file:line`.
- **Evidence** — what proves it: the code path, the log line, the stored row, the failing output.
- **Fix** — the change in one or two lines, and its **owner**: which root, and whether it
  crosses a boundary (then both sides, per the `contracts` skill). A fix that adds a capability
  is a feature — point to `/go:feature`.
- **Not verified** — everything you could not check here, and why.

Then stop, unless `--fix` was passed.

## With `--fix`

1. State the fix and wait for the user's go-ahead.
2. A small single-file fix you may make yourself; anything larger goes to `implementer`, briefed
   with the diagnosis and its evidence and a write boundary of the owning root. Two roots with
   disjoint files launch in one turn — unless one depends on the other's new shape; then in order.
3. Confirm the change on disk, then run `/go:test`. Done when the reproduction from step 1 now
   passes — show that line — and the checks are green. Shipping is `/go:ship`.
