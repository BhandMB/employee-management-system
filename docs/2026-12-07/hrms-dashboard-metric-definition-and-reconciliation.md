# Dashboard metric definition and reconciliation

For each metric, record its business meaning, inclusion/exclusion rules, time basis, source tables, and owner. Distinguish active employees from all employee records and define treatment of suspended, resigned, and future-joining employees.

Use one authoritative service/query for each metric where possible. Apply tenant and role scope consistently. Avoid counting joined rows multiple times when aggregating across departments or attendance records.

Compare dashboard values with a controlled detail report and direct database checks using the same as-of date and filters. Document expected timing differences for cached or asynchronously refreshed values.

Test empty data, duplicate joins, status transitions, future effective dates, department filters, and access scope.