# Employee record ownership and field permissions

## Purpose
Clarify which actor may read or change employee data and prevent UI-only authorization.

## Ownership model
- ADMIN: organization-wide access subject to audit.
- HR: access within assigned organizational scope and approved HR workflows.
- EMPLOYEE: access to their own permitted profile fields only.

The authenticated principal must be mapped server-side to an employee identity. Never trust an employee ID supplied by a request as proof of ownership.

## Field groups
Separate identity and employment fields from self-service fields. Employees may propose changes to approved contact details; changes to salary, role, department, manager, status, and identifiers require privileged workflows.

## Enforcement
Apply authorization in service methods or method-security boundaries. DTOs should expose only fields needed by the caller. Reject mass assignment by mapping request DTO fields explicitly rather than binding entities directly.

## Verification
Test direct API calls as well as page navigation. Include cross-employee ID substitution, hidden-field injection, role escalation attempts, and access after account deactivation. Audit privileged changes with actor, target, changed field names, timestamp, and outcome; avoid logging sensitive values.