# AGENTS.md

Use this repository as a thin, reusable operating layer for AI-assisted software delivery.

## Start Here
Read these files in order:
1. `README.md`
2. `.agent/SOUL.md`
3. `.agent/policies/approvals.md`
4. `.agent/policies/agent-coding-standards.md`
5. `.agent/operating-system/README.md`

## Core Workflow
1. understand the request, constraints, and risk tier
2. check `.agent/operating-system/product/` for intent and constraints
3. create or update a plan in `.agent/operating-system/plans/` when the work is material
4. request approval before any approval-boundary action
5. implement in small, verifiable increments
6. run the smallest useful verification loop
7. update decisions, plans, and docs when the system truth changes
8. store evidence or task-state notes when the work benefits from durable traceability

## Mandatory Artifacts
- ADRs live in `.agent/operating-system/decisions/`
- plans live in `.agent/operating-system/plans/active`, `backlog`, or `historical`
- durable repo-wide standards live under `.agent/policies/`
- prompts, rubrics, and schemas live under `.agent/`

## Approval Boundaries
Stop and request human approval before:
- destructive data changes or irreversible migrations
- changes to secrets, identity, auth, or permission boundaries
- production configuration or infrastructure changes with meaningful blast radius
- public exposure of new endpoints or integrations
- changes that weaken security controls

## Footprint Rule
Keep the root light. Prefer placing agent operating artifacts under `.agent/operating-system/` instead of adding new root-level files.
