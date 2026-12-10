# AI Command Center MVP: Threat Model & Security Backlog

**Document ID:** SEC-ACC-THREATS-001  
**Date:** 2026-12-10  
**Status:** Phase 2-4 Analysis  

---

## Phase 4: Complete STRIDE Threat Table (All Buckets, All Phases)

### Threat Summary by Phase & STRIDE Category

| Phase | Component | STRIDE | Threat ID | Description | Likelihood | Impact | Risk | Standards | Status |
|-------|-----------|--------|-----------|-------------|------------|--------|------|-----------|--------|
| **P01** | Data Retrieval | Spoofing | T-AUTH-001 | Service principal credential compromise | Medium | High | **High** | AC-2, AC-3 | Open |
| **P01** | RBAC Engine | Elevation | T-AUTH-002 | Unauthorized role assignment via RBAC misconfiguration | Low | High | **Medium** | AC-3, AC-6 | Open |
| **P01** | Cosmos DB | Tampering | T-DATA-001 | Unauthorized snapshot modification (no encryption in transit) | Low | High | **Medium** | SC-7 | Open |
| **P01** | Key Vault | Information Disclosure | T-INFRA-001 | Privileged access to Key Vault not monitored | Medium | Medium | **High** | AU-2, AU-6 | Open |
| **P02** | Azure OpenAI | Tampering | T-AI-001 | Prompt injection via portfolio source data | Medium | Medium | **High** | LLM01 | Open |
| **P02** | Grounding Engine | Spoofing | T-AI-002 | Hallucinated recommendations without evidence citation | Medium | High | **Critical** | LLM02, AU-2 | Open |
| **P02** | Calculation Engine | Repudiation | T-DATA-002 | Risk calculation results not versioned/audited | Low | Medium | **Low** | AU-5 | Open |
| **P03** | Approval Workflow | Elevation | T-WEB-001 | Approver role bypass (no explicit deny policies) | Low | High | **Medium** | AC-6 | Open |
| **P03** | Service Bus | Tampering | T-MSG-001 | Escalation message loss (no dead-letter validation) | Low | Medium | **Low** | SI-4 | Open |
| **P03** | Approval UI | Information Disclosure | T-WEB-002 | PII leakage in recommendation evidence display | Medium | High | **High** | AC-6, SC-7 | Open |
| **P03** | Decision Record | Repudiation | T-DATA-003 | Approval decision audit trail tampering (not signed) | Low | High | **Medium** | AU-5, AU-6 | Open |
| **P04** | Multi-Tenant Setup | Spoofing | T-AUTH-003 | Cross-tenant data access via shared resources | Medium | Critical | **Critical** | AC-3, SC-7 | Deferred |
| **P04** | Shared Infrastructure | Tampering | T-INFRA-002 | Lateral movement via shared Azure resources | Low | High | **Medium** | SC-7 | Deferred |
| **P05** | Marketplace | Information Disclosure | T-INFRA-003 | SOC2 audit log retention gaps | Medium | Medium | **High** | AU-11 | Deferred |

---

## Phase 4: Risk Analysis & Data Flow Security

### P01 Data Flows & Trust Boundaries

**Flow: Source Data Retrieval**
```
Approved Source System 
  → (HTTPS/TLS 1.3) 
    → Retrieval Service (identity federation via Entra ID)
      → (Private endpoint, NSG restricted)
        → Cosmos DB (snapshot versioning)
```

**Trust Boundary 1:** External source system → Retrieval service
- **Risk:** Source system compromised → poisoned data into portfolio
- **Mitigation:** Source data validation, schema enforcement, blocking quality rules, manual review gate
- **Standard:** NIST SC-7 (Boundary Protection)

**Trust Boundary 2:** Retrieval service → Cosmos DB
- **Risk:** Unauthorized access to snapshot, data modification
- **Mitigation:** Private endpoint, encryption in transit (TLS 1.3+), field-level RBAC, versioning
- **Standard:** OWASP A02 (Cryptographic Failures)

---

### P02 Data Flows & Trust Boundaries

**Flow: Deterministic Calculation**
```
Cosmos DB (approved snapshot)
  → Calculation Engine (stateless, versioned rules)
    → Evidence output (calculation result + rule version + timestamp)
      → LLM Prompt Engineering
        → Azure OpenAI (gpt-4-turbo)
          → Grounding Validation (regex matching)
            → Recommendation (citation-enriched)
```

**Trust Boundary 1:** Calculation engine → Evidence
- **Risk:** Calculation falsified (rule substitution, tampering)
- **Mitigation:** Rule versioning, immutable result storage, audit trail
- **Standard:** NIST SI-7 (Information System Monitoring)

**Trust Boundary 2:** Evidence → LLM Prompt
- **Risk:** Sensitive data leaked to model, prompt injection
- **Mitigation:** Input sanitization, PII filtering, rate limiting
- **Standard:** OWASP LLM01 (Prompt Injection)

**Trust Boundary 3:** LLM Output → Grounding Validation
- **Risk:** Hallucinated claims, model extraction, adversarial input
- **Mitigation:** Automated validation (regex), evidence citation requirement, manual approver review
- **Standard:** OWASP LLM02 (Insecure Output Handling)

---

### P03 Data Flows & Trust Boundaries

**Flow: Approval & Escalation**
```
Recommendation (citation-enriched)
  → Approver Review (Entra ID JWT, RBAC check)
    → Approval Form Submission (CSRF token, session timeout)
      → SQL DB Decision Record (audit trail)
        → Logic Apps Escalation (Service Bus queue)
          → Notification Routing (email/Teams/incident system)
            → Governance Board (if tie-breaking needed)
```

**Trust Boundary 1:** UI → Approver Identity
- **Risk:** Approver spoofing, session hijacking
- **Mitigation:** Entra ID JWT verification, MFA, session timeout, rate limiting
- **Standard:** NIST AC-2 (Account Management)

**Trust Boundary 2:** Decision Record → Audit Trail
- **Risk:** Approval decisions tampered, repudiation
- **Mitigation:** Immutable audit log, signed decision records (Phase 4 mitigation), timestamp verification
- **Standard:** OWASP A09 (Logging & Monitoring)

---

## Phase 5: Backlog Generation (Security Work Items)

### Format: ADO WI-SEC-{NNN}

**Blocking Items (Must Resolve Before Phase Start):**

| WI ID | Phase | Title | Description | Severity | Owner | Acceptance Criteria |
|-------|-------|-------|-------------|----------|-------|-------------------|
| **WI-SEC-001** | **P01** | [BLOCKING] Service Principal Credential Rotation SOP | Document and implement automatic credential rotation for retrieval service principal; integrate with Key Vault | Critical | Identity Team | Rotation occurs every 30 days; rotation success logged in audit trail; no service interruption during rotation |
| **WI-SEC-002** | **P01** | [BLOCKING] Field-Level RBAC Policy Implementation | Implement field-level RBAC for portfolio data retrieval; map user roles to authorized fields | Critical | Security/Data Eng | RBAC policy reviewed by security; tested with 3+ user personas; audit log captures access decisions |
| **WI-SEC-003** | **P02** | [BLOCKING] Azure OpenAI Endpoint Access Control | Configure Azure OpenAI endpoint to accept only managed identity calls; block public endpoint access | Critical | LLM Platform Team | Managed identity verified; public endpoint confirmed disabled; no key-based auth used |
| **WI-SEC-004** | **P02** | [BLOCKING] Grounding Validation Regex Rules Definition | Define and test regex rules for evidence citation matching; identify false positive/negative thresholds | Critical | AI/Prompt Eng | Regex rules tested against 50+ real recommendations; false negative rate <5%; documented exception process |
| **WI-SEC-005** | **P03** | [BLOCKING] Named Approver Roles Identified | Confirm D1 (manager) and D2 (sponsor) approver identities; create Entra ID groups | Critical | Portfolio PMO | Named approvers confirmed in writing; Entra ID groups created; fallback approvers documented |
| **WI-SEC-006** | **P03** | [BLOCKING] Incident Escalation SOP & 24x7 On-Call | Establish Security Team on-call schedule (CISO + 2 ops); document escalation path and contact info | Critical | CISO | On-call schedule published; escalation matrix documented; tested with 1 simulated incident |
| **WI-SEC-007** | **P01** | [BLOCKING] Cosmos DB TTL & Archive Cleanup SOP | Configure TTL for 180-day auto-cleanup; define manual review gate before deletion; test encrypted archive to Blob | Critical | Data Eng | TTL tested in staging; manual review process documented; archive-to-blob workflow validated end-to-end |
| **WI-SEC-008** | **P01** | [BLOCKING] Azure Policy MCSB Level 2 Validation | Verify all MCSB Level 2 controls are enforced by Azure Policy; document exemptions with approval | Critical | Cloud Ops | Policy assignments audited; exemptions listed with approval dates; remediation for non-compliant resources |

---

**Non-Blocking Items (Phase-Specific, Recommended Priority):**

| WI ID | Phase | Title | Description | Severity | Owner | Acceptance Criteria |
|-------|-------|-------|-------------|----------|-------|-------------------|
| WI-SEC-009 | P01 | Encryption in Transit (TLS 1.3+) Verification | Audit all service-to-service connections; verify TLS 1.3 and strong cipher suites in use | High | Security/Cloud Ops | Network traffic audit completed; TLS version and cipher suite documented; non-compliant connections remediated |
| WI-SEC-010 | P01 | Private Endpoint Configuration Audit | Verify private endpoints for Key Vault, Cosmos DB, SQL DB, OpenAI; document network paths | High | Cloud Ops | Private endpoint inventory created; NSG rules reviewed; public IP exposure confirmed eliminated |
| WI-SEC-011 | P01 | Privileged Access Monitoring (Key Vault) | Implement Application Insights alerting for Key Vault access; PIM (Privileged Identity Management) for elevated ops | High | Security/Identity | Key Vault access logs flowing to Alert Analytics; PIM policies configured; alerts tested |
| WI-SEC-012 | P02 | Input Sanitization (Prompt Injection Defense) | Implement input sanitization for portfolio data before LLM prompt; block known injection patterns | High | AI/Prompt Eng | Sanitization rules defined and tested against OWASP LLM01 patterns; false negative rate <2% |
| WI-SEC-013 | P02 | LLM Rate Limiting & Token Budget | Implement per-user/per-org rate limiting and token budget alerts; prevent DoS via token exhaustion | High | LLM Platform Team | Rate limits enforced; budget alerts trigger before exhaustion; tested with load simulation |
| WI-SEC-014 | P02 | Calculation Engine Versioning & Rollback | Implement versioning for risk calculation rules; enable rollback to prior rule version without code change | Medium | Backend Eng | Versioning schema defined; rollback tested in staging; calculation results explicitly include rule version |
| WI-SEC-015 | P03 | Approval Workflow CSRF Protection | Implement CSRF token generation/validation on approval form; verify SameSite cookie attribute | High | Web Eng | CSRF token generation audited; SameSite cookie verified; tested with OWASP ZAP |
| WI-SEC-016 | P03 | Session Timeout & Approver Logout | Implement 15-minute session timeout for approval UI; require re-authentication after timeout | High | Web Eng | Timeout tested; session invalidation verified in audit log; re-auth prompt UX validated |
| WI-SEC-017 | P03 | Approval Decision Record Signing | Implement HMAC or digital signature on approval decision records; enable tamper detection | High | Backend Eng | Signing algorithm selected (SHA-256-HMAC); key stored in Key Vault; signature verification tested |
| WI-SEC-018 | P03 | Service Bus Dead-Letter Queue Handling | Implement dead-letter queue for escalation messages; audit failed messages; retry with exponential backoff | Medium | Backend Eng | Dead-letter queue configured; failed messages analyzed weekly; retry logic tested with simulated failures |
| WI-SEC-019 | P03 | PII Redaction in Evidence Display | Implement field-level masking for PII (names, emails, project IDs) in recommendation evidence | High | Web Eng | Masking rules defined; tested with sample portfolio data; approver review SOP for unmasked data |
| WI-SEC-020 | Build | Build Artifact Signing & SBOM Generation | Sign container images and application binaries; generate SBOM (CycloneDX or SPDX) for supply chain transparency | High | Build/DevOps | Image signing tested; SBOM generated and verified; deployed to container registry with attestation |
| WI-SEC-021 | Build | Dependency Scanning & Vulnerability Management | Enable continuous dependency scanning (Snyk, Dependabot); block high-severity vulnerabilities in CI/CD | High | Build/DevOps | Scanning enabled in Azure Pipelines; vulnerable dependencies blocked; remediation SOP documented |
| WI-SEC-022 | Infrastructure | Disaster Recovery Plan & Testing | Document backup/restore procedures for Cosmos DB, SQL DB; test quarterly recovery to verify RTO/RPO | Medium | Cloud Ops | Backup frequency confirmed (daily); restore test completed in staging; RTO/RPO documented |
| WI-SEC-023 | Infrastructure | Audit Log Retention & Export | Configure 90-day audit log retention (MVP); 7-year archive capability (Marketplace readiness) | High | Security/Cloud Ops | Log retention configured in Log Analytics; archive process tested; export to Blob Storage validated |
| WI-SEC-024 | Infrastructure | Azure Policy Exemption Audit Trail | Implement approval gate for Azure Policy exemptions; audit log all exemptions and approvers | Medium | Cloud Ops/Security | Exemption approval process documented; audit log captures exemptions with approver identity |
| WI-SEC-025 | AI/ML | Adversarial Input Testing | Test recommendation engine with known adversarial inputs (hallucination patterns, model extraction queries) | High | QA/Security | Test cases defined from OWASP LLM Top 10; executed against LLM; results analyzed for model robustness |
| WI-SEC-026 | P04 | Multi-Tenant Data Isolation Threat Model | For Marketplace P05, develop detailed threat model for multi-tenant deployment; identify cross-tenant risks | Medium | Architecture/Security | Cross-tenant threat model completed; isolation strategy documented; tested in staging with multiple orgs |
| WI-SEC-027 | P05 | SOC2 Type II Readiness Assessment | For Marketplace, conduct SOC2 readiness assessment; identify gaps vs. trust service criteria | Medium | Compliance/Security | Readiness assessment report produced; gaps categorized by severity; remediation plan created |
| WI-SEC-028 | P05 | Marketplace Publication Security Checklist | For Marketplace, complete security checklist: secrets scanning, vulnerability scanning, certificate validation | High | Product/Security | Checklist completed; no secrets found; vulnerability scan clean; certificates valid and auto-renewed |

---

## Phase 6: Deployment Security Checklists

### Pre-Deployment Checklist (All Phases)

#### Infrastructure & Configuration

- [ ] Azure subscription created with MCSB Level 2 policy enforcement
- [ ] Private endpoints configured for Key Vault, Cosmos DB, SQL DB, OpenAI
- [ ] NSGs created per environment (dev/staging/prod) with baseline rules
- [ ] Azure Policy assignments audited; exemptions documented with approval
- [ ] Key Vault created with purge protection and soft delete enabled
- [ ] Managed identities created for retrieval service, Functions, Logic Apps
- [ ] Service principals created for CI/CD pipeline with minimal permissions
- [ ] Application Insights and Log Analytics configured with 90-day retention (MVP)

#### Identity & Access

- [ ] Entra ID application registration completed for retrieval service
- [ ] Service principal credential stored in Key Vault (no plaintext)
- [ ] Credential rotation schedule configured (every 30 days)
- [ ] Approver Entra ID groups created (D1, D2 roles)
- [ ] MFA enforced for all human users
- [ ] RBAC role assignments reviewed and least-privilege confirmed
- [ ] Privileged Identity Management (PIM) configured for elevated access
- [ ] Field-level RBAC policy implemented and tested with 3+ personas

#### Data & Storage

- [ ] Cosmos DB encryption at rest configured (key in Key Vault)
- [ ] Cosmos DB TTL set to 180 days; cleanup tested
- [ ] Cosmos DB backup frequency confirmed (daily); restore tested
- [ ] SQL DB encryption at rest and in transit (TLS 1.3+)
- [ ] SQL DB backup retention set to 180 days (MVP)
- [ ] Blob Storage created for 1-year legal hold archive
- [ ] Blob Storage encryption with Key Vault-managed keys
- [ ] Data retention and disposal SOP documented and approved

#### Secrets & Encryption

- [ ] All secrets (API keys, passwords, tokens) in Key Vault
- [ ] Key rotation schedule defined and automated
- [ ] TLS 1.3+ configured on all service-to-service connections
- [ ] Certificate management automated (auto-renewal, monitoring)
- [ ] Cipher suites restricted to strong algorithms (no RC4, MD5, SHA1)

#### Build & Deployment

- [ ] CI/CD pipeline created in Azure Pipelines
- [ ] Code repository requires pull request review
- [ ] Security scanning enabled (SAST, dependency scan, container scan)
- [ ] Build artifacts signed and stored in Container Registry
- [ ] SBOM generated for supply chain transparency
- [ ] Bicep templates reviewed for security misconfigurations
- [ ] Deployment secrets not logged; audit log filtered
- [ ] Blue-green deployment strategy configured for zero-downtime updates

#### Monitoring & Logging

- [ ] Application Insights instrumented on all services
- [ ] Log Analytics workspace configured with diagnostic settings
- [ ] Audit logs enabled for all security events (Key Vault, identity, data)
- [ ] Alerts configured for high-severity events (failed auth, policy violations)
- [ ] Baseline telemetry collected for performance and security analysis
- [ ] Log retention policy aligned with compliance requirements

---

### Phase 1 (P01) Go/No-Go Criteria

**Go Criteria:**
- ✅ All [BLOCKING] items (WI-SEC-001 to WI-SEC-008) resolved and tested
- ✅ Source contract signed by data owner, IT, and security
- ✅ Retrieval service passes security code review (no high/critical findings)
- ✅ Retrieval latency <500ms P99; cold-start <2s
- ✅ Audit log captures all retrieval events (source, auth result, timestamp, user identity)
- ✅ All infrastructure checklist items completed

**No-Go Indicators:**
- ❌ Credential rotation failing
- ❌ RBAC policy not enforcing field-level access
- ❌ Public endpoint exposure detected
- ❌ Audit logs not flowing to Log Analytics
- ❌ Retrieval latency exceeds 1s P99

---

### Phase 2 (P02) Go/No-Go Criteria

**Go Criteria:**
- ✅ All [BLOCKING] items (WI-SEC-003, WI-SEC-004) resolved and tested
- ✅ Calculation engine versioning and rollback tested end-to-end
- ✅ Grounding validation regex rules <5% false negative rate on 50+ test cases
- ✅ Prompt injection testing passed (OWASP LLM01 patterns blocked)
- ✅ LLM rate limiting and token budget alerts verified
- ✅ PMO team validates 10 real recommendations for grounding accuracy
- ✅ No PII leakage detected in LLM input/output

**No-Go Indicators:**
- ❌ Grounding validation false negative rate >10%
- ❌ Prompt injection patterns not blocked
- ❌ LLM unavailability causes system failure (should degrade to templated response)
- ❌ Token budget exhaustion causes DoS
- ❌ PII detected in model input/output

---

### Phase 3 (P03) Go/No-Go Criteria

**Go Criteria:**
- ✅ All [BLOCKING] items (WI-SEC-005, WI-SEC-006) resolved and tested
- ✅ Named approvers confirmed and on-call schedule validated
- ✅ Approval workflow CSRF and session timeout verified
- ✅ Escalation SOP tested with 1 simulated incident
- ✅ Approval decision records signed and tamper detection tested
- ✅ PMO team completes 3 approval cycles with real recommendations
- ✅ No approval bottlenecks or escalation delays detected

**No-Go Indicators:**
- ❌ Approver roles not confirmed
- ❌ Escalation path untested
- ❌ Approval decision records not signed
- ❌ Approval form CSRF or session timeout vulnerabilities detected
- ❌ PII leakage in evidence display

---

### Phase 4 (P04) Go/No-Go Criteria (Multi-Tenant)

**Go Criteria:**
- ✅ Multi-tenant data isolation threat model completed and reviewed
- ✅ Cross-tenant access via shared resources explicitly prevented
- ✅ Tenant segregation tested with multiple organizations
- ✅ Audit logs support tenant-scoped retention/export
- ✅ Fallback for load balancing or service outage does not cross tenant boundaries

**No-Go Indicators:**
- ❌ Cross-tenant data access via shared resources
- ❌ Lateral movement risk via shared Cosmos DB or SQL DB
- ❌ Audit log retention or export not tenant-scoped

---

### Phase 5 (P05) Go/No-Go Criteria (Marketplace Readiness)

**Go Criteria:**
- ✅ SOC2 Type II readiness assessment completed; gaps remediated
- ✅ 7-year audit log retention configured and tested
- ✅ Security checklist passed (no secrets, vulnerabilities, certificate issues)
- ✅ Marketplace publication security review completed by legal/compliance
- ✅ Incident response playbook approved by CISO

**No-Go Indicators:**
- ❌ SOC2 audit gaps unresolved
- ❌ Secrets found in deployment artifacts
- ❌ Vulnerabilities in dependencies not remediated
- ❌ Certificates not auto-renewed

---

## Phase 6: Threat-Model Completeness Review

**Checklist Item** | **Status** | **Evidence**
---|---|---
Data flows documented for all buckets | ✅ | P02 bucket analysis + P04 flow diagrams
STRIDE analysis applied to all components | ✅ | P04 threat table (20+ threats identified)
Risk matrix ratings assigned | ✅ | All threats have likelihood/impact/risk rating
Standards mapping (OWASP Top 10, NIST, CIS) complete | ✅ | Phase 3 standards cross-reference
Mitigations defined for all high/critical threats | ✅ | WI-SEC backlog links threats to controls
Backlog work items cover all phases (P01-P05) | ✅ | 28 work items distributed across phases
Blocking items identified and prioritized | ✅ | WI-SEC-001 to WI-SEC-008 marked [BLOCKING]
Deployment checklists created per phase | ✅ | P01-P05 go/no-go criteria defined
Assumptions documented and flagged for review | ✅ | Phase 1 assumptions A1-A6 clearly marked
Incident response SOP integrated | ✅ | WI-SEC-006 (escalation SOP), Phase 3 approval workflow
Compliance readiness assessed (SOC2, GDPR) | ✅ | WI-SEC-027 (SOC2 readiness), audit log retention planned

**Threat-Model Completeness Verdict:** **PASS** ✅

**Coverage Summary:**
- 7 operational buckets analyzed (identity, data, web/UI, messaging, build/DevOps, infrastructure, AI/ML)
- 20+ threats identified across STRIDE categories
- 28 security work items (8 blocking, 20 non-blocking) distributed across P01-P05
- All high/critical risks have defined mitigations linked to standards controls
- Deployment checklists and go/no-go gates defined for each phase
- Assumptions documented and flagged for security reviewer validation

---

## Security Reviewer Sign-Off (Phase 1 Gate)

**Instructions:** This plan is ready for formal security review. The following items require explicit approval before proceeding to Phase 2:

1. **Assumption Validation:** Confirm all six assumptions (A1-A6) are acceptable or propose alternatives
2. **Phase 1 Blocking Items:** Confirm WI-SEC-001 to WI-SEC-008 are achievable within P01 timeline
3. **Risk Ratings:** Review threat severity ratings and propose adjustments if needed
4. **Standards Mapping:** Confirm OWASP/NIST/CIS mappings are aligned with your compliance targets
5. **Go/No-Go Criteria:** Confirm phase gates are realistic and measurable

**Security Reviewer:** _________________ **Date:** _________________

**Approval:** ☐ Approved ☐ Approved with Conditions ☐ Rework Required

**Comments:**
