# Employee Reporting-Line Change Effective Dating

## Objective
Represent manager changes accurately without corrupting historical organizational reporting.

## Data rules
A reporting relationship should have a start date and, when superseded, an end date. Prevent overlapping primary-manager assignments for the same employee unless the business explicitly supports matrix reporting. Store the relationship as history rather than overwriting the previous manager.

## Change workflow
- Validate that the new manager is active and eligible to supervise.
- Capture the requested effective date and approval.
- Check for circular reporting relationships before activation.
- Schedule future-dated changes without applying them prematurely.
- Preserve the previous relationship for historical reports.

## Downstream effects
Define how a manager change affects pending approvals, team dashboards, leave requests, and access to subordinate records. Existing approvals should retain their original decision history even if the reporting line changes later.

## Acceptance checks
- Reports for past dates use the manager relationship effective on that date.
- Future changes do not alter current access before their effective date.
- Circular hierarchy assignments are rejected.
- All changes retain actor, approver, effective date, and reason.