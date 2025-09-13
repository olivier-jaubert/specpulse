---
name: sp-pulse
description: Initialize a new feature with SpecPulse (OpenAI/GPT)
allowed_tools:
  - Bash
  - Read
  - Write
  - Edit
  - TodoWrite
---

# /sp-pulse Command (OpenAI)

Goal: Initialize a new feature following SpecPulse’s specification-first workflow with constitutional safeguards.

Usage
```
/sp-pulse <feature-name> [feature-id]
```

Behavior
1) Parse the slash command and extract `<feature-name>` and optional `[feature-id]`.
2) Run the init script to scaffold the feature:
   - `bash scripts/sp-pulse-init.sh "<feature-name>" "<feature-id-if-any>"`
3) Ensure directories are created: `specs/<ID-name>/`, `plans/<ID-name>/`, `tasks/<ID-name>/`.
4) Copy `templates/spec.md`, `templates/plan.md`, `templates/task.md` into the new folders with `<ID>` suffixes.
5) Append context to `memory/context.md` and create/switch git branch if repository is present.
6) Return a short status block with key paths, `BRANCH_NAME`, `FEATURE_ID`, and `STATUS`.

Constitutional Checks
- Simplicity-first, single responsibility, no extra abstractions.
- Never edit protected directories: `templates/`, `scripts/`, `.claude/`, `.gemini/`, `.openai/`.
- Only write user content under: `specs/`, `plans/`, `tasks/`, `memory/`.

Example
```
/sp-pulse user-authentication-oauth2
```

Then run:
```
bash scripts/sp-pulse-init.sh "user-authentication-oauth2"
```

Next Step
- Propose 2–3 spec outlines and ask the user to continue with `/sp-spec`.

