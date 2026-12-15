# Emergency Contact Privacy and Verification

## Scope
Emergency contacts are personal data supplied for a limited operational purpose. Collect only the fields needed to contact the nominated person during a genuine emergency.

## Data handling
- Make the relationship and contact number explicit; avoid collecting unrelated personal details.
- Explain the purpose at collection time and allow employees to review and correct entries.
- Restrict access to roles with a legitimate HR or emergency-response need.
- Mask contact numbers in general employee lists, exports, logs, and screenshots.
- Exclude emergency contacts from public profile endpoints and routine analytics.

## Verification lifecycle
Record when the employee last confirmed the contact details. A reminder should request review, not imply that the contact has been reached or independently verified. Changes should retain a minimal audit event without copying the full contact number into logs.

## Operational safeguards
Define who may access the information during an incident, how access is recorded, and how long details remain after employment ends. Provide a controlled break-glass process with reason capture and review.

## Acceptance criteria
- Unauthorized roles cannot retrieve emergency-contact data.
- Employee self-service can update permitted fields.
- API responses and exports apply the same masking policy.
- Audit records identify access without unnecessarily duplicating sensitive values.

## Decisions required
Set retention periods with applicable policy and legal review.