# EduCMS Deployment Guide

Three deployable parts: the static frontend (`apps/web/dist`), the Node API
(`apps/api`), and PostgreSQL.

## 1. Database (Neon / Supabase / Railway / Render Postgres)

1. Create a PostgreSQL 15+ instance and note the connection string.
2. Run migrations from your machine or a deploy hook:
   ```bash
   DATABASE_URL="postgresql://user:pass@host:5432/db" npm run migrate -w apps/api
   ```
3. Optional demo data (never on a real production database):
   ```bash
   DATABASE_URL=... ALLOW_REMOTE_SEED=true npm run seed -w apps/api
   ```
   The seed **truncates every table**; it refuses non-local hosts without
   `ALLOW_REMOTE_SEED=true` and refuses `NODE_ENV=production` always.

## 2. Backend API (Render / Railway / Fly.io)

- **Build command:** `npm ci && npm run build -w apps/api`
  (the root `postinstall` builds `@educms/shared` automatically)
- **Start command:** `node apps/api/dist/server.js`
- **Health check path:** `/api/health`

Environment variables:

| Variable | Required | Notes |
| --- | --- | --- |
| `NODE_ENV` | yes | `production` (enables trust-proxy, hides error details, requires JWT_SECRET) |
| `PORT` | platform | Most platforms inject it |
| `DATABASE_URL` | yes | Postgres connection string |
| `JWT_SECRET` | yes | Long random string; the app refuses to start in production without it |
| `JWT_EXPIRE` | no | Default `1d` |
| `BCRYPT_ROUNDS` | no | Default `10` |
| `FRONTEND_URL` | yes | The deployed frontend origin, for CORS (e.g. `https://educms.vercel.app`) |
| `UPLOAD_DIR` | no | Default `uploads`. **Use a persistent disk/volume** — uploads are stored on the filesystem and disappear on redeploy otherwise (Render Disk, Railway Volume, Fly Volume) |
| `MAX_FILE_SIZE` | no | Bytes, default 5242880 (5 MB) |
| `REDIS_ENABLED` / `REDIS_URL` | no | Reserved for future caching; leave disabled |

## 3. Frontend (Vercel / Netlify / Render static)

- **Build command:** `npm ci && npm run build -w apps/web`
- **Output directory:** `apps/web/dist`
- **Environment variable:** `VITE_API_URL=https://<your-api-host>/api`
- SPA rewrite: route all paths to `index.html`
  (Vercel does this automatically for Vite; on Netlify add
  `/* /index.html 200` in `_redirects`).

Deploy order matters only for CORS: set the backend's `FRONTEND_URL` to the
final frontend origin and redeploy the API after the frontend URL is known.

## 4. First admin user

The seed creates demo users (`admin@educms.local` / `Password123!`) for
evaluation. For a real deployment, run the seed against a scratch database
or insert your admin manually:

```sql
INSERT INTO users (username, email, password_hash, role)
VALUES ('admin', 'you@school.edu', '<bcrypt-hash>', 'admin');
```

Generate the hash: `node -e "console.log(require('bcryptjs').hashSync('your-password', 10))"`
(run inside `apps/api` where bcryptjs is installed). Then manage all other
users from the admin panel.

## 5. CI

`.github/workflows/ci.yml` runs on every push/PR: install, lint, build,
migrate + seed against a Postgres service container, backend tests, and
frontend tests. The latest local audit pass recorded 89 API tests and 22 web
tests passing.

## Troubleshooting

- **CORS errors in the browser** — `FRONTEND_URL` on the API doesn't match the
  exact frontend origin (scheme + host, no trailing slash).
- **401 immediately after deploy** — `JWT_SECRET` changed between deploys;
  users just need to log in again.
- **Images 404 after redeploy** — `UPLOAD_DIR` isn't on a persistent volume.
- **429 from one office/NAT** — all users share one IP; raise the general
  limiter in `apps/api/src/middleware/rateLimiter.ts`.
- **Migrations fail with SSL errors** — append `?sslmode=require` to
  `DATABASE_URL` for managed Postgres providers.

## API documentation in production

Scalar docs deploy with the API automatically: `/api/docs` (interactive,
testable with the demo accounts) and `/api/openapi.json`. The docs page
relaxes CSP for its own route only (it loads the Scalar UI from a CDN); all
API endpoints keep the full helmet policy. Disable with `SCALAR_ENABLED=false`
if a deployment should not expose documentation.
