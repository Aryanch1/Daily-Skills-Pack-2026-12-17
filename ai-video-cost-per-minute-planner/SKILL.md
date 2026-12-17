---
name: AI Video Cost Per Minute Planner
description: "Plans AI video cost per finished minute: generations, retries, voice, captions, and editing time."
author: Aryanmouli Cherupalli
---

# AI Video Cost Per Minute Planner

Author: Aryanmouli Cherupalli

Theme: AI Video Generation and Faceless Automation

Plans AI video cost per finished minute: generations, retries, voice, captions, and editing time.

## How to trigger this skill

**Command style**

- `/ai-video-cost-per-minute-planner`
- `/ai-video-cost-per-minute-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Video Cost Per Minute Planner for this"
- "Plans AI video cost per finished minute: generations, retries, voice, captions, and editing time."
- "Run /ai-video-cost-per-minute-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-cost-per-minute-planner help`
- "What does /ai-video-cost-per-minute-planner do?"
- "Explain the AI Video Cost Per Minute Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. clip price and length
2. expected retry rate
3. voice and caption tool costs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cost one finished minute including retries.
2. Add voice, captions, and music per minute.
3. Compare against filming or stock for the same minute.
4. Name the biggest cost saver that keeps quality.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO COST PER MINUTE PLANNER RESULT
Cost per finished minute: <...>
Retry cost: <...>
Comparison: <...>
Best saver: <...>
```

## Honesty rules

- Use only prices the user gives; label every estimate as an estimate.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Clips $0.50 per 5 seconds, retry rate 50%. Voice and captions $2 per video of 1 minute.

Output:

```
AI VIDEO COST PER MINUTE PLANNER RESULT
Cost per finished minute: 12 clips x $0.50 = $6 base; with 50% retries $9; plus $2 voice/captions = $11 per finished minute
Retry cost: Retries add $3 of the $11
Comparison: Stock plus voice estimated by user at $4/minute; AI wins only where custom scenes matter
Best saver: Use stock for generic shots, generate only hero scenes; target under $7/minute
```
