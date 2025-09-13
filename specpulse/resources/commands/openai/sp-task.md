---
name: sp-task
description: Break the plan into clear, executable tasks (OpenAI/GPT)
allowed_tools:
  - Bash
  - Read
  - Write
---

# /sp-task Command (OpenAI)

Usage
```
/sp-task breakdown
```

Behavior
1) Detect active `plan-<ID>.md`.
2) Produce `tasks/<ID-name>/task-<ID>.md` with:
   - Txxx entries with titles, dependencies, acceptance criteria.
   - Clear estimates and classifications (dev, test, docs).
3) Keep tasks minimal, test-first, and framework-first.
4) Summarize dependencies and surface any blockers.

