# Deployment Checklist (Content Tracker style)

Based on the Content Tracker pipeline (Docker + Google Cloud Run). The same logic applies to other clouds. Use the Agent to help generate a Dockerfile and deployment steps, then verify yourself.

**Reference project**: https://github.com/navinreddy20/content-tracker

## Pre-deployment
- [ ] Remove hardcoded localhost URLs; serve frontend from the backend (single origin).
- [ ] Ensure `.env` / secrets are not committed; use environment variables or secret managers.
- [ ] Confirm `AGENTS.md` (or rules) documents the exact run, test, and build commands.
- [ ] All tests pass locally (`uv run pytest` or equivalent).
- [ ] Database migrations are committed and reversible.

## Dockerfile & local container test
- [ ] Ask the Agent for a production-ready Dockerfile (multi-stage if appropriate, non-root user, correct Python version).
- [ ] Build: `docker build -t content-tracker .`
- [ ] Run locally: `docker run -p 8080:8080 content-tracker`
- [ ] Verify health endpoint and key user flows work inside the container.
- [ ] Check image size and that no secrets are baked in.

## Cloud setup (Google Cloud example)
- [ ] Create / select GCP project and enable billing.
- [ ] Install and authenticate `gcloud` CLI.
- [ ] Enable required APIs (Cloud Run, Artifact Registry, Cloud Build).
- [ ] Create Artifact Registry repository.

## Build & deploy
- [ ] Push image via Cloud Build or `gcloud builds submit`.
- [ ] Deploy to Cloud Run with appropriate memory/CPU, min instances = 0 (or 1 for warm starts), and environment variables / secrets.
- [ ] Confirm the service URL is HTTPS and publicly reachable (or behind auth if needed).
- [ ] Test the live URL end-to-end.

## Post-deployment
- [ ] Set up basic monitoring / logging (Cloud Run logs, or custom health checks).
- [ ] Document the deploy command and rollback steps in the README.
- [ ] Verify database connection and migrations ran correctly.
- [ ] Remove or rotate any temporary tokens used during setup.

**Interview tip**: Be ready to explain trade-offs (single vs multi-origin, container vs serverless, cold starts, cost controls).
