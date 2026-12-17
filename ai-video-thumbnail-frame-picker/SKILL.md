---
name: AI Video Thumbnail Frame Picker
description: "Picks the strongest thumbnail frame or generated still: expression, contrast, three-word text, and mobile readability."
author: Aryanmouli Cherupalli
---

# AI Video Thumbnail Frame Picker

Author: Aryanmouli Cherupalli

Theme: AI Video Generation and Faceless Automation

Picks the strongest thumbnail frame or generated still: expression, contrast, three-word text, and mobile readability.

## How to trigger this skill

**Command style**

- `/ai-video-thumbnail-frame-picker`
- `/ai-video-thumbnail-frame-picker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Video Thumbnail Frame Picker for this"
- "Picks the strongest thumbnail frame or generated still: expression, contrast, three-word text, and mobile readability."
- "Run /ai-video-thumbnail-frame-picker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-video-thumbnail-frame-picker help`
- "What does /ai-video-thumbnail-frame-picker do?"
- "Explain the AI Video Thumbnail Frame Picker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. video topic and payoff
2. candidate frames described
3. channel style

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score frames on expression, contrast, and curiosity.
2. Write thumbnail text of three words or fewer.
3. Check readability at small phone size.
4. Pick winner and one backup with reasons.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI VIDEO THUMBNAIL FRAME PICKER RESULT
Frame scores: <...>
Thumbnail text: <...>
Mobile check: <...>
Winner and backup: <...>
```

## Honesty rules

- Thumbnail must match video content; never plan clickbait the video does not pay off.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Video: I automated my invoices. Frames: laptop smile, shocked face at bill, plain dashboard.

Output:

```
AI VIDEO THUMBNAIL FRAME PICKER RESULT
Frame scores: Shocked face at bill: expression 9, contrast 8. Laptop smile 6/6. Dashboard 3/5
Thumbnail text: Text: INVOICES ON AUTOPILOT (2 words plus subject)
Mobile check: Shocked frame readable at small size; dashboard text unreadable
Winner and backup: Winner shocked frame; backup laptop smile for a calmer A/B test
```
