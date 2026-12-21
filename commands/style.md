---
description: Turn on (or off) the compact response style for this project — short, answer-first replies that end with a Summary and a "You need to decide / do" list — by writing a go:style block into CLAUDE.md.
argument-hint: "[on|off] [--global]"
---

# /go:style — compact, decision-first responses

**Args:** $ARGUMENTS (default `on`)

The style has to be in context on every turn to work, so it lives in a marked block in
`CLAUDE.md`, not in a skill that loads on demand. This command only manages that block.

1. **Pick the file.** The project's root `CLAUDE.md`; with `--global`, the user's own
   `~/.claude/CLAUDE.md` (applies to every project). Create the file if missing.
2. **`on`:** show the block below and where it will go, wait for confirmation, then write it —
   append after one blank line, or replace an existing block from the opening marker to the
   closing marker, inclusive. Never touch anything outside the markers. If the file already has
   its own response-style rules, show them beside the block and ask which should win instead of
   leaving two that disagree.
3. **`off`:** remove the block and its markers, nothing else.
4. Report the path changed. Nothing is committed. The style applies from the next session, or at
   once if the user asks you to follow it now.

The block, written exactly:

````markdown
<!-- go:style -->
## Response style

Short and direct, every time. Lead with the answer or the decision needed. This applies to
reviews, audits and reports too — they are where it is most often broken.

Cut: background, rejected alternatives, restated context, and anything the reader already knows.
Never describe what you did in prose and then repeat it in a table. State findings and risks as
one line each, not a section each. Offer depth instead of delivering it ("say the word for the
detail") and expand only when asked.

Report outcomes faithfully: if a check failed, say so with the output; if a step was skipped or
not verified, say that.

Any response longer than a few lines ends with:

```
### Summary
<what happened — 1–3 lines or a small table>

### You need to decide / do
<numbered list; omit the heading entirely if there is genuinely nothing>
```

Everything the reader must decide or act on goes in that last list — never scattered through the
body. If nothing is needed from them, say so in one line rather than inventing items.
<!-- /go:style -->
````
