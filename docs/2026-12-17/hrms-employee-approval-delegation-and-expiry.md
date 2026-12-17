# Employee Approval Delegation and Expiry

## Purpose

Define safe delegation for employee lifecycle approvals when an approver is unavailable. Delegations should be scoped by workflow, department, start and end dates, and explicit permission. Expired delegations must stop granting authority automatically. The system should retain the original approver, delegate, action actor, timestamp, and reason in the audit trail. Delegates must not approve their own requests or bypass separation-of-duties rules. QA should cover overlapping delegations, expired windows, revoked access, unauthorized departments, and attempts to self-approve. Confirm the current role model and audit implementation before converting this guide into code.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
