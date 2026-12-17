---
name: AI Video Prompt Shot Board Builder
description: "Turns a video idea into a shot board of generation prompts: shot size, subject, motion, light, and duration per clip."
author: Aryanmouli Cherupalli
---

# AI Video Prompt Shot Board Builder

Author: Aryanmouli Cherupalli

Theme: AI Video Generation and Faceless Automation

Turns a video idea into a shot board of generation prompts: shot size, subject, motion, light, and duration per clip.

## How to trigger this skill

**Command style**

- `/ai-video-prompt-shot-board-builder`
- `/ai-video-prompt-shot-board-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Video Prompt Shot Board Builder for this"
- "Turns a video idea into a shot board of generation prompts: shot size, subject, motion, light, and duration per clip."
- "Run /ai-video-prompt-shot-board-builder on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-prompt-shot-board-builder help`
- "What does /ai-video-prompt-shot-board-builder do?"
- "Explain the AI Video Prompt Shot Board Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. video idea and length
2. visual style references in words
3. number of clips you can afford to generate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the idea into beats that each fit one clip.
2. Write each prompt with subject, action, camera, and light.
3. Keep character and palette words identical across prompts.
4. Mark which shots can be stock or stills to save generations.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO PROMPT SHOT BOARD BUILDER RESULT
Shot board table: <...>
Consistency words: <...>
Save-generation swaps: <...>
Generation order: <...>
```

## Honesty rules

- Never promise a generator will match the prompt exactly; plan a retry budget per hero shot.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 30 second ad for a budgeting app. Style: warm morning light, teal accents. Budget 6 clips.

Output:

```
AI VIDEO PROMPT SHOT BOARD BUILDER RESULT
Shot board table: 6 shots x 5s: wake up, phone alert, app dashboard, coffee saved, chart rising, logo end card
Consistency words: Same words every prompt: young freelancer, teal hoodie, warm morning window light
Save-generation swaps: Chart shot can be a screen recording; end card is a still; saves 2 generations
Generation order: Generate hero shots 1 and 3 first; fill gaps after seeing the character look
```
