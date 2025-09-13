---
name: sp-spec
description: Create or refine a specification from a feature description (OpenAI/GPT)
allowed_tools:
  - Bash
  - Read
  - Write
  - Edit
---

# /sp-spec Command (OpenAI)

Goal: Produce a clear, testable specification document using the project’s template and constitution.

Usage
```
/sp-spec create <short-feature-description>
```

Behavior
1) Detect the current feature directory from `memory/context.md`, git branch, or latest folder under `specs/`.
2) Open `templates/spec.md`, fill it based on the user description, and write to `specs/<ID-name>/spec-<ID>.md`.
3) Ensure required sections exist (requirements, user stories, acceptance criteria). Mark open questions with `[NEEDS CLARIFICATION]`.
4) Keep non-functional requirements and risks explicit. Keep it simple and testable.

Follow-ups
- Summarize gaps and ask for clarifications.
- Suggest `/sp-decompose <ID>` for large scopes, or `/sp-plan generate` otherwise.

