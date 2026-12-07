# Cloud Deployment - EduCMS

## Live Deployment

- Frontend: https://educms-sandy.vercel.app
- Admin panel: https://educms-sandy.vercel.app/admin
- API: https://educms-api.onrender.com
- API docs: https://educms-api.onrender.com/api/docs
- OpenAPI JSON: https://educms-api.onrender.com/api/openapi.json
- Repository: https://github.com/Ericokim/educms

## Deployment Architecture

```mermaid
flowchart LR
    User[Browser] --> Vercel[Vercel Static Frontend]
    Vercel --> RenderAPI[Render Node API]
    RenderAPI --> RenderDB[(Render PostgreSQL)]
    GitHub[GitHub] --> Actions[GitHub Actions CI]
    Actions --> Vercel
    Actions --> RenderAPI
```

## Vercel Frontend

`vercel.json` configures the frontend build:

- Install command: `npm install`
- Build command: `npm run build -w apps/web`
- Output directory: `apps/web/dist`
- SPA rewrites to `index.html`

Required environment variable:

- `VITE_API_URL=https://educms-api.onrender.com/api`

## Render API and Database

`render.yaml` defines:

- Render Node web service: `educms-api`
- Render PostgreSQL database: `educms-db`
- Health check: `/api/health`
- Build command: `npm ci --include=dev && npm run build -w apps/api && npm run migrate -w apps/api`
- Start command: `node apps/api/dist/server.js`

Important environment variables:

- `NODE_ENV=production`
- `DATABASE_URL`
- `JWT_SECRET`
- `FRONTEND_URL=https://educms-sandy.vercel.app`
- `UPLOAD_DIR`
- `MAX_FILE_SIZE`

## CI/CD

GitHub Actions runs on pushes to `main` and pull requests. It installs dependencies, runs lint, builds all workspaces, applies migrations, seeds Postgres, and runs backend and frontend tests.

## Known Limitations

The current public deployment uses free-tier infrastructure. Render may sleep when idle, so the first API request can be slow. Uploaded files are stored on filesystem storage and can be ephemeral without a persistent disk. These limitations are acceptable for demonstration but should be addressed with paid persistent storage or object storage for production use.

## Verification Checklist

- [x] Open frontend home page - `curl -I https://educms-sandy.vercel.app` returned HTTP 200 on 2026-06-24.
- [x] Open `/admin` - `curl -I https://educms-sandy.vercel.app/admin` returned HTTP 200 on 2026-06-24.
- [ ] Log in with demo admin account
- [x] Open API docs - `curl -I https://educms-api.onrender.com/api/docs` returned HTTP 200 after Render wake-up delay on 2026-06-24.
- [ ] Confirm `/api/health` - `curl -I` did not complete before manual cancellation after the docs endpoint had already responded; recheck with a browser or GET request before demo recording.
- [ ] Confirm OpenAPI JSON
- [ ] Verify public articles load after API wake-up
