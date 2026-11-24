---
name: dashboard-deploy-readiness
description: Audit this financial dashboard's local and production deployment readiness. Use before a release, deployment, Docker/Compose change, or when asked whether the dashboard is safe to deploy.
---

# Dashboard Deploy Readiness

Determine whether this repository can be deployed to the requested environment and report evidence-backed blockers. This is an audit, not a deployment tool.

## Safety and scope

- Never deploy, publish images, change hosting resources, or alter production configuration unless the user explicitly requests those actions.
- Do not start or stop services by default. Inspect already-running services only. `docker compose config` is safe for validating the Compose model; `docker compose ps` is safe for observing existing state.
- Do not print secret values. Inspect variable names and configuration structure only.
- Do not assume a hosting provider, public URL, environment variables, or production topology. If unspecified, mark them unknown and report the decision needed.
- Do not treat a successful frontend build, local Compose startup, or browser render as proof that the full stack is production-ready.

## Repository evidence to inspect

Read only the files needed for the requested environment, using current repository contents rather than assuming this guide is up to date:

- `README.md` and `README.es.md` for documented run/deploy instructions and known limits.
- `CONTRIBUTING.md` for the project's verification checklist.
- `docker-compose.yml` for development service boundaries, ports, health checks, and dependency ordering.
- `frontend/Dockerfile`, `frontend/nginx.conf`, and `frontend/vite.config.ts` for production target, reverse proxy, and development proxy.
- `backend/Dockerfile` and `backend/app/main.py` for runtime command and CORS policy.
- Relevant API route files for health and smoke-test endpoints.
- Any production manifests, CI workflows, or environment examples that actually exist. Do not infer their existence.

## Workflow

1. **Establish the target.** Record whether the request concerns local Compose, a production build, or a named deployment environment. If the target is missing, perform a repository-level readiness audit and mark environment-dependent checks as not verified.
2. **Map the topology.** Identify frontend and backend services, exposed ports, internal DNS names, health checks, API proxy path, and which Docker targets are development versus production. Preserve the existing `backend:8000` service hostname when checking container networking; do not suggest `localhost` as a container-to-container fix.
3. **Check production blockers.** Confirm whether there is a production backend image/command and environment-specific CORS policy. Flag development servers, reload mode, debug listeners, wildcard origins with credentials, missing production manifests, or an unspecified hosting topology. Do not silently classify any of these as production-ready.
4. **Validate without changing runtime state.** If Docker is available, run `docker compose config` and inspect `docker compose ps`. Run only relevant existing frontend/backend checks when dependencies are available and the request calls for them. Do not bring services up merely to complete this audit.
5. **Smoke-test only an existing, authorized environment.** If services are already running and their addresses are known, verify backend `/health`, `/docs`, and `GET /api/metrics`; verify the frontend loads API data through its configured proxy. If unavailable, report the exact unverified checks rather than inventing results.
6. **Report status and stop.** Use `Ready`, `Blocked`, `Needs decision`, or `Not verified` per check. Separate repository evidence from runtime observations. For every blocker, state why it matters and the smallest decision or change needed. Do not implement fixes unless explicitly asked.

## Dashboard-specific checks

- **Development Compose:** frontend and backend are the only expected services; ensure the backend health check gates frontend startup and both containers use the configured internal API hostname.
- **Frontend production image:** confirm the production target builds static assets, serves on the configured port, and proxies `/api/` to a resolvable backend service.
- **Backend production:** require a production-appropriate command/image without `debugpy` or Uvicorn `--reload`; require an explicit CORS allowlist appropriate to the deployment. A development Dockerfile is not a production backend.
- **End-to-end API:** confirm that `/health`, `/docs`, and `/api/metrics` are reachable in the intended environment, with the API request traversing the frontend proxy when applicable.
- **Merge/release checks:** apply the relevant manual checklist in `CONTRIBUTING.md`; do not claim CI enforcement unless a workflow or branch protection is present.

## Output format

### Verdict
One sentence stating whether the requested target is ready, blocked, or cannot yet be verified.

### Checks
| Area | Status | Evidence/result |
| --- | --- | --- |

### Blockers and decisions
List concrete blockers and the smallest next decision/action. If there are none, say so explicitly.

### Verification performed
List commands and endpoint checks actually executed. Never present a recommended or unavailable check as completed.
