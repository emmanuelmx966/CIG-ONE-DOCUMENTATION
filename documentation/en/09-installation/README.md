---
document_id: DEP-001
title: "Installation and deployment"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Installation and deployment

Deployment: multi-tenant SaaS with demonstrated isolation and private/on-premises. Both must meet approved functional/security/operational equivalence matrix.

Principles: external configuration, protected secrets, reproducible installation, least privilege, controlled migrations, tested backup/restore, updates with rollback, observability.

Development PostgreSQL: assess a portable user-space distribution without global installation or sudo where needed. Verify initialization, start/stop, connection, persistence, migrations, backup and restore. If it fails, stop; never substitute SQLite.

Private installations must not depend on commercial external providers for essential functions. Operating systems, packaging, network, secrets, topology and capacity remain pending.