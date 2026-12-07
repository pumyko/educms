# EduCMS Architecture

## Overview

EduCMS is an npm-workspaces monorepo:

```
educms/
  apps/
    web/        React 19 + Vite admin panel
    api/        Express 5 REST API
  packages/
    shared/     @educms/shared - types, constants, Zod schemas used by both apps
  docs/         Project documentation
  scripts/      Browser QA driver
  .claude/      Agent operating system (rules, agents, skills, workflows)
```

`@educms/shared` is the contract between frontend and backend: role/status
constants, the API response envelope types, entity types, and the Zod schemas
that validate the same payload on both sides. It compiles to `dist/` via the
root `postinstall` hook.

## Backend (apps/api)

Layered request flow:

```
routes -> middleware (auth, requireRole, validateRequest, rate limits)
       -> controllers (HTTP only)
       -> services (business logic, RBAC ownership checks, activity logging)
       -> repositories (parameterized SQL via pg Pool)
```

- **Response envelope** — every response is
  `{ success, message, data }` or `{ success, message, errors }` via
  `sendSuccess`/`sendError`; the central error handler maps `HttpError`,
  `ZodError` (422 + field errors), Postgres FK/unique violations (400/409),
  multer errors (400/413), and hides internal messages in production.
- **Auth** — JWT (sub + role) signed with `JWT_SECRET`; `authMiddleware`
  reloads the user from the database per request, so deactivation and role
  changes apply immediately. `requireRole(...)` gates routes; services add
  ownership checks (authors only touch their own posts/media) plus
  self-lockout and last-admin guards.
- **Versioning** — every content change snapshots into `post_versions`;
  rollback restores content and appends the restored state, keeping history
  linear.
- **Uploads** — multer disk storage, MIME whitelist + magic-byte content
  verification, uuid filenames, size limit; files served from `/uploads`.
- **Transactions** — `withTransaction` wraps multi-statement writes
  (post + tags + version snapshot).

## Frontend (apps/web)

Feature-based structure:

```
src/
  app/           router (lazy-loaded feature pages), layout (sidebar shell), navigation
  components/
    ui/          shadcn/ui primitives
    shared/      StatCard, StatusBadge, RoleBadge, EmptyState, ErrorState, ConfirmDialog, ...
  features/      auth, dashboard, posts, taxonomy, comments, media, users, analytics
  lib/           api client, auth token store, formatting, debounce
  tests/         vitest + Testing Library
```

- **Server state** — TanStack Query everywhere; mutations invalidate the
  affected query families and toast results. No fetch calls inside components;
  every feature has an `api.ts` service module and a `hooks.ts`.
- **Auth** — token in localStorage behind a `useSyncExternalStore` store;
  `AuthProvider` runs the `/auth/me` query (401 clears the token, transient
  failures show a retry screen). `ProtectedRoute` + `RequireRole` guard routes;
  navigation items are filtered per role from one config.
- **Forms** — react-hook-form + the shared Zod schemas, shadcn field
  components, loading/empty/error/success states on every page.
- **Performance** — 8 feature pages are code-split (`React.lazy`); the editor
  (TipTap) and analytics (recharts) chunks load on demand.

## Data flow example: publishing a post

1. Editor clicks Publish → `usePublishPost().mutate(id)`.
2. `PATCH /api/posts/:id/publish` → `authMiddleware` (reload user) →
   `requireRole(admin, editor)` → controller → `postService.publishPost`.
3. Service loads the post meta (lightweight, no joins), checks access, sets
   status + first-publish timestamp, writes an activity-log entry.
4. Response (full post detail) → mutation invalidates `['posts']` and
   `['analytics']` → table, dashboard, and analytics refresh.

## Database

PostgreSQL 15+; see [database.md](database.md) for tables, constraints, and
indexes. Migrations run via node-pg-migrate (`npm run migrate -w apps/api`).
