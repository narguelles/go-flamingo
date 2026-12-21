---
name: browser
description: Rules for driving a real browser safely. Use whenever browser automation tools are about to click, type or submit in a web app — testing a flow, walking a user journey, reproducing a UI bug, filling a form, taking screenshots of a running app — and when deciding which environment to act on.
---

# Browser

A browser session acts as a real user. Clicks send email, charge cards and delete records.

## Before the first action

1. **Opt-in.** Drive a browser only when the user asked for it in this request or ran a command
   that says so. Otherwise verify through code and tests.
2. **Main session only.** Browser tools are unreliable in sub-agents; do not delegate them.
3. **Connect.** Load the session's browser tools in one call. None available → stop and say how
   to connect one. Do not substitute HTTP requests: a `200` page can still have every script,
   style and image failing.
4. **Pick the target.** The URL the request names, else the tab the user has open, else the
   `Dev server` URL in the `go:facts` block. Ask only when the task writes data and nothing
   settles which environment is meant.
5. **Production: never**, unless the user names it in this request — and then only the steps they
   spelled out.
6. **A local app is not automatically safe.** Dev databases are often shared, and local
   environments often send real email, messages and webhooks. Assume a write has side effects
   until the project's instructions say otherwise. Never start or kill a server another session
   may own; ask.

## While acting

- **Read before every click or keystroke** — page structure or text, a screenshot when layout
  matters. Act on what is there, not on what the task implies should be there.
- **Values.** Use what the task gives. For a required field it omits, invent an obviously-test
  value and report it. An invented email must be an address the user controls (a plus-address on
  their own mailbox), never one that could be a stranger's inbox.
- **Hand to the user** at CAPTCHAs, MFA, identity checks, e-signature, real payment screens and
  every password. A test password the user typed in chat may be entered on a local app only.
- **Stop and confirm before** anything irreversible or outward-facing beyond the request: sending
  messages or documents, deletes, approvals, payments, refunds, retries, anything that enqueues a
  job. Say what it will send and to whom. Creating the record the user asked for is in scope.
- **An error is a finding, not an obstacle.** Capture the exact text plus console and network
  output, then stop. Retry a failing action once at most; never brute-force past it.

## Before calling it a bug

Rule out the environment, and say which it was:

- a stale server that predates the code under test;
- a scheduled or background job that does not run locally;
- an account without the data or the role the step needs;
- dev-mode slowness, overlays and first-compile delays.

Then verify in the code, the data or the mailbox. Retract an earlier claim that turns out wrong.

## Report

What was done and the resulting URL or record · every value invented · every email, message or
other side effect triggered · exact text and location of any error · what the user must finish by
hand · anything left behind in the environment to clean up.
