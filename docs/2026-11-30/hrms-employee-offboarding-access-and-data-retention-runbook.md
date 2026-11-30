# Employee Offboarding Access and Data Retention Runbook

## Purpose

Provide a controlled checklist for employee offboarding while preserving required business records and limiting unnecessary access. Apply the organization's approved legal and retention policy before execution.

## Before the final working day

- Confirm the authorized offboarding request and effective date.
- Identify active sessions, API tokens, assigned devices, and delegated approvals.
- Transfer ownership of business records and pending HR workflows.
- Confirm payroll, leave encashment, and asset-return dependencies.
- Identify records subject to legal hold or statutory retention.

## At the effective time

1. Disable interactive sign-in and revoke active sessions.
2. Revoke or rotate credentials and tokens associated with the departing user.
3. Remove role assignments and delegated access.
4. Preserve employee and transaction history required for audit or reporting.
5. Prevent the account from being reactivated through an ordinary self-service flow.
6. Record each action and its outcome.

## Data handling

Do not delete an employee record merely to remove access. Apply retention schedules to personal data, documents, exports, and backups. Where deletion or anonymization is required, use an approved process that preserves referential integrity and legally required records.

## Exception handling

For delayed termination notices, disputed dates, leave extensions, or legal holds, pause irreversible data actions and obtain HR/legal approval. Escalate any failure to revoke access immediately.

## Verification

- Confirm login is denied after the effective time.
- Confirm existing sessions and refresh tokens no longer work.
- Confirm privileged roles and delegations are removed.
- Confirm required historical payroll and attendance reports remain available to authorized roles.
- Confirm the action log contains timestamps, actor, outcome, and any exception.

## Completion evidence

Record the request reference, effective timestamp, systems checked, actions completed, exceptions, approver, and final verification result. Do not include passwords, tokens, or unnecessary personal data in the evidence.
