# HRMS profile field ownership and edit conflicts

Classify fields as employee-editable, HR-editable, administrator-only, or system-managed. Protect identifiers, roles, employment status, compensation, and audit metadata unless policy explicitly allows changes. Enforce permissions in service methods, not only in the UI.

Use optimistic locking: updates include the version the user read; stale updates return a conflict instead of overwriting newer data. Audit actor, timestamp, changed field names, and redacted values. Test self-service privilege escalation, out-of-scope HR edits, simultaneous saves, stale forms, and unchanged data after denied requests.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
