# Employee directory export scope and data minimization

## Purpose
Establish review criteria for employee-directory exports. This is a proposed control guide, not a statement that export functionality exists.

## Export design
Define approved export columns per role and business purpose. Prefer a small default dataset and require a reason or elevated permission for sensitive fields. Apply the same filters and tenant or organization scope used by the corresponding directory view.

## Controls
- Authorize on the server for every export request.
- Apply row-level access restrictions before generating the file.
- Neutralize spreadsheet formula prefixes in user-controlled values.
- Use predictable date, timezone, and encoding conventions.
- Avoid placing personal data in filenames, URLs, or diagnostic logs.
- Set sensible row limits and provide pagination or asynchronous processing for large exports.

## Verification
Compare exported rows with authorized API results. Test users with different roles, empty results, Unicode names, formula-like values, and attempts to request another department's records.

## Operational questions
Determine whether exports are audited, how long generated files remain available, and whether download links expire.