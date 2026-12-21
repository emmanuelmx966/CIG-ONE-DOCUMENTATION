---
document_id: GOV-005
title: "Risk register"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Risk register

Quantitative scales will be defined in Phase 0.

| ID | Risk | Treatment |
|---|---|---|
| RSK-001 | Complexity of four models | Model-specific capabilities/rules |
| RSK-002 | Improper rule mixing | Separate policies and validate hybrid cases |
| RSK-003 | Weak tenant isolation (critical) | Layered isolation and negative tests |
| RSK-004 | SaaS/on-prem differences | Equivalence matrix |
| RSK-005 | External dependency | Adapters and alternatives |
| RSK-006 | Data loss during interruption | Transactions, backups, RPO/RTO |
| RSK-007 | Inventory inconsistency | Controlled movements/reconciliation |
| RSK-008 | ERP/MES inconsistency (critical) | Contracts, invariants, events |
| RSK-009 | Scope creep | Change control |
| RSK-010 | Incorrect industrial configuration | Versioning, validation, approvals |
| RSK-011 | Token abuse/exposure | Least privilege and rotation |
| RSK-012 | Certificate expiration | Renewal and alerts |
| RSK-013 | Incorrect TLS | Baselines and tests |
| RSK-014 | Unsafe local trust | Explicit CA |
| RSK-015 | Edge/Origin confusion | Separate configurations |
| RSK-016 | Cloudflare outage | No essential dependency |
| RSK-017 | Renewal failure | Monitoring and recovery |
| RSK-018 | Cross-module corruption | Ownership and contracts |
| RSK-019 | Duplicate masters | Single owner |
| RSK-020 | Partial operations | Transactions/compensations |
| RSK-021 | Excessive relationships | Domain boundaries |
| RSK-022 | Direct foreign-table queries | Architecture controls |
| RSK-023 | Difficult ownership transfer | Migration and rollback |
| RSK-024 | Incomplete/manipulable audit | Protection, correlation, retention |
| RSK-025 | Silent corruption/loss | Constraints, backups, testing |
| RSK-026 | Failure to meet 99.9% | SLO, redundancy, resilience |
| RSK-027 | RPO/RTO incompatible with processes | BIA and recovery testing |