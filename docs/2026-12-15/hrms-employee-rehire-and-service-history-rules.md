# Employee Rehire and Service History Rules

## Purpose
Define how the HRMS should represent a person who leaves the organization and later returns without erasing their earlier employment history.

## Identity and employment periods
- Keep a stable person/employee identity separate from each employment period.
- Represent every joining-to-exit interval as a distinct employment record with start date, end date, department, designation, and status.
- Never reopen an old period by overwriting its exit date when a new joining occurs.
- Enforce non-overlapping active periods for the same person unless a documented concurrent-employment policy permits them.

## Rehire workflow
1. Search for an existing person using verified identifiers before creating a new profile.
2. Present a possible-match review; do not merge records automatically on name alone.
3. Create a new employment period and capture the rehire approval reference.
4. Re-evaluate role assignments, reporting line, access, and mandatory onboarding tasks.
5. Preserve historical payroll, attendance, leave, and audit records under the correct period.

## Authorization and audit
Only authorized HR users should initiate rehire. Record actor, timestamp, previous status, new status, effective date, and approval evidence. Sensitive identifiers should be masked in ordinary logs.

## Acceptance checks
- A rehired person retains one person identity and multiple employment periods.
- Historical reports remain attributable to the correct period.
- A duplicate active period is rejected with a useful validation error.
- Rehire does not silently restore old privileged access.

## Open implementation questions
Confirm whether employee IDs are person-level or employment-period-level, and define how downstream payroll integrations identify a period.