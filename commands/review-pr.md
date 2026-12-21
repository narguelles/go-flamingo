---
description: Review a PR, branch or diff commit by commit — what each commit changes, a concrete scenario, feedback and a recommendation — plus a security pass over the whole diff.
argument-hint: "<PR number or URL | branch | diff file> [--post]"
---

# /go:review-pr — commit-by-commit review with a security pass

**Target:** $ARGUMENTS

Reads only: no checkout, no working-tree change, no approve or merge. Nothing is built or run
locally — the review reads code, and the report says so.

1. **Resolve.** PR number or URL → read its metadata with the PRs tool from the project facts
   (title, author, base, head, commits, files, check status); with several roots, match the URL
   or try each. Branch → base is the facts' base branch. Diff file → review it as one unit: skip
   step 2; the header shows only the files and size (no commits, author or CI); there is no
   temporary ref to clean up. Flag a base that is a protected branch a feature should not target.
2. **Fetch without checking out.** Fetch the head into a temporary ref (`refs/go-review/<id>`,
   force-updated so a re-run after a force-push works) and fetch the base. List the commits
   base..head, oldest first. If the count differs from the PR's, say so and use the fetched list.
3. **Review each commit in order**, reading its full diff (and the file at that commit for context):
   - **Changes** — 1–3 lines of behaviour change in plain language, not a file list.
   - **Scenario** — one named actor doing one specific thing, and what now happens that did not
     before, with real values from the diff. For a refactor: what a reader would fear broke, and
     that it did not. Never skipped — it is what makes the review readable to a non-author.
   - **Feedback** — correctness (bugs, edge cases, broken call sites), atomicity (mixed
     concerns, leftovers, broken until a later commit), message fit, and the project's own
     conventions — not style it does not enforce. Each point with `file:line`; at most the three
     that matter, the rest counted. A problem fixed by a later commit is noted as such, not reported.
   - **Recommendation** — one imperative line: ship as-is · fix before merge: … · squash into
     `<sha>` · split: … · reword: ….
4. **Security pass over the net diff** (base...head), not only per commit — apply the security
   part of the `hunt-checklists` skill. Also check every commit for secrets (added then removed
   is still leaked) and name new or bumped dependencies. For a large diff, or one touching auth,
   permissions, payments, uploads, webhooks or secrets, launch one `security` agent, and
   optionally `reviewer` agents on contiguous commit ranges, in one turn per the `delegation`
   skill; check each returned finding against the diff. Every finding needs `file:line`, the
   introducing commit, a concrete exploit or failure scenario and a fix — no scenario, no finding.
5. **Report** in chat, verdict first, commits in history order:

   ```
   ## <PR or branch> — <title>
   <head> → <base> · <author> · <N> commits · +<a>/−<d> in <f> files · CI: <passing|failing: job|pending|not available>
   **Verdict:** Approve | Approve with nits | Request changes | Blocked — <one-line reason>

   #### <n> · `<sha>` <subject> — <good | needs changes | blocker>
   - **Changes:** … · **Scenario:** … · **Feedback:** … · **Recommendation:** …

   ### Security
   <severity · finding · file:line · commit · fix — or "No findings" plus what was checked>
   ### Summary
   <verdict, grade counts, security counts; nothing was built or run locally>
   ### You need to decide / do
   <the review as an ordered to-do list; local proof is: check out the branch, then /go:test>
   ```

   Any Critical or Major finding, or a blocker commit, forces Request changes or Blocked.
6. **Post (`--post` only).** Show the exact comment text and wait for an explicit yes, then post
   it as a comment — never an approval or a change request on the user's behalf.
7. **Clean up** the temporary ref — always, including after a stop or an error.
