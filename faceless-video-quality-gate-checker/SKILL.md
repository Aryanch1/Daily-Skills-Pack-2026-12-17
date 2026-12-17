---
name: Faceless Video Quality Gate Checker
description: "Runs a pre-publish quality gate on faceless AI videos: hook, captions, claims, audio, and platform labels."
author: Aryanmouli Cherupalli
---

# Faceless Video Quality Gate Checker

Author: Aryanmouli Cherupalli

Theme: AI Video Generation and Faceless Automation

Runs a pre-publish quality gate on faceless AI videos: hook, captions, claims, audio, and platform labels.

## How to trigger this skill

**Command style**

- `/faceless-video-quality-gate-checker`
- `/faceless-video-quality-gate-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Faceless Video Quality Gate Checker for this"
- "Runs a pre-publish quality gate on faceless AI videos: hook, captions, claims, audio, and platform labels."
- "Run /faceless-video-quality-gate-checker on my details"

**Help style** - hear what this skill does without running it:

- `/faceless-video-quality-gate-checker help`
- "What does /faceless-video-quality-gate-checker do?"
- "Explain the Faceless Video Quality Gate Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. video topic and script
2. claims made in the video
3. platform you will post on

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check first 3 seconds promise matches the payoff.
2. Check captions readable and synced at phone size.
3. Verify every claim against its source or soften it.
4. Confirm AI labels and rights for voice, music, clips.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FACELESS VIDEO QUALITY GATE CHECKER RESULT
Gate results: <...>
Claim fixes: <...>
Caption fixes: <...>
Publish or hold decision: <...>
```

## Honesty rules

- Hold the video if a claim cannot be sourced; never wave through invented statistics.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Video claims a budgeting trick saves $300 a month for everyone. Captions small. AI voice unlabelled.

Output:

```
FACELESS VIDEO QUALITY GATE CHECKER RESULT
Gate results: Hook pass; captions fail (too small); claims fail; label fail
Claim fixes: Change to: saved me $300 in my test month; show the two bills on screen
Caption fixes: Larger bold captions, 3 words at a time, above the button zone
Publish or hold decision: HOLD until claim softened, captions fixed, AI voice label added
```
