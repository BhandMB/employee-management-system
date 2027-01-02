# Emergency contact visibility and consent

## Purpose
Review how emergency-contact information should be collected and exposed. This is proposed product guidance, not a claim of implemented behavior.

## Data principles
Collect only fields needed for a defined emergency purpose. Explain why the information is requested, who can view it, and how corrections are made. Avoid displaying contact details in broad employee lists or exports by default.

## Suggested access rules
- Employees can review and request correction of their own emergency-contact details.
- HR access should be limited to legitimate administrative needs.
- Managers should not receive unrestricted access unless a documented operational requirement exists.
- Every privileged view or change should be attributable to an authenticated actor.

## Validation and lifecycle
Normalize phone numbers without assuming one country format. Validate required relationships and names, support an explicit no-contact state where policy allows, and define update and deletion rules.

## Acceptance checks
- Unauthorized roles cannot retrieve contact details through UI or API.
- List and export endpoints omit emergency details unless explicitly authorized.
- Updates record actor and timestamp.
- Error messages do not reveal whether another employee's private details exist.

## Decisions
Confirm retention, consent wording, regional privacy requirements, and emergency-access escalation before implementation.