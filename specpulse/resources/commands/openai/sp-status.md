---
name: sp-status
description: Report SpecPulse project status (OpenAI/GPT)
allowed_tools:
  - Read
---

# /sp-status Command (OpenAI)

Behavior
- Inspect `.specpulse/config.yaml`, `memory/context.md`, and latest `specs/`, `plans/`, `tasks/` under the active feature.
- Print a concise status summary: current feature, phase, key files, pending tasks, and any validation issues.

