---
document_id: REQ-002
title: "Catálogo de requisitos"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Catálogo consolidado de requisitos

**Estado:** borrador consolidado; formulaciones cuantitativas y criterios pendientes de formalización.

## Plataforma
REQ-CORE-001 plataforma empresarial centralizada ERP + MES; REQ-CORE-002 multiempresa y multiplanta; REQ-CORE-003 español e inglés desde primera versión; REQ-CORE-004 SaaS y privado/on-premise; REQ-CORE-005 sin operación offline en primera versión.

## Datos
REQ-DATA-001 fuente de verdad única por entidad; 002 propiedad de datos por módulo; 003 prohibición de escritura directa sobre datos internos ajenos; 004 integridad transaccional; 005 trazabilidad de modificaciones relevantes; 006 catálogos maestros con propietario y contratos; 007 identidad empresarial única en ámbito definido; 008 integridad referencial y validaciones; 009 auditoría de operaciones críticas; 010 consistencia intermodular especificada y probada; 011 migración controlada de ownership; 012 consultas consolidadas sin duplicar fuentes maestras.

## Auditoría
REQ-AUDIT-001 registrar operaciones relevantes; 002 identificar actor humano/servicio/proceso; 003 estado anterior/posterior en cambios críticos cuando aplique; 004 proteger evidencia contra alteración/borrado no autorizado; 005 correlacionar eventos de proceso; 006 consulta/exportación bajo autorización. Cobertura, retención, privacidad e inmutabilidad técnica requieren especificación. Nunca registrar secretos ni contraseñas en claro.

## Integridad
REQ-INT-001 integridad estructural, transaccional y empresarial; 002 no dejar estados inválidos por operaciones parciales; 003 detectar alteraciones no autorizadas de evidencias; 004 verificar integridad de backups/restauraciones.

## Disponibilidad
REQ-AVAIL-001 objetivo mínimo 99.9 % mensual; 002 monitoreo continuo de servicios críticos; 003 recuperación controlada; 004 pruebas periódicas de continuidad; 005 interrupciones/degradaciones registradas y medibles. Fórmula, servicios medidos, exclusiones, ventanas de mantenimiento, SLO/SLA, presupuesto de error, RPO y RTO pendientes.

## Manufactura
REQ-MFG-001 discreta: BOM, rutas, operaciones, ensamble y genealogía; 002 repetitiva: líneas, estaciones, ciclos, turnos y tasas; 003 procesos: recetas, formulaciones, lotes, rendimientos y coproductos; 004 bajo pedido: pedido cliente, ingeniería específica y configuración; 005 coexistencia e híbridos; 006 trazabilidad hacia adelante y atrás; 007 revisión/versionado de BOM, rutas y recetas; 008 scrap, retrabajo y no conformes; 009 unidades y conversiones controladas; 010 concurrencia y prevención de duplicados.

## Red
REQ-NET-001 no confirmar éxito antes de confirmación servidor; 002 reintentos idempotentes cuando aplique; 003 recuperación ante interrupciones según política; 004 errores claros y correlacionables; 005 rechazo de entradas inválidas.

## Seguridad
REQ-SEC-001 Zero Trust y mínimo privilegio; 002 contraseñas Argon2id calibrado; 003 autorización server-side por operación; 004 TLS 1.3 en comunicaciones protegidas con excepciones locales documentadas; 005 gestión segura de certificados/secretos; 006 protección frente a fuerza bruta, enumeración y abuso de sesión; 007 auditoría de operaciones/eventos de seguridad.

## Despliegue y persistencia
REQ-DEP-001 PostgreSQL inicial; 002 SQLite prohibido en todos los entornos/componentes; 003 dominio desacoplado mediante puertos/adaptadores; 004 otro motor solo compatible tras implementación y pruebas; 005 equivalencia SaaS/on-premise según matriz; 006 configuración externa y secretos protegidos; 007 migraciones/updates controlados y reversibles o recuperación documentada; 008 backups/restores probados; 009 funciones esenciales on-premise sin dependencia de proveedores comerciales externos.

## Criterios de aceptación
**Centralización:** AC-DATA-001 empleado único; 002 producción consulta empleado mediante contrato; 003 producción no modifica expediente; 004 consulta inventario con consistencia definida; 005 cambios de inventario por operación del propietario; 006 material IQC rechazado no disponible a producción; 007 consulta consolidada sin fuente duplicada; 008 escrituras cruzadas bloqueadas; 009 auditoría de cambios críticos; 010 extracción piloto sin duplicar fuente.

**Auditoría/integridad:** AC-AUDIT-001 reconstrucción de operación crítica; 002 usuario no autorizado no altera evidencia; 003 modificación identifica actor/fecha/motivo/resultado; AC-INT-001 fallos no dejan transacciones inconsistentes; 002 detección de alteración; 003 restauración con integridad comprobable.

**Disponibilidad:** AC-AVAIL-001 demostrar ≥99.9 % mensual según fórmula aprobada; 002 recuperación dentro del RTO; 003 pérdida bajo RPO; 004 incidentes medibles/auditables.

**Manufactura:** AC-MFG-001..010 demostrar órdenes discretas, repetitivas, de proceso y bajo pedido, coexistencia, revisión histórica, genealogía, scrap/retrabajo, UOM y concurrencia. Casos detallados se especificarán por dominio antes de aceptación.