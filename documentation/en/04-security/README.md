---
document_id: SEC-001
title: "Security and privacy"
version: 0.1.0
language: en
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Security and privacy

Principles: Zero Trust, least privilege, defense in depth, default deny, secure design, boundary validation, secret management and audit.

References to assess: OWASP ASVS 5.0, OWASP Top 10, OWASP API Security Top 10, OWASP Cheat Sheets, NIST CSF 2.0, SP 800-53, SP 800-63, CIS Benchmarks, ISO/IEC 27001/27002, ISO/IEC 25010 and applicable Mexican/other jurisdictional laws. Referencing is not certification or demonstrated compliance.

Identity: sign-in/out, policy-based registration, secure recovery, password changes, MFA, session revocation, throttling, brute-force/credential-stuffing/enumeration defenses, secure cookies, CSRF and auditing. Authorization server-side.

Passwords: Argon2id, unique salts, calibrated parameters and rehash upgrades. Never store plaintext; do not use MD5/SHA-1/bcrypt for password storage.

TLS 1.3 for protected network traffic. Never disable certificate validation. Development uses explicit local/self-signed CA and SAN. Distinguish Edge/Origin. Cloudflare DNS-01 only if provider/zone selected and least-privilege token used.

At-rest disk/database/backup/file encryption and key management need specification. Cryptographic agility and PQC evaluation require ADR before becoming implementable requirements.

Audit evidence needs separate access control, tamper protection, retention and controlled export. Never log secrets or excessive personal data. Evaluate hash chaining/WORM/external storage; hash chaining alone cannot prevent privileged full-chain rewrite.

Privacy requires data inventory/classification, purpose, retention, rights, transfers and jurisdictional review.