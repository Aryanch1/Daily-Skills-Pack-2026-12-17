---
name: Offline Agent Sync Planner
description: "Plans how an on-device or offline agent syncs when back online: conflict rules, queue order, and data that never leaves the device."
author: Aryanmouli Cherupalli
---

# Offline Agent Sync Planner

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Plans how an on-device or offline agent syncs when back online: conflict rules, queue order, and data that never leaves the device.

## How to trigger this skill

**Command style**

- `/offline-agent-sync-planner`
- `/offline-agent-sync-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Offline Agent Sync Planner for this"
- "Plans how an on-device or offline agent syncs when back online: conflict rules, queue order, and data that never leaves the device."
- "Run /offline-agent-sync-planner on my details"

**Help style** - hear what this skill does without running it:

- `/offline-agent-sync-planner help`
- "What does /offline-agent-sync-planner do?"
- "Explain the Offline Agent Sync Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks the agent does offline
2. data types involved
3. devices that must agree

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort data into device-only, sync-later, sync-now.
2. Write conflict rule per data type: newest wins or ask.
3. Order the sync queue so approvals go first.
4. Name what happens if sync fails halfway.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OFFLINE AGENT SYNC PLANNER RESULT
Data sync classes: <...>
Conflict rules: <...>
Sync queue order: <...>
Failure behaviour: <...>
```

## Honesty rules

- Device-only data must be named explicitly; never assume everything may upload.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notes app agent on phone and laptop. Private journal entries, shared shopping list, reminders.

Output:

```
OFFLINE AGENT SYNC PLANNER RESULT
Data sync classes: Journal: device-only. Shopping list: sync-later. Reminders: sync-now when online
Conflict rules: Shopping list newest wins per item; reminders ask if times conflict
Sync queue order: Approvals and reminders first, then list, journal never enters queue
Failure behaviour: Half-synced state shows pending badge; nothing marked done until confirmed
```
