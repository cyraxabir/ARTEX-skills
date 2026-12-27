---
name: business-logic-audit
description: Identifies authorized application workflow flaws, state-transition bypasses, parameter tampering, ownership checks and transaction validation weaknesses using safe test workflows.
---

# Business Logic Security Audit

## Coverage
- Workflow sequencing and mandatory-step enforcement.
- Server-side validation of price, quantity, status and ownership fields.
- State transitions, approval boundaries and separation of duties.
- Duplicate submission and idempotency behavior.
- Race-condition indicators using safe, low-volume test cases.
- Role/tenant isolation and object ownership.
- Trust in client-controlled fields and mass assignment.

## Method
Document the intended workflow and expected state machine before testing. Use a dedicated test tenant, synthetic records and test-mode transactions. Change one variable at a time. Verify whether the server enforces business rules independently of the client.

## Evidence
Record workflow preconditions, test account role, request/response, expected vs actual state, demonstrated impact and remediation. Clearly distinguish design ambiguity from a security defect.

## Safety
Never trigger real payments, refunds, transfers, purchases, notifications to real customers or irreversible actions. No high-volume concurrency or destructive state changes. Obtain approval for any state-changing test.
