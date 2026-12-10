---
title: AI Command Center MVP - Comprehensive Security Plan
date: 2026-12-10
phase: Security Planning (Phase 1 Complete, Phase 2-6 In Progress)
status: Draft
plan_id: SEC-ACC-MVP-001
audience: Security Team, Architecture Review, Implementation Team, Executive Sponsor
related_artifacts:
  - '.copilot-tracking/prd-sessions/ai-command-center-prd.md'
  - '.copilot-tracking/brd-sessions/ai-command-center-brd.md'
  - '.copilot-tracking/details/2026-12-10-ai-command-center-architecture-notes.md'
  - '.copilot-tracking/details/2026-12-10-ai-command-center-implementation-details.md'
  - '.copilot-tracking/plans/2026-12-10/ai-command-center-mvp-plan.md'
---

# AI Command Center MVP: Comprehensive Security Plan

**Security Plan ID:** SEC-ACC-MVP-001  
**Project:** AI Command Center (PRD-ACC-001, BRD-ACC-001)  
**Review Date:** 2026-12-10  
**Review Status:** Phase 1 Scoping Complete ✅ | Phases 2-6 Analysis In Progress  
**Framework:** OWASP ASVS • OWASP Top 10 • NIST SSDF

---

## Executive Summary

This security plan evaluates the AI Command Center MVP—an internal, permission-aware decision-support service that consolidates approved portfolio data, applies deterministic risk calculations, drafts grounded AI recommendations, and routes decisions through human approval gates (D0-D3).

**Scope:** MVP phases P01-P03 (source retrieval → deterministic calculation → approval workflow) plus architecture readiness for P04 (multi-tenant) and P05 (Marketplace publication).

**Key Security Principles:**
- **Permission-aware retrieval:** Least-privilege access, field-level RBAC, explicit data denial
- **Deterministic evidence:** Risk calculations separated from AI analysis, versioning enables rollback
- **Grounded AI:** Every recommendation cites source evidence; unsupported claims escalated
- **Human authority:** D1/D2 decisions require approval; D3 actions blocked
- **Immutable audit trail:** All decisions, escalations, and policy changes logged
- **Data minimization:** 180-day snapshot retention, TTL cleanup, encrypted archive

**Risk Profile:** Medium-High (data classification: restricted portfolio + project + financial data; LLM-integrated system; approval workflow complexity)

---

## Phase 1: Scoping & Assumptions (✅ COMPLETE)

### Assumptions Documented

The following assumptions shape the entire threat model and must be validated by the security reviewer before Phase 1 confirmation.

#### A1: Azure Infrastructure & Network Isolation
- **Assumption:** Dedicated Azure subscription, private endpoints for sensitive services (Key Vault, Cosmos DB, OpenAI), NSG restrictions per environment (dev/staging/prod), baseline MCSB Level 2 controls enforced by Azure Policy
- **Impact:** Shapes infrastructure threat model; assumes no lateral movement risk from co-tenancy or public endpoints
- **Validation Gate:** Confirm subscription isolation, private endpoint configuration, and Azure Policy assignments before Phase 1 sign-off

#### A2: Incident Response Authority & Escalation
- **Assumption:** Security Team (CISO + 2 ops) is on-call; escalation path is AI incident → Security Team review → auto-escalate if grounding validation fails or LLM unavailable; templated response with "AI unavailable" flag in audit log
- **Impact:** Shapes Phase 3 approval workflow escalation design; determines if LLM failure can degrade to templated output
- **Validation Gate:** Confirm named incident lead, 24x7 on-call schedule, and templated response SOP before Phase 2 completion

#### A3: Audit & Compliance (MVP vs. Marketplace)
- **Assumption:** MVP designed for internal-only audit (90-day log retention); architecture readiness for SOC2 Type II (7-year archive if Marketplace approved); no GDPR DPA required for MVP (single tenant); identity controls designed for multi-region future
- **Impact:** Determines logging architecture, encryption requirements, and audit archive storage; affects Phase 5 (Marketplace readiness assessment)
- **Validation Gate:** Confirm audit log retention SLAs and SOC2 readiness targets before Phase 2 completion

#### A4: Data Retention & Disposal Strategy
- **Assumption:** 180-day snapshot retention window, TTL auto-cleanup after 180 days, manual review gate before deletion, encrypted blob storage for 1-year legal hold, cryptographic deletion after 1 year; historical recommendations marked "source unavailable" if data source is removed
- **Impact:** Shapes data exfiltration threat surface and insider-threat handling; determines recovery window and compliance gap
- **Validation Gate:** Confirm TTL cleanup procedures, manual review SOP, and encrypted archive location before Phase 1 sign-off

#### A5: Grounding Validation Strategy
- **Assumption:** Every recommendation claim must cite source (portfolio/schedule/risk/resource) with line/paragraph reference; validation is automated (regex match), unsupported claims flagged and auto-escalated; approver sees claim, source reference, and validation result before approval
- **Impact:** Shapes Phase 2 (AI recommendation architecture) and Phase 3 (approval workflow state machine); determines if grounding failure blocks D1/D2 approval
- **Validation Gate:** Confirm validation regex rules, false-positive tolerance, and approver UX before Phase 2 sign-off

#### A6: Approval Authority & Escalation
- **Assumption:** Named approvers TBD (D1 = manager, 1 person; D2 = sponsor, 1 person); fallback escalation (D1 unavailable >4h → D2; D2 unavailable >8h → CISO); tie-breaking (policy contradiction → Governance Board quarterly; urgent → CIO)
- **Impact:** Shapes Phase 3 workflow state machine and SLA enforcement; determines incident escalation triggers
- **Validation Gate:** Confirm named approvers, fallback SOP, and CIO escalation authority before Phase 1 sign-off

---

### Phase 1 Gate Status

**Gate Type:** Hard (requires explicit confirmation)

**Confirmation Checklist:**
- ✅ PRD/BRD/Architecture documents reviewed and scoped
- ✅ AI components detected: Azure OpenAI LLM for grounded recommendations (embedded in P02-P03)
- ✅ Six assumptions documented above
- ⏳ **PENDING:** Security reviewer validates all six assumptions before Phase 1 confirmation

**Phase 1 Confirmation Gate:** Awaiting explicit security reviewer sign-off on documented assumptions.

---

## Phase 2: Operational Bucket Analysis & Standards Mapping

### Component Classification by Bucket

#### Bucket: Identity/Auth

**Components:**
- Entra ID (Azure AD) tenant + application registration
- Service principal (retrieval microservice identity)
- Managed identity for Azure Functions and Logic Apps
- Role-based access control (RBAC) policy engine

**Data Flows:**
- **Inbound:** User login → Entra ID → OAuth token issuance
- **Internal:** Service principal → Key Vault → credential retrieval
- **Internal:** RBAC engine → Cosmos DB → permission decision
- **Outbound:** Approval workflow → Entra ID → approver identity verification

**Integration Points:**
- Connects to web/UI/reporting (approval workflow) via Entra ID JWT
- Connects to data bucket (source retrieval) via field-level RBAC
- Connects to infrastructure (Key Vault, logging) via managed identity

**Existing Controls:**
- Entra ID built-in MFA and conditional access policies
- Service principal credential rotation via Key Vault
- RBAC role assignments with least-privilege principle

**Identified Gaps:**
- T-AUTH-001: No passwordless authentication enforced (assume service principal uses secrets in Key Vault; rotation SOP required)
- T-AUTH-002: Fallback approver escalation lacks automated identity verification
- T-AUTH-003: No explicit deny policies for sensitive operations (approval override, audit log access)

---

#### Bucket: Data

**Components:**
- Cosmos DB (versioned portfolio snapshot storage)
- Azure SQL Database (risk calculation rules, approval decisions)
- Azure Blob Storage (encrypted archive for 1-year legal hold)
- Azure Key Vault (credentials, encryption keys)

**Data Flows:**
- **Inbound:** Source data extraction → snapshot creation → Cosmos DB version storage
- **Internal:** Cosmos DB → retrieval engine → field-level filtering per RBAC
- **Internal:** Approval workflow → SQL DB → decision record capture
- **Outbound:** Cosmos DB TTL cleanup → Blob Storage encrypted archive (manual review gate)
- **Outbound:** Audit logs → Log Analytics → 90-day retention (MVP) or 7-year archive (Marketplace)

**Integration Points:**
- Connects to web/UI/reporting (approval workflow) via SQL DB decision records
- Connects to build/DevOps (data migrations, schema updates) via versioned DB schema
- Connects to identity/auth (field-level RBAC) via Cosmos DB access policy

**Existing Controls:**
- Cosmos DB encryption at rest (key managed by Key Vault)
- Private endpoint access to Cosmos DB and SQL DB (no public IP)
- TTL policy on Cosmos DB for auto-cleanup after 180 days

**Identified Gaps:**
- T-DATA-001: No encryption in transit between retrieval engine and Cosmos DB (assume TLS 1.3, verify cipher suite)
- T-DATA-002: Cosmos DB backup not explicitly versioned (restore to point-in-time is available, but old snapshots not explicitly cleared)
- T-DATA-003: Blob Storage archive access not restricted to incident response team (assume Key Vault access policy, verify)
- T-DATA-004: Approval decision records not signed (enable tamper detection)

---

#### Bucket: Web/UI/Reporting

**Components:**
- Azure App Service (approval workflow UI backend)
- Approval workflow frontend (React, Blazor, or equivalent)
- Dashboard/reporting service (portfolio health display)
- Logic Apps (async escalation notifications)

**Data Flows:**
- **Inbound:** Approver accesses recommendation → UI backend retrieves decision from SQL DB
- **Internal:** UI backend → identity verification via Entra ID → role check → render approval form
- **Internal:** Approver submits decision → UI backend → SQL DB → audit log
- **Outbound:** Decision record → Logic Apps → escalation notification (email, Teams message)
- **Outbound:** Recommendation display includes evidence citations (read-only)

**Integration Points:**
- Connects to identity/auth (Entra ID JWT, RBAC verification)
- Connects to data (SQL DB decision records, Cosmos DB recommendations)
- Connects to messaging (Logic Apps escalation notifications)

**Existing Controls:**
- UI backend runs in Azure App Service (managed service, OS/runtime patches automated)
- Approval form has CSRF token protection (assume standard ASP.NET Core / React security)
- Read-only evidence display (no edit capability for data sources)

**Identified Gaps:**
- T-WEB-001: No explicit rate limiting on approval form submission (assume DoS via repeated submissions)
- T-WEB-002: Recommendation evidence display may expose PII from portfolio data (require field-level masking or redaction)
- T-WEB-003: Escalation notifications sent via email (unencrypted channel; assume email gateway has TLS, verify)
- T-WEB-004: No explicit timeout on approval UI sessions (session hijacking risk if approver leaves browser open)

---

#### Bucket: Messaging

**Components:**
- Azure Service Bus (async escalation queue)
- Azure Logic Apps (workflow orchestration, notification routing)
- Event Grid (event-driven triggers for data source refresh)

**Data Flows:**
- **Inbound:** Escalation trigger → Service Bus queue message → Logic Apps
- **Internal:** Logic Apps processes escalation → routes to appropriate team (Security, CIO, Governance)
- **Outbound:** Escalation notification → email, Teams, or incident ticketing system

**Integration Points:**
- Connects to web/UI/reporting (approval workflow triggers escalation)
- Connects to identity/auth (escalation routes to named incident lead)
- Connects to devops/platform-ops (data source refresh triggers)

**Existing Controls:**
- Service Bus messages encrypted at rest (key in Key Vault)
- Logic Apps execution logs captured in Application Insights
- Event Grid subscriptions require Entra ID managed identity

**Identified Gaps:**
- T-MSG-001: Escalation queue not dead-letter validated (messages may be lost if Logic Apps fails)
- T-MSG-002: No explicit message signing (tamper-resistant audit trail for escalations)
- T-MSG-003: Logic Apps notification routing depends on hard-coded email/Teams addresses (single point of failure)

---

#### Bucket: Build/DevOps

**Components:**
- Azure Pipelines (CI/CD for retrieval service, calculation engine, approval workflow)
- Bicep templates (infrastructure as code)
- Azure Container Registry (image storage for containerized services)
- Key Vault (CI/CD secrets: GitHub PAT, Azure subscription credentials)

**Data Flows:**
- **Inbound:** Source code push → Azure Pipelines trigger
- **Internal:** Build pipeline → unit tests, security scanning (SAST, container scan)
- **Internal:** Build artifacts → Azure Container Registry
- **Internal:** Deployment pipeline → Key Vault → credential retrieval → Bicep deployment
- **Outbound:** Build logs → Application Insights (filtered for secrets)

**Integration Points:**
- Connects to infrastructure (Bicep deploys App Service, Functions, Cosmos DB)
- Connects to identity/auth (CI/CD service principal, managed identity)
- Connects to data (schema migrations, versioned DB updates)

**Existing Controls:**
- Code repository requires pull request review before merge
- CI/CD pipeline runs security scanning (OWASP Dependency Check, Snyk, or equivalent)
- Deployment credentials stored in Key Vault, accessed by pipeline identity

**Identified Gaps:**
- T-BUILD-001: No explicit supply chain verification (assume third-party dependencies are pinned, verify lock file integrity)
- T-BUILD-002: Build artifacts not signed (no tamper-proof provenance for deployed images)
- T-BUILD-003: CI/CD pipeline logs may contain sensitive data (verify that secrets are not logged)
- T-BUILD-004: No automated security scanning for infrastructure drift (Bicep templates may be deployed manually)

---

#### Bucket: Infrastructure

**Components:**
- Azure subscription governance (resource groups, management groups)
- Azure Policy (compliance controls, MCSB Level 2 enforcement)
- Network security groups (NSG) and private endpoints
- Application Insights and Log Analytics (monitoring, logging)
- Azure Key Vault (secrets and encryption key management)

**Data Flows:**
- **Inbound:** Deployment of new resources via CI/CD → Azure Policy evaluation
- **Internal:** Telemetry from all services → Application Insights → Log Analytics
- **Internal:** Audit logs from identity/auth, data, and messaging buckets → Log Analytics
- **Outbound:** Log Analytics data → backup to Blob Storage (7-year archive if SOC2 readiness)

**Integration Points:**
- Connects to all buckets (provides foundational monitoring, logging, security)
- Connects to build/DevOps (Bicep deployment targets infrastructure)

**Existing Controls:**
- Private endpoints for Key Vault, Cosmos DB, SQL DB, OpenAI (no public IP exposure)
- NSGs restrict inbound/outbound traffic per environment (dev/staging/prod)
- Azure Policy enforces MCSB Level 2 controls (require TLS 1.2+, encryption at rest)
- Key Vault purge protection and soft delete enabled (prevent accidental key deletion)

**Identified Gaps:**
- T-INFRA-001: No explicit monitoring for privileged operations (Key Vault access, role assignment changes)
- T-INFRA-002: Azure Policy exemptions may be granted without audit trail (verify exemption SOP)
- T-INFRA-003: No network traffic encryption between services (assume TLS 1.3, verify cipher suites)
- T-INFRA-004: Disaster recovery strategy not explicitly defined (Cosmos DB backup frequency, SQL DB backup retention)

---

#### Bucket: AI/ML (RAI-Enabled)

**Components:**
- Azure OpenAI endpoint (gpt-4 or gpt-4-turbo model)
- LLM prompt orchestration framework (Guidance, LiteLLM, or equivalent)
- Grounding validation engine (regex-based claim matching)
- Token budget and cost tracking

**Data Flows:**
- **Inbound:** Risk calculation evidence + approved source facts → prompt engineering layer
- **Internal:** Prompt → Azure OpenAI API → model inference → structured response (JSON)
- **Internal:** Response → grounding validation layer → evidence citations extracted
- **Outbound:** Recommendation (citation-enriched) → approval workflow

**Integration Points:**
- Connects to data (Cosmos DB approved source facts, SQL DB calculation evidence)
- Connects to web/UI/reporting (approval workflow displays recommendations)
- Connects to identity/auth (Azure OpenAI endpoint accessed via managed identity)
- Connects to infrastructure (Application Insights tracks token usage, latency)

**Existing Controls:**
- Azure OpenAI endpoint deployed in customer-managed Azure subscription (no cross-tenant data)
- Input filtering for PII and confidential data before sending to model
- Output validation for supported claims (regex match against evidence)
- Token budget tracking per request (cost visibility and throttling)

**Identified Gaps:**
- T-AI-001: Prompt injection not explicitly mitigated (assume input sanitization, verify regex rules)
- T-AI-002: Model weights/training data extraction risk (assume closed-source model, verify access controls)
- T-AI-003: Adversarial inputs may cause hallucinations (assume grounding validation catches, verify test coverage)
- T-AI-004: LLM model updates may change behavior (versioning strategy for model rollback not documented)
- T-AI-005: Token budget exhaustion DoS (assume rate limiting per user, verify)

---

### Bucket Summary Table

| Bucket | Primary Components | Data Classification | RBAC Scope | Threat Count |
|--------|-------------------|-------------------|------------|--------------|
| Identity/Auth | Entra ID, RBAC engine, Key Vault access | Restricted | Field-level per user role | 3 |
| Data | Cosmos DB, SQL DB, Blob Storage, Key Vault | Restricted | Portfolio/project/field-level | 4 |
| Web/UI | App Service, approval workflow, dashboard | Internal/Restricted | User role + approval authority | 4 |
| Messaging | Service Bus, Logic Apps, Event Grid | Internal | Service principal identity | 3 |
| Build/DevOps | Azure Pipelines, Container Registry, Bicep | Internal | Pipeline identity + secret access | 4 |
| Infrastructure | Azure Policy, NSG, App Insights, Key Vault | Internal | Subscription-level RBAC | 4 |
| AI/ML | Azure OpenAI, grounding validation | Restricted (input/output) | Managed identity + rate limiting | 5 |

**GS (General Security) Cross-Cutting Overlay:** Logging & monitoring, incident response, compliance & evidence, key management, container security, API security, AI-specific concerns (prompt injection, hallucination, model extraction)

---

## Phase 3: Standards Mapping (OWASP Top 10 + NIST 800-53)

### Bucket-to-Standards Cross-Reference

#### Identity/Auth Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | NIST 800-53 | CIS | Mitigation |
|--------|--------|-------------------|------------|-----|-----------|
| Spoofing | Service principal credential compromise | A02:2021 (Cryptographic Failures) | AC-2, AC-3 | 5.1 | Credential rotation via Key Vault, MFA for user logins |
| Elevation | Unauthorized role assignment | A01:2021 (Broken Access Control) | AC-2, AC-3 | 5.3 | RBAC least-privilege, field-level authorization |
| Repudiation | Approver identity unverified | A09:2021 (Logging & Monitoring) | AU-2 | 6.2 | Entra ID JWT verification, audit log capture |

#### Data Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | NIST 800-53 | CIS | Mitigation |
|--------|--------|-------------------|------------|-----|-----------|
| Tampering | Cosmos DB data modification | A02:2021 (Cryptographic Failures) | SC-7, SI-7 | 2.3 | Versioning, immutable snapshots, audit trail |
| Information Disclosure | Portfolio data exfiltration | A01:2021 (Broken Access Control) | AC-6, SC-7 | 1.6 | Private endpoints, encryption in transit (TLS 1.3), field-level access control |
| Repudiation | Approval decision audit trail tampering | A09:2021 (Logging & Monitoring) | AU-5, AU-6 | 6.2 | Immutable audit log, signed decision records (Phase 4 mitigation) |

#### Web/UI Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | NIST 800-53 | CIS | Mitigation |
|--------|--------|-------------------|------------|-----|-----------|
| Tampering | CSRF attack on approval form | A03:2021 (Injection) | SC-7 | 3.1 | CSRF token, SameSite cookie attribute |
| Information Disclosure | PII leakage in recommendation evidence | A01:2021 (Broken Access Control) | AC-6, SC-7 | 1.6 | Field-level masking, PII redaction in evidence display |
| Denial of Service | Approval form rate limiting | A04:2021 (Insecure Deserialization) | SI-4 | 2.2 | Rate limiting, WAF rules (future) |

#### Messaging Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | NIST 800-53 | CIS | Mitigation |
|--------|--------|-------------------|------------|-----|-----------|
| Tampering | Escalation message modification | A02:2021 (Cryptographic Failures) | SC-7 | 2.3 | Message signing, encryption at rest |
| Repudiation | Escalation notification not delivered | A09:2021 (Logging & Monitoring) | AU-2 | 6.2 | Dead-letter queue, audit log of message processing |

#### Build/DevOps Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | NIST 800-53 | CIS | Mitigation |
|--------|--------|-------------------|------------|-----|-----------|
| Tampering | Malicious code in build pipeline | A02:2021 (Cryptographic Failures) | SA-3 | 4.1 | Dependency scanning, build artifact signing, SBOM generation |
| Elevation | CI/CD service principal privilege escalation | A01:2021 (Broken Access Control) | AC-2, AC-3 | 5.1 | Credential rotation, least-privilege pipeline identity |

#### Infrastructure Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | NIST 800-53 | CIS | Mitigation |
|--------|--------|-------------------|------------|-----|-----------|
| Tampering | Azure Policy exemption without audit | A02:2021 (Cryptographic Failures) | CM-3 | 2.1 | Policy exemption audit trail, approval gate |
| Denial of Service | Resource quota exhaustion | A04:2021 (Insecure Deserialization) | SI-4 | 2.5 | Resource quota alerts, auto-scaling limits |

#### AI/ML Bucket

| STRIDE | Threat | OWASP Top 10 (2025) | OWASP LLM Top 10 (2025) | NIST AI RMF | Mitigation |
|--------|--------|-------------------|------------|-------------|-----------|
| Tampering | Prompt injection via source data | A03:2021 (Injection) | LLM01 (Prompt Injection) | MANAGE-1.1 | Input sanitization, prompt guard rails |
| Information Disclosure | Model extraction via query patterns | A02:2021 (Cryptographic Failures) | LLM05 (Supply Chain Vulnerabilities) | GOVERN-6.1 | Rate limiting, query complexity limits |
| Spoofing | Hallucinated recommendations without evidence | A09:2021 (Logging & Monitoring) | LLM02 (Insecure Output Handling) | GOVERN-6.2 | Grounding validation, evidence citation requirement |

---

## Phase 4: STRIDE Threat Identification & Risk Assessment

### Threat Table: All Buckets, All Phases (P01-P05)

(Continuing in next section due to length...)

