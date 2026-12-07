# Employee export column-level privacy

## Objective
Ensure employee exports contain only the fields the requesting role is allowed to access and the business purpose requires.

## Export contract
Use explicit export DTOs and approved column sets. Do not serialize employee entities directly. Separate standard directory fields from restricted compensation, identity, and personal-contact fields.

## Controls
Authorize the export operation and each restricted field group on the server. Apply organizational scope before generating rows. Escape spreadsheet formula prefixes in untrusted text values to prevent formula injection.

## Delivery
Generate files in private temporary storage, use short-lived authorized download links, and delete artifacts according to retention policy. Log requester, scope, selected export type, row count, and completion outcome without copying sensitive cell values into logs.

## Verification
Test role-specific column sets, cross-department scope, formula-like cell values, expired download links, and export access after role revocation.