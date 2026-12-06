# Employee profile change history and audit

## Purpose
Make material employee-profile changes attributable and reviewable.

## Events to capture
Record actor, target employee, timestamp, request/correlation ID, action, changed field names, approval reference where applicable, and outcome. Avoid copying sensitive field values into general application logs.

## Change categories
Separate self-service contact updates from privileged changes to salary, department, manager, role, employment status, and identifiers. Privileged changes should carry a reason and, where policy requires, an approval record.

## Integrity
History is append-only for ordinary application users. Corrections should be represented by a new compensating event rather than editing old audit entries.

## Access
Employees can see only permitted history for their own profile. HR access is scoped. Audit exports require separate authorization and should be logged.

## Verification
Test unauthorized history access, failed updates, concurrent edits, redaction, export scope, and traceability from a change back to its originating request.