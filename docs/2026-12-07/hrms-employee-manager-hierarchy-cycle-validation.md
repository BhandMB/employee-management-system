# Manager hierarchy cycle validation

## Rule
An employee cannot be assigned as their own manager, and a manager assignment must not create a cycle anywhere in the reporting hierarchy.

## Validation
Before saving a proposed manager, traverse the manager chain from the proposed manager and reject the assignment if the target employee is encountered. Bound traversal and detect pre-existing corrupt cycles so validation cannot loop indefinitely.

## Concurrency
Two simultaneous manager changes can each pass a read-only check and jointly create a cycle. Serialize hierarchy changes, use an appropriate transaction/locking strategy, or validate against a versioned hierarchy before commit.

## Authorization
Only permitted HR or administrator roles may change reporting relationships. Scope checks must apply to both the employee and proposed manager.

## Tests
Cover self-assignment, direct and indirect cycles, valid reassignment, inactive managers, cross-scope changes, concurrent updates, and corrupted historical hierarchy data.