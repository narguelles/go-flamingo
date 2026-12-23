---
name: ui-consistency
description: Auditing an existing design system before designing, and finding where one product does the same job two ways. Use before building, restyling or redesigning any screen or component; when asked to make UI "nicer", "more polished", "consistent" or "uniform"; when auditing which shared components screens use; and when mirroring one screen's design onto another.
---

# UI consistency

New UI should be indistinguishable from the best existing screen in the product. Read
before designing; the project's documented design decisions and approved exceptions always
win over this skill. For decoration and copy that could sit on any product, load `ui-slop`.

## Audit before designing

1. **Tokens.** Find where colour, type scale, spacing, radius, shadow and breakpoints are
   defined. Note the values in use, not the ones a framework offers.
2. **Shared components.** List what exists for buttons, form fields, tables and lists,
   badges, dialogs, menus, empty states, errors, loading and page headers, with each one's
   variants. Grep usage counts: the most-used pattern is the house pattern.
3. **Patterns.** How do existing screens handle page layout and width, density, motion,
   empty / loading / error states, confirmation of destructive actions, and small screens?
4. **Sibling screens.** Read two or three screens nearest in purpose to the target. Note
   which screen mirrors which, so a change propagates in the right direction.
5. **Inventory the target** before touching it: every field shown, every action (buttons,
   menu items, exports, links), every state (empty, loading, error, permission-denied,
   each status). **Restyle is not replace** — verify each item survives; a dropped action
   is a regression, not a simplification.
6. A cross-cutting change ends with a search for the old pattern and a straggler count.

## Inconsistency: the same job done two ways

Name the job, count every way the product does it, report the ways that are not the standard.
**The standard**, in order: the project's written design rules; its documented patterns;
majority usage among sibling screens of the same kind. A written rule wins even when most
screens break it — those screens are the backlog. With no rule and a minority of 30% or
more it is not a finding: put both counts on an **owner must pick** list.

| Layer | What drifts | How to find it |
| --- | --- | --- |
| Component | One job (tabs, single choice, row menu, form field, confirmation, empty state, error, table, date, status, loading) served by several components, raw elements or hand-rolled lookalikes | Count importing files per component, product-wide, excluding demos and the components themselves |
| Variant | One component, different props for one role: "Cancel" in three button variants, one status in two colours | Count literal button label × variant pairs; compare status → colour maps |
| Override | Local size, weight, padding, radius or shadow overrides on shared components; hard-coded colours and pixel values | Search the audited files |
| Pattern | A screen laying out header, toolbar, cards, states or small screens unlike 2–3 siblings of its kind, or unlike its mirror | Read; differing from all siblings is the finding |
| Vocabulary | Several verbs for one action ("Delete" / "Remove", "Add" / "Create" / "New"); mixed capitalisation; mixed date or money formats | The same label count |

The census is always product-wide — a standard needs the whole population — and findings are
reported only inside the audited scope. Some pairs are legitimate by context (a dialog vs a
side panel, a status badge vs a filter chip, a skeleton vs a spinner inside a button): read
the hit before reporting it. Drop demos, emails and surfaces with their own visual language.

Report a census row for each job with more than one way — job · ways (files) · standard ·
stragglers in scope — then one line per finding, then **Owner must pick**. Rate High for a
broken written rule, Medium for the minority way or a screen out of step with all its
siblings, Low for a single override.
