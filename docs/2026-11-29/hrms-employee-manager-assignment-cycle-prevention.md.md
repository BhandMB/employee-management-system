# Manager assignment cycle prevention

## Rule
The reporting hierarchy must not contain cycles. An employee cannot report to themselves, directly or indirectly.

## Validation
When assigning a manager, verify the manager exists, is eligible, and is within the permitted organizational scope. Traverse or query the reporting chain and reject an assignment that would create a cycle. Apply the check inside the service boundary so every client receives the same protection.

## Concurrency
Two simultaneous hierarchy changes can each pass a simple pre-check and jointly create a cycle. Use an appropriate transaction/locking strategy or revalidate against committed state before persistence.

## Tests
Self-assignment, two-person cycle, multi-level cycle, inactive manager, cross-department policy, concurrent assignments, and valid reassignment. Confirm rejected changes do not alter the existing hierarchy.
