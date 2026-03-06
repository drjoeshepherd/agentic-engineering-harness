# ARCHITECTURE.md

This is the top-level architecture map for the repository.

## System style

Choose and document the architectural style:
- modular monolith
- service-oriented architecture
- event-driven system
- data platform
- workflow orchestration system
- hybrid model

## Major domains
- Applications
- Services
- Data
- Infrastructure
- Observability

## Boundary rules
Examples:
- apps may call services but may not query databases directly
- each domain service owns its schema and migrations
- cross-domain data access occurs through contracts or APIs
- background jobs must be idempotent
