---
name: Message Agent Receipt Log Designer
description: "Designs receipt logs a message agent sends after acting: what was done, cost, undo path, and proof link or reference."
author: Aryanmouli Cherupalli
---

# Message Agent Receipt Log Designer

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Designs receipt logs a message agent sends after acting: what was done, cost, undo path, and proof link or reference.

## How to trigger this skill

**Command style**

- `/message-agent-receipt-log-designer`
- `/message-agent-receipt-log-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Message Agent Receipt Log Designer for this"
- "Designs receipt logs a message agent sends after acting: what was done, cost, undo path, and proof link or reference."
- "Run /message-agent-receipt-log-designer on my details"

**Help style** - hear what this skill does without running it:

- `/message-agent-receipt-log-designer help`
- "What does /message-agent-receipt-log-designer do?"
- "Explain the Message Agent Receipt Log Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. actions the agent takes
2. what proof each action produces
3. how long receipts should be kept

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define receipt fields per action type.
2. Add cost and undo path to every receipt.
3. Batch small receipts into a daily digest option.
4. Set retention and export format.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MESSAGE AGENT RECEIPT LOG DESIGNER RESULT
Receipt template: <...>
Undo paths: <...>
Digest option: <...>
Retention: <...>
```

## Honesty rules

- A receipt must never claim success before the underlying action confirms.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent books cabs, orders groceries, sends reminder emails. Keep receipts 1 year.

Output:

```
MESSAGE AGENT RECEIPT LOG DESIGNER RESULT
Receipt template: Template: Done: action. When. Cost. Reference. Undo: how and until when
Undo paths: Cab: cancel link until pickup. Groceries: cancel window shown. Email: no undo, follow-up draft offered
Digest option: Receipts under $10 batch into 9pm digest; bigger ones immediate
Retention: Keep 1 year, export monthly as one file for records
```
