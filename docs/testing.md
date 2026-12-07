# EduCMS Testing Report

Last updated: 2026-06-10 (Phase 13)

## Strategy

Three layers, all runnable locally:

1. **Backend integration tests** (`npm run test -w apps/api`) — vitest + supertest
   against the real Express app and a migrated, seeded local PostgreSQL.
2. **Frontend component tests** (`npm run test -w apps/web`) — vitest + jsdom +
   Testing Library for forms, route guards, navigation, and shared components.
3. **Browser QA suite** (`npm run qa:browser`) — Playwright driving headless
   Chromium through the running app (both dev servers must be up); produces
   screenshots in `qa-screenshots/`.

## Backend integration tests — 89 passing

| Suite | Covers |
| --- | --- |
| health | health + db health envelopes |
| middleware | Zod 422 field errors, HttpError mapping, malformed JSON 400, 404 envelope |
| auth | login success/failure/validation, /me with valid/missing/tampered/expired tokens, requireRole 200/403 |
| posts | create with slug + version, list/search/pagination, author scoping + cross-author 403, version-on-update, publish RBAC + publishedAt, slug fetch, rollback, duplicate slug 409, 422 errors, subscriber 403, delete RBAC |
| taxonomy | category/tag CRUD, case-insensitive duplicate 409, editor 403, deletes keep posts |
| comments | subscriber comment → pending, draft post 400, moderator list filter, approve→spam→trash walk, subscriber 403, 404 |
| media | upload with safe uuid filename, file serving, type rejection, magic-byte mismatch rejection, 413 oversize, subscriber 403, alt-text update, cross-author 403, featured image + SET NULL on delete, invalid reference 400 |
| users | non-admin 403, create + immediate login, duplicate 409s, filter/search, update + password rotation, role change + self-role 400, instant deactivation lockout, last-admin guard, reactivation |
| analytics | dashboard data + RBAC, post/user analytics shapes, author 403 |

Requirements: local PostgreSQL with `npm run migrate -w apps/api` and
`npm run seed -w apps/api` applied.

## Frontend component tests — 22 passing

- **LoginPage** — empty-submit validation without API call, valid submit payload,
  server rejection surfaced as a form alert.
- **ProtectedRoute** — unauthenticated redirect to login, session spinner,
  retry screen on transient load failure, renders content when authenticated.
- **RequireRole** — access-denied for wrong role, renders for permitted roles.
- **navigation** — role-filtered nav items for all four roles.
- **Shared components** — StatusBadge (all 7 statuses), EmptyState, ErrorState retry.

## Browser QA suite — 10/10 passing

Steps (admin + subscriber journeys): login page render → invalid login error →
admin login lands on dashboard with real stats → posts table with seed content →
search filtering → users page with "(you)" marker → comments moderation page →
analytics charts → logout → subscriber login shows restricted nav. No unexpected
browser console errors (one expected 401 from the invalid-login step).

## Bugs found and fixed during QA

1. **Stale login return path crossing users** (browser QA): logging out from a
   role-restricted page stored it as the login return path, so the next user to
   sign in (e.g. a subscriber) landed on "Access denied". Fixed: explicit logout
   navigates to a clean `/login` without a return path. Re-tested: 10/10.

## Known gaps

- Rate limiters are disabled in the test environment; the login limiter was
  verified live in Phase 12 (21st attempt → 429).
- Mobile layouts rely on the responsive sidebar/table primitives; verified at
  desktop viewport only in the automated browser suite.

## Update (public site + publishing flow)

- Backend: **89 integration tests** (public namespace coverage includes:
  draft/archived hiding asserted against the DB, admin-field exposure,
  taxonomy filters, approved-only comments, pending submission, view counts).
- Browser QA: rewritten as a **17-step end-to-end suite** covering the public
  site (home, listing, article, search, category) and the full publishing
  lifecycle: create draft → verify hidden publicly → preview (verify still
  hidden) → publish → public URL live → subscriber comment → pending hidden →
  editor approval → publicly visible → cleanup. 17/17 passing.
