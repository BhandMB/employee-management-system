# HRMS Employee Status History and Effective-Date Invariants

**Date:** 2026-12-14  
**Document type:** Engineering design and review note

## Objective

Define how employee status changes should be represented over time so that active headcount, historical reports, access decisions, and downstream workflows use consistent semantics.

## Proposed rules

- Record each status transition as an auditable event with the employee identifier, prior status, new status, effective date, actor, reason, and creation timestamp.
- Distinguish the time a change is entered from the date it becomes effective.
- Reject invalid transitions, such as reactivating a record that has not completed the required separation review.
- Prevent overlapping or contradictory effective periods for the same employee.
- Define how future-dated changes affect current access and reporting.
- Preserve historical events rather than overwriting the only copy of a prior status.

## Validation and tests

- Verify allowed and disallowed transitions for every supported status.
- Test future-dated and backdated changes around reporting boundaries.
- Confirm that current headcount uses the effective status for the requested date.
- Confirm that unauthorized roles cannot alter status history.
- Verify audit records are retained when a transition is reversed or corrected.

## Scope note

This is design guidance. It does not claim that these rules are already implemented in the repository.
