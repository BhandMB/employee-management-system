# Employee List Pagination, Count, and Snapshot Consistency

## Purpose

Define predictable employee list behavior while records are created or updated during pagination.

## Ordering

Every paginated query should use a deterministic order with a unique tie-breaker. Sorting by a non-unique field alone can cause records to appear twice or be skipped between pages.

## Count semantics

Document whether total count reflects the same filters and authorization scope as the returned rows. If count and page data are computed separately, define the consistency guarantee and acceptable drift.

## Concurrent changes

For offset pagination, explain how inserts and deletes can shift page boundaries. Consider cursor pagination for frequently changing lists. Cursor tokens should be opaque, validated, and bound to relevant filters and sort order.

## Verification scenarios

Create and delete employees between page requests, update sort keys, and compare count and page results. Verify that restricted employees are not exposed through totals or cursor behavior.

## Acceptance criteria

Pagination stability, count semantics, ordering, cursor lifetime, and authorization scope are documented and tested under concurrent changes.
