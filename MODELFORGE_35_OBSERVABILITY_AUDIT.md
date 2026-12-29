SUB-MASTER PROMPT 35 — MODELFORGE™ OBSERVABILITY & INTEGRATION CONTROL CENTER
GROUP I — QUALITY & INFRASTRUCTURE

**References:** 01_MODELFORGE_MASTER_ARCHITECTURE.md, 04_MODELFORGE_BACKEND_API.md, 28_MODELFORGE_APPROVAL_AUDIT.md

============================================================
1. PURPOSE
============================================================

Implement platform-wide observability (logs, metrics, tracing) and the Integration Control Center monitoring ModelForge™'s connections to every external system it depends on.

============================================================
2. SCOPE
============================================================

**Tracked logs**: Application, API, Agent, Training, Compute, Audit, Security, Integration.

**Metrics**: API latency, job duration, training throughput, GPU utilization, failure rate, agent success rate, platform availability.

**Platform Health dashboard**: API, Database, Queue, Agents, Training, Evaluation, ISCF, Storage, Integrations.

**Integration Control Center** (Super/System Admin, Sub-Master Prompt 27): monitor ModelForge API, MCP, GitHub, ISCF, LifeDataMesh, AgriDataFabric, LabSynape, ModelGateway — per integration: connection status, authentication status, API health, request logs, error rate, last successful communication.

============================================================
3. NON-SCOPE
============================================================

- Audit trail immutability/business logic (→ Sub-Master Prompt 28, this document owns technical logging/metrics, not the governance audit record)
- Disaster recovery procedures (→ Sub-Master Prompt 37, though this document's health data feeds those procedures)

============================================================
4. INTEGRATION HEALTH REQUIREMENT
============================================================

Every external dependency (GitHub, ISCF, LifeDataMesh™, AgriDataFabric™, LabSynape™, ModelGateway™) has a real, continuously-updated health status visible to System Admin (Sub-Master Prompt 27) — never an assumed-healthy default with no active monitoring.

============================================================
5. ACCEPTANCE CRITERIA
============================================================

- Every log category in Section 2 is captured and queryable
- Integration Control Center accurately reflects real connection/auth/health status for all eight listed integrations
- Platform Health dashboard correctly surfaces a degraded/unhealthy state within a defined detection window

============================================================
6. DEFINITION OF DONE
============================================================

Logging/metrics/tracing infrastructure implemented across all services; Integration Control Center verified against real (or realistically mocked) integration failures; Platform Health dashboard tested with simulated degradation scenarios.

============================================================
7. AI CODING AGENT INSTRUCTIONS
============================================================

Never ship a new integration (Sub-Master Prompts 19-25) without adding its health check to the Integration Control Center. Never let a service run without structured logging.
