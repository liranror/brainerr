---
name: Projects
description: One folder per project. The project's spec, status and local decisions live with it; the live line lives in working.md.
type: reference
---

# Projects

`projects/<slug>/` holds everything specific to one project: spec, architecture notes, runbooks, local decisions. The one-line current status lives in `context/working.md`; the project folder is where the detail goes so `working.md` stays small.

Suggested files: `README.md` (what and why), `status.md` (dated), `decisions.md` (local ones; cross-cutting ones go to `memory/decisions.md`).
