---
name: Agent Context Window Allocator
description: "Allocates an agent context window across instructions, memory, tools, and history so nothing important gets squeezed out."
author: Aryanmouli Cherupalli
---

# Agent Context Window Allocator

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Allocates an agent context window across instructions, memory, tools, and history so nothing important gets squeezed out.

## How to trigger this skill

**Command style**

- `/agent-context-window-allocator`
- `/agent-context-window-allocator` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Context Window Allocator for this"
- "Allocates an agent context window across instructions, memory, tools, and history so nothing important gets squeezed out."
- "Run /agent-context-window-allocator on my details"

**Help style** - hear what this skill does without running it:

- `/agent-context-window-allocator help`
- "What does /agent-context-window-allocator do?"
- "Explain the Agent Context Window Allocator skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. total context size
2. sizes of instructions, memory, and tool outputs
3. what must never be dropped

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Reserve space for never-drop items first.
2. Cap history and tool outputs with summarise-first rules.
3. Leave a safety margin for the reply itself.
4. Write the drop order when context fills up.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT CONTEXT WINDOW ALLOCATOR RESULT
Allocation table: <...>
Summarise-first rules: <...>
Safety margin: <...>
Drop order: <...>
```

## Honesty rules

- Token counts are planning estimates unless the user supplies measured counts.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 128k context. Instructions 4k, memory 20k, tools return up to 60k, history grows fast.

Output:

```
AGENT CONTEXT WINDOW ALLOCATOR RESULT
Allocation table: Instructions 4k; memory capped 20k; tool outputs capped 40k; history 40k; reply reserve 16k; margin 8k
Summarise-first rules: Tool outputs over 10k get summarised before entering context
Safety margin: 16k reserved for reply plus 8k margin
Drop order: Drop oldest history first, then old tool outputs; never drop instructions or current task
```
