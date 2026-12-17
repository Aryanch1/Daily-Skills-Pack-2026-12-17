---
name: Message Agent Command Menu Designer
description: "Designs the command menu for a message-first personal agent: short commands, examples, and confirm-before-act rules."
author: Aryanmouli Cherupalli
---

# Message Agent Command Menu Designer

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Designs the command menu for a message-first personal agent: short commands, examples, and confirm-before-act rules.

## How to trigger this skill

**Command style**

- `/message-agent-command-menu-designer`
- `/message-agent-command-menu-designer` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Message Agent Command Menu Designer for this"
- "Designs the command menu for a message-first personal agent: short commands, examples, and confirm-before-act rules."
- "Run /message-agent-command-menu-designer on my details"

**Help style** - hear what this skill does without running it:

- `/message-agent-command-menu-designer help`
- "What does /message-agent-command-menu-designer do?"
- "Explain the Message Agent Command Menu Designer skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks you want by message
2. tasks that must confirm first
3. channel: WhatsApp, Telegram, SMS, or similar

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group tasks into check, do, and schedule commands.
2. Write each command in 2-4 words with an example.
3. Mark confirm-first commands with the exact confirm text.
4. Add a help command listing the menu.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MESSAGE AGENT COMMAND MENU DESIGNER RESULT
Command menu: <...>
Examples: <...>
Confirm-first list: <...>
Help text: <...>
```

## Honesty rules

- Never design commands that move money or delete data without a confirm step.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: check calendar, add reminder, draft email, book cab. Booking must confirm price first.

Output:

```
MESSAGE AGENT COMMAND MENU DESIGNER RESULT
Command menu: Check: today, free slots. Do: remind me, draft reply. Schedule: book cab, move meeting
Examples: Example: remind me 6pm call mom. Example: draft reply to Sam about Friday
Confirm-first list: Book cab and move meeting confirm first: Reply YES to book at the shown price
Help text: Help command returns grouped menu with one example per command
```
