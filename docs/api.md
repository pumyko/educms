# EduCMS API Reference

Base URL: `http://localhost:4000/api` locally, `https://educms-api.onrender.com/api` in production.

**Interactive docs:** this entire API is browsable and testable through Scalar at
[`/api/docs`](https://educms-api.onrender.com/api/docs) (raw spec at `/api/openapi.json`).
The spec lives in `apps/api/src/docs/openapi.ts` - update it in the same change
that adds or alters a route.

## Testing authenticated requests in Scalar

1. Open `/api/docs`.
2. Run `POST /auth/login` (demo: `admin@educms.local` / `Password123!`).
3. Copy `data.token` from the response.
4. Paste it as the Bearer token in the Authentication panel.
5. Run protected endpoints (`GET /auth/me`, `GET /users`, ...). Public
   endpoints need no token; role-restricted endpoints return 403 for
   insufficient roles. `SCALAR_ENABLED=false` disables the docs routes.

## Conventions

- **Auth**: `Authorization: Bearer <jwt>` from `POST /auth/login`.
- **Envelope**: success `{ "success": true, "message", "data" }`; error
  `{ "success": false, "message", "errors": [{ "field?", "message" }] }`.
- **Status codes**: 200/201 success · 400 bad request (incl. invalid references)
  · 401 unauthenticated · 403 forbidden · 404 not found · 409 conflict ·
  413 file too large · 422 validation (with field errors) · 429 rate limited.
- **Pagination**: list endpoints take `page`, `limit` and return
  `{ items, pagination: { page, limit, total, totalPages } }`.
- **Roles**: `admin` > `editor` > `author` > `subscriber`. "Staff" = admin,
  editor, author. Authors are restricted to their own posts and media at the
  service level.

## Health

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| GET | /health | — | API health, uptime |
| GET | /health/db | — | Database connectivity (503 when down) |

## Auth

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| POST | /auth/login | — | `{ email, password }` → `{ token, user }`. Rate limit 20/15min |
| GET | /auth/me | any | Current user |
| POST | /auth/logout | any | Stateless acknowledgement |

## Posts (staff)

| Method | Path | Roles | Description |
| --- | --- | --- | --- |
| GET | /posts | staff | Filters: `status`, `categoryId`, `tagId`, `search`, `page`, `limit`. Authors see only their own |
| GET | /posts/:id | staff (own for authors) | Full detail incl. content, tags, SEO |
| GET | /posts/slug/:slug | any | Published posts only |
| POST | /posts | staff | Create draft. Body: `title, content, excerpt?, slug?, categoryId?, featuredImageId?, tagIds, metaTitle?, metaDescription?, metaKeywords?`. Auto-slug if omitted; explicit duplicate slug → 409 |
| PATCH | /posts/:id | staff (own for authors) | Update; content/SEO changes create a new version |
| PATCH | /posts/:id/publish | admin, editor | Sets `published_at` on first publish |
| PATCH | /posts/:id/archive | admin, editor | |
| DELETE | /posts/:id | admin | Deletes post + versions |
| GET | /posts/:id/versions | staff (own for authors) | Version history (newest first) |
| POST | /posts/:id/rollback/:versionId | admin, editor | Restores content; appends restored state as a new version |

## Categories & Tags

| Method | Path | Roles | Description |
| --- | --- | --- | --- |
| GET | /categories, /tags | staff | Lists with `postCount` |
| POST | /categories, /tags | admin | `{ name, slug?, description? }` (tags: no description). Duplicate name/slug → 409 |
| PATCH | /categories/:id, /tags/:id | admin | |
| DELETE | /categories/:id | admin | Posts keep existing, uncategorized |
| DELETE | /tags/:id | admin | Removes only the post links |

## Comments

| Method | Path | Roles | Description |
| --- | --- | --- | --- |
| GET | /comments | admin, editor | Filters: `status`, `page`, `limit` |
| POST | /comments | any | `{ postId, content }` on published posts only; lands as `pending`. Rate limit 30/15min |
| PATCH | /comments/:id/approve · /spam · /trash | admin, editor | Moderation transitions |

## Media (staff)

| Method | Path | Roles | Description |
| --- | --- | --- | --- |
| GET | /media | staff | Paginated, newest first |
| POST | /media/upload | staff | multipart `file` field. jpeg/png/gif/webp/pdf, max `MAX_FILE_SIZE` (default 5 MB), content verified against declared type. Rate limit 60/15min |
| PATCH | /media/:id | staff (own for authors) | `{ altText?, caption? }` |
| DELETE | /media/:id | staff (own for authors) | Removes row + file; posts using it as featured image keep working |

Files are served at `/uploads/<filename>` (no `/api` prefix).

## Users (admin only)

| Method | Path | Description |
| --- | --- | --- |
| GET | /users | Filters: `role`, `search`, `page`, `limit` |
| GET | /users/:id | |
| POST | /users | `{ username, email, password, firstName?, lastName?, role }` |
| PATCH | /users/:id | Same minus role; empty password keeps the current one |
| PATCH | /users/:id/role | `{ role }`. Self-change blocked; last active admin protected |
| PATCH | /users/:id/deactivate | Instant lockout (existing tokens die). Self/last-admin blocked |
| PATCH | /users/:id/activate | |

## Analytics

| Method | Path | Roles | Description |
| --- | --- | --- | --- |
| GET | /analytics/dashboard | staff | Stats, recent posts, pending comments, activity |
| GET | /analytics/posts | admin, editor | Top content, category performance, posts/month, comments by status |
| GET | /analytics/users | admin, editor | Users by role, author performance |

## Rate limits

All windows are 15 minutes, per client IP: global `/api` 300 · login 20 ·
comment creation 30 · uploads 60. Responses include `RateLimit-*` headers;
exceeding returns 429.

## Public namespace (no auth, published content only)

| Method | Path | Description |
| --- | --- | --- |
| GET | /public/posts | Published posts. Filters: `categorySlug`, `tagSlug`, `search`, `sort` (latest/popular), `page`, `limit` |
| GET | /public/posts/:slug | Published article with tags, reading time, and 3 related posts. 404 for drafts/archived |
| GET | /public/categories | Categories with published-post counts |
| GET | /public/categories/:slug/posts · /public/tags/:slug/posts | Published posts by taxonomy |
| GET | /public/search?q= | Search published title/excerpt/content (min 2 chars) |
| GET | /public/posts/:slug/comments | Approved comments only (id, author, content, createdAt) |
| POST | /public/posts/:slug/comments | Authenticated; `{ content }`; lands as pending. Rate limit 30/15min |
| POST | /public/posts/:slug/view | Anonymous view-count increment; 404 unless published |

Public responses never include status, author ids, or other admin fields.
