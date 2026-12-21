---
document_id: API-001
title: "APIs, contratos y eventos"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# APIs, contratos y eventos

Contratos externos versionados, estables y tipados; validación de entradas y autorización por frontera; errores normalizados; correlación; idempotencia para operaciones con efectos; compatibilidad controlada; cambios incompatibles con versión/ADR y migración. No exponer entidades internas ni acoplar consumidores al esquema físico.

Eventos describen hechos ocurridos e identifican versión, instante, origen y correlación. Outbox/inbox, deduplicación y reintentos se especificarán según flujo.

REST/OpenAPI, gRPC y mensajería son opciones por evaluar, no stack aprobado. Comunicación interna inicial puede usar interfaces locales.