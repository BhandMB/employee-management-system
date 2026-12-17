# Employee Profile Field Ownership and Edit Conflicts

## Purpose

Document ownership and conflict handling for employee profile fields. Classify fields by who may propose, review, and update them; distinguish employee-editable contact data from HR-controlled identifiers and employment attributes. Updates should validate on the server, preserve existing values when optional fields are omitted, and reject stale edits when optimistic-lock versions no longer match. The UI should explain conflicts without silently overwriting another user's changes. Audit sensitive field changes with actor, field category, timestamp, and approval reference while avoiding unnecessary copies of personal data. Test concurrent edits, role restrictions, invalid values, and stale version submissions.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
