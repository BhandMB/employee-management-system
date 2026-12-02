# HRMS Production Secret Rotation and Configuration Validation

## Purpose

Provide a controlled process for rotating application and database credentials without unnecessary downtime or accidental secret disclosure.

## Secret inventory

List secret purpose, owning team, consumers, storage location, rotation interval, and emergency revocation procedure. Do not place actual secret values in this document or source control.

## Rotation sequence

1. Create a replacement credential with least-privilege permissions.
2. Update the approved secret store and dependent services.
3. Verify new connections and application health.
4. Revoke the old credential after confirming all consumers have migrated.
5. Record rotation time, owner, and verification outcome.

## Configuration validation

Fail startup clearly when required production secrets are missing or use known placeholder values. Keep development defaults separate from production configuration. Never log secret values during validation.

## Verification scenarios

Test missing credentials, invalid credentials, overlapping rotation, rollback to a still-valid credential, and revocation of the old secret. Inspect logs and deployment artifacts for accidental disclosure.

## Acceptance criteria

Every production secret has an owner and rotation procedure. A rehearsal demonstrates successful rotation and confirms the old credential is no longer accepted.
