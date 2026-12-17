---
name: Portable Prompt Library Packager
description: "Packages your best prompts into a portable library: purpose, inputs, example output, and model notes per prompt."
author: Aryanmouli Cherupalli
---

# Portable Prompt Library Packager

Author: Aryanmouli Cherupalli

Theme: Durable Stacks and Multimodal Creator Business

Packages your best prompts into a portable library: purpose, inputs, example output, and model notes per prompt.

## How to trigger this skill

**Command style**

- `/portable-prompt-library-packager`
- `/portable-prompt-library-packager` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Portable Prompt Library Packager for this"
- "Packages your best prompts into a portable library: purpose, inputs, example output, and model notes per prompt."
- "Run /portable-prompt-library-packager on my details"

**Help style** - hear what this skill does without running it:

- `/portable-prompt-library-packager help`
- "What does /portable-prompt-library-packager do?"
- "Explain the Portable Prompt Library Packager skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. prompts you reuse
2. tasks they serve
3. models you use them on

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick prompts with proven output, not experiments.
2. Write purpose, inputs, and example per prompt.
3. Note model quirks and settings that matter.
4. Version the library so improvements are tracked.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PORTABLE PROMPT LIBRARY PACKAGER RESULT
Library index: <...>
Prompt entry format: <...>
Model notes: <...>
Version rule: <...>
```

## Honesty rules

- Example outputs must be real or clearly labelled sample; never fabricate results.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Reuse 12 prompts: hooks, scripts, summaries, email drafts. Use two models.

Output:

```
PORTABLE PROMPT LIBRARY PACKAGER RESULT
Library index: Index grouped: video hooks, scripts, summaries, emails; 12 entries
Prompt entry format: Entry: purpose, inputs needed, prompt text, one example output, last tested date
Model notes: Note which model each prompt was tuned on and what breaks on the other
Version rule: Version monthly; keep old version until new one wins on 3 real tasks
```
