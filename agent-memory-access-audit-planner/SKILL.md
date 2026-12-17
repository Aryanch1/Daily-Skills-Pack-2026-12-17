---
name: Agent Memory Access Audit Planner
description: "Plans an audit of who and what can read an agent memory store, with least-access fixes per reader."
author: Aryanmouli Cherupalli
---

# Agent Memory Access Audit Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Plans an audit of who and what can read an agent memory store, with least-access fixes per reader.

## How to trigger this skill

**Command style**

- `/agent-memory-access-audit-planner`
- `/agent-memory-access-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Access Audit Planner for this"
- "Plans an audit of who and what can read an agent memory store, with least-access fixes per reader."
- "Run /agent-memory-access-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-access-audit-planner help`
- "What does /agent-memory-access-audit-planner do?"
- "Explain the Agent Memory Access Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. who or what can read the memory store
2. what each reader actually needs
3. sensitive memory categories

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every reader: people, agents, tools, integrations.
2. Compare each reader access against actual need.
3. Flag readers with broad access to sensitive categories.
4. Write the fix: narrow, expire, or remove per reader.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY ACCESS AUDIT PLANNER RESULT
Reader access table: <...>
Over-access flags: <...>
Fix per reader: <...>
Re-audit date: <...>
```

## Honesty rules

- Never ask for real credentials or memory contents; audit access shape only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Readers: me, support agent, analytics tool, old contractor login. Memory holds addresses and order history.

Output:

```
AGENT MEMORY ACCESS AUDIT PLANNER RESULT
Reader access table: Owner: full; Support agent: orders only; Analytics: counts only; Contractor: none needed
Over-access flags: Analytics tool can read addresses it never uses; contractor login still active
Fix per reader: Analytics: aggregated export only. Contractor: remove login today
Re-audit date: Re-audit in 30 days and after any team change
```
