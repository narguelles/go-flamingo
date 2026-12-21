---
name: ui-consistency
description: Auditing an existing design system before designing, and spotting generic AI-looking UI and copy. Use before building, restyling or redesigning any screen or component; when asked to make a page "nicer", "more polished", "modern" or "consistent"; when reviewing UI for "slop", "AI-looking" or "generic" design; and when mirroring one screen's design onto another.
---

# UI consistency

New UI should be indistinguishable from the best existing screen in the product. Read
before designing; the project's documented design decisions and approved exceptions always
win over this skill.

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

## Tells of generic AI-looking UI

The test for every candidate is removal: if deleting it loses no information and no action,
it is a finding. A treatment that encodes state through a shared component is not.

| Tell | Usual fix |
| --- | --- |
| Decorative gradients — backgrounds, gradient text, glows, glass blur | Flat surface; a hairline border and at most a small shadow |
| Pastel tinted surfaces on cards, callouts and sections | Neutral surface + hairline; colour only where it encodes state |
| Coloured accent stripe down one edge of a card or callout | No stripe; the shared notice component or a neutral divider |
| An icon in a tinted tile on every card, heading and row | Remove; keep icons where they aid scanning or stand alone as a control |
| Emoji or sparkle / magic glyphs as UI | The project's icon set, or nothing |
| Card-grid filler — three identical icon + title + one-liner tiles; cards inside cards; a card around one line | Delete, or replace with the real data or action |
| Vanity stats — a number row nobody can act on, invented trends | Remove, or show a figure the user acts on |
| A marketing hero (pill badge, huge centred headline) on a working screen | A plain page header |
| Over-rounded everything, pills everywhere | The radius the shared components already set |
| Decorative motion — hover scale, bounce, pulse | Motion only for a state change |
| Default purple / indigo, hard-coded colours and pixel values | Theme tokens and the spacing scale |
| Badge inflation — pills on things with no status, many accent colours per row | Badges for real statuses only |
| Hand-rolled duplicate of a shared component | Use the shared component; do not override its size or weight locally |

## Tells in copy

- **Buzzwords** (seamless, powerful, effortless, unlock, streamline) → say what it does.
- **Cheerleading** and exclamation marks ("You're all set!") → a plain statement.
- **UI narrating itself** ("This page lets you…", "Manage your X in one place") → delete,
  or state the one fact the user lacks.
- **Generic empty and error states** ("No data found", "Something went wrong") → name the
  object and give one next step.
- **Vague calls to action** ("Get started", "Learn more", "Submit") → verb + object.
- **Placeholder or invented content** shipped as real (sample people, fake metrics, "coming
  soon") → real data or remove.
