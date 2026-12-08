# HRMS directory search indexes and query budget

Specify supported filters, sort fields, page limits, default ordering, and blank-query behavior. Allowlist sort fields and use a stable unique tie-breaker. Project only list-view fields and avoid lazy relationship loading for every row.

Inspect SQL plans for name, employee code, department, status, and date filters. Ensure count and content queries share authorization predicates. Test Unicode, wildcard characters, invalid sort fields, maximum page size, empty results, deep pages, query counts, and representative latency with seeded data.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
