# Employee bulk update validation and rollback

## Scope
Define safe bulk changes to employee attributes such as department, status, and reporting manager.

## Preflight
- Accept only an explicit allowlist of updateable fields.
- Validate every row and report errors with source row numbers.
- Check the caller's authorization for every target employee.
- Preview affected records and before/after values before confirmation.
- Require a reason and a stable batch identifier.

## Execution
Choose and document atomic or partial-success semantics. Use bounded batches and optimistic locking to avoid overwriting concurrent edits. Make retries idempotent and preserve a result for each input row.

## Recovery
If a batch fails, report committed and rejected rows accurately. Use compensating updates where rollback is not transactionally possible. Never claim a full rollback if some changes remain committed.

## Tests
Cover mixed valid/invalid rows, unauthorized targets, duplicate IDs, stale versions, retry, partial failure, and audit-event creation.
