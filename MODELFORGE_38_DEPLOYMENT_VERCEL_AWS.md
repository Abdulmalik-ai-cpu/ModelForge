SUB-MASTER PROMPT 38 — MODELFORGE™ DEPLOYMENT — VERCEL + AWS
GROUP I — QUALITY & INFRASTRUCTURE

**References:** 01_MODELFORGE_MASTER_ARCHITECTURE.md, 19_MODELFORGE_ISCF_INTEGRATION.md

============================================================
1. PURPOSE
============================================================

Implement ModelForge™'s split deployment topology: Vercel for frontend, AWS for backend/control-plane — matching ModelGateway™'s deployment pattern.

============================================================
2. SCOPE
============================================================

```
                     GitHub (source of truth)
              ┌───────────────┴───────────────┐
              ▼                               ▼
      apps/dashboard                  apps/api, apps/worker,
      (Next.js frontend)               apps/scheduler (backend)
              ▼                               ▼
           VERCEL                            AWS
```

**Vercel (frontend/dashboard)**: hosts `apps/dashboard` — User Application, Super Admin Portal, System Admin Portal, project workspace, model/training/evaluation UIs. Preview deployment per PR, production on merge. Environment variables cover API base URL, auth config, feature flags only — never secrets that grant backend infrastructure access. The dashboard calls ModelForge™'s versioned REST/GraphQL API on AWS and never holds direct database or infrastructure credentials.

**AWS (backend/control-plane)**: API, worker, and scheduler services (containerized); PostgreSQL (RDS or equivalent, Sub-Master Prompt 05); Secrets via AWS Secrets Manager/Parameter Store (Sub-Master Prompt 06); object storage (S3) for artifact metadata references (not full domain datasets, Sub-Master Prompt 08); event bus/queue (SNS/SQS or equivalent, Sub-Master Prompt 22); IAM-scoped service identities for service-to-service auth.

============================================================
3. NON-SCOPE
============================================================

- Compute execution for training/evaluation (→ ISCF, Sub-Master Prompt 19 — AWS here refers only to ModelForge's own control-plane infrastructure, never scientific compute)
- CI/CD pipeline mechanics themselves (→ Sub-Master Prompt 36, this document owns only the deployment targets it deploys to)

============================================================
4. ENVIRONMENT ISOLATION
============================================================

Development, Staging, and Production each get equivalent Vercel + AWS environment pairs with independent credentials and isolated data — no shared database, secrets, or compute between environments.

============================================================
5. INFRASTRUCTURE-AGNOSTIC CORE PRINCIPLE
============================================================

AWS is a deployment TARGET only — core domain/service code stays infrastructure-agnostic (Master Architecture Sections 1, 12, 38). AWS specifics are isolated behind adapters in `infrastructure/aws/` — never scattered through business logic.

============================================================
6. ACCEPTANCE CRITERIA
============================================================

- Preview deployments work correctly per pull request on Vercel
- No secret capable of granting backend infrastructure access is ever exposed in a Vercel-side environment variable
- Dev/Staging/Production environments are fully isolated (verified by attempting cross-environment access and confirming denial)

============================================================
7. DEFINITION OF DONE
============================================================

Vercel and AWS deployment pipelines implemented for all three environments; environment isolation verified; infrastructure-agnostic core verified via the Sub-Master Prompt 36 static check (no AWS-specific code outside `infrastructure/aws/`).

============================================================
8. AI CODING AGENT INSTRUCTIONS
============================================================

Never place AWS-specific SDK calls or configuration outside the `infrastructure/aws/` adapter layer. Never expose a backend-infrastructure-granting secret through a Vercel frontend environment variable.
