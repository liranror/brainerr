---
name: Rules rationale
description: The full story behind every one-line rule in CLAUDE.md - the incident, the edge cases, what the rule protects. Read when a rule's edge case matters, never at every turn.
type: reference
---

# Why each rule in CLAUDE.md exists

`CLAUDE.md` loads on every turn of every session, so every rule there is one line. This file is where the line came from. Keep the two in sync: when a pattern is promoted to `CLAUDE.md`, write its story here under the same heading, and name the lessons that earned it.

The entries below are the stories behind the rules this template ships with. Replace them with your own as your rules change; keep the shape.

## Do it, don't delegate to the human
**The rule:** anything automatable, the assistant executes end to end; a gated action gets the human's yes, then the assistant runs it; the only manual ask allowed is a one-time credential bootstrap into `_private/`.
**Why:** the failure mode of a capable assistant is a to-do list for the human: "run this command", "paste this into the form", "open the dashboard and check". Each item is small; together they make the human the bottleneck of their own system. The rule inverts the default: the human's job is to decide, the assistant's job is to do.
**Edge:** if the step genuinely needs a secret the assistant must not see, make it one command the human runs, and stop there.

## Model gate - first thing in every task
**The rule:** match the task's tier to the session model before any work (see `context/reference/model-routing.md`). Below tier ⇒ stop and say so. Above ⇒ route down with a subagent.
**Why:** running an open-ended, irreversible task on a model picked for speed produces confident wrong work; running a sorting task on the top model burns budget. Checking first costs one line.

## Evidence before "done"
**The rule:** run the proving check fresh, and make sure it hits the path that can actually break.
**Why:** three kinds of false green show up over and over: a check on the wrong path (a GET of the page as the proof of a POST), an assertion that compares nothing to nothing, and a constant response read as a result. An agent's self-report is a claim, not evidence. The bar is: could this check have gone red? If not, it is not a check.

## Evidence before "missing / failed / zero" too
**The rule:** a negative verdict needs the same bar as a positive one.
**Why:** "not found" is only meaningful if the search could have found it: re-fetch the object itself (listings truncate), check the vendor's own records (a failed local grep is not absence), and measure in a window where a positive was possible. Counts come from the unit that marks the human decision, not from intake tables or defaults. When only the human can know, ask one question.

## An unmeasured option doesn't get ranked
**The rule:** say "don't know, measuring", measure against the real system, then rank.
**Why:** ranking from documentation or memory produces a confident table in which the wrong option wins. Searching the vault first catches the cases that were already measured.

## working.md is LIVE, with absolute caps
**The rule:** `working.md` ≤40KB, `boot-digest.md` ≤14KB, done items retire verbatim to `shipped-log.md`.
**Why:** the boot payload is injected at every session start and every compaction, so each KB is paid over and over. A relative cap ("digest ≤ a third of working.md") let both files grow together until the boot cost tens of thousands of tokens and nobody noticed. The caps are numbers the hook checks.

## Never `git add -A`
**The rule:** commit by explicit path only.
**Why:** parallel sessions, a cron and a half-finished experiment can all have files in the same working tree. One blind sweep shipped another session's work in progress to production. `git status --short` is read, not skimmed, before every add.

## Never delete knowledge
**The rule:** archive to `_archive/`; retire to `shipped-log.md`.
**Why:** a deleted decision gets made again, usually the other way. Disk is cheaper than the second debate.

## Secrets behind two fences
**The rule:** credentials live in `_private/`; a `Read` deny rule plus a Bash guard keep them out of the transcript.
**Why:** a deny rule is scoped to one tool. `sed -n '1,20p' <secret>` through Bash walked straight past the Read deny the first time anyone needed a staging password. The guard judges the command, not the tool.

## The core never grows
**The rule:** `CLAUDE.md` stays one line per rule; capability drops in as skills, agents and files.
**Why:** every line in the core is paid every turn. Inventory (which script does what, which ID is which) belongs in a reference file read on need.

## A pattern seen 3× gets promoted
**The rule:** third occurrence ⇒ a line in `CLAUDE.md`.
**Why:** the memory loop only compounds if promotion actually happens. The count lives in the lesson itself (auto memory, or the agent's `feedback.md`), and it is only checkable if you search before you add.
