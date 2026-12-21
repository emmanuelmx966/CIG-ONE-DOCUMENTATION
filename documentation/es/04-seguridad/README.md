---
document_id: SEC-001
title: "Seguridad y privacidad"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Seguridad y privacidad

Principios: Zero Trust, mínimo privilegio, defensa en profundidad, default deny, seguridad por diseño, validación fronteriza, secretos protegidos y auditoría.

Referencias a evaluar: OWASP ASVS 5.0, OWASP Top 10, OWASP API Security Top 10, OWASP Cheat Sheets, NIST CSF 2.0, SP 800-53, SP 800-63, CIS Benchmarks, ISO/IEC 27001/27002, ISO/IEC 25010 y legislación aplicable en México y otras jurisdicciones. Referencia no equivale a certificación ni cumplimiento demostrado.

Identidad: login/logout, registro según política, recuperación segura, cambio de contraseña, MFA, sesiones/revocación, rate limiting, protección brute-force/credential stuffing/enumeración, cookies seguras, CSRF y auditoría. Autorización server-side.

Contraseñas: Argon2id, salts únicos, parámetros calibrados y rehash al elevar parámetros. No almacenar contraseñas en claro; no usar MD5/SHA-1/bcrypt para almacenamiento.

TLS 1.3 para comunicaciones de red protegidas. No desactivar validación. Desarrollo con CA local/autofirmada, SAN y confianza explícita. Diferenciar Edge y Origin. DNS-01 con Cloudflare solo si se selecciona proveedor/zona y token de mínimo privilegio.

Cifrado en reposo de discos, DB, backups y archivos y gestión de claves requieren especificación. Agilidad criptográfica y evaluación PQC pendientes de ADR; perfiles y transición deben validarse antes de convertirlos en requisitos implementables.

Auditoría: acceso separado, protección contra manipulación, retención, acceso auditado y exportación controlada. No registrar secretos ni datos excesivos. Evaluar hash chaining/WORM/almacenamiento externo; hash chaining por sí solo no impide que un administrador privilegiado reescriba toda la cadena.

Privacidad legal requiere inventario, clasificación, finalidad, retención, derechos, transferencias y revisión por jurisdicción.