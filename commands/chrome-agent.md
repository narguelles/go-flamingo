---
description: Drive the connected browser to carry out a free-text instruction in a web app (e.g. "create a new customer"), reading before acting and stopping before anything irreversible.
argument-hint: "<instruction to perform in the browser> [--env <name or url>]"
disable-model-invocation: true
---

# /go:chrome-agent — do one task in the browser

**Task:** $ARGUMENTS

Running this is the user's opt-in to browser automation for this one task. It edits no code and
touches no repository. Every rule for connecting, choosing the environment, acting and stopping
is in the `browser` skill — load it first and follow it; this file only sets the task.

1. **Restate the task in one line**, with the target environment (`--env`, else as the `browser`
   skill picks it). If the task writes data and the environment is unclear, ask before acting.
2. **Plan the steps** you expect, in a few words each, and name any that the skill says need a
   hand-off (login, payment, signature) or a confirmation (send, delete, approve, pay). Raise
   those up front so the user is not surprised mid-flow.
3. **Carry it out**, reading the page before every action. Keep the user posted with one short
   line every few steps and at every hand-off.
4. **Stay inside the instruction.** Creating the record the user asked for is in scope; tidying
   other data, changing settings or exploring unrelated pages is not. If the task turns out
   larger or different than described, stop and say so.
5. **On an error**, capture it and stop, as the skill says. Rule out the environment before
   concluding the app is broken; if it looks like a real bug, offer `/go:troubleshoot` with the
   captured text.
6. **Report** in the shape the `browser` skill gives, with a final screenshot when the outcome is
   visual.
