# Employee Directory Search and Filter Contract

## Goal
Keep directory behavior predictable across the UI, REST API, and database as the employee dataset grows.

## Query contract
Define supported filters explicitly: status, department, designation, location, and a bounded free-text query. Normalize whitespace and case consistently. Reject unknown sort fields rather than interpolating client input into SQL.

## Pagination
Use a stable ordering with a unique tie-breaker such as employee ID. Validate page size against a server-side maximum. Return the effective page, size, total count when available, and a clear indication of whether more results exist.

## Privacy
Search results should contain only directory-approved fields. Do not expose personal contact information, compensation, emergency contacts, or internal notes through broad search. Apply authorization and row-level visibility before returning results.

## Performance
Inspect query plans for common filter combinations. Add indexes only after measuring actual query patterns; avoid leading-wildcard searches on large tables without a deliberate search strategy.

## Acceptance checks
- Same filters produce deterministic ordering.
- Invalid sort keys and excessive page sizes are rejected safely.
- Restricted employees cannot discover records outside their authorized scope.
- Empty results are represented as a successful empty collection, not a server error.