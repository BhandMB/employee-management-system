# Employee attachment access and file validation

## Upload controls
Validate file size, allowed extensions, detected media type, and file signature. Do not trust the browser-provided content type or filename. Generate storage names and prevent path traversal and overwrite collisions.

## Access controls
Authorize every upload, preview, and download against the employee record and document purpose. Store files outside public web roots or in private object storage. Avoid exposing physical paths or predictable identifiers.

## Data protection
Apply malware scanning where available, encryption and retention policy as required, and safe download headers. Do not log document contents or sensitive filenames.

## Verification
Test mismatched extension/signature, oversized files, traversal strings, duplicate names, unauthorized cross-employee access, expired sessions, and deletion/retention behavior.
