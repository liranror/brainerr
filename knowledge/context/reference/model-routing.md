---
name: Model routing
description: The model gate - which model tier runs which kind of task, the check at the start of every task, and how to pin skills and agents to a model.
type: reference
---

# Model routing

Quality first, cost second. The right model per task - and if the session model is wrong for the task, the assistant says so before doing the work.

## The four tiers

The mapping below is an example. Edit it to the models you have and the work you do.

| Tier | The task | Example model |
|---|---|---|
| 1 - open, hard, irreversible | No recipe, many moving parts, expensive to get wrong: strategy, pricing, architecture, security, contracts, incidents across systems | Fable 5.1 |
| 2 - build and write with judgment | Real judgment inside a known frame: features, bug fixes, documents, decks, reviews | Opus 5.5 |
| 3 - a written recipe | Clear inputs and outputs: scheduled jobs, reports, summaries, data reads | Sonnet 5.5 |
| 4 - sort and tag | Mechanical, high volume: triage, labeling, routing, yes/no checks | Haiku 5.5 |

Rule of thumb: start at tier 2, step down when a smaller model does the job well, step up when the work is open and hard.

## The gate - first thing in every task

1. Classify the task into a tier.
2. Compare it with the session model (it is stated in the system prompt).
3. **Session model BELOW the tier ⇒ stop before any work.** First line of the reply: the tier the task needs and the command, e.g. `/model fable` or `/model opus`. Resume when the human switches or says "continue anyway".
4. **Session model ABOVE the tier ⇒ don't stop, route down:** a pinned skill, or a subagent with a smaller model. A short conversational task just runs.
5. A task that changes tier halfway (a routine job turns into an incident) ⇒ run the gate again.

Switching model mid-session drops the prompt cache, so the gate fires at the start of a task, not late in a long session.

## Pinning skills and agents

- **Skill:** add `model: sonnet` (or `haiku`, `opus`) to the frontmatter of its `SKILL.md`. The pin wins over the session model.
- **Subagent:** add `model: <model>` to the agent definition's frontmatter, or pass `model:` on the `Agent` call to override it for one task.
- **No `model:` line** = it inherits the session model. Leave it off for skills that need judgment or run with the human live.

Don't trust a model's answer about which model it is. Measure from usage data if it matters.
