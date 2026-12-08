# HRMS employee status transitions and reactivation

Document valid lifecycle transitions and the actor, effective date, and reason required for each. Keep transitions in a transactional service method; prevent invalid or repeated transitions and overlapping employment periods unless supported by policy.

Deactivation must revoke access according to session policy without erasing payroll or attendance history. Reactivation must retain the employee identity and must not revive old sessions. Test forbidden transitions, concurrent changes, repeated requests, self-service status changes, history preservation, and a complete audit trail.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
