# HRMS dashboard metric definition and reconciliation

## Objective
Ensure dashboard totals have clear business definitions and reconcile with underlying records.

## Metric catalogue
For each metric, document its name, definition, inclusion/exclusion rules, source tables, effective-date behavior, refresh frequency, and authorization scope. Distinguish active employees from all employee records and current departments from historical assignments.

## Consistency
Use one shared query/service definition for dashboard cards and reports where possible. Define how inactive, terminated, future-dated, and soft-deleted records are treated. Avoid counting joined rows multiple times.

## Verification
Prepare small fixtures with known totals, compare dashboard values with independently queried source data, and test role-based visibility, date boundaries, empty datasets, and concurrent updates. Display the metric's as-of time when data is cached.
