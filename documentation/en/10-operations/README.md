---
document_id: OPS-001
title: "Operations, availability and continuity"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Operations, availability and continuity

Minimum operational availability target: **99.9% monthly**. A 30-day month allows approximately 43 minutes 12 seconds of total downtime if measured 24x7 without exclusions. This is not achieved availability or a contractual guarantee.

Pending definition: critical services; user-perspective measurement; maintenance; partial degradation; external dependencies; formula/telemetry; SLO/SLA and error budget. A responding API is not availability if critical business operations cannot be completed.

Continuity requires monitoring, alerts, justified redundancy, elimination of single points of failure, incident management, recovery, safe deployment and periodic tests.

RPO/RTO are not assigned. Derive them from business impact analysis by process/criticality, not arbitrary uniform values.

Backups require multiple copies, segregated credentials, protection from tampering/ransomware, automated verification and tested restoration with reconciliation/evidence. An untested backup proves no recoverability.

Observability: metrics, structured logs, traces/correlation, health checks, actionable alerts and incident records. Do not log secrets/sensitive data.