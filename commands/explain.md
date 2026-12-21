---
description: Explain a piece of code or a flow end to end — entry point to final effect, across layers and repos, with file:line at every hop. Read-only.
argument-hint: "<file, symbol, route or flow in words> [--depth brief|full]"
---

# /go:explain — trace and explain, read-only

**Target:** $ARGUMENTS

No edits, no builds, no git writes. `--depth` defaults to `brief`.

## 1. Find the entry point

Work out what the target is — a screen, a function, a route, a job, a data type, or a flow
described in words — and search for it across the Roots in the project facts. If several
candidates match, name them in one line and take the most likely; ask only when they lead to
genuinely different flows.

## 2. Trace hop by hop

Follow the code, not the names: read each hop and confirm it really calls the next. Start
wherever the target sits and walk both ways as far as the question needs — typically:

1. the trigger (user action, request, schedule, event) and any access check on it;
2. the call that crosses a boundary (network, queue, process, package), with its method and address;
3. the receiver, its validation and authorization;
4. the logic that decides, and what it reads and writes;
5. what happens afterwards — events, jobs, notifications, external calls.

At every hop record `file:line`. Note where the chain **branches** (role, status, flag,
configuration) and where a hop is **missing** — a call with no receiver, an event nothing
handles, a handler nothing reaches. A missing hop is a finding; say it plainly.

Trace a single chain yourself. Only when the flow fans out into several independent chains,
launch one read-only agent per chain in a single turn (per the `delegation` skill), each
returning its hop list with `file:line`; re-read any hop your answer leans on.

When library or framework behaviour decides the answer, check its documentation or source in
the project's dependencies rather than answering from memory, and say which you read.

## 3. Answer

**Brief (default):** two to four sentences on what happens, then the hop list:

```
<n>. <what happens> — <file:line>
```

**Full:** add the branches and their conditions, the data shapes that cross each boundary, side
effects, and anything surprising you saw in the code. Still one line per point.

State any hop you inferred rather than read. End with one line offering the next step that
fits: `/go:audit` to look for problems in this flow, `/go:troubleshoot` if it is misbehaving.
