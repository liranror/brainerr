---
name: System Feedback
description: Optional. A file for lessons in git, for anyone who doesn't use Claude Code's auto memory. Also the entry format for each agent's own feedback.md.
type: feedback
---

# System Feedback

_**Off by default.** Lessons go to Claude Code's auto memory, which loads its index by itself. Two places for lessons means neither is complete, so pick one: to use this file instead, turn auto memory off (`/memory`), add this file to the start-of-session list in `CLAUDE.md`, and point step 4 there at it._

_Before adding an entry, `grep` this file for the same pattern: if this is the third occurrence, promote it to a one-line rule in `CLAUDE.md` now and write the story in `rules-rationale.md`._

## The promotion rule
A pattern seen once is an entry. Seen twice, mark the entry "(2nd occurrence)". Seen three times, it is a rule: one line in `CLAUDE.md`, the full story here and in `rules-rationale.md`. The count is only checkable if you actually look.

## Format
### YYYY-MM-DD | <area / who>
**What happened:** <the correction or the confirmed approach, concretely>
**Why:** <the reason, in the human's words where possible>
**How to apply:** <the behavior from now on>

---

## Entries

### <YYYY-MM-DD> | <area>
**What happened:** <...>
**Why:** <...>
**How to apply:** <...>
