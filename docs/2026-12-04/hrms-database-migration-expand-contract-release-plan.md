# HRMS database migration expand-contract release plan

## Purpose
Reduce deployment risk when a schema change must coexist briefly with the currently deployed application version.

## Release sequence
1. Expand: add nullable columns, new tables, or compatible indexes without removing existing structures.
2. Deploy application code that can read both old and new representations where required.
3. Backfill data in bounded, observable batches.
4. Validate row counts, null rates, uniqueness, and application behavior.
5. Switch reads and writes to the new representation.
6. Contract only after the old application version and rollback window are no longer needed.

## Operational safeguards
Take a verified backup, estimate lock and runtime impact, define a stop condition, and record the migration owner. Avoid destructive schema changes in the same release that first introduces the replacement.

## Acceptance checks
- Old and new application versions behave safely during the compatibility window.
- Backfill can resume without duplicating work.
- Validation detects incomplete or inconsistent rows.
- Rollback instructions are tested against a representative environment.
- Contract migration has an explicit approval gate.
