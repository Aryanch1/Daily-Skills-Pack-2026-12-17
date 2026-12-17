---
name: Personal Agent Weekend Mode Planner
description: "Sets a weekend mode for a personal agent: work tasks paused, family and rest protected, Monday catch-up prepared."
author: Aryanmouli Cherupalli
---

# Personal Agent Weekend Mode Planner

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Sets a weekend mode for a personal agent: work tasks paused, family and rest protected, Monday catch-up prepared.

## How to trigger this skill

**Command style**

- `/personal-agent-weekend-mode-planner`
- `/personal-agent-weekend-mode-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Personal Agent Weekend Mode Planner for this"
- "Sets a weekend mode for a personal agent: work tasks paused, family and rest protected, Monday catch-up prepared."
- "Run /personal-agent-weekend-mode-planner on my details"

**Help style** - hear what this skill does without running it:

- `/personal-agent-weekend-mode-planner help`
- "What does /personal-agent-weekend-mode-planner do?"
- "Explain the Personal Agent Weekend Mode Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. work tasks the agent usually runs
2. weekend priorities
3. Monday start needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pause or queue work tasks with Friday cutoff.
2. Protect rest blocks and family time in calendar rules.
3. Allow only named weekend exceptions.
4. Prepare Monday catch-up brief Sunday evening.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PERSONAL AGENT WEEKEND MODE PLANNER RESULT
Paused and queued list: <...>
Protected blocks: <...>
Weekend exceptions: <...>
Monday brief plan: <...>
```

## Honesty rules

- Weekend mode must be easy to override for real emergencies; never lock the owner out.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent runs job alerts, inbox triage, invoice reminders. Weekends for family. Monday 9am team standup.

Output:

```
PERSONAL AGENT WEEKEND MODE PLANNER RESULT
Paused and queued list: Job alerts and invoice reminders pause Friday 7pm; inbox triage queues without notifying
Protected blocks: Saturday family block and Sunday morning rest protected from scheduling
Weekend exceptions: Exceptions: family messages and true emergencies only
Monday brief plan: Sunday 8pm brief: queued items count, Monday standup notes, top 3 priorities
```
