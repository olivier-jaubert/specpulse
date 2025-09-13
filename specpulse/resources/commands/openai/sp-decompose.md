---
name: sp-decompose
description: Decompose a large specification into services/APIs/interfaces (OpenAI/GPT)
allowed_tools:
  - Bash
  - Read
  - Write
---

# /sp-decompose Command (OpenAI)

Usage
```
/sp-decompose <spec-id>
```

Behavior
1) Locate `specs/<ID-*>/spec-<ID>.md` by `<spec-id>` or detect the latest.
2) Create a `decomposition/` folder under the feature path.
3) Generate:
   - `microservices.md` (service boundaries, responsibilities)
   - `api-contract.yaml` (OpenAPI 3.0 outline per service)
   - `interface.ts` (interfaces and data contracts)
   - `integration-plan.md` (communication patterns, sequencing)
4) Keep changes scoped to the feature directory; do not edit templates.
5) Summarize service boundaries and ask for confirmation.

