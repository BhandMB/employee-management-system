# Employee Bulk Import Duplicate, Idempotency, and Recovery

## Purpose

Define how a bulk employee import behaves when a user retries after a timeout or when part of a batch fails. This is a proposed contract, not evidence that the workflow is implemented.

## Batch identity

Assign each accepted upload a stable batch identifier and retain a fingerprint of the normalized input. Repeated submission of the same batch identifier and content should return the existing batch outcome rather than create duplicate employees.

## Processing model

Document whether a batch is all-or-nothing or permits valid rows to commit independently. For partial processing, each row needs a stable outcome such as CREATED, UPDATED, UNCHANGED, REJECTED, or FAILED. Do not report a batch as fully successful while unresolved rows remain.

## Recovery rules

- A retry must not duplicate rows already committed.
- A transient failure must leave enough state to resume safely.
- A changed file must use a new batch identity.
- Concurrent workers must not process the same row twice.
- Operators must be able to distinguish retryable failures from permanent validation errors.

## Audit and privacy

Record uploader, batch ID, timestamps, source checksum, counts, and terminal status. Restrict access to source files and row-level error reports. Avoid storing secrets or unnecessary personal data in logs.

## Verification scenarios

Test duplicate batch submission, changed content with a reused ID, worker interruption, concurrent processing, partial failure, and safe retry after commit but before response delivery.

## Acceptance criteria

Batch semantics, retention, retry rules, and row outcomes are documented. Integration tests prove retries do not duplicate employee records.
