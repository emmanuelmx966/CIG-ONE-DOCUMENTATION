---
document_id: ARC-001
title: "Arquitectura conceptual"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Dirección arquitectónica conceptual

No existe arquitectura técnica detallada aprobada ni stack seleccionado.

## Monolito modular auténtico
Límites de dominio, propiedad de datos, reglas, casos de uso, contratos y pruebas independientes. Una división artificial de carpetas no satisface el principio.

## Reglas
Sin dependencias circulares; dominio independiente de framework/ORM/SQL/transporte; cada módulo escribe sus datos; consumidores usan contratos del propietario; adaptadores separan tecnología; comunicación local inicialmente; contratos/eventos versionados, idempotentes y correlacionables; consistencia transaccional o eventual declarada; evaluar outbox donde sea necesario.

## Microservicios
Extracción selectiva y justificada por escala, disponibilidad, aislamiento, despliegue o estructura de equipos. Requiere ADR, análisis de dependencias, migración de ownership, compatibilidad, observabilidad, seguridad, rollback y pruebas.

## Persistencia
PostgreSQL inicial; dominio desacoplado. Una base lógica central por instalación es la intención inicial. Esquemas separados por módulo no están aprobados. ORM, multitenancy y migraciones pendientes de ADR.

Las proyecciones de lectura deben ser derivadas, reconstruibles y gobernadas, nunca fuentes maestras paralelas.