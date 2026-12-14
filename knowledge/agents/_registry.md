---
name: Agent Registry
description: The current agent org - who's hired, what they own, and their status. Source of truth for the lean agent system.
type: project
---

# Agent Registry

_Read at every session start. Default: don't hire. A specialist agent is hired when the same kind of job shows up for the third time and a single thread keeps doing it badly or slowly._

## Active agents
| Agent | Owns | Asks before | Status |
|---|---|---|---|
| `<assistant>` | Everything not listed below; chief of staff | Gated actions (money, sending, deleting, deploying) | active |

## On the bench (not hired - hire on concrete need)
- <role> - <the job that would justify it; the count so far>

## Hiring log
- <YYYY-MM-DD> - <agent> hired for <job>; charter in `agents/<name>/`
