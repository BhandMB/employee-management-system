# Employee import dry-run and row-level outcomes

## Purpose
Give HR users a reliable preview before importing employee records and make every row outcome explainable.

## Processing stages
1. Validate file type, size, encoding, and required headers.
2. Parse records into temporary staging data without mutating employee tables.
3. Normalize values and validate identifiers, dates, departments, and manager references.
4. Detect duplicates within the file and against existing records.
5. Produce a preview with row number, safe field summary, validation messages, and proposed action.
6. Bind confirmation to the preview version and importing user.

## Row outcomes
Use explicit states such as READY, REJECTED, DUPLICATE, and COMMITTED. Never silently skip a row. If partial import is supported, display its consequences before confirmation.

## Audit and privacy
Record file digest, uploader, timestamps, counts, and final status. Avoid retaining raw files longer than policy permits and mask sensitive values in preview responses.

## Acceptance checks
Test malformed rows, duplicate identifiers, stale previews, retry after timeout, unauthorized preview access, and a file containing both valid and invalid rows.