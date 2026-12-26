# Employee Profile Update: Concurrency and Validation

## Purpose
Review safe employee profile edits. This guidance does not confirm that optimistic locking or every validation rule exists.

## Validation
Validate required fields server-side, normalize values consistently, enforce length limits, and reject invalid references such as inactive departments or unknown managers. Distinguish omitted values from intentionally cleared optional fields.

## Concurrent edits
Use a version or timestamp strategy to detect stale writes. Never silently overwrite a newer update. Return a controlled conflict so the client can refresh and reconcile.

## Sensitive changes
Identity, employment status, compensation-related fields, and role assignments may require elevated permission or separate approval. Keep enforcement server-side and audit authorized changes.

## Tests
Cover missing fields, excessive lengths, invalid references, stale versions, unauthorized restricted-field changes, intentional clearing, and partial-write failures.