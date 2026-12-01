# HRMS Dashboard Metric Definitions and Reconciliation Rules

## Purpose

Make dashboard figures consistent with operational reports and explain differences between live, period-based, and cached metrics.

## Metric catalogue

For every metric, document its business definition, source tables or service, inclusion and exclusion rules, time boundary, timezone, refresh frequency, and owning team. Examples include active employees, open leave requests, attendance exceptions, and payroll totals.

## Boundary decisions

Define whether an employee on notice, suspended, or on extended leave is counted as active. Specify whether date ranges are inclusive and which timezone determines a day boundary. Distinguish current headcount from period-end headcount.

## Reconciliation

Compare dashboard values with an authoritative report using the same filters and cutoff. Record expected timing differences caused by asynchronous processing or cache refresh. Never conceal a mismatch by changing a display label alone.

## Performance and freshness

Document cache TTL, refresh triggers, and acceptable staleness. If a metric is delayed, show its last-updated timestamp. Ensure cache keys include all authorization and filter dimensions.

## Verification scenarios

- Compare dashboard and report totals for identical filters.
- Test employees whose status changes at midnight or at period end.
- Verify role-specific views do not leak restricted totals.
- Simulate a delayed event and confirm freshness is visible.
- Check that cached results are invalidated after relevant mutations.

## Acceptance criteria

Each displayed metric has an owner and unambiguous definition. Reconciliation tests use shared fixtures and cover date, status, timezone, authorization, and cache boundaries.
