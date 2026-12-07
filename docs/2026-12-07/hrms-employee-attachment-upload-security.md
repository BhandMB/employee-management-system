# Employee attachment upload security

Allow only required file types, verify content signatures rather than trusting extensions, and enforce file-size and count limits. Reject malformed or executable content.

Store uploads outside the public web root using opaque generated names. Keep original filenames as sanitized display metadata only. Do not expose filesystem paths or public object URLs.

Check permission for both upload and download. Enforce employee ownership and organizational scope on every request, not only in the UI.

Scan files where supported. Treat previews and document conversion as untrusted processing. Define retention, deletion, and backup handling.

Test spoofed MIME types, oversized files, path traversal names, unauthorized downloads, and deleted employee access.