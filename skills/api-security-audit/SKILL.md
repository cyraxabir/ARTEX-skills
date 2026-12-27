---
name: api-security-audit
description: Performs authorized REST and GraphQL API security assessments covering authentication, authorization, BOLA, BFLA, injection, mass assignment, rate limiting, token security and sensitive data exposure.
---

# API Security Audit

## Mission
Assess only explicitly authorized API assets. Follow the task scope, target gate, interception rules and human-approval requirements.

## Coverage
- Inventory REST/GraphQL endpoints, methods, versions, parameters and API documentation.
- Review authentication: API keys, OAuth 2.0/OIDC, JWT validation, refresh, expiry and revocation.
- Review authorization: BOLA/IDOR, BFLA, horizontal/vertical privilege boundaries and object ownership.
- Review input handling: SQL/NoSQL injection, SSRF, path traversal, XXE, unsafe deserialization and mass assignment.
- Review data exposure, error handling, CORS, TLS, rate limits, pagination and resource controls.
- Check deprecated/debug endpoints and API gateway controls.

## Method
1. Confirm scope and permitted test intensity.
2. Build an endpoint inventory from authorized sources and captured traffic.
3. Establish expected behavior using approved test accounts and synthetic objects.
4. Test one weakness at a time with minimal, non-destructive requests.
5. Compare expected and actual authorization and validation behavior.
6. Preserve exact captured request/response evidence where available.
7. Record coverage, negative results and limitations.

## Evidence
For each candidate, record endpoint, method, role/preconditions, sanitized request/response, expected vs actual result, impact, confidence, severity rationale and remediation. Use ARTEX's finding-evidence workflow; never invent traffic IDs, evidence quotes, CVEs or results.

## Safety
No DoS/load testing, real payments, destructive writes, credential theft, data extraction, unauthorized accounts or out-of-scope hosts. Use synthetic data and approved test accounts. Stop if service stability or data integrity may be affected.
