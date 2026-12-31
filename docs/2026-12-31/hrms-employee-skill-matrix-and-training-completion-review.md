# Employee Skill Matrix and Training Completion Review

> Proposed design and review guidance. This document is not evidence that the capability is already implemented.

## Purpose

Provide a consistent review baseline for employee skills and training.

## Recommended rules

- Define skill categories, proficiency levels, and evidence expectations consistently across departments.
- Track training assignments, completion dates, and assessment outcomes separately from self-reported skills.
- Restrict edits to authorized roles and retain a history of material proficiency changes.
- Provide a review view for overdue training and skills that need manager validation.

## Implementation review

1. Confirm current behavior in source code, persistence models, and API or UI contracts.
2. Identify responsible services, data ownership, and authorization boundaries.
3. Specify normal, boundary, invalid-input, retry, and unauthorized scenarios.
4. Define audit and rollback expectations before changing persisted state.
5. Add focused automated tests and update documentation when implementation is complete.

## Acceptance checklist

- [ ] Business rules and state transitions are explicit.
- [ ] Effective dates and policy versions are handled consistently where relevant.
- [ ] Server-side validation and authorization protect every sensitive operation.
- [ ] Repeated requests cannot create duplicate or inconsistent state.
- [ ] Audit evidence is useful without exposing secrets or unnecessary personal data.
- [ ] Documentation describes verified behavior and clearly labels remaining proposals.

## Verification evidence

For a completed implementation, record relevant test names, representative scenarios, and manual verification steps. Until then, treat this document as a proposal and review checklist only.
