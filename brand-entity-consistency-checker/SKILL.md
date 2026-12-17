---
name: Brand Entity Consistency Checker
description: "Checks brand name, description, founder, and links match everywhere AI systems learn from: site, profiles, directories."
author: Aryanmouli Cherupalli
---

# Brand Entity Consistency Checker

Author: Aryanmouli Cherupalli

Theme: AI Answer Brand Visibility and Influencer Campaign Agents

Checks brand name, description, founder, and links match everywhere AI systems learn from: site, profiles, directories.

## How to trigger this skill

**Command style**

- `/brand-entity-consistency-checker`
- `/brand-entity-consistency-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Brand Entity Consistency Checker for this"
- "Checks brand name, description, founder, and links match everywhere AI systems learn from: site, profiles, directories."
- "Run /brand-entity-consistency-checker on my details"

**Help style** - hear what this skill does without running it:

- `/brand-entity-consistency-checker help`
- "What does /brand-entity-consistency-checker do?"
- "Explain the Brand Entity Consistency Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. canonical brand name and one-line description
2. places your brand appears
3. known variations or old names

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compare name and description across every place listed.
2. Flag old names, wrong categories, dead links.
3. Rank fixes by how often AI cites that source.
4. Write the corrected text block to paste everywhere.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BRAND ENTITY CONSISTENCY CHECKER RESULT
Mismatch table: <...>
Fix priority: <...>
Corrected text block: <...>
Recheck date: <...>
```

## Honesty rules

- Only judge places the user lists or supplies; never claim to have crawled the web.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Brand: BudgetBuddy. Appears on site, LinkedIn, Product Hunt, app store. Old name Budget Pal still on Product Hunt.

Output:

```
BRAND ENTITY CONSISTENCY CHECKER RESULT
Mismatch table: Product Hunt: old name Budget Pal. App store: description says tax app (wrong). LinkedIn: matches
Fix priority: Fix Product Hunt name first, then app store category line
Corrected text block: Paste block: BudgetBuddy, budgeting app for freelancers. Tracks spending and subscriptions
Recheck date: Recheck all four places in 14 days after fixes
```
