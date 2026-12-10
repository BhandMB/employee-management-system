# HRMS bulk employee update dry-run and approval gate

## Dry-run contract
A bulk update should first validate the complete input and return a preview containing accepted row references, rejected row numbers, changed field names, and aggregate counts. Do not mutate employee records during preview. Apply field-level authorization to every proposed change and exclude sensitive before/after values from the preview unless explicitly required.

## Commit gate
Require an authorized confirmation bound to the preview version or content fingerprint. Revalidate records at commit time to detect changes since preview. Use a transaction strategy that matches the documented all-or-nothing or partial-success behavior, and make repeated submissions idempotent.

## Verification
Test stale previews, duplicate rows, mixed permissions, concurrent edits, repeated confirmation, and rollback after a mid-batch failure. Confirm the final audit record links the preview, approver, and outcome.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
