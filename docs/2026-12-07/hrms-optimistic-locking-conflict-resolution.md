# Optimistic locking and conflict resolution

## Purpose
Prevent one HR user from silently overwriting another user's more recent employee update.

## Contract
Expose a version token or equivalent concurrency marker when reading an editable record. Require the client to submit the version it edited. A stale version must produce a conflict response rather than overwrite current data.

## User experience
Return a safe conflict message and enough current non-sensitive information to let the user reload and reconcile changes. Do not automatically retry a stale full-record update.

## Scope
Apply version checks to high-contention employee profile, department, manager, and employment-status updates. Define whether related child records share or maintain separate versions.

## Tests
Simulate two users editing the same record, stale partial updates, concurrent manager changes, and a retry after conflict. Confirm that exactly one conflicting update wins and the other receives a clear conflict.