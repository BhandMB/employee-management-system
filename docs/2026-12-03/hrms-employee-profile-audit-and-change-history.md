# Employee profile audit and change history

## Goal
Make sensitive employee-profile changes attributable and reviewable without turning audit logs into a second copy of the employee database.

## Events to capture
Record profile creation, edits to selected business fields, department or manager changes, status transitions, and privileged administrative actions. Each event should include an immutable event ID, employee ID, actor ID, timestamp, action, request correlation ID, and a concise list of changed field names.

## Data minimization
Do not store passwords, authentication tokens, full request bodies, or unnecessary personal values in audit events. For fields where before/after values are essential, classify the data and mask or omit sensitive values. Restrict audit access separately from ordinary employee read access.

## Reliability
Write the business change and its audit event in the same transaction, or use a documented outbox pattern if events are published asynchronously. An employee update must not succeed while silently losing its required audit evidence.

## Review workflow
Provide authorized reviewers with filters by employee, actor, event type, and date range. Export should be permission-gated, logged, and bounded by a maximum range.

## Acceptance checks
- A failed update creates neither a profile change nor a success audit event.
- A successful department transfer records actor, time, and changed field names.
- Ordinary employees cannot browse another employee's audit history.
- Audit entries cannot be edited through application APIs.
- Export activity itself is auditable.

## Retention
Define a retention period with the organization and legal requirements. Expiry must be controlled and documented rather than implemented as ad hoc deletion.
