---
name: Campaign Agent Content Approval Flow
description: "Designs content approval flow for campaign agents: draft checks, claim rules, brand voice, and who approves what."
author: Aryanmouli Cherupalli
---

# Campaign Agent Content Approval Flow

Author: Aryanmouli Cherupalli

Theme: AI Answer Brand Visibility and Influencer Campaign Agents

Designs content approval flow for campaign agents: draft checks, claim rules, brand voice, and who approves what.

## How to trigger this skill

**Command style**

- `/campaign-agent-content-approval-flow`
- `/campaign-agent-content-approval-flow` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Campaign Agent Content Approval Flow for this"
- "Designs content approval flow for campaign agents: draft checks, claim rules, brand voice, and who approves what."
- "Run /campaign-agent-content-approval-flow on my details"

**Help style** - hear what this skill does without running it:

- `/campaign-agent-content-approval-flow help`
- "What does /campaign-agent-content-approval-flow do?"
- "Explain the Campaign Agent Content Approval Flow skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. content types in campaign
2. claims rules and banned words
3. approvers and turnaround needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort content into auto-check, human-approve, never-post.
2. Write claim and disclosure checks per type.
3. Set turnaround times and escalation if approver silent.
4. Log every approval with version approved.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CAMPAIGN AGENT CONTENT APPROVAL FLOW RESULT
Approval tiers: <...>
Claim checks: <...>
Turnaround rules: <...>
Approval log: <...>
```

## Honesty rules

- Health, money, and results claims always need human approval, never agent-only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Campaign: creator reels and brand reposts. Banned: guaranteed results. I approve; backup approver Sam.

Output:

```
CAMPAIGN AGENT CONTENT APPROVAL FLOW RESULT
Approval tiers: Creator reels human-approve; reposts auto-check captions only; guaranteed-results posts never-post
Claim checks: Check disclosure label, no banned words, price matches current offer
Turnaround rules: Approve within 24h; if silent, escalate to Sam; never auto-post on silence
Approval log: Log creator, version link, approver, date, claim check result
```
