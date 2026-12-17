---
name: Agent Memory Export Packager
description: "Packages an agent memory export so the owner can move to another tool without losing preferences, facts, and history."
author: Aryanmouli Cherupalli
---

# Agent Memory Export Packager

Author: Aryanmouli Cherupalli

Theme: Agent Memory Governance Routing and Budgets

Packages an agent memory export so the owner can move to another tool without losing preferences, facts, and history.

## How to trigger this skill

**Command style**

- `/agent-memory-export-packager`
- `/agent-memory-export-packager` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Export Packager for this"
- "Packages an agent memory export so the owner can move to another tool without losing preferences, facts, and history."
- "Run /agent-memory-export-packager on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-export-packager help`
- "What does /agent-memory-export-packager do?"
- "Explain the Agent Memory Export Packager skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the current tool stores
2. destination tool or plain files
3. memories you refuse to move

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Inventory memory by category with counts.
2. Choose portable formats: plain text or JSON per category.
3. Exclude refused and expired memories explicitly.
4. Write import steps and a spot-check list for the new home.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY EXPORT PACKAGER RESULT
Export inventory: <...>
Formats per category: <...>
Excluded list: <...>
Import and spot-check steps: <...>
```

## Honesty rules

- Never include secrets or passwords in an export package; flag them for a password manager instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tool stores 40 preferences, 120 project facts, chat history, and 3 API keys I pasted once.

Output:

```
AGENT MEMORY EXPORT PACKAGER RESULT
Export inventory: Preferences 40; project facts 120; chat history summarised by month
Formats per category: Preferences and facts as JSON plus readable text; history as monthly summaries
Excluded list: 3 pasted API keys excluded: rotate them, store in a password manager, never export
Import and spot-check steps: Import facts first, then preferences; spot-check 10 random facts against the old tool
```
