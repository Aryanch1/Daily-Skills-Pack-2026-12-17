---
name: AI Video Character Consistency Bible
description: "Writes a character bible for AI video series: face, hair, outfit, props, and prompt phrases that keep the character stable."
author: Aryanmouli Cherupalli
---

# AI Video Character Consistency Bible

Author: Aryanmouli Cherupalli

Theme: AI Video Generation and Faceless Automation

Writes a character bible for AI video series: face, hair, outfit, props, and prompt phrases that keep the character stable.

## How to trigger this skill

**Command style**

- `/ai-video-character-consistency-bible`
- `/ai-video-character-consistency-bible` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Video Character Consistency Bible for this"
- "Writes a character bible for AI video series: face, hair, outfit, props, and prompt phrases that keep the character stable."
- "Run /ai-video-character-consistency-bible on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-character-consistency-bible help`
- "What does /ai-video-character-consistency-bible do?"
- "Explain the AI Video Character Consistency Bible skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. character description
2. series setting
3. things that must never change

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Fix face, hair, age, and build in exact repeatable words.
2. Fix signature outfit and one prop.
3. Write negative prompts for common drift.
4. Add a per-episode check against the bible.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO CHARACTER CONSISTENCY BIBLE RESULT
Character bible: <...>
Signature outfit and prop: <...>
Negative prompts: <...>
Episode check: <...>
```

## Honesty rules

- A bible reduces drift; never guarantee identical faces across generators or episodes.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Series: a young gardener teaching balcony plants. Must keep same green cap.

Output:

```
AI VIDEO CHARACTER CONSISTENCY BIBLE RESULT
Character bible: Woman, late 20s, warm brown skin, black ponytail, friendly smile, same face every episode
Signature outfit and prop: Green cap, cream shirt, terracotta pot as signature prop
Negative prompts: Negative: different person, short hair, no cap, cartoon style
Episode check: Check cap, ponytail, and pot in first frame of every clip before editing
```
