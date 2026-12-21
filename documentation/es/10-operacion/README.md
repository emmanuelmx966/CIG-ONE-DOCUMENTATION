---
document_id: OPS-001
title: "Operación, disponibilidad y continuidad"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Operación, disponibilidad y continuidad

Objetivo de disponibilidad operativa mínima: **99.9 % mensual**. En un mes de 30 días equivale a máximo aproximado de 43 min 12 s de indisponibilidad si la medición es 24x7 sin exclusiones. No demuestra disponibilidad alcanzada ni constituye garantía contractual.

Definición pendiente: servicios críticos; medición desde el usuario; mantenimiento; degradación parcial; dependencias externas; fórmula y telemetría; SLO/SLA y presupuesto de error. API respondiendo no significa servicio disponible si no se completan operaciones críticas.

Continuidad: monitoreo, alertas, redundancia justificada, eliminación de puntos únicos de falla, gestión de incidentes, recuperación, despliegue seguro y pruebas periódicas.

RPO/RTO aún no asignados. Derivar de análisis de impacto por proceso y criticidad; no imponer valores uniformes sin justificación.

Backups: copias múltiples, credenciales segregadas, protección contra alteración/ransomware, verificación automática y restauración probada con conciliación y evidencia. Un backup no probado no demuestra recuperación.

Observabilidad: métricas, logs estructurados, trazas/correlación, health checks, alertas accionables e incidentes. Nunca registrar secretos/datos sensibles innecesarios.