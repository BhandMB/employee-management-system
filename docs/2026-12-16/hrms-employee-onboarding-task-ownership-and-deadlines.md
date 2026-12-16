# Employee Onboarding Task Ownership and Deadlines

## Purpose
Define a transparent onboarding workflow in which required tasks have clear owners, due dates, and completion evidence.

## Task model
Each task should include a stable task type, employee reference, owner, due date, status, and optional evidence reference. Keep task templates versioned so changes to onboarding policy do not rewrite tasks already assigned to employees.

## Workflow
1. Create tasks from the applicable onboarding template when a joining event is confirmed.
2. Assign each task to an accountable role or named owner.
3. Notify owners with a due date and a concise description.
4. Record completion with actor and timestamp.
5. Escalate overdue tasks according to policy.
6. Close the onboarding checklist only when all mandatory tasks are complete or an authorized exception is recorded.

## Controls
Employees should see only tasks intended for them. HR administrators may reassign tasks, but reassignment must preserve the prior owner and reason. Avoid storing sensitive document contents in task comments.

## Acceptance criteria
- Tasks are generated from a versioned template.
- Every open task has an owner and due date.
- Completion and reassignment are auditable.
- Optional tasks do not block checklist closure.
- Overdue reminders are idempotent and do not spam recipients.