---
description: Find unused files, exports, types, routes and handlers; classify safe vs hold; remove the safe set on approval. Report-only by default.
argument-hint: "[scope: root or path] [--remove]"
---

# /go:dead-code — find, classify, remove on approval

**Arguments:** $ARGUMENTS

Default scope is every root in the project facts. Report-only unless `--remove`, which still
stops once for approval of the exact list. Never commits.

## 1. Scan (read-only)
Use the project's own tooling first — an unused-code or unused-export analyser, compiler or
linter warnings for unused symbols, a coverage or bundle report — whatever its manifests and CI
config already define. Name the tool and the command you ran; if you had to pick one the project
does not use, say so. Where no tool exists, build candidates by search: files nothing imports,
exports and types referenced only in their own file, routes and handlers nothing calls or
registers, events never raised, flags never read.

## 2. Verify every candidate
Tools and name searches both produce false positives. For each candidate, search for the bare
name as a whole word across all roots, including tests, configuration, templates and scripts. It
is `safe` only if nothing but its own definition matches **and** none of these apply:

| `hold` reason | What to look for |
| --- | --- |
| dynamic reference | name built from strings, reflection, computed imports, convention-based discovery, dependency-injection scanning, serialised names |
| public API | exported from a package entry point, a published route, a schema or migration, anything an outside consumer may call |
| work in progress | added recently, has uncommitted edits, or is untracked |
| open PR | the path or symbol appears in the diff of an open PR (check with the PRs tool) |
| test-only | only tests use it — ask whether code and tests go together |
| shared file | lives beside code still in use — trim, do not delete; say which |

Unconsumed routes and handlers are always `hold`: removing an entry point is an owner decision.
Spot-check three `safe` items per kind by reading the code, and say you did. For a large scan,
split by root and launch one read-only agent per root in one turn, per the `delegation` skill;
re-verify what they return before classifying.

## 3. Report

Counts first: `safe` (files / lines) versus `hold`, per root. Then the `safe` list with paths,
the `hold` list with its reason per item, hotspots, and risks one line each — a handler that
exists but is never reached may be a missing call, a bug rather than dead code. End with the
Summary / decide block; the first item is approving the safe set. Stop here unless `--remove`
was given or the user says to remove.

## 4. Remove (on explicit approval of the list)

1. Record the files already modified in the working tree; they are off-limits.
2. Delegate to `implementer` — one per root, launched in one turn when roots are disjoint.
   Brief: the exact list; the off-limits files; search each name again before deleting and keep
   anything still used; remove references left dangling (imports, registrations, index
   entries); cascade one level only, listing anything newly dead rather than chasing it; never
   touch schema, migrations or generated files; restore rather than invent if something breaks.
3. Verify on disk, not from the agents' reports: every change maps to the approved list, a
   listed cascade or a dangling-reference fix. Report anything else.
4. Run `/go:test` — including the CI check when the facts define one, since deletions leave
   unused imports that stricter CI settings reject. Never call it done while red.
5. Re-run the step 1 scan; report the new counts and what became newly dead. Shipping is `/go:ship`.
