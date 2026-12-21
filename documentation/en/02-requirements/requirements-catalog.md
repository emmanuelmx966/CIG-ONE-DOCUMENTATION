---
document_id: REQ-002
title: "Requirements catalog"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Consolidated requirements catalog

**Status:** consolidated draft; quantitative definitions and criteria require formalization.

## Platform
REQ-CORE-001 centralized enterprise ERP + MES platform; 002 multi-company and multi-plant; 003 Spanish and English from first release; 004 SaaS and private/on-premises; 005 no offline operation in first release.

## Data
REQ-DATA-001 one source of truth per entity; 002 module-level data ownership; 003 no direct writes to another module's internal data; 004 transactional integrity; 005 traceability of relevant changes; 006 owned master catalogs consumed through contracts; 007 unique enterprise identity within defined scope; 008 referential integrity and validation; 009 audit critical operations; 010 specified/tested cross-module consistency; 011 controlled ownership migration; 012 consolidated queries without duplicate master sources.

## Audit
REQ-AUDIT-001 record relevant operations; 002 identify human/service/process actor; 003 before/after state for critical changes where applicable; 004 protect evidence against unauthorized alteration/deletion; 005 correlate process events; 006 authorized query/export. Coverage, retention, privacy and technical immutability need specification. Never log secrets or plaintext passwords.

## Integrity
REQ-INT-001 structural, transactional and business integrity; 002 no invalid states from partial operations; 003 detect unauthorized evidence alteration; 004 verify backup/restore integrity.

## Availability
REQ-AVAIL-001 minimum 99.9% monthly target; 002 continuous critical-service monitoring; 003 controlled recovery; 004 periodic continuity tests; 005 record/measure interruption and degradation. Formula, measured services, exclusions, maintenance, SLO/SLA, error budget, RPO and RTO pending.

## Manufacturing
REQ-MFG-001 discrete: BOM, routes, operations, assembly, genealogy; 002 repetitive: lines, stations, cycles, shifts, rates; 003 process: recipes, formulations, batches, yields, co-products; 004 make-to-order: customer order and specific engineering; 005 coexistence/hybrid; 006 forward/backward traceability; 007 BOM/route/recipe revisions; 008 scrap, rework, nonconformance; 009 controlled units/conversions; 010 concurrency and duplicate prevention.

## Network
REQ-NET-001 do not confirm success before server confirmation; 002 idempotent retries where applicable; 003 recover from interruptions under policy; 004 clear, correlatable errors; 005 reject invalid input.

## Security
REQ-SEC-001 Zero Trust/least privilege; 002 calibrated Argon2id passwords; 003 server-side authorization per operation; 004 TLS 1.3 for protected traffic with documented local exceptions; 005 secure certificate/secret management; 006 brute-force, enumeration and session-abuse protection; 007 audit operations/security events.

## Deployment and persistence
REQ-DEP-001 PostgreSQL initially; 002 SQLite prohibited everywhere; 003 domain decoupled using ports/adapters; 004 another engine compatible only after implementation/tests; 005 SaaS/on-prem equivalence under approved matrix; 006 external configuration/protected secrets; 007 controlled migrations/updates with rollback or documented recovery; 008 tested backup/restore; 009 essential private functions independent of commercial external providers.

## Initial acceptance criteria
**Centralization:** AC-DATA-001 unique employee master; 002 production reads employee through contract; 003 production cannot modify employee; 004 inventory reads have defined consistency; 005 inventory mutations through owner; 006 IQC-rejected material unavailable to production; 007 consolidated views do not duplicate masters; 008 cross-domain writes blocked; 009 critical changes audited; 010 pilot extraction does not duplicate source.

**Audit/integrity:** AC-AUDIT-001 reconstruct critical operation; 002 unauthorized user cannot alter evidence; 003 critical modification identifies actor/time/reason/outcome; AC-INT-001 failures leave no inconsistent transactions; 002 detect evidence tampering; 003 restored data has verifiable integrity.

**Availability:** AC-AVAIL-001 demonstrate ≥99.9% monthly using approved formula; 002 recovery within approved RTO; 003 loss within approved RPO; 004 incidents measurable/auditable.

**Manufacturing:** AC-MFG-001..010 demonstrate discrete, repetitive, process and make-to-order orders; coexistence; historical revisions; genealogy; scrap/rework; UOM; concurrency. Detailed cases specified per domain before acceptance.