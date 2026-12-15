# Employee Deactivation and Access Revocation

## Objective
Ensure employment status changes and application access changes are coordinated, auditable operations.

## Required sequence
1. Validate the requested effective date and the caller's HR authorization.
2. Record the approved employment-status transition.
3. Revoke or schedule revocation of active sessions, refresh tokens, and assigned application roles.
4. Disable future sign-in while preserving records needed for audit and reporting.
5. Confirm dependent workflows such as pending approvals and assigned assets have an owner.

## Consistency safeguards
Treat the status change as a business operation with explicit success and failure states. If identity-provider revocation fails, surface a retryable operational alert; do not report complete revocation until confirmed. Make retries idempotent.

## Audit fields
Capture employee reference, prior and new status, effective timestamp, initiating actor, approval reference, and result of each access-revocation step. Do not log credentials or token values.

## Acceptance checks
- A deactivated account cannot start a new authenticated session.
- Existing sessions are invalidated according to the configured security model.
- Historical HR records remain readable to authorized auditors.
- Repeated requests do not create duplicate transitions or inconsistent states.