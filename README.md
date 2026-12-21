# CIG ONE — Project Documentation

> **Integrated enterprise platform ERP + MES | Documentary baseline 0.1.0**

CIG ONE is the project for an integrated enterprise platform intended to manage administrative, operational and industrial processes in one environment. Its target scope combines ERP (Enterprise Resource Planning) and MES (Manufacturing Execution System), with planned support for multi-company, multi-plant organizations and multiple manufacturing models.

## Current status
- **Stage:** discovery and scope consolidation (Phase 0).
- **Implementation:** not started; no working software is claimed.
- **Initial technology stack:** pending selection.
- **Architecture:** conceptual direction defined; detailed technical design pending.
- **Recorded directives:** 20 numbered decisions, plus official product identity.
- **Availability target:** minimum 99.9% monthly; measurement definition, scope, SLO/SLA and exclusions require formalization.
- **Documentation:** Spanish and English, separated into different folders.

## Vision
Build a centralized enterprise platform connecting departments and processes through one source of truth per entity, explicit domain boundaries, access controls, auditable traceability and data integrity. Functional centralization does not imply unrestricted table access or remove each module's data ownership.

## Target functional scope
Enterprise administration, identity and security, human resources, procurement and suppliers, sales and customers, inventory, MRP and planning, production/MES, quality, maintenance, finance and costing, document management, analytics, integrations, customization, notifications and automation.

The platform is intended to support discrete, repetitive, process and make-to-order manufacturing, including hybrid scenarios within the same company or plant.

## Principles
- Integrated ERP + MES; multi-company and multi-plant.
- Spanish and English from the first release.
- PostgreSQL as the initial engine; architectural persistence independence.
- Absolute SQLite prohibition across all environments and components.
- Strict TypeScript as a directive; full stack not yet selected.
- Genuine modular monolith initially, prepared for controlled progressive extraction.
- Module data ownership and one source of truth per entity.
- Zero Trust, least privilege and server-side authorization.
- End-to-end traceability, protected audit evidence and verifiable integrity.
- Minimum operational availability target of 99.9% monthly.
- SaaS and private/on-premises deployment.
- No offline operation in the first release.

## Documentation
- [Documentación en español](documentation/es/README.md)
- [Documentation in English](documentation/en/README.md)

## Roadmap
Phase 0 — Discovery and scope.  
Phase 1 — Architecture and planning.  
Phase 2 — Technical foundation.  
Phase 3 — Core and security.  
Phase 4 — Design system and internationalization.  
Phase 5 — ERP.  
Phase 6 — MES.  
Phase 7 — ERP/MES integration.  
Phase 8 — Comprehensive validation.  
Phase 9 — Operational readiness.  
Phase 10 — Audit and delivery.

Implementation cannot begin before Phases 0 and 1 are approved.

## Status truthfulness
This repository contains definition documentation. It does not prove code, deployments, software tests, certifications, operational controls, achieved availability or compatibility with engines other than PostgreSQL. Objectives may only be declared achieved with verifiable tests and evidence.
