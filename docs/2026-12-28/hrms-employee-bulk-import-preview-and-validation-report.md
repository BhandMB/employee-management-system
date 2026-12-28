# Employee Bulk Import Preview and Validation Report

## Purpose
Define a safe review stage for importing employee records. This is design and QA guidance, not evidence that bulk import is implemented.

## Preview requirements
- Validate file type, size, headers, and required columns before processing.
- Normalize values consistently and validate department, manager, and employee-code references.
- Detect duplicate rows within the upload and conflicts with existing employees.
- Show row-level errors and warnings without exposing unrelated employee data.
- Require an authorized user to confirm the reviewed import.

## Processing safeguards
Use a stable import-batch identifier. Define whether valid rows can proceed when other rows fail; communicate partial success explicitly. Make retries safe so a repeated upload does not create duplicate employee records.

## Acceptance checks
Test malformed files, missing columns, duplicate employee codes, invalid references, large uploads, partial failures, and retry after timeout. Provide a downloadable or viewable summary of accepted, rejected, and skipped rows.