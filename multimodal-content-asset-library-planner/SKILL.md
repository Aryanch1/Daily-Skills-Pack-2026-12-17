---
name: Multimodal Content Asset Library Planner
description: "Plans a reusable library of text, image, audio, and video assets with naming, rights, and reuse rules."
author: Aryanmouli Cherupalli
---

# Multimodal Content Asset Library Planner

Author: Aryanmouli Cherupalli

Theme: Durable Stacks and Multimodal Creator Business

Plans a reusable library of text, image, audio, and video assets with naming, rights, and reuse rules.

## How to trigger this skill

**Command style**

- `/multimodal-content-asset-library-planner`
- `/multimodal-content-asset-library-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Multimodal Content Asset Library Planner for this"
- "Plans a reusable library of text, image, audio, and video assets with naming, rights, and reuse rules."
- "Run /multimodal-content-asset-library-planner on my details"

**Help style** - hear what this skill does without running it:

- `/multimodal-content-asset-library-planner help`
- "What does /multimodal-content-asset-library-planner do?"
- "Explain the Multimodal Content Asset Library Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. asset types you create
2. platforms you reuse across
3. rights limits on assets

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define folders or tags by topic and format.
2. Set naming rule with date, topic, format, rights.
3. Mark assets safe to reuse versus one-time licensed.
4. Add monthly prune of stale assets.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MULTIMODAL CONTENT ASSET LIBRARY PLANNER RESULT
Library structure: <...>
Naming rule: <...>
Reuse rights marks: <...>
Prune rhythm: <...>
```

## Honesty rules

- Licensed assets must carry their limits in the name or tag; never rely on memory.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Assets: reels, thumbnails, voice clips, carousels. Some stock clips single-use licensed.

Output:

```
MULTIMODAL CONTENT ASSET LIBRARY PLANNER RESULT
Library structure: Top level by topic, inside by format: video, image, audio, text
Naming rule: Name: 2026-12-17_agent-budget_reel_owned.mp4 style with rights suffix
Reuse rights marks: Suffix owned, licensed-single, licensed-multi; single-use never reposted
Prune rhythm: Monthly prune: archive assets older than 6 months with no reuse
```
