# Employee onboarding checklist and state guardrails

## Objective
Create a consistent onboarding workflow that prevents incomplete or unauthorized employee activation.

## Required sequence
1. Create a draft employee record with a unique employee code.
2. Validate required identity, department, designation, manager, joining date, and employment type fields.
3. Verify that referenced department and manager records are active and within the permitted organizational scope.
4. Assign a role through an authorized workflow; never accept arbitrary role names from a public registration form.
5. Create or invite the account only after employee data passes validation.
6. Record activation time, actor, and onboarding checklist completion.

## State rules
A draft employee is not eligible for authentication or payroll. Activation requires all mandatory checks. Cancellation must preserve an audit record and must not erase related historical events.

## Acceptance checks
Test missing fields, duplicate employee codes, inactive managers, unauthorized role assignment, repeated activation, and onboarding cancellation.