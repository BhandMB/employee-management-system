# Employee search, filtering, and pagination performance

Bound page size and search length. Allow only documented filters and sort fields. Apply caller authorization scope before calculating totals or returning rows.

Inspect query plans for employee code, name, email, department, and status searches. Add indexes only where workload evidence supports them. Avoid leading-wildcard searches on large tables unless a suitable search strategy exists.

Use deterministic ordering with a unique tie-breaker. Document offset pagination behavior during concurrent changes; consider cursor pagination for large datasets.

Capture query duration, returned row count, and safe query category. Never log raw search terms if they may contain personal information.

Test maximum page size, invalid sort keys, empty results, restricted HR scope, high-cardinality filters, and representative query plans.