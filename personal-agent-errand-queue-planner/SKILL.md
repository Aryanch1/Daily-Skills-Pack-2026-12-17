---
name: Personal Agent Errand Queue Planner
description: "Plans a personal agent errand queue: priority order, time windows, dependencies, and what waits for your approval."
author: Aryanmouli Cherupalli
---

# Personal Agent Errand Queue Planner

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Plans a personal agent errand queue: priority order, time windows, dependencies, and what waits for your approval.

## How to trigger this skill

**Command style**

- `/personal-agent-errand-queue-planner`
- `/personal-agent-errand-queue-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Personal Agent Errand Queue Planner for this"
- "Plans a personal agent errand queue: priority order, time windows, dependencies, and what waits for your approval."
- "Run /personal-agent-errand-queue-planner on my details"

**Help style** - hear what this skill does without running it:

- `/personal-agent-errand-queue-planner help`
- "What does /personal-agent-errand-queue-planner do?"
- "Explain the Personal Agent Errand Queue Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. errands list
2. deadlines and time windows
3. errands needing approval before acting

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort errands by deadline then dependency.
2. Batch errands that share a trip, call, or login.
3. Mark approval-gated errands and what approval shows.
4. Write the end-of-day queue report format.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PERSONAL AGENT ERRAND QUEUE PLANNER RESULT
Ordered queue: <...>
Batches: <...>
Approval gates: <...>
Daily report format: <...>
```

## Honesty rules

- Never queue payments or bookings as auto-approved unless the user set a cap in writing.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Errands: refill prescription, book dentist, compare phone plans, order groceries under $60.

Output:

```
PERSONAL AGENT ERRAND QUEUE PLANNER RESULT
Ordered queue: 1 Dentist booking (window today), 2 prescription refill, 3 groceries, 4 phone plan comparison
Batches: Prescription and groceries batch into one pharmacy-plus-store trip plan
Approval gates: Groceries auto only under $60 cap; dentist time needs approval tap
Daily report format: Done / waiting approval / blocked with reason, one line each
```
