---
name: sp-execute
description: Execute tasks continuously, advancing automatically (OpenAI/GPT)
allowed_tools:
  - Bash
  - Read
  - Write
  - Edit
---

# /sp-execute Command (OpenAI)

Usage
```
/sp-execute [all|<TaskID>]
```

Behavior
1) If `all`, iterate through pending tasks from `tasks/<ID-name>/task-<ID>.md`.
2) For each task:
   - Propose changes, apply edits, and validate against the plan/spec.
   - Keep PR-sized diffs; respect constitution and simplicity.
3) After completion, mark progress and continue to the next task.
4) If a specific TaskID is given, start there and continue.

Notes
- Use the repo’s scripts and structure; do not edit `templates/`, `scripts/`, or `.openai/commands`.
- Summarize changes after each task and request user confirmation if needed.

