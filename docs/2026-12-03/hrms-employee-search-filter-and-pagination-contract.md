# Employee search, filter, and pagination contract

## Purpose
Keep the employee directory predictable as data volume and filter combinations grow.

## Request contract
Support a bounded page size, stable sort fields, direction, free-text query, department, employment status, and optional joining-date range. Reject unknown sort fields and invalid page sizes instead of passing user input into query construction. Normalize whitespace and define whether text matching is case-insensitive.

## Query behavior
Apply authorization scope before user-selected filters. An employee role must never widen its visibility by changing query parameters. Use parameterized predicates and avoid loading every employee before filtering in application memory.

## Stable pagination
Offset pagination is acceptable for small directories, provided sorting always includes a unique tie-breaker such as employee ID. For deep or frequently changing result sets, evaluate cursor pagination. Return the total count only if the product needs it; count queries can be expensive and must use the same authorization and filter predicates as the result query.

## Response contract
Return applied filters, current page, page size, sort definition, total count when requested, and employee summary DTOs. Do not expose password, internal security, or unrelated personal fields.

## Acceptance checks
- Empty query and no filters return only records visible to the caller.
- Combining department, status, and date filters produces an AND-based result.
- Invalid sort names and excessive page sizes return validation errors.
- Equal sort values produce deterministic ordering.
- Count and result queries enforce identical access scope.
- Search results do not expose entity internals.

## Operational note
Capture query duration and result count without logging raw search terms that may contain personal information.
