# HRMS employee identifier uniqueness and merge governance

## Identifier rules
Define which identifiers are immutable, unique, case-sensitive, and scoped globally or by organization. Enforce uniqueness in the database as well as service validation. Normalize values consistently before comparison and document treatment of whitespace and Unicode.

## Duplicate resolution
Do not silently merge employee records based on name or email similarity. Require an authorized review that identifies the surviving record, affected references, and reason. Preserve an auditable mapping from retired identifiers to the surviving employee where policy permits.

## Verification
Test concurrent duplicate creation, case variants, changed email addresses, historical references, and attempted unauthorized merges. Confirm payroll, attendance, leave, and audit history remain correctly associated after an approved merge.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
