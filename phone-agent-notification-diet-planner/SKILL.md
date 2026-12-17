---
name: Phone Agent Notification Diet Planner
description: "Puts a phone agent on a notification diet: what interrupts, what batches into a digest, and quiet hours."
author: Aryanmouli Cherupalli
---

# Phone Agent Notification Diet Planner

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Puts a phone agent on a notification diet: what interrupts, what batches into a digest, and quiet hours.

## How to trigger this skill

**Command style**

- `/phone-agent-notification-diet-planner`
- `/phone-agent-notification-diet-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Phone Agent Notification Diet Planner for this"
- "Puts a phone agent on a notification diet: what interrupts, what batches into a digest, and quiet hours."
- "Run /phone-agent-notification-diet-planner on my details"

**Help style** - hear what this skill does without running it:

- `/phone-agent-notification-diet-planner help`
- "What does /phone-agent-notification-diet-planner do?"
- "Explain the Phone Agent Notification Diet Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. notifications you get now
2. what truly cannot wait
3. your quiet hours

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort notifications into interrupt, digest, silent-log.
2. Set digest times and format.
3. Protect quiet hours with named exceptions.
4. Review rule: any interrupt not acted on twice gets demoted.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PHONE AGENT NOTIFICATION DIET PLANNER RESULT
Notification tiers: <...>
Digest plan: <...>
Quiet hours: <...>
Demotion rule: <...>
```

## Honesty rules

- Emergency contacts and safety alerts always interrupt; never diet those away.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notifications: news, app promos, agent approvals, family messages, delivery updates. Quiet 11pm-7am.

Output:

```
PHONE AGENT NOTIFICATION DIET PLANNER RESULT
Notification tiers: Interrupt: family, approvals over $50. Digest: deliveries, agent summaries. Silent: news, promos
Digest plan: Digest at 8am and 6pm, one screen, grouped by type
Quiet hours: Quiet 11pm-7am; exceptions family calls and safety alerts only
Demotion rule: Two ignored interrupts in a week moves that type to digest
```
