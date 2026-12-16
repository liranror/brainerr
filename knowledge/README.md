---
name: Vault map
description: What lives where in this knowledge base, and what each session reads.
type: reference
---

# The vault

This folder is the brain. Everything the assistant knows between sessions is a markdown file in here, committed to git. It opens as an Obsidian vault; nothing depends on Obsidian.

| Folder | What goes there | Read when |
|---|---|---|
| `me/` | Who you are (`profile.md`), how the assistant operates (`assistant.md`) | Every session start |
| `context/working.md` | LIVE state: focus, open threads, next actions. Cap 40KB | Every session start (via the digest) |
| `context/boot-digest.md` | Compressed `working.md`, cap 14KB, injected by the hook | Automatically, at boot and after compaction |
| `context/shipped-log.md` | Done items, retired verbatim. Append-only | Only when you need the history of something (`grep`) |
| `context/operating-model.md` | The principles behind this structure | Every session start |
| `context/reference/` | Preferences, model routing, any stable reference | Every session start (preferences, routing); the rest on need |
| `memory/feedback.md` | Optional: lessons in git, if you don't use Claude Code's auto memory. Pick one | Only if you picked it |
| `memory/decisions.md` | Durable choices, append-only | Every session start |
| `memory/rules-rationale.md` | The full story behind each one-line rule in `CLAUDE.md` | When a rule's edge case matters |
| `sessions/` | One log per session | The last 3, at session start |
| `goals/` | The year's goals | Every session start |
| `projects/` | One folder per project: spec, status, decisions local to it | When working on that project |
| `agents/` | The agent org: registry, org chart, one folder per hired agent | Registry at start; the agent's folder when it runs |
| `outputs/` | Deliverables, indexed in `outputs/README.md` | On need |
| `templates/` | Reusable skeletons (session log) | When creating the thing |
| `_archive/` | Anything retired that is not a `working.md` item. Nothing is deleted | Rarely |
| `_private/` | Credentials. Gitignored, behind a Read deny rule and a Bash guard | Never into a transcript |

Two files are special:

- **`working.md` is LIVE.** It describes now. It is not a log. When something ships, its line moves verbatim to `shipped-log.md`.
- **`boot-digest.md` is derived.** Never edit it by hand with content that is not in `working.md`. It is rewritten from scratch at every session close.
