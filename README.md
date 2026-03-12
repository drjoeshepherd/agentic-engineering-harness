# AI Agent Repo Starter

This repository is a starting point for any codebase that wants disciplined AI coding-agent execution without bloating the root of the repo.

## Root Footprint
Only two root files are expected:
- `AGENTS.md`
- `README.md`

Everything else lives under `.agent/`.

## Included Operating System
- `.agent/SOUL.md`: enduring engineering posture
- `.agent/policies/`: approvals, standards, collaboration rules, and risk tiers
- `.agent/prompts/`: reusable prompt skeletons for common work types
- `.agent/rubrics/`: review checklists for code, security, docs, and architecture
- `.agent/schemas/`: light schemas for requirements, ADRs, and plans
- `.agent/operating-system/`: product brief template, ADRs, plans, and repo-wide operating docs
- `.agent/memory/`: evidence and task-state storage when durable traceability is useful

## Plan Lifecycle
- `active/`: work in progress
- `backlog/`: candidate plans
- `historical/`: completed plans worth keeping
- `templates/`: starter plan formats

## Use This Starter
1. Fill in `.agent/operating-system/product/templates/project-brief-template.md` or create a real brief beside it.
2. Open or create a plan under `.agent/operating-system/plans/active/` for non-trivial work.
3. Add ADRs in `.agent/operating-system/decisions/` when boundaries or architecture change.
4. Keep policy, plan, and decision artifacts current as implementation changes reality.
5. Add repo-specific code, tests, infra, and runbooks only when the host repository actually needs them.
