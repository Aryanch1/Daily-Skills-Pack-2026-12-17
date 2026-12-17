---
name: AI Answer Competitor Claim Checker
description: "Checks claims AI answers make about competitors versus your product, separating true gaps from AI errors to correct."
author: Aryanmouli Cherupalli
---

# AI Answer Competitor Claim Checker

Author: Aryanmouli Cherupalli

Theme: AI Answer Brand Visibility and Influencer Campaign Agents

Checks claims AI answers make about competitors versus your product, separating true gaps from AI errors to correct.

## How to trigger this skill

**Command style**

- `/ai-answer-competitor-claim-checker`
- `/ai-answer-competitor-claim-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Answer Competitor Claim Checker for this"
- "Checks claims AI answers make about competitors versus your product, separating true gaps from AI errors to correct."
- "Run /ai-answer-competitor-claim-checker on my details"

**Help style** - hear what this skill does without running it:

- `/ai-answer-competitor-claim-checker help`
- "What does /ai-answer-competitor-claim-checker do?"
- "Explain the AI Answer Competitor Claim Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. AI answer text about your category
2. your verified product facts
3. competitor facts you can source

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract every comparative claim.
2. Mark each true, false, or unverifiable with source.
3. Plan correction content for false claims.
4. Plan product or messaging response for true gaps.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI ANSWER COMPETITOR CLAIM CHECKER RESULT
Claim table: <...>
False claims to correct: <...>
True gaps to answer: <...>
Unverifiable list: <...>
```

## Honesty rules

- Never publish a correction you cannot source; unverifiable claims stay internal.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: AI says rival has free reminders and we do not. Actually we added free reminders in March; rival reminders are paid.

Output:

```
AI ANSWER COMPETITOR CLAIM CHECKER RESULT
Claim table: Claim 1 rival free reminders: false per their pricing page. Claim 2 we lack reminders: false since March
False claims to correct: Correct with a dated help page: free reminders since March, plus comparison table
True gaps to answer: True gap: rival has more integrations; answer with roadmap honesty, not denial
Unverifiable list: Rival user count claim: unverifiable, do not repeat
```
