---
name: Agent Routing Fallback Ladder
description: "Designs the fallback ladder when an agent primary model or tool is down, slow, or refusing, step by step."
author: Aryanmouli Cherupalli
---

# Agent Routing Fallback Ladder

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Designs the fallback ladder when an agent primary model or tool is down, slow, or refusing, step by step.

## How to trigger this skill

**Command style**

- `/agent-routing-fallback-ladder`
- `/agent-routing-fallback-ladder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Routing Fallback Ladder for this"
- "Designs the fallback ladder when an agent primary model or tool is down, slow, or refusing, step by step."
- "Run /agent-routing-fallback-ladder on my details"

**Help style** - hear what this skill does without running it:

- `/agent-routing-fallback-ladder help`
- "What does /agent-routing-fallback-ladder do?"
- "Explain the Agent Routing Fallback Ladder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. primary model or tool per task
2. acceptable substitutes
3. tasks that must wait rather than degrade

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Order substitutes by quality drop and cost.
2. Set timeout and error triggers for each step down.
3. Mark wait-dont-degrade tasks clearly.
4. Write the user-facing message for each fallback level.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT ROUTING FALLBACK LADDER RESULT
Fallback ladder: <...>
Step-down triggers: <...>
Wait-dont-degrade list: <...>
User messages: <...>
```

## Honesty rules

- Never present a degraded fallback answer as if it came from the primary route.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Primary large model for support drafts; small model available; refunds must stay accurate.

Output:

```
AGENT ROUTING FALLBACK LADDER RESULT
Fallback ladder: 1 Large model; 2 small model with template for drafts; 3 human queue
Step-down triggers: Step down after 2 timeouts or 30 seconds; step back up after 10 clean minutes
Wait-dont-degrade list: Refund decisions wait for primary or human, never small model alone
User messages: Level 2: Drafts may be simpler today. Level 3: A human will reply within one business day
```
