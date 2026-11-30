# Employee Merge and Duplicate Resolution Policy

## Purpose

Define a controlled process for resolving duplicate employee records without losing employment history, auditability, or references from related HRMS modules. This is a proposed policy and does not assert that merge functionality is implemented.

## Detection signals

Potential duplicates may be identified using combinations of employee number, verified work email, government or payroll identifier where legally permitted, and normalized name plus date-of-birth signals where policy allows. A name match alone must never trigger an automatic merge.

## Review workflow

1. Flag candidates with a reason code and confidence level.
2. Restrict candidate details to authorized HR reviewers.
3. Compare authoritative identifiers and employment history.
4. Select the surviving employee record and document the rationale.
5. Require a second reviewer for records connected to payroll, statutory reporting, or active employment.
6. Record the decision and notify relevant system owners where downstream reconciliation is required.

## Merge invariants

- Employee identifiers must remain traceable; never silently recycle a retired identifier.
- Preserve original record IDs in a restricted alias or merge-history table.
- Repoint foreign-key relationships transactionally and validate row counts.
- Do not combine conflicting payroll, attendance, leave, or bank details without explicit review.
- Preserve audit events and original effective dates.
- Ensure the surviving record does not gain permissions merely because two records were merged.

## Rejection and reversal

If evidence is insufficient, mark the candidate pair as reviewed-but-not-merged. A reversal must be a separately authorized operation with a documented reason and a reconciliation plan for dependent records. Avoid destructive deletion as a shortcut.

## Verification scenarios

- Similar names with different employee numbers are not merged automatically.
- Exact duplicate identifiers are surfaced for authorized review.
- A merge preserves attendance, leave, payroll, and document references.
- A conflicting payroll profile blocks the merge pending resolution.
- Unauthorized users cannot view or execute merge actions.
- Audit history shows both source records, survivor, reviewer, timestamp, and rationale.

## Acceptance criteria

The product defines duplicate signals, reviewer permissions, merge invariants, rollback boundaries, and downstream reconciliation. Tests cover duplicate detection, authorization, transactional failure, and preservation of historical references.
