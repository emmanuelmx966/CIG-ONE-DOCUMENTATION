---
document_id: API-001
title: "APIs, contracts and events"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# APIs, contracts and events

Versioned, stable and typed contracts; boundary validation and authorization; normalized errors; correlation; idempotency for effectful operations; controlled compatibility; breaking changes require version/ADR and migration plan. Do not expose internal entities or couple consumers to physical schemas.

Events describe facts and identify version, timestamp, origin and correlation. Outbox/inbox, deduplication and retry policies are specified per flow.

REST/OpenAPI, gRPC and messaging are options to assess, not an approved stack. Initial internal communication may use in-process interfaces.