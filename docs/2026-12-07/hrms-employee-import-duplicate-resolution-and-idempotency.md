# Employee import duplicate resolution and idempotency

Define a stable matching key such as employee code; do not infer identity from display name alone. Normalize identifiers consistently. The import preview must report duplicates within the file and conflicts with existing records, classifying each row as create, update candidate, skip, or reject. Require explicit resolution for ambiguous matches.

Bind confirmation to a preview version and file digest. Revalidate uniqueness inside the transaction because database state may change after preview. Use a durable import identifier so retries are idempotent.

Record actor, import ID, outcome counts, and row status without retaining unnecessary personal data. Test repeated uploads, concurrent imports, identifier case differences, ambiguous matches, and retry after timeout.