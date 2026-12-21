---
document_id: DEP-001
title: "Instalación y despliegue"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Instalación y despliegue

Modalidades: SaaS multi-tenant con aislamiento demostrado y despliegue privado/on-premise. Ambos deben cumplir matriz de equivalencia funcional, seguridad y operación.

Principios: configuración externa, secretos protegidos, instalación reproducible, mínimo privilegio, migraciones controladas, backup/restore probado, actualizaciones con rollback y observabilidad.

PostgreSQL de desarrollo: evaluar distribución portable en espacio de usuario, sin instalación global ni sudo cuando el entorno lo requiera. Verificar inicialización, arranque/parada, conexión, persistencia, migraciones, backup y restauración. Si falla, detener; nunca sustituir por SQLite.

Instalaciones privadas no dependerán de proveedores comerciales externos para funciones esenciales. Sistemas operativos, empaquetado, red, secretos, topología y capacidad quedan pendientes.