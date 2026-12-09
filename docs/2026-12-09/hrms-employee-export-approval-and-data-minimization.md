# HRMS employee export approval and data minimization

## Scope and authorization
Define which roles may export which employee fields and populations. Apply the same tenant, department, and record-level authorization as the directory. Require a business purpose for sensitive exports and prevent unrestricted exports by default.

## Safe export handling
Use an explicit field allowlist, mask sensitive values where full values are unnecessary, and exclude credentials and internal security metadata. Apply row and file-size limits, short-lived download links, and expiry. Record requester, approver where required, filters, fields, row count, and completion status without logging exported values.

## Verification
Test unauthorized fields, cross-department filters, oversized exports, expired links, repeated downloads, and audit completeness. Confirm exported totals match the authorized filtered population.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
