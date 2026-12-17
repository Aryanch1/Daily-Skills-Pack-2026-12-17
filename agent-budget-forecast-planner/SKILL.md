---
name: Agent Budget Forecast Planner
description: "Forecasts an agent fleet budget for the month from task volumes, unit costs, and retry rates, with warning thresholds."
author: Aryanmouli Cherupalli
---

# Agent Budget Forecast Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Forecasts an agent fleet budget for the month from task volumes, unit costs, and retry rates, with warning thresholds.

## How to trigger this skill

**Command style**

- `/agent-budget-forecast-planner`
- `/agent-budget-forecast-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Budget Forecast Planner for this"
- "Forecasts an agent fleet budget for the month from task volumes, unit costs, and retry rates, with warning thresholds."
- "Run /agent-budget-forecast-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-budget-forecast-planner help`
- "What does /agent-budget-forecast-planner do?"
- "Explain the Agent Budget Forecast Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. expected task volume per agent
2. cost per task
3. typical retry or failure rate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Multiply volume by unit cost per agent.
2. Add retry overhead using the rate given.
3. Set warning thresholds at 50, 80, and 100 percent of budget.
4. Name the first cost lever to pull if forecast exceeds budget.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT BUDGET FORECAST PLANNER RESULT
Forecast by agent: <...>
Retry overhead: <...>
Warning thresholds: <...>
First cost lever: <...>
```

## Honesty rules

- Show arithmetic for every total; a forecast is not a guarantee of the final bill.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Research agent 300 tasks at $0.40, retry rate 20%. Support agent 1000 tasks at $0.05, retry 10%. Budget $200.

Output:

```
AGENT BUDGET FORECAST PLANNER RESULT
Forecast by agent: Research: 300 x $0.40 = $120; Support: 1000 x $0.05 = $50; subtotal $170
Retry overhead: Research retries add $24; support retries add $5; forecast total $199
Warning thresholds: Warn at $100, $160, and $200; pause non-urgent research at $200
First cost lever: Route simple research summaries to a cheaper model before cutting support
```
