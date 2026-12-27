---
name: reconnaissance-audit
description: Performs scoped, low-impact attack-surface discovery, endpoint inventory, technology fingerprinting and service mapping for authorized targets.
---

# Authorized Reconnaissance

## Objectives
Create an accurate inventory of in-scope assets and reachable application surfaces without expanding authorization.

## Coverage
- Exact approved domains, hosts, IPs and URLs.
- DNS records and passive subdomain intelligence, subject to scope rules.
- HTTP routes, API documentation and links from authorized applications.
- Low-rate service identification where explicitly permitted.
- Technology and version fingerprinting with confidence levels.
- Authentication boundaries, entry points and third-party dependencies.

## Method
1. Read the scope and exclusions.
2. Use passive sources first.
3. Validate candidate assets against the allowlist before any active request.
4. Keep request rates conservative and honor 429/503, robots/operational restrictions and stop instructions.
5. Record discovered, unreachable, excluded and unverified assets separately.

## Output
Asset, source, timestamp, scope decision, observed service, confidence, and recommended next assessment area. Third-party intelligence is not proof of asset ownership or authorization.

## Safety
Never scan guessed or out-of-scope hosts, perform brute force, DoS, intrusive enumeration or bypass target gates.
