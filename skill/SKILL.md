---
name: workflow-capture
description: >
  Meta-skill: automatically extract successful multi-step workflows from the current conversation
  and generate reusable SKILL.md files. Use this skill whenever the user says "turn this into a skill",
  "capture this workflow", "save this as a skill", "make this reusable", "把这个流程变成skill",
  "记住这个做法", "create a skill from what we just did", or wants to package a conversation workflow
  for future reuse. Also triggers when the user has completed a complex task and wants to repeat it later.
allowed-tools: "Write, Bash, Read, Glob"
---

# Workflow Capture

Turn what just happened in this conversation into a reusable skill.

## Language

Instructions are in English. Match output language to user's language.

## When This Skill Triggers

The user has just completed a multi-step workflow in this conversation and wants to capture it for reuse. Common triggers:
- "Turn what we just did into a skill"
- "I want to do this again later — save it"
- "Make this into a reusable workflow"

## Step 1: Analyze the Conversation

Look back through the current conversation and extract:

### Tool Sequence
What tools were called, in what order? This becomes the workflow skeleton.

```
Example extraction:
1. Glob → find target files
2. Read → understand current state
3. Grep → search for patterns
4. Edit → make changes
5. Bash → run tests
6. Bash → git commit
```

### Decision Points
Where did the workflow branch or require judgment? These become instructions, not rigid steps.

Example: "If tests fail, read the error and fix before committing" — this is a decision point, not a linear step.

### User Corrections
**These are the most valuable signal.** When the user said "no, do X instead" or "don't do Y", these become hard constraints in the generated skill.

Example: User said "don't use sed, use the Edit tool" → skill should say "Use the Edit tool for file modifications, not sed."

### Input/Output Patterns
- What did the user provide as starting input?
- What was the final deliverable?
- Abstract these: "user provided a CSV file" not "user provided sales-q4.csv"

### Error Recovery
What went wrong and how was it fixed? These become error handling instructions.

## Step 2: Present Extraction Summary

Show the user what you extracted. Format:

```markdown
## Workflow I Captured

**Purpose:** [one sentence — what this workflow accomplishes]

**Steps:**
1. [Step description]
2. [Step description]
...

**Key Constraints** (from your corrections):
- [constraint]
- [constraint]

**Input:** [what the user provides]
**Output:** [what gets produced]

Does this capture the workflow correctly? Anything to add or change?
```

Wait for user confirmation. Adjust based on feedback.

## Step 3: Interactive Refinement

Ask these questions ONE AT A TIME (skip any already answered):

1. **Name:** "What should this skill be called? Something short and descriptive."

2. **Trigger scenarios:** "In what situations should this skill activate? What would you say to invoke it?"

3. **Flexibility:** "Which steps are always exactly the same, and which need to adapt to different inputs?"

4. **Scope:** "Should this skill ONLY do what we just did, or should it handle variations? For example, [suggest a reasonable variation based on the workflow]."

## Step 4: Generate SKILL.md

Create a complete skill directory. The generated skill should follow these principles:

### Generalize, Don't Memorize
Extract the PATTERN, not the specific instance.

Bad: "Read the file sales-q4.csv and look for the revenue column"
Good: "Read the user-specified CSV file and identify the target column"

### Preserve Corrections as Constraints
User corrections are gold. Turn them into clear instructions.

Bad: (silently following the pattern)
Good: "Use the Edit tool for file modifications — do not use sed or awk, as these are harder to review."

### Explain Why, Not Just What
For each step, briefly explain why it matters. This helps the future Claude adapt when the situation is slightly different.

Bad: "Run `npm test` after editing"
Good: "Run tests after editing to catch regressions immediately — if tests fail, fix before moving on."

### Keep It Lean
Only include steps that were genuinely part of the workflow. Don't add:
- Speculative error handling for errors that didn't happen
- Extra validation steps that weren't needed
- "Best practice" additions that weren't in the original workflow

### Generated Structure

```yaml
---
name: [user-chosen-name]
description: >
  [What this skill does + when to trigger, written to be "pushy" enough
  to reliably trigger. Include both English and Chinese trigger phrases
  if the user works in both languages.]
user-invocable: true
allowed-tools: "[extracted from tool usage in conversation]"
---
```

```markdown
# [Skill Name]

[One-line description]

## When to Use
[Trigger scenarios from user input]

## Input
[What the user needs to provide]

## Workflow

### Step 1: [Action Name]
[Instructions — generalized from the specific instance]
[Why this step matters]

### Step 2: [Action Name]
...

## Constraints
[Hard rules derived from user corrections]

## Error Handling
[Recovery steps derived from actual errors encountered]

## Output
[What the skill produces]
```

## Step 5: Save and Offer Packaging

Save the generated skill to `.claude/skills/[skill-name]/SKILL.md`.

Then ask: "Skill saved to `.claude/skills/[skill-name]/`. Want me to also package it as a `.skill` file you can share with others?"

If yes and `package_skill.py` is available, run it. Otherwise, note that the skill is ready to use locally.

## Edge Cases

### Short Conversations
If the conversation only had 1-2 steps, the resulting skill will be very simple. That's OK — mention it to the user: "This is a pretty simple workflow. A skill might be overkill — you could also just remember the steps. Want me to create it anyway?"

### Conversations with Many Dead Ends
If the conversation involved a lot of trial and error, focus on the FINAL successful path, not the failed attempts. But DO extract lessons from failures as constraints: "We tried X first but it didn't work because Y — use Z instead."

### No Clear Workflow
If the conversation was mostly Q&A or exploration without a repeatable workflow, say so: "This conversation was more exploratory than procedural. I don't see a clear repeatable workflow to capture. Would you like me to try anyway, or is there a specific part you want to turn into a skill?"
