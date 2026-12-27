---
name: cloud-security-audit
description: Reviews authorized cloud environments for IAM over-permission, public storage, network exposure, key management, logging and configuration risks using least-privilege read-only assessment.
---

# Cloud Security Audit

## Coverage
- IAM users, roles, policies, trust relationships and privilege boundaries.
- Public object storage and overly broad bucket/container policies.
- Network security groups, firewall rules and public management exposure.
- Secrets and key management configuration (never reveal secret material).
- Logging, audit trails, monitoring and alerting coverage.
- Encryption at rest/in transit and backup protection.
- Metadata service and workload identity configuration.
- Public endpoints and resource exposure.

## Method
Use only the explicitly authorized account, subscription, project and regions. Prefer read-only inventory and configuration review. Validate effective access without accessing sensitive object contents.

## Evidence
Record provider, account/project alias, region, resource identifier (redacted where needed), policy/configuration excerpt, effective exposure, impact and remediation. Do not claim a permission is exploitable without demonstrating the effective path safely.

## Safety
No key extraction, secret retrieval, resource modification, privilege escalation, persistence, destructive actions or cross-account access. Require explicit approval for any active validation.
