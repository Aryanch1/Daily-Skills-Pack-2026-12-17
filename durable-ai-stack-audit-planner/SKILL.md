---
name: Durable AI Stack Audit Planner
description: "Audits an AI stack for durability: single-vendor risks, export paths, cost cliffs, and parts you own outright."
author: Aryanmouli Cherupalli
---

# Durable AI Stack Audit Planner

Author: Aryanmouli Cherupalli

Theme: Durable Stacks and Multimodal Creator Business

Audits an AI stack for durability: single-vendor risks, export paths, cost cliffs, and parts you own outright.

## How to trigger this skill

**Command style**

- `/durable-ai-stack-audit-planner`
- `/durable-ai-stack-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Durable AI Stack Audit Planner for this"
- "Audits an AI stack for durability: single-vendor risks, export paths, cost cliffs, and parts you own outright."
- "Run /durable-ai-stack-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/durable-ai-stack-audit-planner help`
- "What does /durable-ai-stack-audit-planner do?"
- "Explain the Durable AI Stack Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools and models in your stack
2. what each one is critical for
3. monthly cost per tool

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rate each tool replaceable, painful, or trapped.
2. Check export path per tool.
3. Flag cost cliffs: usage pricing that explodes with success.
4. Rank hardening moves by risk removed per effort.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DURABLE AI STACK AUDIT PLANNER RESULT
Durability ratings: <...>
Export check: <...>
Cost cliffs: <...>
Hardening moves: <...>
```

## Honesty rules

- Ratings are judgement from user facts; never present vendor survival odds as known.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Stack: hosted agent builder $49/mo, model API $120/mo, vector DB $25/mo, no exports tested.

Output:

```
DURABLE AI STACK AUDIT PLANNER RESULT
Durability ratings: Agent builder: trapped. Model API: replaceable. Vector DB: painful
Export check: No exports tested: test agent builder and vector DB exports this week
Cost cliffs: Model API cost doubles if users double; add caching and cheaper routing
Hardening moves: 1 Export prompts to own repo. 2 Cache repeat answers. 3 Document rebuild steps
```
