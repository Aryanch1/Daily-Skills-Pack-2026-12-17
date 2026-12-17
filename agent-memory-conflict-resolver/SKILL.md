---
name: Agent Memory Conflict Resolver
description: "Resolves conflicts when an agent remembers two different facts about the same person, project, or preference."
author: Aryanmouli Cherupalli
---

# Agent Memory Conflict Resolver

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Resolves conflicts when an agent remembers two different facts about the same person, project, or preference.

## How to trigger this skill

**Command style**

- `/agent-memory-conflict-resolver`
- `/agent-memory-conflict-resolver` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Conflict Resolver for this"
- "Resolves conflicts when an agent remembers two different facts about the same person, project, or preference."
- "Run /agent-memory-conflict-resolver on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-conflict-resolver help`
- "What does /agent-memory-conflict-resolver do?"
- "Explain the Agent Memory Conflict Resolver skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the conflicting memories with dates
2. source of each memory
3. which source you trust most

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Date-order both facts and name their sources.
2. Decide keep-newer, keep-trusted-source, or ask-user for each conflict.
3. Write the merged memory in one plain sentence.
4. Log what was discarded so the decision can be undone.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY CONFLICT RESOLVER RESULT
Conflict decisions: <...>
Merged memory: <...>
Discarded facts log: <...>
Ask-user list: <...>
```

## Honesty rules

- Never silently overwrite a fact about identity, money, or health; those always go to the ask-user list.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Memory A (Jan): prefers email. Memory B (Dec): prefers WhatsApp, said by user directly.

Output:

```
AGENT MEMORY CONFLICT RESOLVER RESULT
Conflict decisions: Keep B: newer and direct from user beats older inferred preference
Merged memory: Prefers WhatsApp for updates (confirmed Dec)
Discarded facts log: Discarded: prefers email (Jan, inferred from signup form)
Ask-user list: None; no identity, money, or health facts involved
```
