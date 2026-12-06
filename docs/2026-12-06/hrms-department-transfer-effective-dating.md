# Department transfer effective dating

## Domain rule
A department transfer has an effective date and must not rewrite the employee's historical department assignment.

## Workflow
Capture current assignment, destination department, effective date, reason, requester, and approval. Validate that the destination is active on the effective date and that the transfer does not create an invalid manager or reporting relationship.

## Historical model
Represent assignments as dated records with non-overlapping effective periods. Close the prior assignment at the appropriate boundary and create the new assignment atomically. Define date inclusivity consistently across the application.

## Downstream effects
Attendance, payroll, leave approval routing, and department reports must use the assignment effective for the relevant business date. Historical reports must remain stable after a future transfer is scheduled.

## Tests
Cover future-dated transfer, same-day transfer, cancellation, overlapping assignments, inactive destination department, and payroll period spanning a transfer.