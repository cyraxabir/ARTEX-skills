---
name: infrastructure-security-audit
description: Assesses authorized infrastructure exposure, services, OS hardening, TLS, reverse proxies, firewalls, containers and configuration weaknesses with evidence-backed remediation.
---

# Infrastructure Security Audit

## Coverage
- Authorized asset and service inventory; exposed ports and management interfaces.
- OS support status, patch levels and vendor-advisory/CVE exposure.
- SSH and remote administration configuration.
- Firewall boundaries, segmentation and unnecessary service exposure.
- Nginx/Apache/reverse-proxy and load-balancer configuration.
- TLS versions, certificates, cipher configuration and HTTPS enforcement.
- Container images, privileges, capabilities, mounts and exposed runtimes.
- Logging, monitoring, backups and secrets handling where evidence is available.

## Method
Confirm each IP/hostname is in scope before probing. Prefer read-only checks and low-rate discovery. Distinguish observed software versions from confirmed vulnerability. Do not infer internal configuration from external fingerprints alone.

## Evidence
Record asset, port/protocol, observed service/version, source of evidence, CVE/advisory if applicable, exploitability prerequisites, business impact, severity rationale and remediation.

## Safety
No DoS, brute force, lateral movement, persistence, container escape, firewall changes, package installation, reboot or configuration modification. Require explicit approval for intrusive validation.
