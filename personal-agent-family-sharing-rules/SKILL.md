---
name: Personal Agent Family Sharing Rules
description: "Writes sharing rules when a family shares one personal agent: private zones, shared lists, and who sees what."
author: Aryanmouli Cherupalli
---

# Personal Agent Family Sharing Rules

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Writes sharing rules when a family shares one personal agent: private zones, shared lists, and who sees what.

## How to trigger this skill

**Command style**

- `/personal-agent-family-sharing-rules`
- `/personal-agent-family-sharing-rules` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Personal Agent Family Sharing Rules for this"
- "Writes sharing rules when a family shares one personal agent: private zones, shared lists, and who sees what."
- "Run /personal-agent-family-sharing-rules on my details"

**Help style** - hear what this skill does without running it:

- `/personal-agent-family-sharing-rules help`
- "What does /personal-agent-family-sharing-rules do?"
- "Explain the Personal Agent Family Sharing Rules skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. family members and ages
2. shared versus private data
3. tasks children may request

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Draw private zones per person.
2. List shared spaces: lists, calendar, reminders.
3. Set child request limits and parent approval.
4. Write the who-saw-what log the family can check.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PERSONAL AGENT FAMILY SHARING RULES RESULT
Private zones: <...>
Shared spaces: <...>
Child limits: <...>
Visibility log: <...>
```

## Honesty rules

- A shared agent must never reveal one member private items to another, even when asked nicely.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two parents, teen 15, child 9. Shared grocery list and family calendar. Parents keep private notes.

Output:

```
PERSONAL AGENT FAMILY SHARING RULES RESULT
Private zones: Each parent private notes and messages; teen private journal; child no private zone yet
Shared spaces: Grocery list, family calendar, home reminders shared to all
Child limits: Child may add to grocery list and set own reminders; purchases need parent approval
Visibility log: Log shows who added or changed shared items; private zones never appear in log
```
