# HRMS manager hierarchy cycle and scope validation

## Hierarchy invariants
A manager assignment must not create a cycle, assign an employee as their own manager, or cross an organizational boundary unless policy permits it. Define behavior for vacant managers, inactive managers, transfers, and temporary delegation.

## Transactional validation
Validate the proposed hierarchy against current persisted relationships inside the update transaction. Protect concurrent manager changes with optimistic locking or an appropriate database constraint/locking strategy. Do not rely only on a client-side tree check.

## Tests
Cover direct and indirect cycles, concurrent updates that would jointly create a cycle, inactive manager assignment, transfer across departments, and unauthorized hierarchy edits. Verify rejected changes leave the hierarchy unchanged.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
