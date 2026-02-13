---
name: your-skill-name
description: >
  Brief description of what this skill does. Handles [specific tasks].
  Use when user says "example phrase 1", "example phrase 2",
  or any [category] task.
license: MIT
# Optional fields:
# compatibility: Requires network access for API calls
# metadata:
#   author: your-name
#   version: 1.0.0
#   mcp-server: server-name
---

# Your Skill Name

A one-sentence overview of what this skill does and why it's useful.

<!-- Optional: link to reference files loaded into context -->
<!-- Before starting, consult [references/guide.md](references/guide.md) for [specific context]. -->

## Workflow Overview

<!-- Optional: a simple ASCII diagram showing the workflow -->
<!--
```
Step 1 → Step 2 → Step 3 → Done
                     ↑       |
                     └───────┘
```
-->

Follow steps 1-N in order.

## Step 1: Gather Context

<!-- What information should the agent collect from the user? -->

Ask the user about:

- **Key detail 1** — What it is and why it matters
- **Key detail 2** — What it is and why it matters

## Step 2: Execute

<!-- Core logic of the skill. Reference scripts if applicable. -->
<!-- Be specific: show the command and describe expected output. -->

<!--
```bash
scripts/your_script.py arg1 arg2
```
Expected output: A table of results with columns for [X] and [Y].
-->

## Step 3: Present Results

<!-- How should the agent format and present the output? -->

Present results in the following format:

```markdown
# Results

| Column 1 | Column 2 |
|----------|----------|
| value    | value    |
```

<!-- Add more steps as needed -->

## Examples

<!-- Concrete scenarios help Claude understand how to use the skill. -->

### Example 1: [Common scenario]

User says: "[example request]"

Actions:
1. [First action]
2. [Second action]

Result: [What the user sees]

### Example 2: [Edge case or variation]

User says: "[example request]"

Actions:
1. [First action]
2. [Second action]

Result: [What the user sees]

## Troubleshooting

<!-- Common errors and how to resolve them. -->

### Error: [Common error message]

Cause: [Why it happens]
Solution: [How to fix it]

### Error: [Another common error]

Cause: [Why it happens]
Solution: [How to fix it]
