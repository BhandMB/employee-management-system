# Employee import: preview validation and commit boundary

## Purpose
Define a safe import flow that lets HR detect bad rows before employee records are changed.

## Proposed lifecycle
1. Upload a file to a quarantined temporary location and validate its type, size, encoding, and headers.
2. Parse rows without writing employee data. Assign each row a stable row number and normalized preview representation.
3. Validate required fields, email and employee-code formats, department references, duplicate keys within the file, and conflicts with existing employees.
4. Return row-level errors and warnings. Do not silently discard unknown columns or coerce ambiguous dates.
5. Require explicit confirmation against the preview version before committing.
6. Commit the accepted batch in a transaction, recording an import job ID and per-row outcome.

## Consistency rules
Bind the preview to a checksum of the uploaded content and the validation-rules version. If either changes, require a new preview. A retry with the same idempotency key must return the original job rather than create duplicate employees.

## Failure handling
A failed transaction must not leave a partially imported batch unless partial acceptance is an explicit product requirement. Keep rejected source files out of public paths and apply a short retention policy.

## Acceptance checks
- Duplicate employee codes within a file are identified before commit.
- Existing employee conflicts are distinguished from malformed rows.
- A stale preview cannot be committed.
- Repeating a confirmed request does not create duplicate records.
- The audit record identifies the actor, source checksum, counts, and outcome.

## Open decision
Choose and document whether imports are all-or-nothing or allow explicitly selected valid rows. The UI and audit model must express the same policy.
