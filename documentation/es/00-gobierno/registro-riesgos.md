---
document_id: GOV-005
title: "Registro de riesgos"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Registro de riesgos

La escala cuantitativa se definirá en Fase 0.

| ID | Riesgo | Tratamiento |
|---|---|---|
| RSK-001 | Complejidad de cuatro modelos | Capacidades y reglas específicas |
| RSK-002 | Mezcla indebida de reglas | Separar políticas y validar híbridos |
| RSK-003 | Aislamiento multi-tenant insuficiente (crítico) | Aislamiento por capas y pruebas negativas |
| RSK-004 | Diferencias SaaS/on-premise | Matriz de equivalencia |
| RSK-005 | Dependencia externa | Adaptadores y alternativas |
| RSK-006 | Pérdida por interrupción | Transacciones, backups, RPO/RTO |
| RSK-007 | Inconsistencia de inventario | Movimientos controlados y conciliación |
| RSK-008 | Consistencia ERP/MES (crítico) | Contratos, invariantes, eventos |
| RSK-009 | Scope creep | Control de cambios |
| RSK-010 | Configuración industrial incorrecta | Versiones, validación, aprobaciones |
| RSK-011 | Abuso/exposición de token | Mínimo privilegio y rotación |
| RSK-012 | Vencimiento de certificados | Renovación y alertas |
| RSK-013 | TLS incorrecto | Baselines y pruebas |
| RSK-014 | Confianza local insegura | CA explícita |
| RSK-015 | Confusión Edge/Origin | Configuraciones separadas |
| RSK-016 | Cloudflare indisponible | No dependencia esencial |
| RSK-017 | Fallo de renovación | Monitoreo y recuperación |
| RSK-018 | Corrupción entre módulos | Ownership y contratos |
| RSK-019 | Duplicación de maestros | Propietario único |
| RSK-020 | Operaciones parciales | Transacciones/compensaciones |
| RSK-021 | Relaciones excesivas | Límites de dominio |
| RSK-022 | Consultas directas a tablas ajenas | Controles arquitectónicos |
| RSK-023 | Transferencia de ownership difícil | Migración y rollback |
| RSK-024 | Auditoría incompleta/manipulable | Protección, correlación y retención |
| RSK-025 | Corrupción/pérdida silenciosa | Restricciones, backups y pruebas |
| RSK-026 | No alcanzar 99.9 % | SLO, redundancia y resiliencia |
| RSK-027 | RPO/RTO incompatibles con procesos | BIA y pruebas de recuperación |