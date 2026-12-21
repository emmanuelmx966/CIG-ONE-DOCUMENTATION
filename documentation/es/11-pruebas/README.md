---
document_id: TST-001
title: "Pruebas y calidad"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Calidad, verificación y pruebas

Ningún requisito se declara cumplido sin evidencia reproducible. Pruebas: unitarias, integración, sistema, regresión, contrato, E2E, seguridad, rendimiento, carga, estrés, resiliencia, accesibilidad, migración, backup/restore, aislamiento multi-tenant y recuperación ante desastres.

Criterios globales: cero defectos críticos/altos pendientes al liberar; cero violaciones de aislamiento; cero SQLite; pruebas obligatorias con evidencia; documentación veraz y sin discrepancias críticas; backup/restauración probados; SaaS/on-premise verificados; TLS, Argon2id, autorización, auditoría y tipado verificados; 99.9 % demostrado durante ventana representativa acordada antes de declarar SLO cumplido.

Cada prueba registra ID, requisito, entorno, versión, datos, pasos, resultado esperado/real, evidencia, responsable, fecha y defectos.