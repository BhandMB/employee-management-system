# Employee Record Ownership and Field-Level Edit Permissions

## Purpose

Clarify which roles may view or change employee attributes and prevent broad edit permissions from exposing sensitive fields.

## Field classification

Group attributes into public directory data, employee-editable profile data, HR-managed employment data, and restricted payroll or identity data. Assign a data owner and retention rule to each group.

## Authorization model

Evaluate both the actor's role and the target employee scope. Employees may update only explicitly permitted fields on their own profile. HR access should be constrained by assigned organizational scope where applicable. Administrative access should still be audited.

## Update contract

Use dedicated request DTOs for each actor/workflow rather than binding arbitrary entity fields. Reject unknown or immutable fields. Apply server-side validation and preserve fields omitted from partial updates.

## Audit requirements

Record actor, target employee, changed field names, timestamp, reason where required, and outcome. Mask sensitive before/after values in general audit views.

## Verification scenarios

Attempt mass assignment of role, salary, employee number, and account status. Test self-service updates, HR scope boundaries, partial updates, and unauthorized direct API calls.

## Acceptance criteria

The field matrix is approved, endpoint permissions are mapped, and negative tests demonstrate that clients cannot modify fields outside their authority.
