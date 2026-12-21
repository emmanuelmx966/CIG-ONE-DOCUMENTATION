---
document_id: GOV-001
title: "Gobierno documental"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Gobierno documental

1. Cada documento tendrá ID, título, versión, idioma, estado y fecha.
2. Los equivalentes ES/EN compartirán ID y versión.
3. Las decisiones registrarán contexto, alternativas, consecuencias y aprobación.
4. No se inferirá aprobación por silencio o inclusión en un borrador.
5. Toda discrepancia se registra y resuelve antes de continuar el trabajo afectado.
6. Trazabilidad: REQ → SPEC → TASK → CODE → TEST → EVIDENCE → ACCEPTANCE.
7. No se cierra una fase sin criterios demostrados y aprobación explícita.

| Estado | Significado |
|---|---|
| DRAFT | Borrador, no aprobado |
| READY | Preparado; dependencias verificadas |
| IN_PROGRESS | Trabajo autorizado en curso |
| BLOCKED | Bloqueado |
| IN_REVIEW | En revisión |
| VERIFIED | Evidencia revisada |
| APPROVED | Aprobación formal |
| REJECTED | Rechazado |

Todo cambio debe evaluar impactos en requisitos, arquitectura, datos, seguridad, riesgos, pruebas, documentación y roadmap. Cambios a directrices aprobadas requieren decisión/ADR y aprobación.