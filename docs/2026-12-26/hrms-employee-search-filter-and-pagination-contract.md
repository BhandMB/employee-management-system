# Employee Search, Filtering, and Pagination Contract

## Purpose
Define predictable behavior for employee listings. This is a proposed contract and QA guide, not proof that every behavior is implemented.

## Query rules
Search only fields the caller is authorized to discover. Document case sensitivity, whitespace normalization, and searchable fields. Validate filter values and sort fields on the server; never concatenate untrusted sort input into a database query.

## Pagination
- Publish whether page numbering is zero- or one-based.
- Set a default and maximum page size.
- Return consistent page metadata.
- Use a stable tie-breaker for non-unique sort values.
- Define empty-result and out-of-range-page behavior.

## Security and tests
Apply role and department scope before returning rows or counts. Test empty search, whitespace, invalid sort, oversized page size, restricted department access, and deterministic ordering. Prefer summary projections over loading full entities when possible.