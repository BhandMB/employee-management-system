# Production configuration and secret validation

## Configuration principles
Keep environment-specific values outside source control. Production startup must fail clearly when required secrets or database settings are missing or use known placeholder values.

## Required controls
- Use unique, high-entropy database and application secrets.
- Do not commit local environment files, database files, uploads, logs, or build output.
- Restrict database accounts to the privileges the application needs.
- Disable development-only diagnostics and sample credentials in production.
- Enforce HTTPS at the deployment boundary and configure secure cookie attributes.
- Rotate credentials through a documented process.

## Validation
Add a startup configuration check for required properties and unsafe defaults. Do not print secret values in validation errors or logs.

## Release checks
Review effective configuration, repository secret scanning, container environment variables, database permissions, and backup access before deployment.