---
name: sp-plan
description: Generate an implementation plan from the spec (OpenAI/GPT)
allowed_tools:
  - Bash
  - Read
  - Write
---

# /sp-plan Command (OpenAI)

Usage
```
/sp-plan generate [focus=<PERFORMANCE|SECURITY|SIMPLICITY|COST>]
```

Behavior
1) Detect the active feature and its `spec-<ID>.md`.
2) Fill `templates/plan.md` and write `plans/<ID-name>/plan-<ID>.md`.
3) Include: architecture overview (mermaid placeholder), stack choices with rationale, phased tasks, testing approach.
4) Ensure consistency with the specification and constitution.
5) End with crisp next steps: `/sp-task breakdown`.

