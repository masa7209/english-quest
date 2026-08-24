# English Quest --- Security Baseline

This is product guidance, not a substitute for a repository-specific
security review.

## Non-negotiable requirements

-   Never store plaintext student PINs.
-   Never expose secrets in client bundles or logs.
-   Enforce permissions server-side.
-   Prevent cross-student/cross-campus data access.
-   Minimize personal data.
-   Use environment variables / secret management appropriately.
-   Validate and sanitize untrusted input.
-   Protect bulk/destructive operations.
-   Preserve auditability for important admin changes.
-   Separate development/test and production before real student use.
-   Maintain backup/recovery capability appropriate to the deployment
    stage.
-   Keep dependencies reviewed and updated deliberately.

## Supabase candidate

If Supabase is adopted: - design Row Level Security deliberately; - do
not rely only on frontend filtering; - test policies for student,
teacher and admin roles; - ensure service-role credentials never reach
the client.

## Logging

May include: - timestamp; - app version; - device/browser; - page; -
technical error.

Must not include: - plaintext PIN; - auth secrets/tokens; - unnecessary
personal information.

## High-risk changes

Authentication, authorization, personal-data expansion, external data
sharing, major database migration and destructive operations are Level 3
changes and require Product Owner approval.
