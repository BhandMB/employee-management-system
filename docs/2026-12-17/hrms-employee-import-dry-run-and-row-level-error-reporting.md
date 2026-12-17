# Employee Import Dry Run and Row-Level Error Reporting

## Purpose

Specify a safe employee import process with a dry-run stage. Validate file type, size, headers, required fields, date formats, duplicate identifiers, and referenced departments before any write occurs. Return row numbers and actionable error codes without exposing unrelated employee data. A confirmed import should be atomic where practical or clearly report partial outcomes with a reconciliation identifier. Repeated submissions should not create duplicate employees. Restrict import and export permissions, record the initiating user, and define retention for uploaded source files. Acceptance tests should include malformed files, duplicate rows, unknown departments, partial failures, and retry behaviour.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
