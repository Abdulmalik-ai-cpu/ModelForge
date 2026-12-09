# Frontend hosting directive: AWS Amplify Hosting — ModelForge

> **Audience:** AI coding agent building this platform.
> **Status:** this platform is **not built yet**. There is nothing to migrate. This file fixes the frontend hosting target so you build on it from the first commit.
> **Where to keep this file:** `docs/hosting/MODELFORGE_FRONTEND_HOSTING_AWS_AMPLIFY.md`. Add one line to the repo's agent instructions file (`AGENTS.md`, `CLAUDE.md` or equivalent): *"Frontend hosting is AWS Amplify Hosting: follow `docs/hosting/MODELFORGE_FRONTEND_HOSTING_AWS_AMPLIFY.md`."*

## 0. Rules (read first)
- Frontend hosting is **AWS Amplify Hosting**. The backend is **AWS**. This decision is final for this platform.
- **Never introduce Vercel**: no `vercel.json`, `.vercel/`, `@vercel/*` packages, Vercel CLI or GitHub Action, `vercel/` infrastructure folder, or `VERCEL_*` variables. Use `amplify/` where a spec says `vercel/`.
- If an older prompt, spec or note you are given still says Vercel, treat that wording as **superseded by this file**, do not follow it, and list it in your report.
- Do only what is listed here. Do not change architecture, naming, schemas, APIs, RBAC, security rules, UX or scope.
- If anything here conflicts with a spec, **stop and ask**. Never claim something works unless you ran the check and can show the result (No Fabrication).

## 1. Sources of truth (already updated)
- 03_MODELFORGE_FRONTEND_DASHBOARD.md / MODELFORGE_03_FRONTEND_DASHBOARD.md (updated)
- ModelForge__A___1_.docx (updated, Section 41)
- MODELFORGE_01_MASTER_ARCHITECTURE (see MASTER_PROMPTS_VERCEL_TO_AWS_PATCH.md §1)

## 2. What this platform deploys
`apps/dashboard` (Next.js) hosts the User Application and the embedded Super Admin and System Admin shells (`/admin/super/*`, `/admin/system/*`). `infrastructure/vercel/` becomes `infrastructure/amplify/`.

## 3. Apply while building the frontend, infrastructure-as-code, CI/CD and deployment parts
1. **Hosting config.** Create the Amplify configuration for each frontend app listed in section 2 (`amplify.yml`, monorepo app root, build output) under `infrastructure/amplify/`, using the IaC tool the specs already name. Do not add another IaC tool. Check Next.js version compatibility against current AWS Amplify documentation before fixing versions.
2. **Headers and CSP.** Define security headers, redirects and rewrites in `next.config` or Amplify custom headers, exactly as the frontend spec requires (CSP, HSTS, frame-ancestors, cookies).
3. **Observability.** Use the observability spine the spec names (error tracking, RUM, CloudWatch RUM where applicable). Do not add Vercel Analytics or Speed Insights.
4. **CI/CD.** Preview deployment per pull request; production on merge to main with the gates the spec defines; rollback to a previous build.
5. **Environment and secrets.** Amplify environment variables hold public values only (API base URL, auth config, feature flags). Secrets come from AWS Secrets Manager / Parameter Store. Nothing secret in any client bundle. Keep dev / staging / production separate.
6. **Domains and certificates.** Define the Amplify domain and ACM certificate configuration as code or documented steps. A human performs DNS changes.
7. **Streaming transport.** Live WebSocket/SSE connections must connect to a dedicated AWS streaming endpoint (API Gateway WebSocket API, or a container service behind an ALB) and must **not** pass through Amplify-hosted SSR or route handlers, because their serverless compute has request time limits and is unsuitable for long-lived connections. Use short-lived stream tokens, heartbeats and resume-from-last-event. Keep the polling fallback the spec defines.

## 4. Platform-specific requirements
- In the sub-master documents, rename the file `38_MODELFORGE_DEPLOYMENT_VERCEL_AWS.md` to `38_MODELFORGE_DEPLOYMENT_AWS.md` and fix references.
- Live training/GPU/metrics views must use the AWS streaming endpoint directly.
- Route access control stays enforced by the backend (Sub-Master 06). Change nothing there.

## 5. Out of scope (do not touch)
Anything not listed above, including backend services, database, auth/RBAC logic, business rules and design tokens.

## 6. Verification (once the relevant parts are built; run and report real results)
- Every frontend app builds on Amplify and a test pull request produces a working preview.
- No `vercel` reference in the repo except historical notes you list in your report.
- No secret appears in any client bundle (use the repo's secret scan or grep the build output).
- Security headers and CSP match the frontend spec.
- A stream stays connected longer than the Amplify request time limit, survives a reconnect with resume, and does not appear in Amplify function logs.

## 7. Stop and ask if
A requirement in the specs cannot be hosted on Amplify as written; a Next.js feature the specs need is unsupported on Amplify Hosting; a spec conflicts with this file.

## 8. Report format
Files created, any Vercel wording found and superseded, verification results (real outputs), open decisions for a human, and the manual steps still required (DNS, WAF, identity federation).
