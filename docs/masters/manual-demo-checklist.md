# Manual Demo Checklist

## Before Recording

- [ ] Wake Render API by opening API docs.
- [ ] Recheck `/api/health` with GET, not only HEAD.
- [ ] Open live frontend.
- [ ] Open `/admin`.
- [ ] Login with admin demo account.
- [ ] Confirm dashboard loads.
- [ ] Confirm posts page loads.
- [ ] Confirm preview/publish workflow is demo-ready.
- [ ] Confirm comments moderation page loads.
- [ ] Confirm media library page loads.
- [ ] Confirm analytics page loads.
- [ ] Confirm API docs open.
- [ ] Close or stop local Docker Postgres if no longer needed.

## Recording Flow

- [ ] Introduce project.
- [ ] Show public site.
- [ ] Show admin login.
- [ ] Show dashboard.
- [ ] Show posts workflow.
- [ ] Show comments moderation.
- [ ] Show media library.
- [ ] Show analytics.
- [ ] Show API docs.
- [ ] Summarize testing and deployment.
- [ ] Mention limitations honestly.

## Local Cleanup

The local Docker Postgres container was still running during the final audit. If no more local API tests are needed, stop it with:

```bash
docker compose down
```

