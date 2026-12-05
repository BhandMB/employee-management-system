# Employee bulk-import preview and commit safety

## Purpose
Specify a safe workflow for importing employee records without partially applying an unreviewed spreadsheet.

## Workflow
1. Accept only documented CSV/XLSX formats and enforce a configurable file-size limit.
2. Parse into a staging representation; do not write employee rows during parsing.
3. Normalize headers and values, then validate required fields, dates, email formats, department references, and allowed employment states.
4. Detect duplicates within the upload and against existing employees using the agreed stable identifier.
5. Return a preview with row number, normalized values, and actionable validation errors. Mask personal fields that the reviewing user is not allowed to see.
6. Require an explicit confirmation tied to the preview version before commit.

## Commit boundary
Commit valid rows in one transaction when the import is all-or-nothing. If partial acceptance is a product requirement, make it explicit in the preview and persist a per-row outcome; never silently skip failures.

## Security and audit
Authorize import and preview separately. Record uploader, timestamp, file digest, accepted/rejected counts, and import result. Do not retain the original file longer than the approved retention period.

## Acceptance checks
- Invalid headers fail before staging.
- Duplicate rows are reported deterministically.
- A stale preview cannot be committed after the underlying data changes.
- Retrying a completed import does not create duplicate employees.
- Unauthorized users cannot inspect another department's import results.