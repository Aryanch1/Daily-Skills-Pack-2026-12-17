---
name: Agent Memory Retention Policy Writer
description: "Writes retention rules for what an agent may remember, for how long, and what must auto-expire or need re-consent."
author: Aryanmouli Cherupalli
---

# Agent Memory Retention Policy Writer

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Writes retention rules for what an agent may remember, for how long, and what must auto-expire or need re-consent.

## How to trigger this skill

**Command style**

- `/agent-memory-retention-policy-writer`
- `/agent-memory-retention-policy-writer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Retention Policy Writer for this"
- "Writes retention rules for what an agent may remember, for how long, and what must auto-expire or need re-consent."
- "Run /agent-memory-retention-policy-writer on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-retention-policy-writer help`
- "What does /agent-memory-retention-policy-writer do?"
- "Explain the Agent Memory Retention Policy Writer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. types of memory the agent stores
2. sensitivity of each type
3. how long each type stays useful

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort memories into never-store, session-only, dated, and long-term buckets.
2. Assign an expiry and review date to every dated bucket.
3. Mark memories needing fresh consent before reuse.
4. Define deletion proof: what the user sees when memory is removed.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY RETENTION POLICY WRITER RESULT
Retention table: <...>
Never-store list: <...>
Re-consent triggers: <...>
Deletion proof: <...>
```

## Honesty rules

- Never claim deletion happened in a real system; this writes the policy the owner must implement.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent remembers order IDs, addresses, health notes, tone preference.

Output:

```
AGENT MEMORY RETENTION POLICY WRITER RESULT
Retention table: Order IDs: 90 days; Address: session-only unless saved by user; Tone preference: long-term
Never-store list: Health notes: never-store
Re-consent triggers: Reusing an old address after 30 days; any memory older than its expiry
Deletion proof: User gets a list of deleted items with date and bucket
```
