# Serious Agentic Engineering Harness

This repository is an AI-native software delivery operating system for teams that want agents such as Codex to perform the implementation work while humans retain strategic and risk-bearing control.

## Purpose

Use this repository when you want to:
- start a new product, platform, service, or data system from requirements
- let AI agents own most implementation work
- keep architecture, requirements, plans, and operations in the repo
- enforce quality, security, and documentation discipline mechanically
- create a repeatable pattern for future AI-built projects

## Success model

A human should be able to:
1. clone the repo
2. fill in product requirements and constraints
3. point an agent at the repo
4. instruct the agent to create an execution plan
5. allow the agent to implement in isolated task environments
6. review evidence instead of manually doing the engineering work

## Design principles

1. Repo as system of record
2. Thin routing files, rich structured docs
3. Mandatory execution plans
4. Machine-verifiable rules
5. Observability is part of the build
6. Humans steer, agents execute

## Non-negotiables

- no substantial change without a plan
- no architecture change without doc updates or an ADR
- no API change without contract updates
- no migration without rollback notes
- no deployable service without observability
- no security-sensitive change without human review
- no doc drift accepted as good enough
