# Employee Import Preview and Row-Level Error Reporting

## Goal
Make bulk employee imports safe to review and correct before records are written.

## Import stages
1. Upload and validate file type and size.
2. Parse rows without persisting employee records.
3. Normalize supported fields and validate required values.
4. Detect duplicates within the file and against existing employees.
5. Present a preview with row-level errors and warnings.
6. Require an authorized confirmation before applying valid rows.

## Error contract
Each issue should identify the row, field, stable error code, and human-readable explanation. Do not echo sensitive values in error messages. Distinguish blocking errors from warnings that require acknowledgement.

## Transaction strategy
Define whether the import is atomic or supports partial success. For partial success, report exactly which rows were committed and provide a safe retry mechanism that will not duplicate them. Store an import-batch identifier for audit and troubleshooting.

## Acceptance criteria
- Preview does not create or modify employee records.
- Invalid rows are clearly identified.
- Duplicate detection is deterministic.
- Import results can be reconciled to the original batch.
- Unauthorized users cannot execute bulk imports.