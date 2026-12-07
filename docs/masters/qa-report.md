# QA Report - EduCMS

## Strategy

EduCMS uses layered quality assurance:

1. Backend integration tests with Vitest and Supertest against the real Express app and PostgreSQL.
2. Frontend component tests with Vitest, jsdom, and Testing Library.
3. Browser QA with Playwright through the running public/admin UI.
4. GitHub Actions CI for repeatable validation on push and pull request.

## Existing Evidence

From the latest local quality gate and `docs/testing.md`:

- Backend tests: 89 integration tests.
- Frontend tests: 22 component tests.
- Browser QA: 17-step publishing and moderation walkthrough.
- CI: lint, build, migrate, seed, backend tests, frontend tests.

## Key Flows Covered

- Health checks and error envelopes.
- Authentication, invalid credentials, expired/tampered tokens.
- RBAC and role guards.
- Posts CRUD, draft/publish/archive, versioning, rollback.
- Public site only exposing published content.
- Taxonomy management.
- Comment creation and moderation.
- Media upload validation.
- User management and deactivation.
- Analytics dashboard.
- Login and route guard behavior in the web app.

## Quality Commands

```bash
npm run lint
npm run build
npm run test
npm run test -w apps/api
npm run test -w apps/web
npm run qa:browser
```

## Current Documentation-Pass Result

This Master's preparation pass only added documentation/workflow files and did not change application behavior.

Commands run on 2026-06-24:

- `npm run lint` - passed.
- `npm run build` - passed.
- `docker compose up -d postgres` - started local PostgreSQL for API tests.
- `npm run migrate -w apps/api` - passed.
- `npm run seed -w apps/api` - passed.
- `npm run test -w apps/api` - passed, 89 tests.
- `npm run test` - passed, 89 API tests and 22 web tests.
- `curl -I https://educms-sandy.vercel.app` - returned HTTP 200.
- `curl -I https://educms-sandy.vercel.app/admin` - returned HTTP 200.
- `curl -I https://educms-api.onrender.com/api/docs` - returned HTTP 200 after Render wake-up.
- `curl -I https://educms-api.onrender.com/api/health` - did not complete before manual cancellation; recheck with `GET` before recording.

Browser QA was not rerun in this pass because it requires both dev servers to be running. Existing documentation records the 17-step browser QA suite as passing.

## Known Gaps

- API tests require a migrated and seeded local PostgreSQL database.
- Browser QA requires running dev servers.
- Live deployment should be manually smoke-tested on demo day because Render free-tier sleep can affect first response time.
- Browser login/admin smoke testing remains manual for the final recording pass.
