SUB-MASTER PROMPT 39 — MODELFORGE™ PRODUCTION HARDENING
GROUP I — QUALITY & INFRASTRUCTURE (FINAL DOCUMENT IN SERIES)

**References:** All prior sub-master prompts (01–38) — this document is the final production-readiness gate over the entire platform.

============================================================
1. PURPOSE
============================================================

Verify and harden ModelForge™ against the complete Final Acceptance Test (Master Architecture Section 8, sourced from the original master prompt's Section 54) before declaring the platform production-ready.

============================================================
2. SCOPE
============================================================

Cross-cutting hardening pass across every subsystem: security review, performance tuning, load testing, failure-injection testing, documentation completeness, and final verification against every acceptance criterion stated across Sub-Master Prompts 01–38.

============================================================
3. NON-SCOPE
============================================================

- New feature development (this document only hardens what Sub-Master Prompts 01-38 have already built)

============================================================
4. FINAL ACCEPTANCE TEST (INHERITED, MASTER ARCHITECTURE SECTION 8)
============================================================

ModelForge™ is complete only when:

- A researcher can create a project, define a requirement, select/receive a dataset, and launch training/fine-tuning/domain adaptation through the guided wizard or an autonomous agent
- An agent can be assigned a task, work in an isolated workspace, use RAG/KG/dataset/registry tools via the Tool Gateway, commit code, open a pull request, and submit a training job — entirely without direct database or credential access
- Training jobs route exclusively through ISCF, with no provider-specific compute logic inside ModelForge™
- Model versions carry full lineage and are immutable once released
- Evaluation and governance gates block unapproved models from reaching ModelGateway™
- RetrainingRequested events correctly trigger a new, policy-validated ModelForge™ project/experiment
- Super Admin and System Admin portals enforce their respective authority boundaries server-side
- Plans/entitlements restrict usage; quotas and usage metering work
- Dashboard is live on Vercel; API/worker/scheduler stack is live on AWS, in isolated Dev/Staging/Production environment pairs
- Logs, metrics, tracing/correlation, and audit records work end to end

============================================================
5. HARDENING CHECKLIST (CROSS-REFERENCED TO OWNING SUB-MASTER PROMPTS)
============================================================

- [ ] Zero direct cloud-provider compute SDK calls (Sub-Master Prompt 19)
- [ ] Zero cross-tenant data leaks under load (Sub-Master Prompt 26)
- [ ] No unbounded agent loop possible under any configuration (Sub-Master Prompt 10, 16)
- [ ] No secret ever exposed to agents, logs, or frontend environment variables (Sub-Master Prompt 06, 38)
- [ ] Every sensitive operation requires and records approval (Sub-Master Prompt 28)
- [ ] Model Registry immutability holds under concurrent write attempts (Sub-Master Prompt 14)
- [ ] Disaster recovery restore tested and timed (Sub-Master Prompt 37)
- [ ] CI/CD pipeline blocks every category of violation identified across this series (Sub-Master Prompt 36)

============================================================
6. LOAD & FAILURE TESTING
============================================================

- Load test: concurrent training job submissions, concurrent agent tasks, concurrent API/SDK/MCP calls at expected production scale
- Failure injection: ISCF unavailable, GitHub unavailable, ModelGateway™ unavailable, database failover, event bus backlog — each must degrade gracefully per Sub-Master Prompt 30's error-handling standard, never silently corrupt state

============================================================
7. ACCEPTANCE CRITERIA
============================================================

- Every item in Section 4 (Final Acceptance Test) is independently verified, not merely assumed complete because its owning sub-master prompt was implemented
- Every item in the Section 5 checklist passes under adversarial/load testing, not just happy-path testing
- Documentation (`docs/`) accurately reflects the as-built system for every sub-master prompt

============================================================
8. DEFINITION OF DONE
============================================================

Full Final Acceptance Test (Section 4) executed against a staging environment with real (or realistic) data and confirmed passing; hardening checklist (Section 5) fully checked off with evidence; load and failure testing (Section 6) completed with documented results; ModelForge™ declared production-ready only after this document's criteria are met — not before.

============================================================
9. AI CODING AGENT INSTRUCTIONS
============================================================

Never mark ModelForge™ "production-ready" based on individual sub-master prompt completion alone — this document's cross-cutting verification is the final, mandatory gate. Never skip failure-injection testing because "it probably works" — verify explicitly.

============================================================
10. SERIES COMPLETION STATEMENT
============================================================

This is the 39th and final sub-master prompt in the ModelForge™ series (01–39), fully implementing the MASTER PROMPT v1.0 — MODELFORGE™'s Section 44 index. Every sub-master prompt in this series inherits Sub-Master Prompt 01's Master Architecture, engine table, and governance rules without exception, consistent with the source master prompt's own Sections 45 (Sub-Master Prompt Rule), 49 (Consistency), and 56 (Final Governance Rule).
