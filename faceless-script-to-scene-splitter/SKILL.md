---
name: Faceless Script To Scene Splitter
description: "Splits a faceless video script into scenes with visual type, on-screen text, and timing per line."
author: Aryanmouli Cherupalli
---

# Faceless Script To Scene Splitter

Author: Aryanmouli Cherupalli

Theme: AI Video Generation and Faceless Automation

Splits a faceless video script into scenes with visual type, on-screen text, and timing per line.

## How to trigger this skill

**Command style**

- `/faceless-script-to-scene-splitter`
- `/faceless-script-to-scene-splitter` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Faceless Script To Scene Splitter for this"
- "Splits a faceless video script into scenes with visual type, on-screen text, and timing per line."
- "Run /faceless-script-to-scene-splitter on my details"

**Help style** - hear what this skill does without running it:

- `/faceless-script-to-scene-splitter help`
- "What does /faceless-script-to-scene-splitter do?"
- "Explain the Faceless Script To Scene Splitter skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. full script or outline
2. target length
3. visuals you have: stock, AI clips, screen recordings

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split script at idea changes, not fixed seconds.
2. Assign visual type per scene from what user has.
3. Write on-screen text shorter than the spoken line.
4. Time each scene from word count.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FACELESS SCRIPT TO SCENE SPLITTER RESULT
Scene table: <...>
Visual assignments: <...>
On-screen text: <...>
Total timing: <...>
```

## Honesty rules

- Never assign visuals the user does not have rights to use.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Script about 3 phone settings that save battery, 45 seconds, stock clips and screen recordings available.

Output:

```
FACELESS SCRIPT TO SCENE SPLITTER RESULT
Scene table: Scene 1 hook 0-5s; scenes 2-4 one setting each; scene 5 recap and save CTA
Visual assignments: Hook stock phone clip; settings as screen recordings; recap as text card
On-screen text: Setting names only on screen, spoken line carries the detail
Total timing: About 45 seconds at normal pace; trim scene 3 line by 8 words to fit
```
