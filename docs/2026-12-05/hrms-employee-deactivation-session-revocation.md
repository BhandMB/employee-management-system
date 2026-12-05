# Employee deactivation and session revocation

## State transition
Deactivation is a controlled transition from an active account to an inactive account. Preserve the employee record and historical references; do not cascade-delete business history.

## Required behavior
1. Verify actor permission and capture a reason.
2. Mark the account inactive and prevent new authentication.
3. Revoke refresh tokens or server-side sessions and invalidate remember-me credentials.
4. Ensure already-issued access tokens are rejected through a revocation/version check or a suitably short expiry policy.
5. Preserve payroll, attendance, leave, and audit records.
6. Emit an audit event and notify approved stakeholders.

## Reactivation
Require an authorized actor, an explicit reason, and fresh credential or identity verification where policy requires it. Do not automatically restore old sessions.

## Tests
Verify login denial, token invalidation, access denial on existing sessions, preservation of historical records, and audit completeness. Confirm that deactivation is idempotent and concurrent requests cannot produce inconsistent states.