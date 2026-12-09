# Vercel → AWS Amplify Hosting migration brief — ModelForge

> **Audience:** AI coding agent working in this repository.
> **Where to keep this file:** `docs/migrations/MODELFORGE_VERCEL_TO_AWS_AMPLIFY.md`. Add one line to the repo's agent instructions file (`AGENTS.md`, `CLAUDE.md` or equivalent): *"Frontend hosting migration (Vercel → AWS Amplify Hosting): follow `docs/migrations/MODELFORGE_VERCEL_TO_AWS_AMPLIFY.md`."*

## 0. Rules (read first)
- Do **only** what is listed here. Do not change architecture, naming, schemas, APIs, RBAC, security rules, UX or scope.
- Do not delete or modify the existing Vercel projects, domains or DNS. A human performs the cutover after you report.
- If anything here conflicts with the repository or with an updated spec, **stop and ask**. Do not guess.
- Never claim something works unless you ran the check and can show the result (No Fabrication).

## 1. Goal
Frontend hosting moves from Vercel to **AWS Amplify Hosting**. The backend was already on AWS and does not change.

## 2. Sources of truth (already updated, do not re-edit)
- 03_MODELFORGE_FRONTEND_DASHBOARD.md / MODELFORGE_03_FRONTEND_DASHBOARD.md (updated)
- ModelForge__A___1_.docx (updated, Section 41)
- MODELFORGE_01_MASTER_ARCHITECTURE (see MASTER_PROMPTS_VERCEL_TO_AWS_PATCH.md §1)

## 3. What this platform deploys
`apps/dashboard` (Next.js) hosts the User Application and the embedded Super Admin and System Admin shells (`/admin/super/*`, `/admin/system/*`). `infrastructure/vercel/` becomes `infrastructure/amplify/`.

## 4. Tasks
1. **Inventory first (no changes yet).** Search the whole repo for: `vercel` (any case), `vercel.json`, `.vercel/`, `@vercel/*` packages, `VERCEL_*` env vars, `infrastructure/vercel/`, CI steps using the Vercel CLI or action, README/docs mentions. Write the list to `docs/migrations/vercel-inventory.md`.
2. **Hosting config.** Create the Amplify configuration for each frontend app listed in section 3 (`amplify.yml`, monorepo app root, build output) under `infrastructure/amplify/`, using the IaC tool the repo already uses. Do not introduce a new IaC tool. Verify Next.js version compatibility against current AWS Amplify documentation.
3. **Headers and CSP.** Move anything defined in `vercel.json` (headers, redirects, rewrites) into `next.config` or Amplify custom headers. Behaviour must be identical (CSP, HSTS, frame-ancestors, cookies).
4. **Remove Vercel-only code.** Remove `@vercel/analytics`, `@vercel/speed-insights`, `@vercel/edge-config`, Vercel KV/Blob and similar. Replace them only with what the spec already names (observability spine, CloudWatch RUM). If a feature has no spec'd replacement, stop and ask.
5. **CI/CD.** Preview deployment per pull request; production on merge to main with the existing gates; rollback to a previous build. Replace Vercel CLI/action steps; keep every existing test, lint and security gate.
6. **Environment and secrets.** Amplify environment variables hold public values only (API base URL, auth config, feature flags). Anything secret comes from AWS Secrets Manager / Parameter Store. Nothing secret in the client bundle. Keep per-environment separation (dev / staging / production).
7. **Domains and certificates.** Prepare the Amplify domain and ACM certificate configuration as code or documented steps. Do not switch DNS.
8. **Streaming transport.** Live WebSocket/SSE connections must connect to a dedicated AWS streaming endpoint (API Gateway WebSocket API, or a container service behind an ALB) and must **not** pass through Amplify-hosted SSR or route handlers, because their serverless compute has request time limits and is unsuitable for long-lived connections. Use short-lived stream tokens, heartbeats and resume-from-last-event. Keep the existing polling fallback.

## 5. Platform-specific requirements
- Rename the sub-master file `38_MODELFORGE_DEPLOYMENT_VERCEL_AWS.md` to `38_MODELFORGE_DEPLOYMENT_AWS.md` and fix references.
- Live training/GPU/metrics views must use the AWS streaming endpoint directly.
- Route access control stays enforced by the backend (Sub-Master 06). Change nothing there.

## 6. Out of scope (do not touch)
Backend services, database, auth/RBAC logic, business rules, design tokens, tests unrelated to hosting, anything not listed above.

## 7. Verification (run and report real results)
- Build succeeds for every frontend app on Amplify; preview deploy works for a test PR.
- No remaining `vercel` reference except the inventory file and intentionally retained historical notes (list them).
- No secret appears in any client bundle (run the repo's existing bundle/secret scan, or a grep of the build output).
- All existing unit, component, E2E and security tests pass unchanged.
- Security headers and CSP identical to before (compare responses).
- A stream stays connected longer than the Amplify request time limit, survives a reconnect with resume, and does not appear in Amplify function logs.

## 8. Stop and ask if
A task needs a decision not in the specs (for example Amplify cannot host a feature as specified); a spec conflicts with the code; a Next.js feature in use is unsupported on Amplify Hosting; a change would touch anything in section 6.

## 9. Report format
Files changed, inventory result, verification results (real outputs), open decisions for a human, and the manual cutover steps still required.
