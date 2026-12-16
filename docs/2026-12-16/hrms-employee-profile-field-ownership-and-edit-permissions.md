# Employee Profile Field Ownership and Edit Permissions

## Purpose
Document who may view and change each category of employee profile information.

## Field classification
Group fields into identity, contact, employment, organizational, compensation, and sensitive-personal categories. For each field define its authoritative source, permitted editor, validation rule, and whether employee self-service is allowed.

## Permission model
Use explicit permissions rather than relying only on broad role names. A user may be allowed to update contact details but not employment status or compensation. Enforce these rules in service/API boundaries as well as the UI.

## Change handling
Validate the proposed change, record the actor and timestamp, and retain prior values only where policy requires an audit history. For sensitive changes, require approval or verification before the new value becomes effective.

## Acceptance checks
- Unauthorized field updates are rejected even when submitted directly to the API.
- UI edit controls reflect the same policy as the backend.
- Sensitive values are not unnecessarily copied into logs.
- Field ownership and approval rules are documented and testable.