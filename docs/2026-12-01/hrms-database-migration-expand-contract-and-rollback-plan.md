# HRMS Database Migration Expand-Contract and Rollback Plan

## Purpose

Provide a low-risk approach for schema changes when application versions may overlap during deployment.

## Expand phase

Add backward-compatible columns, tables, or indexes first. Prefer nullable additions or safe defaults where appropriate. Deploy code that can read the old and new representations while writes are introduced in a controlled manner.

## Backfill phase

Use bounded batches, checkpoints, and observable progress. Make backfills restartable and idempotent. Monitor lock duration, replication lag where applicable, and application error rates.

## Contract phase

Remove obsolete schema only after all running application versions have stopped depending on it and data reconciliation is complete. Destructive changes require explicit approval and a verified recovery plan.

## Rollback strategy

Distinguish application rollback from database rollback. Prefer forward-compatible schema during the rollback window; do not assume a destructive migration can be reversed automatically. Capture backups and define restore ownership before execution.

## Verification scenarios

- Run old and new application versions against the expanded schema.
- Interrupt a backfill and resume from its checkpoint.
- Verify old fields and new fields remain consistent during transition.
- Simulate deployment rollback before contract phase.
- Measure migration lock impact on representative data volume.

## Acceptance criteria

Every migration has compatibility notes, backfill procedure, rollback limits, monitoring signals, and an owner. Release evidence includes preflight and post-migration checks.
