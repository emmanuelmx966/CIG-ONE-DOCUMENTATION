# CIG ONE — Documentación del proyecto / Project Documentation

> **Plataforma empresarial integral ERP + MES / Integrated enterprise platform ERP + MES**  
> **Línea base documental / Documentation baseline:** 0.1.0  
> **Estado / Status:** DRAFT — Descubrimiento y consolidación / Discovery and scope consolidation

---

## Español

CIG ONE es el proyecto de una plataforma empresarial integrada que busca unificar procesos administrativos, operativos e industriales en un entorno común. El alcance objetivo combina ERP y MES, con soporte previsto para organizaciones multiempresa, multiplanta y distintos modelos de manufactura.

### Estado actual
- Fase 0 — Descubrimiento y alcance; todavía no cerrada.
- Implementación no iniciada.
- Stack tecnológico inicial pendiente de selección.
- Dirección arquitectónica conceptual registrada; arquitectura técnica detallada pendiente.
- 20 decisiones de producto registradas.
- Disponibilidad mínima objetivo: 99.9 % mensual; medición, alcance, SLO/SLA, exclusiones, RPO y RTO pendientes de formalización.
- Trazabilidad auditable e integridad verificable establecidas como principios rectores.

### Principios fundamentales
- Una plataforma empresarial y una fuente de verdad por entidad.
- Propiedad de datos por módulo; sin escrituras directas no autorizadas entre dominios.
- Monolito modular auténtico inicialmente, preparado para extracción progresiva.
- PostgreSQL como motor inicial; independencia arquitectónica de persistencia.
- Prohibición absoluta de SQLite.
- Zero Trust, mínimo privilegio y autorización del lado servidor.
- Español e inglés desde la primera versión.
- Despliegue SaaS y privado/on-premise.
- Sin operación offline en la primera versión.

**[Abrir documentación en español](documentation/es/README.md)**

---

## English

CIG ONE is the project for an integrated enterprise platform intended to unify administrative, operational and industrial processes in one environment. Its target scope combines ERP and MES, with planned support for multi-company, multi-plant organizations and multiple manufacturing models.

### Current status
- Phase 0 — Discovery and scope; not yet closed.
- Implementation has not started.
- Initial technology stack pending selection.
- Conceptual architecture direction recorded; detailed technical architecture pending.
- 20 product decisions recorded.
- Minimum availability target: 99.9% monthly; measurement, scope, SLO/SLA, exclusions, RPO and RTO require formalization.
- Auditable traceability and verifiable data integrity established as guiding principles.

### Fundamental principles
- One enterprise platform and one source of truth per entity.
- Module data ownership; no unauthorized direct cross-domain writes.
- Genuine modular monolith initially, prepared for progressive extraction.
- PostgreSQL as initial engine; architectural persistence independence.
- Absolute SQLite prohibition.
- Zero Trust, least privilege and server-side authorization.
- Spanish and English from the first release.
- SaaS and private/on-premises deployment.
- No offline operation in the first release.

**[Open English documentation](documentation/en/README.md)**

---

## Roadmap / Hoja de ruta

0. Discovery and scope / Descubrimiento y alcance  
1. Architecture and planning / Arquitectura y planificación  
2. Technical foundation / Fundación técnica  
3. Core and security / Núcleo y seguridad  
4. Design system and internationalization / Sistema visual e internacionalización  
5. ERP  
6. MES  
7. ERP/MES integration / Integración ERP/MES  
8. Comprehensive validation / Validación integral  
9. Operational readiness / Preparación operativa  
10. Audit and delivery / Auditoría y entrega

Implementation must not begin until Phases 0 and 1 have been approved.

## Status and truthfulness / Estado y veracidad

This is a **documentation baseline**, not a software release. No code, deployment, completed test, certification, achieved availability or unverified database compatibility is claimed. Objectives can only be reported as achieved after reproducible verification and recorded evidence.

Esto es una **línea base documental**, no una versión de software. No se declara código, despliegue, prueba completada, certificación, disponibilidad alcanzada ni compatibilidad de bases de datos no verificada. Los objetivos solo podrán declararse cumplidos mediante verificación reproducible y evidencia registrada.

## Document control / Control documental

- Baseline version / Versión de línea base: **0.1.0**
- Languages / Idiomas: **ES / EN**
- Document status / Estado documental: **DRAFT**
- Last baseline update / Última actualización de línea base: **2026-12-21**
- Identifiers / Identificadores: `DEC`, `REQ`, `RSK`, `AC`, `ADR`, `TASK`
