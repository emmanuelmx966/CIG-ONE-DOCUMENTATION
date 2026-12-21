---
document_id: DOM-001
title: "Domains and business processes"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Domains and business processes

Domains: organization/governance, identity, HR, procurement, sales, catalog/engineering, inventory, planning, production, quality, maintenance, finance, documents, analytics, integrations, configuration and automation.

Conceptual master ownership: Organization—companies/plants; Security—identities/permissions; HR—employees; Procurement—suppliers; Sales—customers; Catalog/Engineering—materials/products; shared catalog—UOM; finance configuration—currencies. Detailed allocation requires approval.

## Receiving flow
Procurement creates order → Warehouse receives → Inventory records restricted receipt → Quality performs IQC → accepted: Inventory authorizes availability → rejected: quarantine/NCR/disposition → Production consumes eligible material only. Specification example, not implemented software.

## Manufacturing models
Discrete: multilevel BOM, operations, assembly, serials, genealogy. Repetitive: lines, stations, cycles, shifts, rates. Process: recipes, formulations, batches, mixes, yields, co-products. Make-to-order: customer order, configuration, specific engineering, project. Models coexist through specialized rules.

Industrial traceability: lots/serials, forward/backward traceability, BOM/route/recipe revisions, ECO/ECN, nonconformance, quarantine/release, UOM, approvals, controlled documents, consumption, time and scrap.