# Employee Profile Change History and Effective Dates

## Purpose

Define how changes to employment attributes are recorded so historical reports remain explainable. This document is a proposed domain and audit design, not a claim of implementation.

## Attribute classification

Classify fields before deciding how to store history:

- Identity and contact fields: retain change events according to privacy and retention policy.
- Organizational fields: department, manager, location, and job title may require effective dates.
- Employment lifecycle fields: hire, confirmation, suspension, and termination require explicit event dates and authorized transitions.
- Payroll-driving fields: compensation and bank details require stricter access and approval.

## Effective-date semantics

For each effective-dated attribute, define whether the effective date is inclusive, how overlapping intervals are prevented, and how backdated changes are approved. A historical report should use the value effective for its reporting date, not simply the current value.

## Audit record

Capture actor, timestamp, field or event type, prior and new values where justified, effective date, reason code, approval reference, and correlation ID. Mask or omit highly sensitive values from general audit views.

## Correction workflow

A correction to a past effective date should create a new auditable correction event. Do not overwrite the original audit event. Downstream payroll and attendance effects must be assessed before the correction is finalized.

## Verification scenarios

- A department transfer effective next month does not change today's reporting line.
- A backdated title correction preserves the original event and records the correction.
- A payroll-driving field change requires the configured approval.
- An unauthorized employee cannot inspect another employee's change history.
- Historical reports resolve the correct value for a past date.

## Acceptance criteria

The domain model documents effective-date rules, overlap constraints, approval requirements, privacy treatment, and historical query behavior. Tests cover backdating, overlapping intervals, authorization, and report reconstruction.
