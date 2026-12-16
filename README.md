# brainerr

**A brain for Claude Code.** A markdown knowledge base in git, plus a `CLAUDE.md` operating system, hooks and skills - so your assistant remembers across sessions, boots from a small digest, and closes every session with nothing lost.

## Why

Claude Code remembers bits. Its built-in memory keeps lessons it picks up along the way, on one machine. The full picture - what's open, what you decided and why, the half-finished threads - still lives in a chat you will never reopen. The next session starts with fragments, and you rebuild the rest by hand.

The fix is not a bigger context window. It is a brain the assistant reads from at the start and writes to at the end. And a boot that stays small, because whatever you load at boot you pay for at every start and every compaction.

brainerr is that brain, as a template. It is the generic skeleton of a private vault that has run 500+ sessions over six months of a real business.

## What's in the box

```
brainerr/
  README.md
  CLAUDE.md                        the operating system - loaded every turn, one line per rule
  LICENSE                          MIT
  .claude/
    settings.json                  hooks + deny rules (versioned)
    skills/over-and-out/           the session-close skill (git submodule)
  scripts/
    session-boot.sh                SessionStart hook - injects the boot digest
    guard-secret-reads.py          PreToolUse(Bash) hook - blocks commands that would print a secret
  knowledge/                       the vault root
    README.md                      map of the vault
    me/
      profile.md                   who you are - fill this first
      assistant.md                 how the assistant operates
    context/
      working.md                   LIVE state: focus, open threads, decisions, next actions. Cap 40KB
      boot-digest.md               compressed working.md, injected at boot. Cap 14KB
      shipped-log.md               append-only; done items retire here. Never loaded at boot
      operating-model.md           the principles behind the structure
      reference/
        preferences.md             how you want output written
        model-routing.md           which model runs which kind of task
    memory/
      feedback.md                  optional: lessons in git instead of auto memory (pick one)
      decisions.md                 append-only decision ledger
      rules-rationale.md           the full story behind every one-line rule in CLAUDE.md
    sessions/                      one log per session: YYYY-MM-DD-topic-slug.md
    goals/                         this year's goals
    projects/                      one folder per project
    agents/                        _registry.md, _org-chart.md, _template.md - the lean agent org
    outputs/                       deliverables + a README index
    templates/session-log.md
    _archive/                      nothing is deleted; it moves here
    _private/                      gitignored - credentials, never read into a transcript
```

What `.claude/settings.json` does:

- **SessionStart** runs `scripts/session-boot.sh`. It prints the boot digest (or `working.md` if the digest is missing), the head of the latest session log, and warnings: digest older than `working.md`, `working.md` over 40KB, digest over 14KB, HEAD not on `main`.
- **PreToolUse(Bash)** runs `scripts/guard-secret-reads.py`. It blocks `cat`, `sed`, `grep`, `python` and friends on `_private/`, `credentials.md` and `.env`. Sourcing a secret into a process still works. If the guard itself errors, it fails open.
- **Deny rules**: `Read` on `.env`, `credentials.md` and `_private/`. `Bash` on force-push, `reset --hard` and `clean -f`.

## How a session runs

**Boot.** You open Claude Code in the repo. The hook injects the digest - a few KB of "what's going on right now". `CLAUDE.md` tells the assistant what to read next: your profile, your preferences, `working.md`, your goals, your decisions, the last three session logs. Claude Code loads the index of its own auto memory by itself. It starts oriented.

**Work.** You work. The assistant writes deliverables to `knowledge/outputs/`, tasks to your task board, and decisions as they happen.

**Close.** You say "over and out". The skill runs:

1. Reviews what happened - `git status` and `git log`, not memory.
2. Writes the session log.
3. Updates `working.md`, retires done items to `shipped-log.md`, regenerates the digest.
4. Files every open task on your task board.
5. Saves lessons to Claude Code's auto memory and durable choices to `memory/decisions.md`.
6. If you stopped mid-work, books a calendar event with the exact prompt to resume.
7. Commits by explicit path and pushes.
8. Checks that it all landed, then tells you what is still open, what is waiting on you, and anything that failed.

Then you close the window. Nothing is lost.

## The principles

**A LIVE file, not a log.** `working.md` is current state only. History goes to `sessions/` and `shipped-log.md`. A context file that keeps everything turns into a 100KB archive nobody can boot from.

**Absolute caps.** `working.md` 40KB, digest 14KB. Not "keep it short" - a number the boot hook checks. Relative caps grow with the file they measure. The boot payload is paid at every start and every compaction, so bloat is paid again and again.

**The memory loop.** Every correction goes to Claude Code's auto memory with a why. Every durable choice goes to `memory/decisions.md`. When the same pattern shows up three times, it gets promoted to a one-line rule in `CLAUDE.md`. That is how the system compounds instead of repeating mistakes.

Auto memory is on by default and stays on your machine. To keep it in git with the rest of the brain, point it into the repo in `.claude/settings.local.json` (absolute path, or one that starts with `~/`):

```json
{ "autoMemoryDirectory": "~/my-brain/knowledge/memory/auto" }
```

**The task board is the single source of truth.** One place for tasks - Notion, Linear, a markdown file, your pick. It holds what a person or an agent has to do; follow-ups the assistant checks itself stay in `working.md` with a date, and your reminders go to your calendar. A task that lives only in chat does not exist.

**Evidence before "done".** Before claiming something works, run the check that proves it - fresh, now. And make sure the check can go red: a test that passes no matter what is not a test. The same bar applies to "it's missing" or "it failed".

**Never delete knowledge.** Archive to `knowledge/_archive/`. Disk is cheap. A deleted decision is a decision you will make again.

**Explicit-path commits.** Never `git add -A` or `git add .`. Another session, a cron, or a half-finished experiment may have files in the working tree. A blind `git add -A` once shipped another session's half-finished work to production. Commit with `git commit <paths> -m`.

**Secrets behind two fences.** Credentials live in `knowledge/_private/` (gitignored). A `Read` deny rule blocks one tool; `cat` through Bash walks right past it. So there is a Bash guard too. A deny on one tool is not a fence.

**The core never grows.** `CLAUDE.md` is loaded every turn. One line per rule. The story behind each rule - the incident, the edge cases - lives in `memory/rules-rationale.md`, read only when the edge case matters. New capability drops in as a skill, an agent or a file. It never lands in the core as inventory.

**Lean agent org.** Don't hire a specialist subagent until the same job shows up three times. One assistant thread does the work by default. When you do hire, the agent gets a charter, a registry line, and its own feedback file.

## Quick start

1. Get your own copy, in your own **private** GitHub repo. Click **Use this template** on GitHub, choose Private, then clone your new repo with the submodule:
   ```bash
   git clone --recurse-submodules https://github.com/<you>/my-brain.git
   ```
   Check `.claude/skills/over-and-out`. If it is empty, run `git submodule update --init`. If it is missing, run `git submodule add --force https://github.com/liranror/over-and-out.git .claude/skills/over-and-out`.

   Cloned this repo directly instead? Then `origin` still points here and "over and out" has nowhere to back up your work. Create an empty private repo on GitHub and connect your copy to it:
   ```bash
   git remote set-url origin https://github.com/<you>/my-brain.git
   git push -u origin main
   ```
2. Fill `knowledge/me/profile.md` - who you are, what you do, how you work.
3. Replace the placeholders in `CLAUDE.md`: `<your name>`, `<assistant>`, `<your task board>`. Give your assistant a name. It makes the feedback loop feel like talking to someone, and it makes rules easier to write.
4. Edit `knowledge/context/reference/preferences.md` and `model-routing.md` to taste.
5. Open Claude Code in the repo. The hook fires and the digest loads.
6. Work.
7. Say "over and out".

The first few sessions fill `working.md` and memory. After that, every session starts where the last one ended.

## Skills

`over-and-out` is the first. It ships as a submodule at `.claude/skills/over-and-out`. Its "Adapt these paths first" table maps onto this layout one to one: `<vault>` is `knowledge/`, and `sessions/`, `context/working.md`, `context/boot-digest.md`, `context/shipped-log.md` and `memory/` are already where the skill expects them. Lessons go to auto memory. The only thing to name is your task board.

More are coming. Each one drops into `.claude/skills/` without touching `CLAUDE.md`.

## Obsidian?

Optional. `knowledge/` opens as an Obsidian vault and the wiki links work there. Nothing depends on it. Git is the sync engine; any editor works.

## Who made this

[Liran Rorlich](https://liran.ai) - AI transformation strategist. I don't code. I run my business through Claude Code and a markdown vault, and brainerr is the structure every one of those sessions runs on. This template has its own page: [liran.ai/resources/brainerr](https://liran.ai/resources/brainerr/?utm_source=github&utm_medium=readme). The session-close skill has one too: [liran.ai/resources/overnout](https://liran.ai/resources/overnout/?utm_source=github&utm_medium=readme).

MIT licensed. Issues and PRs welcome.
