# Employee deactivation and access revocation

## Goal
Make employee offboarding consistent across HR records, application access, and outstanding work.

## Workflow
A deactivation request should capture effective date, reason category, requester, and required approval. At the effective transition, disable sign-in, revoke active sessions or refresh tokens, and prevent new privileged actions. Preserve historical employee and transaction records needed for business and legal purposes.

## Dependency review
Define handling for assigned approvals, pending leave, payroll processing, manager responsibilities, and owned resources. Reassign work explicitly rather than deleting ownership relationships.

## Reliability
Make downstream revocation idempotent and retryable. Record completion or failure for each dependent system so partial offboarding is visible.

## Acceptance checks
- A deactivated account cannot start a new session.
- Existing sessions are invalidated according to policy.
- Historical records remain attributable.
- Repeated offboarding events do not corrupt state.
- Reactivation requires an authorized, audited workflow.
