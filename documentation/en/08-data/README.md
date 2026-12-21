---
document_id: DAT-001
title: "Data governance and architecture"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Data governance and architecture

One source of truth per entity and one write owner per domain. Centralization does not allow modules to write foreign internal tables.

PostgreSQL initially; domain engine-independent. One central logical DB per installation is initial intent; future physical service separation is possible. SQLite is prohibited in development, testing, CI, demos, auxiliary storage and production.

Per-module schemas or alternative organization is pending. Assess ORM, migrations, referential integrity, multitenancy, permissions, backups and extraction.

Integrity requires DB constraints, domain validation, transaction boundaries, concurrency control, invariants, identifiers and UOM. Monetary/quantity values must not use Float/Double; exact types belong to data design.

Critical audit changes record actor, time, context, reason, entity, delta and outcome. Retention/access pending.

Every master has an owner, stable ID, lifecycle, quality rules and contract. Derived projections are not master sources.

Ownership migration requires cutover, reconciliation, compatibility, integrity, rollback and evidence that two write authorities never coexist.