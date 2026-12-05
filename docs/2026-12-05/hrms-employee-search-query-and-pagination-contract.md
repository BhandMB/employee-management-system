# Employee search and pagination contract

## Request contract
Support a bounded page size, stable sort keys, optional department/status filters, and a normalized search term. Reject negative page values, unsupported sort properties, and excessive page sizes.

## Query behavior
Search only approved fields such as employee code, display name, and work email. Escape wildcard characters or document their semantics. Apply authorization scope before filtering and pagination so totals do not disclose inaccessible records.

## Stable ordering
Use a deterministic secondary key (employee ID) when sorting by non-unique values. Prefer a cursor strategy for rapidly changing large datasets; if offset pagination is retained, document that concurrent inserts may shift page boundaries.

## Response contract
Return items, page metadata, total count where appropriate, and the applied sort. Do not return entity internals or confidential fields.

## Acceptance criteria
- Same query and unchanged data produce deterministic ordering.
- Invalid sort keys return a validation response.
- HR sees only authorized organizational scope.
- Empty results return an empty collection, not null.
- Query plans use suitable indexes and avoid unbounded wildcard scans.