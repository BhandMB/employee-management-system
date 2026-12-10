# HRMS employee notification preferences and delivery audit

## Preference model
Separate mandatory operational notices from optional notifications. Store preferences with effective dates and define channel behavior for email, in-app, and other supported delivery methods. Do not expose another employee's contact preferences to ordinary users.

## Delivery lifecycle
Track queued, attempted, delivered, bounced, and failed states where provider evidence exists. Avoid treating an accepted provider request as proof of delivery. Retry transient failures with bounded backoff and idempotent message identifiers; do not retry permanent failures indefinitely.

## Verification
Test preference changes, disabled optional channels, provider timeout after acceptance, duplicate events, invalid destinations, and sensitive content redaction. Ensure notification logs contain references and outcomes rather than unnecessary message contents.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
