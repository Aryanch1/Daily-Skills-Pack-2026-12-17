---
name: Agent Spend Per Outcome Tracker
description: "Tracks agent spend per real outcome, like cost per resolved ticket or booked meeting, not just cost per call."
author: Aryanmouli Cherupalli
---

# Agent Spend Per Outcome Tracker

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Tracks agent spend per real outcome, like cost per resolved ticket or booked meeting, not just cost per call.

## How to trigger this skill

**Command style**

- `/agent-spend-per-outcome-tracker`
- `/agent-spend-per-outcome-tracker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Spend Per Outcome Tracker for this"
- "Tracks agent spend per real outcome, like cost per resolved ticket or booked meeting, not just cost per call."
- "Run /agent-spend-per-outcome-tracker on my details"

**Help style** - hear what this skill does without running it:

- `/agent-spend-per-outcome-tracker help`
- "What does /agent-spend-per-outcome-tracker do?"
- "Explain the Agent Spend Per Outcome Tracker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent spend for the period
2. outcomes achieved
3. outcome definition you trust

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Divide spend by outcomes for the headline unit cost.
2. Split spend into productive, retry, and wasted buckets.
3. Compare against the human or previous-period cost given.
4. Name one change that lowers cost per outcome, not just calls.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SPEND PER OUTCOME TRACKER RESULT
Cost per outcome: <...>
Spend buckets: <...>
Comparison: <...>
Best cost lever: <...>
```

## Honesty rules

- If outcomes are self-reported by the agent, say so and suggest a human-checked sample.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Spent $340 in a month. Agent claims 170 tickets resolved; human spot-check confirmed 150.

Output:

```
AGENT SPEND PER OUTCOME TRACKER RESULT
Cost per outcome: $340 / 150 confirmed = $2.27 per resolved ticket (agent-claimed figure would be $2.00)
Spend buckets: Productive $260; retries $50; abandoned runs $30
Comparison: Previous human-only cost given as $6 per ticket; agent route is cheaper even after retries
Best cost lever: Cut abandoned runs with a task time limit; saves about $30 with no outcome loss
```
