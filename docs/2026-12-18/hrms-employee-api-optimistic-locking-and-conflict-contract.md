# Employee API Optimistic Locking and Conflict Contract

## Purpose

Define how employee update endpoints prevent lost updates. Include a version or equivalent concurrency token in read and update contracts. Reject stale writes with a stable conflict response that lets the client refresh and reconcile rather than silently overwriting another user's change. Ensure partial updates distinguish omitted fields from explicit null values. Document retry safety and avoid automatically replaying non-idempotent operations. Test two users editing the same record, stale versions, concurrent changes to separate fields, and client recovery from conflict responses.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
