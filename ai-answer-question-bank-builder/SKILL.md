---
name: AI Answer Question Bank Builder
description: "Builds the bank of questions buyers ask AI assistants in your category, grouped by intent, to test and earn visibility."
author: Aryanmouli Cherupalli
---

# AI Answer Question Bank Builder

Author: Aryanmouli Cherupalli

Theme: AI Answer Brand Visibility and Influencer Campaign Agents

Builds the bank of questions buyers ask AI assistants in your category, grouped by intent, to test and earn visibility.

## How to trigger this skill

**Command style**

- `/ai-answer-question-bank-builder`
- `/ai-answer-question-bank-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Answer Question Bank Builder for this"
- "Builds the bank of questions buyers ask AI assistants in your category, grouped by intent, to test and earn visibility."
- "Run /ai-answer-question-bank-builder on my details"

**Help style** - hear what this skill does without running it:

- `/ai-answer-question-bank-builder help`
- "What does /ai-answer-question-bank-builder do?"
- "Explain the AI Answer Question Bank Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. your category and product
2. buyer types
3. questions you already hear

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List questions by intent: best-of, comparison, price, problem.
2. Add questions naming competitors buyers compare.
3. Mark questions where wrong AI answers hurt most.
4. Set monthly re-test rhythm.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI ANSWER QUESTION BANK BUILDER RESULT
Question bank by intent: <...>
Competitor questions: <...>
High-hurt list: <...>
Re-test rhythm: <...>
```

## Honesty rules

- Questions come from buyer language; never stuff brand keywords buyers would not say.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Category: invoice apps for freelancers. Buyers: solo designers and consultants.

Output:

```
AI ANSWER QUESTION BANK BUILDER RESULT
Question bank by intent: Best-of: best invoice app for freelancers. Price: cheapest with reminders. Problem: how to chase late invoices politely
Competitor questions: App A vs App B for freelancers; alternatives to the big accounting suites
High-hurt list: High-hurt: pricing and reminder features, where wrong answers lose signups
Re-test rhythm: Re-test top 20 questions monthly across major AI assistants, log changes
```
