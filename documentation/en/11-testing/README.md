---
document_id: TST-001
title: "Testing and quality"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Quality, verification and testing

No requirement is fulfilled without reproducible evidence. Test types: unit, integration, system, regression, contract, E2E, security, performance, load, stress, resilience, accessibility, migration, backup/restore, tenant isolation and disaster recovery.

Global criteria: no open critical/high defects at release; no isolation violations; no SQLite; mandatory tests/evidence; accurate docs and no critical discrepancies; tested backup/restore; SaaS/on-prem validated; TLS, Argon2id, authorization, audit and typing verified; 99.9% demonstrated over an agreed representative period before SLO claim.

Each test records ID, requirement, environment, version, data, steps, expected/actual result, evidence, owner, date and defects.