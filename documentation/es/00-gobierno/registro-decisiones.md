---
document_id: GOV-002
title: "Registro de decisiones"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Registro de decisiones de producto

**Estado:** directrices comunicadas como aprobadas; no sustituye ADRs técnicos.

| ID | Decisión |
|---|---|
| DEC-001 | Plataforma integral ERP + MES |
| DEC-002 | Multiempresa y multiplanta |
| DEC-003 | TypeScript con tipado estricto |
| DEC-004 | Español e inglés desde el inicio |
| DEC-005 | PostgreSQL como motor inicial |
| DEC-006 | Prohibición absoluta de SQLite en cualquier entorno/componente |
| DEC-007 | Independencia arquitectónica del motor de persistencia |
| DEC-008 | Argon2id para contraseñas |
| DEC-009 | Zero Trust y mínimo privilegio |
| DEC-010 | Monolito modular inicial |
| DEC-011 | Preparado para evolución a microservicios |
| DEC-012 | Personalización visual desde web |
| DEC-013 | Soporte de los principales modelos de manufactura |
| DEC-014 | Sin operación offline en primera versión |
| DEC-015 | Despliegue SaaS y privado/on-premise |
| DEC-016 | TLS 1.3 en comunicaciones de red protegidas, con excepciones locales documentadas |
| DEC-017 | Certificados autofirmados/CA local para desarrollo |
| DEC-018 | Cloudflare API Token de privilegios mínimos para DNS-01 si aplica; Origin CA opcional en arquitectura compatible |
| DEC-019 | Monolito modular auténtico y extracción progresiva, segura y controlada |
| DEC-020 | Centralización lógica, fuente de verdad por entidad, propiedad de datos por módulo y prohibición de escrituras externas no autorizadas |

**Identidad:** nombre oficial CIG ONE; ID CIG-ONE.

## Objetivos pendientes de formalización
- Disponibilidad mínima objetivo: 99.9 % mensual. Faltan definición de servicio, fórmula, alcance, exclusiones, SLO/SLA y presupuesto de error; no es disponibilidad demostrada.
- Trazabilidad integral auditable e integridad verificable: principios rectores pendientes de especificación técnica y evidencias.

## ADRs pendientes
Stack y versiones, ORM, esquemas PostgreSQL, multitenancy, almacenamiento documental, mensajería, caché, alta disponibilidad y RPO/RTO.