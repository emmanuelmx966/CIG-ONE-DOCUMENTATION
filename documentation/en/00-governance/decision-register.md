---
document_id: GOV-002
title: "Product decision register"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Product decision register

**Status:** directives communicated as approved; not a substitute for technical ADRs.

| ID | Decision |
|---|---|
| DEC-001 | Integrated ERP + MES platform |
| DEC-002 | Multi-company and multi-plant |
| DEC-003 | Strictly typed TypeScript |
| DEC-004 | Spanish and English from the beginning |
| DEC-005 | PostgreSQL as initial engine |
| DEC-006 | Absolute SQLite prohibition across every environment/component |
| DEC-007 | Architectural persistence-engine independence |
| DEC-008 | Argon2id for passwords |
| DEC-009 | Zero Trust and least privilege |
| DEC-010 | Initial modular monolith |
| DEC-011 | Prepared for microservices |
| DEC-012 | Web-based visual customization |
| DEC-013 | Support for major manufacturing models |
| DEC-014 | No offline operation in first release |
| DEC-015 | SaaS and private/on-premises deployment |
| DEC-016 | TLS 1.3 for protected network communications, with documented local exceptions |
| DEC-017 | Self-signed/local CA certificates for development |
| DEC-018 | Least-privilege Cloudflare API Token for DNS-01 where applicable; Origin CA optional in compatible architecture |
| DEC-019 | Genuine modular monolith and secure, controlled progressive extraction |
| DEC-020 | Logical centralization, one source of truth per entity, module data ownership and prohibition of unauthorized external writes |

**Identity:** official name CIG ONE; ID CIG-ONE.

## Objectives pending formalization
- Minimum 99.9% monthly availability target. Service definition, formula, scope, exclusions, SLO/SLA and error budget are pending; this is not achieved availability.
- End-to-end auditable traceability and verifiable integrity are guiding principles requiring technical specification and evidence.

Stack/versions, ORM, PostgreSQL schemas, multitenancy, document storage, messaging, cache, high availability and RPO/RTO remain open ADRs.