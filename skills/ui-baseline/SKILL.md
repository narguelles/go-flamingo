---
name: ui-baseline
description: A baseline of checkable interface rules drawn from Apple's Human Interface Guidelines — hierarchy, colour, type, alerts, modality, feedback, writing, data entry and accessibility. Use when auditing or reviewing UI quality, checking a screen for "slop" or generic design, reviewing accessibility basics, or before shipping a new or restyled screen on any platform.
---

# UI baseline

Rules that hold on any platform, adapted from Apple's Human Interface Guidelines
(developer.apple.com/design/human-interface-guidelines). Sizes are points on native
platforms and CSS pixels on the web. **Precedence: the project's documented design
decisions, then its own patterns, then this baseline** — where they disagree the project
rule stands and the item is not a finding. Platform-specific material is left out.

The principles behind it: every element earns its place; be deliberate with each decision;
adapt to diverse contexts and needs; do not mistake delight for decoration.

## Search for

| Check | Finding when | Fix |
| --- | --- | --- |
| Light font weights | Thin or light weights on text people read | Regular or heavier |
| Tiny text | Under 11 | 11 minimum; larger for sentences |
| Icon-only controls | No accessible label | A text alternative |
| Small hit targets | Under 28 (44 is the touch default) | Grow the target, not just the glyph |
| "We" and blame in messages | "We couldn't…", "oops", "uh-oh" | Say what happened and how to fix it |
| Empty titles | "Error", "Warning", an error code | Name what failed |
| OK / Yes / No on a decision | The button does not name the action | A verb; "Cancel" for cancel |
| Self-starting media | Audio or video plays with no controls | Give controls |
| Motion | No reduced-motion handling; motion on frequent interactions | Honour the setting; keep it brief and optional |

Each hit is a candidate: check a shared wrapper does not already handle it.

## Read for

- **Hierarchy and layout.** The most important content sits top and leading; related items
  are grouped and aligned. One or two prominent buttons per view, the preferred choice told
  apart by style, not size. Every screen size keeps the same functions — a small screen
  may show less, never do less.
- **Colour and type.** One colour, one meaning. State is never carried by colour alone.
  Contrast 4.5:1 for text up to 17, 3:1 at 18 and up or bold, in every theme shipped. As
  few typefaces as possible; the hierarchy holds at 200% text size. Icons share one size,
  stroke weight and level of detail.
- **Alerts and modality.** Dialogs are used sparingly: never only to inform, never on
  launch, never one on top of another, none for a common undoable action even if
  destructive. A destructive action is never the primary button, sits beside a Cancel, and
  Cancel is not the default. A modal task is short, names its task, has an obvious way
  out, and confirms before closing only when work would be lost.
- **Feedback and loading.** Something shows at once; determinate progress when the duration
  is known; the rest of the product stays usable. Nothing important disappears on a timer.
  A control that cannot be used says why.
- **Writing.** Fewest words that are clear; verbs on buttons and links; one capitalisation
  rule per element type, applied everywhere; blank screens give a next step; errors sit
  near the problem.
- **Data entry and agency.** Choices instead of free text where the options are known;
  nothing asked that the system already holds; fields validated as they are filled;
  required fields clear before the user tries to proceed. Guided flows can be skipped or
  escaped, and a mistake is recoverable — undo before confirm.

Rate contrast, hit-target, label and colour-only failures at least Medium: they block
people, not just taste. Report one line per finding with `file:line` and the fix.
