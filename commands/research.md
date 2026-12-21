---
description: External research — market, vendor, standards or technical — by one researcher agent; cited, dated claims with confidence, saved as a report with a short summary.
argument-hint: "<question> [--depth quick|deep]"
---

# /go:research — external research, saved as a cited report

**Question:** $ARGUMENTS

You brief, check and summarise. The searching and the writing happen in a sub-agent so neither
the search noise nor the full report lands in this session.

## 1. Check what is already known

Search `docs/research/` (and wherever the project keeps earlier reports) for the topic. If a
report covers the question, summarise it with its date and ask whether a refresh is worth it —
prices, limits and coverage go stale in months, behaviour more slowly. Also note anything the
project's own docs or code already settle; research should not rediscover it.

## 2. Brief one `researcher`

The agent starts with nothing, so the brief (per the `delegation` skill) carries:

- **The question** as 2–4 concrete sub-questions, and the decision the answer feeds.
- **Context** — what the project is and the constraints that matter to this question, in a few
  lines, plus the paths of the earlier reports and docs from step 1 to build on.
- **Depth** — `quick` (default): a handful of sources, a primary one required. `deep`: several
  sources per sub-question, following references one or two hops.
- **Source rules** — primary sources (official documentation, specifications, pricing pages,
  filings, source code) over commentary; every claim carries its URL and the date it was read;
  anything unverified is marked so; no invented, averaged or extrapolated numbers; conflicting
  sources are reported as a conflict, not resolved silently.
- **Output** — the agent writes `docs/research/<slug>-<YYYY-MM-DD>.md` (date from the system
  clock): a short answer, findings each with confidence (high / medium / low) and its sources,
  what it means for the decision, open questions, and the source list. Its final message is
  at most 15 lines: the answer, the three findings that matter most with URLs, the file path.
- **Limits** — that file is its only write: no other edits, no git, nothing sent anywhere.

A question about one library's current API is usually answered faster by reading its
documentation directly; say so instead of launching research.

## 3. Check and summarise

1. Confirm the file exists and has the sections. If the agent stopped without a final message,
   read the file rather than re-asking.
2. **Spot-check.** Open the cited source for the two or three claims the answer rests on and
   confirm each says what the report says. A miss → correct the file, lower that finding's
   confidence, and say so.
3. Reply in **3–5 lines**: the answer, the one finding that most changes the decision, the
   confidence, the file path, and which claims you source-checked.

If the answer conflicts with something the project's docs or an earlier report state, say so in
one line rather than silently siding with either. The report is a local file; nothing is
committed or published.

Done when the report is on disk, its key claims are source-checked, and the summary names the file.
