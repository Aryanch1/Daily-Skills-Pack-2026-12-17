---
name: Wrapper App Exit Plan Builder
description: "Builds an exit plan if a wrapper app or AI tool you depend on shuts down: data export, replacement, and user communication."
author: Aryanmouli Cherupalli
---

# Wrapper App Exit Plan Builder

Author: Aryanmouli Cherupalli

Theme: Durable Stacks and Multimodal Creator Business

Builds an exit plan if a wrapper app or AI tool you depend on shuts down: data export, replacement, and user communication.

## How to trigger this skill

**Command style**

- `/wrapper-app-exit-plan-builder`
- `/wrapper-app-exit-plan-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Wrapper App Exit Plan Builder for this"
- "Builds an exit plan if a wrapper app or AI tool you depend on shuts down: data export, replacement, and user communication."
- "Run /wrapper-app-exit-plan-builder on my details"

**Help style** - hear what this skill does without running it:

- `/wrapper-app-exit-plan-builder help`
- "What does /wrapper-app-exit-plan-builder do?"
- "Explain the Wrapper App Exit Plan Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tool you depend on and for what
2. data stored inside it
3. users affected if it dies

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Inventory data and workflows trapped in the tool.
2. Test export now, not during shutdown.
3. Pick replacement and migration steps.
4. Draft user communication for shutdown day.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WRAPPER APP EXIT PLAN BUILDER RESULT
Trapped inventory: <...>
Export test plan: <...>
Replacement path: <...>
User message draft: <...>
```

## Honesty rules

- Never wait for a shutdown announcement to test exports; untested export equals no export.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: My app uses a hosted AI chat wrapper for support answers. 800 users. Chat history inside wrapper.

Output:

```
WRAPPER APP EXIT PLAN BUILDER RESULT
Trapped inventory: Trapped: support prompts, chat history, user feedback tags
Export test plan: Export prompts and history this week; verify files open outside the tool
Replacement path: Replacement: direct model API with own prompt files; rebuild in 2 weekends
User message draft: Message: Support chat moves in-house on [date]; your history and account stay the same
```
