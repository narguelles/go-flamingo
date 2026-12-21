---
description: Audit the existing design system and the target screen, then build interactive demo variants that match the rest of the app — mock data, production screen untouched.
argument-hint: "<path to screen or component> [variants=3] [focus: ...] [--browser]"
---

# /go:reimagine — design variants that belong to this app

**Target:** $ARGUMENTS

No target → ask which screen first. `variants=N` sets the count (default 3), `focus:` the
emphasis; `--browser` opts in to screenshots (otherwise code-only). The variants must look like
this app — more consistent and usable than today, not a new visual language. The production
screen is never edited and nothing is committed.

## 1. Audit before any variant (reads only), then write the brief — the one file written here
Follow the `ui-consistency` skill, recording `file:line`. For a large app, split A and B across
two read-only agents launched in one turn; otherwise do it yourself.

- **A — the design system as used.** The tokens in play (colour, type, spacing, radius,
  elevation), shared components, layout and motion patterns, and the project's written design
  rules (Conventions in the project facts). Note shared components the target could use and does not.
- **B — the target and 2–3 sibling screens of the same kind.** The target's structure and data;
  how the siblings lay out header, toolbar, content and small-screen view; where the target is
  inconsistent with them or shows the generic tells the skill lists.
- **Inventory** every action, field and state on the target — buttons, menu items, filters,
  tabs, exports, empty / loading / error. Restyle ≠ replace: each must survive in every variant.
- With `--browser`, screenshot the target and siblings at a wide and a narrow width as the
  baseline, on a dev server that is already running — look only, click nothing that writes.

**Write a short design brief** — the tokens and components variants must use, the sibling
pattern to align with, the inconsistencies to fix, the inventory, the usability problems worth
solving — to `docs/design/<slug>-brief.md`, and show it to the user in ten lines or fewer.

## 2. Propose the variants
N genuinely different directions, each grounded in the brief: what it changes (hierarchy,
layout, interaction model), which inconsistency it fixes, which sibling pattern it follows, and
a small text sketch. Variants differ in **arrangement and interaction only** — never new
colours, fonts or primitives. Ask which to build and wait.

## 3. Build the demo
One `implementer`, briefed per the `delegation` skill with the brief's path, the chosen variants
and a write boundary of the demo location only:
- **Isolated** — a separate demo route or entry beside the app's existing demos or examples,
  kept out of production the way the project already does it; say how.
- **Mock data** typed against the real data shapes, fixed dates, realistic values; no live
  calls, no writes. Switchers for the variant and for the data state (populated / empty /
  loading / error), so every state can be seen.
- **Interactive** — working tabs, filters, search, sort, open/close and focus states on the mock
  data, using the app's existing motion and small-screen patterns.
- **Uniform** — existing components and tokens only. A missing component is composed from
  existing ones and listed as a gap, never added as a new primitive.

## 4. Verify, review, report
1. `/go:test` for the demo files — typecheck and lint clean, with the evidence line.
2. Every inventory item is present in every variant — search for each label.
3. One `designer` and one `reviewer`, launched in one turn, both given the brief. Critical and
   Major findings go back to `implementer` as one batch; re-check against that list yourself (demo
   fixes are small — `convergence` skill). With `--browser`, screenshot each variant beside the baseline.
4. Report: how to open the demo; one line per variant (what it changes, what it fixes); the gap
   list; which sibling screens would need the same change. Promoting a variant is a separate `/go:feature`.
