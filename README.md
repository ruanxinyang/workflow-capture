# Workflow Capture

> Turn any successful conversation workflow into a reusable skill.
>
> 把对话中的工作流自动提取为可复用的 Skill

A meta-skill for Claude Code that analyzes your current conversation, extracts the multi-step workflow you just completed, and generates a reusable SKILL.md file — so you never have to repeat the same process manually.

## Features

- **Auto-Extraction** - analyzes tool sequence, decision points, and error recovery from conversation history
- **Correction-Aware** - your corrections become hard constraints in the generated skill
- **Generalization** - extracts patterns, not specific instances
- **Interactive Refinement** - confirms workflow, asks about naming and flexibility
- **Package-Ready** - outputs a complete SKILL.md ready to use or share

## Installation

### Method 1: Install .skill file (Recommended)

Download `workflow-capture.skill` from this repo, then run in Claude Code:

```
/install-skill /path/to/workflow-capture.skill
```

### Method 2: Manual install

```bash
# Project-level
cp -r skill/ .claude/skills/workflow-capture/

# Global
cp -r skill/ ~/.claude/skills/workflow-capture/
```

## Usage

After completing a multi-step task in Claude Code, say:

| Trigger | Description |
|---------|-------------|
| "Turn this into a skill" | Capture current workflow |
| "Save this as a skill" | Same |
| "Make this reusable" | Same |
| "Capture this workflow" | Same |
| "把这个流程变成 skill" | Chinese trigger |
| "记住这个做法" | Remember this workflow |
| "Create a skill from what we just did" | Same |

## How It Works

1. **Analyze** - scans conversation for tool calls, decisions, corrections, and outputs
2. **Summarize** - presents extracted workflow for your confirmation
3. **Refine** - asks about naming, triggers, and flexibility (one question at a time)
4. **Generate** - creates a complete SKILL.md with generalized instructions
5. **Save** - writes to `.claude/skills/` and optionally packages as `.skill`

## What Gets Captured

| Element | Source | Becomes |
|---------|--------|---------|
| Tool calls | Conversation history | Workflow steps |
| User corrections | "No, do X instead" | Hard constraints |
| Decision points | Branching logic | Conditional instructions |
| Error recovery | What went wrong + fix | Error handling section |
| Input/output | What was provided/produced | Input/Output specification |

## File Structure

```
skill/
└── SKILL.md    # Main skill instructions
```

## License

MIT
