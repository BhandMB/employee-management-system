# HRMS employee import: row-level errors and replay

Define a safe bulk-import contract: distinguish file-level failures from row-level validation, return stable row numbers and machine-readable error codes, and never echo secrets or sensitive source values. State clearly whether the import is atomic or partial. Give each accepted row an idempotent reference so retries cannot create duplicate employees.

Replay must re-check authorization and validation, bind corrected rows to the original import, and record the actor and outcome. Verify mixed valid/invalid files, duplicate employee codes, malformed dates, repeated replay, changed source files, and redaction of sensitive values.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
