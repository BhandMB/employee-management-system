# Employee export data minimization and access

## Objective
Ensure spreadsheet and report exports disclose only the employee data required for a legitimate business purpose.

## Export design
Define separate export profiles for directory, payroll support, and compliance review. Each profile should have an explicit field allowlist, row scope, maximum date range, and permitted roles.

## Security controls
Apply authorization before generating the export, not only when displaying the export button. Protect generated files with short-lived access, non-public storage, and a retention policy. Record requester, selected profile, filters, row count, and download event.

## Data handling
Exclude credentials, tokens, internal security fields, and unrelated personal information. Avoid placing sensitive values in filenames or logs. Consider masking fields unless the selected purpose requires full values.

## Acceptance checks
- A caller cannot export employees outside their authorized scope.
- Changing query parameters cannot add restricted columns.
- Download links expire and cannot be reused after expiry.
- Export generation and download are auditable.
- Empty and oversized exports have defined behavior.
