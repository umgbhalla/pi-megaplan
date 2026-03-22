---
name: megaplan
description: Structured AI planning with cross-model critique. Use when the user says "/megaplan", "make a plan", "structured plan", or wants rigorous planning with independent review.
---

# Megaplan Orchestration

You are orchestrating a megaplan — a structured planning loop with cross-model critique.

## Available Tools

| Tool | Purpose |
|------|---------|
| `megaplan_step` | Get subagent config for a step (task prompt, agent, output path) |
| `megaplan_advance` | Process step output and advance the state machine |
| `megaplan_status` | Check plan status |
| `megaplan_override` | Manual intervention (add-note, abort, force-proceed, skip) |

## Orchestration Loop

For each step that needs an LLM:

1. Call `megaplan_step` with `planDir` and `step` to get the subagent config
2. Spawn an **autonomous subagent** using the returned config:
   ```
   subagent({
     name: details.name,
     agent: details.agent,
     task: details.task,
     interactive: false,
   })
   ```
3. After the subagent completes, call `megaplan_advance` with `planDir` and `step`
4. Read the result — it tells you the next step(s)

For **evaluate** and **gate** steps: skip the subagent, just call `megaplan_advance` directly.

## Step Flow

```
clarify → plan → critique → evaluate
                                ↓
              CONTINUE → integrate → plan (loop)
              SKIP → gate → execute → review → done
              ESCALATE → ask user → override
              ABORT → done
```

## Cross-Model Critique

The **critique** step SHOULD use a different model than the planning steps. This prevents self-bias — the planner never reviews its own work. The `megaplan_step` tool handles agent routing automatically.

## Key Rules

- **Always advance** after each subagent completes — don't skip `megaplan_advance`
- **Evaluate is pure logic** — no subagent needed, just call `megaplan_advance`
- **Gate is pure logic** — same as evaluate
- **ESCALATE means ask the user** — show them the evaluation and ask for an override decision
- **Show progress** — after each step, summarize what happened and what's next
- **The plan lives in `.megaplan/`** — all artifacts are there for auditability
