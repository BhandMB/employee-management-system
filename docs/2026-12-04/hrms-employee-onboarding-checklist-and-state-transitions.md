# Employee onboarding checklist and state transitions

## Purpose
Define a controlled onboarding lifecycle so incomplete employee records are not treated as active employees.

## Suggested states
DRAFT, PENDING_REVIEW, READY, ACTIVE, and CANCELLED. Define permitted transitions centrally and reject invalid transitions with a stable conflict response.

## Required evidence
Track completion of identity and contact details, department assignment, manager assignment, employment details, required documents, and account provisioning. Store completion status and reviewer identity rather than copying sensitive document contents into workflow history.

## Controls
Only authorized roles may approve activation. Prevent activation when mandatory fields or approvals are missing. Provisioning retries should be idempotent and should not create duplicate user accounts.

## Acceptance checks
- Incomplete onboarding cannot transition to ACTIVE.
- A cancelled onboarding cannot be activated without an explicit reopen workflow.
- Each transition records actor, timestamp, and reason.
- Repeated provisioning requests do not create duplicate accounts.
- Employee access begins only after the approved activation transition.
