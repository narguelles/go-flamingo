# Changelog

## 0.4.0

- **New skill `coverage-map`:** a persistent record of what has been audited — rows by risk,
  columns by angle, cells naming the pass and what it found — so the next audit starts where
  the last one stopped instead of re-reading covered ground.
- **`/go:audit`:** the scope is now optional. With none, it offers the riskiest areas never
  audited from some angle; with one, it aims at the angles still missing. Every audit updates
  the map.
- **Skills (12).**

## 0.3.0

- **New skill `ui-baseline`:** checkable interface rules adapted from Apple's Human Interface
  Guidelines — hierarchy, colour and type, alerts and modality, feedback, writing, data entry
  and accessibility basics. Project rules take precedence.
- **`/go:audit --focus slop`** and the `ui-slop` skill now apply it.
- **Skills (11).**

## 0.2.0

- **`/go:audit`:** new `leaks` focus (in the default run) for data reaching the wrong reader, and
  opt-in `consistency`, `slop` and `design` focuses for UI code.
- **New skill `data-leaks`:** row- and field-level over-return, caches, notification recipients
  and content, links and files, side channels.
- **New skill `ui-slop`:** a definition of generic AI-looking UI — four tests and six families,
  adding ceremony and missing states to the earlier tells.
- **`ui-consistency`:** now carries the census of one job done two ways (component, variant,
  override, pattern and vocabulary drift); the slop tells moved to `ui-slop`.
- **Skills (10).**

## 0.1.0

First release.

- **Commands (16):** `init`, `style`, `plan`, `research`, `feature`, `reimagine`, `test`, `audit`,
  `review-pr`, `ux-audit`, `troubleshoot`, `explain`, `ship`, `dead-code`, `document`,
  `chrome-agent`.
- **Agents (9):** `implementer`, `tester`, `writer`, `reviewer`, `security`, `debugger`,
  `architect`, `designer`, `researcher`.
- **Skills (8):** `evidence`, `delegation`, `convergence`, `hunt-checklists`, `safe-git`,
  `contracts`, `ui-consistency`, `browser`.
- Project facts block (`go:facts`) and optional response style block (`go:style`) in `CLAUDE.md`.
