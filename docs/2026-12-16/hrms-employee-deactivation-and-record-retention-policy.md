# Employee Deactivation and Record Retention Policy

## Purpose

Define a consistent, reviewable approach for deactivating employee accounts while retaining the historical records needed for legitimate HR and audit purposes. This document is a design and review guide; it does not claim that these controls are already implemented.

## Deactivation versus deletion

- Deactivation should prevent a former employee from signing in.
- Historical employee, attendance, leave, and payroll references should remain interpretable.
- Hard deletion should be exceptional and subject to an approved retention and privacy process.
- A deactivated employee must not appear in active-employee counts, but may remain visible in authorized historical reports.

## Recommended workflow

1. Confirm the employee identifier and effective separation date.
2. Verify that the requester has the required HR or administrator permission.
3. Record the reason category and approval reference without placing unnecessary sensitive details in free text.
4. Disable the associated login account and revoke active sessions or tokens.
5. Mark the employment record inactive using an effective date.
6. Preserve relationships to historical transactions.
7. Record who performed the action and when.
8. Confirm that the employee can no longer authenticate and that historical reports remain consistent.

## Authorization checks

- Employees must not deactivate themselves through ordinary profile-edit endpoints.
- HR users may perform the workflow only if the application permission model explicitly grants it.
- Administrative overrides should be auditable.
- Every state-changing endpoint should enforce authorization on the server, not only in the UI.

## Data and reporting rules

- Active headcount should use the employment status and effective date consistently.
- Historical reports should include records that were active during the requested reporting period.
- Deactivation must not cascade-delete payroll, attendance, leave, or audit history.
- Rehire should be modelled explicitly; avoid silently reactivating an old login without review.

## Acceptance checks

- A deactivated account cannot authenticate.
- Existing historical records remain accessible to authorized roles.
- Active headcount excludes the employee after the effective date.
- Reports for earlier periods remain unchanged.
- Unauthorized users receive a consistent forbidden response.
- The action produces an audit event with actor, target, timestamp, and outcome.

## Open implementation questions

Before implementation, confirm the existing employee status model, user-to-employee relationship, session/token strategy, audit mechanism, and applicable retention requirements.
