SUB-MASTER PROMPT 37 — MODELFORGE™ DISASTER RECOVERY
GROUP I — QUALITY & INFRASTRUCTURE

**References:** 01_MODELFORGE_MASTER_ARCHITECTURE.md, 05_MODELFORGE_DATABASE.md, 14_MODELFORGE_MODEL_REGISTRY_LINEAGE.md, 38_MODELFORGE_DEPLOYMENT_VERCEL_AWS.md

============================================================
1. PURPOSE
============================================================

Define backup, restore, and disaster-recovery procedures ensuring ModelForge™'s data — especially the immutable Model Registry — survives infrastructure failure.

============================================================
2. SCOPE
============================================================

- Database backup/restore procedures (PostgreSQL, Sub-Master Prompt 05)
- Model Registry/artifact-reference backup (Sub-Master Prompt 14) — the registry's integrity is treated as scientifically critical, not merely operationally convenient
- Event bus/queue recovery (Sub-Master Prompt 22)
- Recovery Time Objective (RTO) / Recovery Point Objective (RPO) definitions per environment

============================================================
3. NON-SCOPE
============================================================

- Raw domain data backup (owned by LifeDataMesh™/AgriDataFabric™ themselves, external)
- ISCF's own compute-infrastructure disaster recovery (external, ISCF's responsibility)

============================================================
4. MODEL REGISTRY PRIORITY
============================================================

Given the Model Registry's role as the platform's scientific provenance record (Sub-Master Prompt 14), its backup frequency and integrity verification must exceed general application-data standards — a lost or corrupted lineage record is a scientific-integrity incident, not merely a data-loss incident.

============================================================
5. ACCEPTANCE CRITERIA
============================================================

- A full database restore from backup is tested and verified to succeed within the defined RTO
- Model Registry lineage integrity is verified after every restore test (no broken lineage chains)
- Disaster recovery runbook is documented and accessible to System Admin (Sub-Master Prompt 27)

============================================================
6. DEFINITION OF DONE
============================================================

Backup schedule implemented and automated; restore procedure tested end-to-end at least once in a non-production environment; RTO/RPO documented and validated against the test restore's actual timing.

============================================================
7. AI CODING AGENT INSTRUCTIONS
============================================================

Never treat Model Registry backup as equivalent in priority to general application logs — verify its integrity explicitly after any restore operation. Never mark disaster recovery "complete" without an actual, timed restore test.
