# Employee Import Preview and Row-Level Error Recovery

> Proposed design and review guidance. This document does not claim the capability is already implemented.

## Purpose

Provide a focused review baseline for employee data import.

## Recommended rules

- Validate required fields and reference values before committing imported rows.
- Show row-level errors with safe, actionable messages and preserve valid rows for review.
- Detect duplicates using normalized identifiers and require explicit resolution.
- Record batch identity, actor, outcome, and counts for inserted, skipped, and rejected rows.

## Review workflow

1. Inspect current source code, persistence models, and API or UI contracts before changing behavior.
2. Identify the responsible service and all authorization boundaries.
3. Document normal, boundary, invalid-input, retry, and unauthorized scenarios.
4. Define audit, reconciliation, and rollback expectations for persisted changes.
5. Add focused automated tests and update documentation after implementation is verified.

## Acceptance checklist

- [ ] Business rules and state transitions are explicit.
- [ ] Validation and authorization are enforced server-side where applicable.
- [ ] Repeated requests cannot create duplicate or inconsistent records.
- [ ] Audit evidence supports review without exposing secrets or unnecessary personal data.
- [ ] Boundary and failure cases have focused test coverage.
- [ ] Documentation distinguishes proposed behavior from verified implementation.

## Verification evidence

For a completed change, record relevant test names, representative scenarios, and concise manual verification steps. Until then, use this document as a proposal and review checklist only.
