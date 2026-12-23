---
name: ui-slop
description: Spotting generic AI-looking UI and copy ("slop"). Use when reviewing a screen for "slop", "AI-looking", "generic" or "template" design; before shipping new or restyled UI; when asked to make a page feel less machine-made; and when auditing design quality.
---

# UI slop

**Slop is a default nobody chose**: an element that no decision about this product, this
user or this data produced. The project's documented design decisions and approved
exceptions always win over this skill. A candidate fails at least one test:

| Test | Question |
| --- | --- |
| Removal | Delete it — is any information or action lost? |
| Swap | Could it ship unchanged on any other product? |
| Reason | Can you name the data, task or documented decision behind it? |
| Stress | Does it survive real content: 0 rows, 500 rows, a 60-character name, a small screen, an error? |

Not slop: a treatment that encodes state through a shared component, motion for a state
change, and anything carrying real data.

## Six families

| Family | Tells | Usual fix |
| --- | --- | --- |
| Decoration without meaning | Gradients, glows, glass blur; pastel tinted surfaces; a coloured accent stripe down a card edge; an icon in a tinted tile on every card and heading; emoji or sparkle glyphs as UI; pills everywhere; hover scale, bounce, pulse; default purple | Flat neutral surface and a hairline; colour only where it encodes state; the project's icon set or nothing; motion only for a state change |
| Structure without content | Three identical icon + title + one-liner tiles; cards inside cards; a card around one line; a marketing hero on a working screen; centred body content; sections padded to match a sibling; nothing says where to look first | Delete, or replace with the real data or action; a plain page header |
| Words without information | Buzzwords (seamless, powerful, unlock); cheerleading and exclamation marks; UI narrating itself ("This page lets you…"); adjective triplets; Title Case On Labels; a description under every heading; helper text restating its label; vague calls to action ("Get started", "Submit"); generic empty and error states ("No data found") | Say what it does; name the object and one next step; verb + object |
| Fake substance | Sample people, invented metrics and trends, "coming soon", a number row nobody can act on | Real data, or remove |
| Ceremony and redundancy | A tab bar with one tab; a wizard around a short form; a confirm dialog on a reversible action; a success message for a change already visible; the same fact shown twice; a tooltip on a labelled control | Remove the machinery; keep confirmation for what cannot be undone or leaves the system |
| Happy path only | No designed loading, empty or error state; no small-screen layout; long names and values unhandled; a disabled control that never says why | Design the missing state — this is slop by omission |

## Finding and rating

1. **Search** the audited files for the tells a pattern can match — gradient, tint, blur and
   shadow utilities, emoji, the buzzword list, generic state strings, success messages. Every
   hit is a candidate, not a finding.
2. **Read** each screen once for what a search cannot see: structure, ceremony, and the
   states that are missing. Apply the `ui-baseline` skill in the same pass — its rules are
   the floor a deliberate screen meets. A view that fetches data with no loading or error branch in the
   same file is a hint — confirm a parent does not handle it.
3. **Triage.** Drop, and count what you drop: comments and test strings, documented
   exceptions, tints and motion that encode state, "Continue" on a real multi-step flow.
4. **Rate.** High — visible on first paint, or something the project has already rejected.
   Medium — repeated across the screen, or ceremony or a missing state in a primary flow.
   Low — isolated.
5. **Report** one line per finding: family, `file:line`, the offending class or string, the
   fix. Group repeats ("7 places, first at …").

Hand-rolled copies of shared components and local overrides are inconsistency, not slop:
they are measured against the product's own screens, and belong to the `ui-consistency` skill.
