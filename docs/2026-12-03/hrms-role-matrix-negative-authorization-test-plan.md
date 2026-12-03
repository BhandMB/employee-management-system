# HRMS role matrix and negative authorization test plan

## Objective
Verify authorization by testing forbidden actions, not only successful navigation.

## Baseline role expectations
- ADMIN: manage users and employees, including privileged administrative actions.
- HR: perform approved employee lifecycle and profile operations, but not administer security configuration or perform admin-only deletion unless explicitly granted.
- EMPLOYEE: view permitted self-service information and update only approved fields on their own profile.

These are proposed expectations; reconcile them with the application's actual policy before implementation.

## Test dimensions
For each endpoint, test authenticated and anonymous callers, each role, own-resource and other-resource IDs, valid and invalid state transitions, and direct HTTP calls that bypass the UI. Include both read and write operations.

## High-value negative cases
- EMPLOYEE requests another employee's profile by changing the path ID.
- EMPLOYEE attempts to change role, status, salary, or department through crafted JSON.
- HR calls an admin-only user-management or delete endpoint directly.
- A disabled account reuses an existing session.
- A caller guesses an export or attachment URL belonging to another employee.

## Test design
Use isolated test identities and persisted fixtures. Assert HTTP status and verify the database remains unchanged after denied writes. Avoid tests that pass merely because a UI button is hidden.

## Release gate
No role-matrix test should be skipped silently. Any intentional exception needs a policy reference, owner, and expiry or review date. Record the tested build and environment with results.
