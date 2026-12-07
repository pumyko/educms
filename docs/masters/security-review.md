# Security Review - EduCMS

## Scope

This review covers authentication, authorization, public/admin separation, validation, database access, uploads, error handling, environment variables, and deployment security.

## Findings Summary

- CRITICAL: none identified from the scanned documentation and architecture. No critical security blocker was found during this review.
- WARNING: free-tier upload storage is ephemeral unless persistent storage is configured.
- WARNING: demo credentials are public for evaluation and should not be used for a real production tenant.
- SUGGESTION: use object storage such as S3-compatible storage for long-term media.
- SUGGESTION: add refresh-token rotation or server-side token revocation if the system grows beyond demo/institutional pilot scope.

## Existing Controls

### Authentication

EduCMS uses JWT authentication with bcrypt password hashing. Production requires `JWT_SECRET`, and the API reloads the user from the database on each authenticated request so account deactivation and role changes take effect immediately.

### Authorization

Role-based access is enforced through route middleware and service-level checks. Admin, editor, author, and subscriber roles have different access levels. Authors are additionally restricted to their own posts/media where appropriate.

### Public/Admin Separation

Public content uses a dedicated `/api/public` namespace. Draft and archived posts are filtered at the SQL level, comments are approved-only publicly, and admin-only fields are not exposed through public endpoints.

### Input Validation

The API and frontend share Zod schemas through `@educms/shared`. Invalid input returns structured error envelopes. This reduces drift between client and server validation.

### SQL Injection Protection

Repositories use parameterized SQL through `pg`. Business logic remains in services, reducing the temptation to assemble SQL in UI-facing layers.

### Upload Security

Media upload handling validates MIME type, checks file signatures, enforces size limits, and stores randomized UUID filenames rather than trusting client filenames.

### HTTP and Operational Controls

The API uses Helmet, CORS configured to the frontend origin, rate limiting, and centralized error handling that hides internal details in production.

### Secrets Handling

Secrets are supplied through environment variables. `.env` files are not intended to be committed.

## Remaining Manual Checks

- Recheck live login before recording the demo.
- Recheck `/api/health` with `GET` because the earlier `HEAD` check hung.
- Replace public demo accounts before any real institutional deployment.

## Conclusion

EduCMS demonstrates a reasonable security baseline for a Master's-level cloud web system. The main production hardening item is persistent/object media storage and replacing public demo accounts with institution-specific accounts before real use.
