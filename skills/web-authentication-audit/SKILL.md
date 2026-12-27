---
name: web-authentication-audit
description: Assesses authorized web authentication, session management, OAuth2/OIDC, JWT, MFA, password recovery and access-control boundaries using approved test accounts.
---

# Web Authentication and Session Audit

## Coverage
- Login, logout, registration and account recovery flows.
- MFA enrollment, challenge, recovery and enforcement.
- Session creation, rotation, expiration, invalidation and cookie flags.
- OAuth 2.0/OIDC redirect validation, state, nonce, PKCE and token audience/issuer.
- JWT signature, algorithm, key handling, claims, expiry and revocation.
- Password reset and account enumeration behavior.
- Role enforcement and authenticated route protection.

## Method
Map the normal flow first. Use only operator-provided test accounts and compare roles/accounts only where explicitly authorized. Prefer passive inspection and safe boundary tests. Do not attempt password spraying, credential stuffing, MFA fatigue or bypasses against real users.

## Evidence
Capture sanitized requests/responses and document preconditions, expected/actual behavior, impact, confidence and remediation. Treat a suspicious response as a hypothesis until independently verified.

## Safety
Never obtain, guess or reuse third-party credentials; never access another user's private data. Do not alter real accounts or MFA settings. Stop on unexpected account lockout or service impact.
