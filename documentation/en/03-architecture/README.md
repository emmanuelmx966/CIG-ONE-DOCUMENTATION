---
document_id: ARC-001
title: "Conceptual architecture"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Conceptual architecture direction

No detailed technical architecture or stack has been approved.

## Genuine modular monolith
Domain boundaries, data ownership, business rules, use cases, contracts and independent tests. Artificial folder separation does not satisfy this principle.

## Rules
No circular dependencies; domain independent of framework/ORM/SQL/transport; each module writes owned data; consumers use owner contracts; adapters isolate technology; start with in-process communication; versioned, idempotent, correlated contracts/events; explicitly define transactional/eventual consistency; assess outbox as needed.

## Microservices
Selective extraction justified by scale, availability, isolation, deployment or team structure. Requires ADR, dependency analysis, ownership migration, compatibility, observability, security, rollback and tests.

## Persistence
PostgreSQL initially; decoupled domain. One central logical database per installation is initial intent. Per-module schemas are not approved. ORM, multitenancy and migration design require ADRs.

Read projections must be derived, rebuildable and governed, never silent parallel master sources.