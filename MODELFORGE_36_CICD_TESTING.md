SUB-MASTER PROMPT 36 — MODELFORGE™ CI/CD & TESTING
GROUP I — QUALITY & INFRASTRUCTURE

**References:** 01_MODELFORGE_MASTER_ARCHITECTURE.md, 19_MODELFORGE_ISCF_INTEGRATION.md, 26_MODELFORGE_MULTITENANCY.md

============================================================
1. PURPOSE
============================================================

Implement continuous integration/delivery pipelines and the automated test suite covering every sub-master prompt's acceptance criteria.

============================================================
2. SCOPE
============================================================

- Unit, integration, and end-to-end test suites per subsystem (each sub-master prompt's own Acceptance Criteria/Definition of Done sections define required test coverage)
- Static analysis checks, including the Sub-Master Prompt 19 "zero direct cloud-provider SDK calls" check and the Sub-Master Prompt 26 cross-tenant isolation check
- CI pipeline: lint → type-check → unit tests → security scan → build → integration tests → API tests → deploy (preview/staging/production per Sub-Master Prompt 38)

============================================================
3. NON-SCOPE
============================================================

- Actual deployment infrastructure (→ Sub-Master Prompt 38)
- Disaster recovery testing specifically (→ Sub-Master Prompt 37, though CI/CD may run some of those tests)

============================================================
4. MANDATORY STATIC CHECKS (NEVER SKIPPABLE)
============================================================

- No direct cloud-provider compute SDK import anywhere in core services (Sub-Master Prompt 19)
- No data-access query missing tenant scoping (Sub-Master Prompt 26)
- No hard-coded secret/credential in source (Sub-Master Prompt 06)

============================================================
5. ACCEPTANCE CRITERIA
============================================================

- CI pipeline blocks merge on any failing test, lint error, or mandatory static check violation
- Every sub-master prompt's Acceptance Criteria has at least one corresponding automated test
- Security scan runs on every pull request, not just before major releases

============================================================
6. DEFINITION OF DONE
============================================================

CI/CD pipeline implemented and enforced on the main branch (with branch protection, Sub-Master Prompt 20); test coverage report published; mandatory static checks (Section 4) verified to correctly block a violating pull request in a test scenario.

============================================================
7. AI CODING AGENT INSTRUCTIONS
============================================================

Never merge code that fails the CI pipeline, including the mandatory static checks in Section 4. Never disable or skip a failing test to force a merge — fix the underlying issue or escalate for explicit approval.
