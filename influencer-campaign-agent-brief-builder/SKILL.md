---
name: Influencer Campaign Agent Brief Builder
description: "Briefs an agent to run influencer campaign outreach: creator criteria, offer, approval gates, and reporting."
author: Aryanmouli Cherupalli
---

# Influencer Campaign Agent Brief Builder

Author: Aryanmouli Cherupalli

Theme: AI Answer Brand Visibility and Influencer Campaign Agents

Briefs an agent to run influencer campaign outreach: creator criteria, offer, approval gates, and reporting.

## How to trigger this skill

**Command style**

- `/influencer-campaign-agent-brief-builder`
- `/influencer-campaign-agent-brief-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Influencer Campaign Agent Brief Builder for this"
- "Briefs an agent to run influencer campaign outreach: creator criteria, offer, approval gates, and reporting."
- "Run /influencer-campaign-agent-brief-builder on my details"

**Help style** - hear what this skill does without running it:

- `/influencer-campaign-agent-brief-builder help`
- "What does /influencer-campaign-agent-brief-builder do?"
- "Explain the Influencer Campaign Agent Brief Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product and campaign goal
2. creator criteria and budget
3. messages agent may never send without approval

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define creator fit: niche, audience, size, exclusions.
2. Set offer range and deliverables agent may propose.
3. Gate contracts, payments, and claims behind approval.
4. Define weekly report: contacted, replied, booked, cost.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INFLUENCER CAMPAIGN AGENT BRIEF BUILDER RESULT
Creator criteria: <...>
Offer guardrails: <...>
Approval gates: <...>
Weekly report: <...>
```

## Honesty rules

- Agent outreach must disclose it is acting for the brand; never pose as a fan or fake customer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Skincare brand, goal 20 creators, budget $5,000, creators 10k-200k in beauty, no medical claims.

Output:

```
INFLUENCER CAMPAIGN AGENT BRIEF BUILDER RESULT
Creator criteria: Beauty creators 10k-200k, real engagement, no past medical-claim sponsors
Offer guardrails: Agent may propose $150-300 per post plus product; above $300 needs approval
Approval gates: Contracts, payments, and any results claim need human approval before sending
Weekly report: Report: contacted, reply rate, booked, average cost, top 3 creators by fit
```
