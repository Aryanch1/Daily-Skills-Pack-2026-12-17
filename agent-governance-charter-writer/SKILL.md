---
name: Agent Governance Charter Writer
description: "Writes a one-page governance charter for an agent fleet: owners, limits, audit rhythm, and shutdown authority."
author: Aryanmouli Cherupalli
---

# Agent Governance Charter Writer

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Writes a one-page governance charter for an agent fleet: owners, limits, audit rhythm, and shutdown authority.

## How to trigger this skill

**Command style**

- `/agent-governance-charter-writer`
- `/agent-governance-charter-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Governance Charter Writer for this"
- "Writes a one-page governance charter for an agent fleet: owners, limits, audit rhythm, and shutdown authority."
- "Run /agent-governance-charter-writer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-governance-charter-writer help`
- "What does /agent-governance-charter-writer do?"
- "Explain the Agent Governance Charter Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agents in the fleet and their jobs
2. who owns each agent
3. limits and risks you care about

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name an owner and a backup per agent.
2. Set fleet-wide limits: spend, sends, deletes.
3. Set audit rhythm and what each audit checks.
4. Name who can shut the fleet down and how.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT GOVERNANCE CHARTER WRITER RESULT
Owners table: <...>
Fleet limits: <...>
Audit rhythm: <...>
Shutdown authority: <...>
```

## Honesty rules

- A charter guides people; never claim it enforces anything by itself.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agents: research, support drafts, invoice reminders. I own all; my partner is backup.

Output:

```
AGENT GOVERNANCE CHARTER WRITER RESULT
Owners table: Research, support, invoices: owner Aryan; backup partner for all three
Fleet limits: Fleet spend cap $250/month; no agent deletes; sends need approval over 5/day
Audit rhythm: Weekly spend check; monthly memory and access audit; quarterly kill-switch drill
Shutdown authority: Owner or backup can pause all agents; pause steps listed in the charter appendix
```
