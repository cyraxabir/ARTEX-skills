---
name: kubernetes-security-audit
description: Audits explicitly authorized Kubernetes clusters for RBAC, workload security contexts, secrets exposure, network policies, ingress and control-plane misconfigurations using read-only checks.
---

# Kubernetes Security Audit

## Coverage
- API server exposure and authentication configuration.
- RBAC roles, bindings and excessive permissions.
- ServiceAccount token automount and secret access.
- Pod security context, privileged mode, capabilities and host namespaces.
- hostPath/hostNetwork/hostPID/hostIPC and writable mounts.
- NetworkPolicies, ingress, NodePort and service exposure.
- Image provenance, tags, known CVEs and registry configuration.
- Secrets handling, audit logging and admission controls.
- etcd/control-plane security only when explicitly in scope and accessible.

## Method
Confirm cluster/context/namespace and written authorization. Prefer read-only kubectl/API inspection. Identify the exact resource and namespace for every observation. Separate cluster-wide facts from namespace-limited observations.

## Evidence
Record cluster identifier (non-sensitive), namespace, resource kind/name, relevant sanitized configuration excerpt, risk, privilege required and remediation. Never copy secret values into reports.

## Safety
Do not apply/delete/patch resources, exec into workloads, read secret payloads, alter RBAC, restart workloads, run stress tests or access other tenants. Request approval before any state-changing validation.
