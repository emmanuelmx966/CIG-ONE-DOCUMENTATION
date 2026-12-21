---
document_id: DAT-001
title: "Gobierno y arquitectura de datos"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Gobierno y arquitectura de datos

Una fuente de verdad por entidad y un propietario de escritura por dominio. Centralización no permite a módulos escribir tablas internas ajenas.

PostgreSQL inicial; dominio independiente del motor. Una base lógica central por instalación es la intención inicial; separación física futura por servicio es posible. SQLite prohibido en desarrollo, pruebas, CI, demos, almacenamiento auxiliar y producción.

Esquemas separados por módulo u otra estrategia pendientes. Evaluar ORM, migraciones, integridad referencial, multitenancy, permisos, backups y extracción.

Integridad: restricciones DB, validación de dominio, límites transaccionales, control de concurrencia, invariantes, identificadores y UOM. Cantidades y valores monetarios no usarán Float/Double; tipos precisos se especificarán en diseño de datos.

Auditoría de cambios críticos: actor, fecha, contexto, motivo, entidad, delta y resultado. Retención y acceso pendientes.

Cada maestro tendrá propietario, ID estable, ciclo de vida, reglas de calidad y contrato. Proyecciones derivadas no serán fuentes maestras.

Extracción: plan de corte, reconciliación, compatibilidad, integridad, rollback y evidencia de que nunca coexisten dos autoridades de escritura.