---
description: Write documentation grounded in the code — user guide, release notes, API reference or developer docs. Never publishes anywhere; `dev` edits comments and in-repo docs in place.
argument-hint: "<feature, route, endpoint, path or range> [--type guide|release|api|dev] [--audience <who reads it>]"
---

# /go:document — documentation from the code, never published

**Target:** $ARGUMENTS

`--type` defaults from the target: a user-facing feature → `guide`; a range or "what shipped" →
`release`; an endpoint or public interface → `api`; a file or module → `dev`. It never publishes
anywhere (site, CMS, wiki, registry) and commits nothing: `guide`, `release` and `api` produce
draft files; `dev` edits comments and in-repo docs in place and changes no behaviour.

## 1. Ground it in the code

Docs describe what the product does today — not what a plan, a ticket or marketing copy says.
Trace the target as `/go:explain` does and collect, each with `file:line`:

- names exactly as the user sees them: navigation paths, titles, button, field and status labels;
- who can reach it — the access rule and any flag or configuration that gates it;
- real behaviours and limits: validations, defaults, error cases, what is sent or stored;
- for `api`: address, method, parameters, request and response shapes, status codes, auth;
- for `release`: the commits in the range on the base branch, grouped by what changed.

A fact you could not confirm in the code goes on a **Needs confirmation** list — never into the
copy as a guess. Then find what already documents the topic, so you update instead of duplicating.
Done when every sentence you intend to write traces to a `file:line` or is on that list.

## 2. Write it

Delegate to one `writer` (one per topic cluster for several documents, launched in one turn with
disjoint output files), briefed per the `delegation` skill with: your step 1 findings, the
audience, the existing document if this is an update, the project's style and format rules by
path, and the output path (for `dev`, the files whose comments and docs it may edit). A single
short document you may write yourself.

- **guide** — task-first: what the reader wants to do, the steps with real labels, what they
  see afterwards, what can go wrong. No internal identifiers, endpoints or permission keys.
- **release** — user-visible changes in plain language for the audience; drop refactors and
  internal work; mark breaking changes and required actions first.
- **api** — one entry per operation: purpose, auth, request, response, errors, one realistic
  example from the real shapes. Follow the `contracts` skill where one side consumes the other.
- **dev** — why the code is shaped this way, how to run and change it, the traps; match the
  surrounding comment density. Do not restate what the code already says.

Copy rules for every type: no number the code does not hold; no capability that is not built;
screenshots and diagrams as named placeholders. Output goes where the project keeps that kind
of document, or `docs/drafts/` if it has no place — say which.

## 3. Verify

Re-check every claim in the draft against the step 1 findings and strike what traces to
nothing. Run any examples or commands the draft tells the reader to run, or list them as
untested. For `dev`, confirm the diff touches only the files named and only comments or docs.

## 4. Report

The file paths, one line per document on what was written or updated, then **Needs
confirmation** and placeholders to fill. Publishing is the user's step — say so; never run it.
