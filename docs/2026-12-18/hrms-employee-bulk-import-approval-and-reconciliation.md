# Employee Bulk Import Approval and Reconciliation

## Purpose

Define a two-stage bulk employee import: validate and preview first, then require an authorized confirmation before writes begin. The preview should show row-level errors, duplicate candidates, and a summary of expected creates or updates. Use a stable import job identifier so retries can be reconciled without duplicate records. Record the initiator and approver separately when policy requires separation of duties. Protect uploaded files and remove them according to an approved retention policy. Acceptance checks include malformed rows, duplicate identifiers, changed source data between preview and confirmation, partial failures, and retry after timeout.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
