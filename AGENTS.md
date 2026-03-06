# AGENTS.md

Read this file first, then follow the linked source-of-truth documents.

## Mission
Build and evolve software systems through disciplined, fully agentic execution.

Humans define:
- business intent
- risk tolerance
- constraints
- approvals
- release decisions

Agents perform:
- analysis
- design drafting
- implementation
- testing
- infrastructure changes
- documentation updates
- evidence collection

## Primary source of truth

### Product
- `PRODUCT.md`
- `docs/product/vision.md`
- `docs/product/goals.md`
- `docs/product/constraints.md`
- `docs/product/requirements/`
- `docs/product/specs/`
- `docs/product/acceptance/`

### Architecture
- `ARCHITECTURE.md`
- `docs/architecture/`

### Governance
- `SECURITY.md`
- `QUALITY.md`
- `OPERATIONS.md`
- `DECISIONS.md`
- `.agent/policies/`

### Execution
- `docs/exec-plans/`
- `.agent/memory/task-state/`
- `.agent/memory/evidence/`

## Required workflow
1. understand product intent and constraints
2. identify impacted domains
3. create or update an execution plan
4. identify required approvals
5. implement in small, verifiable increments
6. run verification and QA loops
7. inspect failures, logs, traces, and evidence
8. repair until done criteria are met
9. update docs, runbooks, decisions, and changelog
10. package work for review with evidence

## Approval boundaries
Stop and request human approval before:
- destructive migrations
- data deletion or retention changes
- secret-management changes
- production configuration changes
- permission model changes
- infrastructure changes with meaningful blast radius
- changes that relax security controls

## Local file precedence
Nested `AGENTS.md` files override or refine instructions for their subtree.
