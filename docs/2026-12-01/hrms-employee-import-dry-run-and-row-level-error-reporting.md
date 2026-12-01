# Employee Import Dry Run and Row-Level Error Reporting

## Purpose

Define a safe review stage for bulk employee imports so operators can identify invalid rows before making persistent changes. This document describes expected behavior and does not claim the workflow is implemented.

## Dry-run behavior

A dry run should parse the uploaded file, validate headers and row values, resolve permitted references, and report the proposed actions without writing employee records. The preview should identify creates, updates, unchanged rows, and rejected rows.

## Validation contract

Validate required fields, field lengths, date formats, enumerated values, unique employee identifiers, department references, and cross-field rules. Normalize whitespace and documented formats before duplicate checks. Do not silently truncate values.

## Error report

Each row-level issue should include a row number, field or column, stable error code, concise explanation, and safe suggested correction. Avoid echoing sensitive values in the report. Provide a downloadable report only to the authorized uploader and apply retention limits.

## Commit stage

After preview approval, revalidate critical uniqueness and authorization conditions inside the write transaction. Define whether valid rows can be committed independently or whether the entire batch is atomic. Make this behavior explicit to the operator.

## Verification scenarios

- Invalid headers reject the file before row processing.
- Duplicate employee numbers are identified within the file and against persisted records.
- A dry run creates no database changes or audit events that imply successful creation.
- A concurrent import between preview and commit is detected.
- An unauthorized user cannot download another user's error report.
- Large files are bounded by documented size and row limits.

## Acceptance criteria

The import contract documents validation, normalization, partial-versus-atomic commit semantics, privacy, and retry behavior. Tests cover malformed files, duplicate data, concurrency, authorization, and dry-run non-mutation.
