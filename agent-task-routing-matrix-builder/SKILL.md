---
name: Agent Task Routing Matrix Builder
description: "Builds a routing matrix that sends each task type to the cheapest model or agent that can do it reliably."
author: Aryanmouli Cherupalli
---

# Agent Task Routing Matrix Builder

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Builds a routing matrix that sends each task type to the cheapest model or agent that can do it reliably.

## How to trigger this skill

**Command style**

- `/agent-task-routing-matrix-builder`
- `/agent-task-routing-matrix-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Task Routing Matrix Builder for this"
- "Builds a routing matrix that sends each task type to the cheapest model or agent that can do it reliably."
- "Run /agent-task-routing-matrix-builder on my details"

**Help style** - hear what this skill does without running it:

- `/agent-task-routing-matrix-builder help`
- "What does /agent-task-routing-matrix-builder do?"
- "Explain the Agent Task Routing Matrix Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task types and volumes
2. models or agents available with costs
3. quality bar per task type

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank task types by risk and difficulty.
2. Match each type to the cheapest capable model or agent.
3. Set the escalation trigger when the cheap route fails.
4. Estimate monthly cost per route from volume given.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT TASK ROUTING MATRIX BUILDER RESULT
Routing matrix: <...>
Escalation triggers: <...>
Monthly cost estimate: <...>
Never-route-cheap list: <...>
```

## Honesty rules

- Costs are estimates from numbers the user gives; never invent model prices.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: classify 10k tickets, draft replies 2k, refund decisions 200. Small model $0.001/call, large $0.02/call.

Output:

```
AGENT TASK ROUTING MATRIX BUILDER RESULT
Routing matrix: Classify: small model; Draft replies: small with template; Refund decisions: large plus human
Escalation triggers: Draft confidence low or angry customer: escalate to large model
Monthly cost estimate: Classify $10 + drafts $2 + refunds $4 = about $16/month
Never-route-cheap list: Refund decisions and legal threats never go to the small model alone
```
