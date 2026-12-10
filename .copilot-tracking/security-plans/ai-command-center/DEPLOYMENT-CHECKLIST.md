# AI Command Center MVP: Phase-by-Phase Deployment Security Checklist

**Document ID:** SEC-ACC-DEPLOYMENT-001  
**Date:** 2026-12-10  
**Status:** Ready for Implementation Team

---

## Overview

This checklist guides security hardening across all five phases (P01-P05) of the AI Command Center MVP. Each phase has:
- **Pre-deployment checklist** (what must be in place before development starts)
- **Implementation acceptance criteria** (what must be verified before phase sign-off)
- **Go/No-Go gates** (blocking vs. advisory items)

---

## Phase P01: MVP Source Contract & Permission-Aware Retrieval

**Objective:** Establish production-ready data retrieval with permission-aware authorization and versioned snapshots.

**Duration:** 4-6 weeks  
**Security Owner:** Security Team + Data Eng  
**Key Blocking Items:** WI-SEC-001, WI-SEC-002, WI-SEC-007, WI-SEC-008

### Pre-P01 Checklist (Before Development Starts)

#### Governance & Authority
- [ ] Data owner assigned and committed to MVP source
- [ ] Security Team authority confirmed (CISO + 2 ops for incident response)
- [ ] Approval authority for data retention/deletion policy (CFO or data governance board)
- [ ] Compliance targets confirmed (internal audit only for MVP; SOC2 readiness if Marketplace green-lit)

#### Source Contract Documentation
- [ ] Data source selected (project schedule, risk register, or resource plan)
- [ ] Data dictionary created (fields, data types, constraints, examples)
- [ ] Classification assigned (restricted: portfolio + project + financial data)
- [ ] Lineage documented (source origin, refresh frequency, authorized users)
- [ ] Quality baseline defined (error rate tolerance, fill rate expectations, staleness SLA)
- [ ] Missing data encoding rule documented (null handling, explicit denial vs. zero)
- [ ] Blocking failure procedures defined (batch quarantine, manual review gate, prior snapshot retention)

#### Technical Prerequisites
- [ ] Azure subscription allocated and isolated (dedicated for MVP, no co-tenants)
- [ ] Azure Policy with MCSB Level 2 enforcement assigned to subscription
- [ ] Entra ID tenant confirmed with integration to corporate identity
- [ ] Service principal naming convention established
- [ ] Key Vault provisioned with purge protection and soft delete
- [ ] Cosmos DB and SQL DB provisioned in same region (data residency compliance)
- [ ] Private endpoints approved for all sensitive services
- [ ] NSG rules baseline defined (dev/staging/prod environments)
- [ ] Application Insights and Log Analytics workspaces created

### P01 Implementation Acceptance Criteria

#### Data Retrieval Service
- [ ] Retrieval microservice deployed to Azure App Service or Container Apps
- [ ] Service responds in <500ms P99 latency (target: 200ms median)
- [ ] Cold-start latency <2s (first call after deployment)
- [ ] Service principal authentication verified (Entra ID managed identity)
- [ ] No secrets stored in code or configuration files (all in Key Vault)
- [ ] HTTPS/TLS 1.3 enforced for all external connections
- [ ] Input validation on source data (schema enforcement, data type checking)

#### Field-Level RBAC Engine
- [ ] RBAC policy engine implemented and deployed
- [ ] At least 3 user personas tested (portfolio lead, project manager, analyst)
- [ ] Denied data gracefully handled (explicit "Access Denied" in response, not silent omission)
- [ ] All access decisions logged (user identity, source ID, permission result, timestamp)
- [ ] Fallback behavior for identity service unavailability defined and tested

#### Versioned Snapshot Storage
- [ ] Cosmos DB snapshot created with version ID, timestamp, and lineage
- [ ] TTL policy configured for 180-day auto-cleanup
- [ ] Manual review gate implemented before TTL deletion
- [ ] Snapshot immutability enforced (no edit after creation)
- [ ] Rollback capability verified (restore prior snapshot without data loss)
- [ ] Encryption at rest verified (key in Key Vault)

#### Audit Trail
- [ ] Audit log captures: source identity, retrieval timestamp, auth result, user identity, snapshot version
- [ ] No PII or secrets logged in audit trail
- [ ] Audit logs flow to Log Analytics with 90-day retention (MVP)
- [ ] Alert configured for failed auth attempts (threshold: >5 failures/hour/user)
- [ ] Audit log export capability verified (CSV, JSON)

#### Security Testing
- [ ] Code review completed (SAST scan: no high/critical findings)
- [ ] Dependency scan completed (no high/critical vulnerabilities in libraries)
- [ ] Container image scan completed (no high/critical vulnerabilities)
- [ ] Penetration testing for auth bypass (attempted RBAC bypass, JWT manipulation)
- [ ] Load testing to verify no information leakage under stress

### P01 Go/No-Go Gate

**BLOCKING Items (all must be resolved to proceed to P02):**
1. ✅ Service principal credential rotation SOP implemented (WI-SEC-001)
2. ✅ Field-level RBAC policy tested with 3+ personas (WI-SEC-002)
3. ✅ Cosmos DB TTL and archive cleanup tested end-to-end (WI-SEC-007)
4. ✅ Azure Policy MCSB Level 2 enforcement verified (WI-SEC-008)

**ADVISORY Items (recommended but non-blocking):**
- Encryption in transit audit (WI-SEC-009)
- Private endpoint configuration audit (WI-SEC-010)
- Privileged access monitoring setup (WI-SEC-011)

**Decision Authority:** Security Team + Data Owner + Arch Lead

**Sign-Off:** 
```
P01 Ready for P02: ☐ Yes ☐ No, rework required

Security Lead: _________________ Date: _________
Data Owner: _________________ Date: _________
Arch Lead: _________________ Date: _________
```

---

## Phase P02: Deterministic Evidence & Grounded AI Responses

**Objective:** Implement risk calculation engine and AI-grounded recommendation drafting with evidence citation.

**Duration:** 6-8 weeks  
**Security Owner:** AI/Prompt Eng + Backend Eng  
**Key Blocking Items:** WI-SEC-003, WI-SEC-004  
**Prerequisite:** P01 is complete and retrieval service is production-ready

### Pre-P02 Checklist

#### Risk Calculation Rules
- [ ] Risk rule set documented (schedule slippage threshold, cost variance, resource conflicts, etc.)
- [ ] Rule versioning strategy defined (each rule set gets immutable version ID)
- [ ] Rule validation test cases prepared (happy path, edge cases, all-missing, conflicting fields)
- [ ] Calculation accuracy verified against manual PMO analysis (±5% acceptable variance)

#### LLM Configuration
- [ ] Azure OpenAI endpoint provisioned in customer-managed subscription
- [ ] Model selection confirmed (gpt-4-turbo recommended for reliability)
- [ ] Managed identity configured for endpoint access
- [ ] Public endpoint disabled (private endpoint or no endpoint exposure)
- [ ] Token budget and cost tracking instrumented

#### Grounding Validation Strategy
- [ ] Grounding requirement document produced: "Every claim must cite source with line/paragraph ref"
- [ ] Regex matching rules defined for evidence citation (e.g., "Schedule: Section 2.1, Line 15")
- [ ] False positive tolerance established (target: <2% false negatives on hallucination patterns)
- [ ] Manual approver review SOP documented (approver sees claim, source reference, validation result)

#### Input/Output Security
- [ ] PII filter list created (names, emails, phone numbers, project IDs to redact)
- [ ] Input sanitization rules defined (prompt injection patterns to block)
- [ ] Output validation rules defined (supported claims only, no ad-hoc recommendations)
- [ ] Rate limiting per user/org defined (target: 100 recommendations/day/user)

### P02 Implementation Acceptance Criteria

#### Deterministic Calculation Engine
- [ ] Calculation microservice deployed (stateless, versioned, idempotent)
- [ ] Every calculation result includes: trigger reason, calc value, rule version, timestamp
- [ ] Missing data flagged explicitly (never silently converted to zero or default)
- [ ] Calculation latency <500ms P99
- [ ] Calculation results reproducible (same input → same output with same rule version)
- [ ] Rule rollback capability verified (re-run calculation with historical rule version)
- [ ] All calculation logic unit-tested (edge cases, missing data, conflicting inputs)

#### LLM Recommendation Generation
- [ ] Prompt engineering framework integrated (Guidance, LiteLLM, or equivalent)
- [ ] Input sanitization applied before LLM call (PII redacted, injection patterns blocked)
- [ ] Response structured as JSON: {trigger, facts, citations, calc_result, assumptions, gaps, options, impact, risks, decision_owner}
- [ ] Evidence citations formatted consistently (source: field: location reference)
- [ ] Response latency <3s P99 (retrieval + calculation + LLM + grounding)
- [ ] Token usage tracked and alerted (budget exhaustion triggers alert at 80%)
- [ ] Rate limiting enforced (quota per user, quota per org)

#### Grounding Validation
- [ ] Automated validation regex matching tested against 50+ real recommendations
- [ ] False negative rate <5% (hallucinated claims missed <5% of time)
- [ ] False positive rate <2% (valid claims flagged as unsupported <2% of time)
- [ ] Validation results stored with recommendation (claim → source ref → validation status)
- [ ] Unsupported claims trigger escalation flag (marked for approver review)
- [ ] All validation logic unit-tested and documented

#### PII Handling & Input Safety
- [ ] PII redaction tested on 20+ real recommendations (no names/emails/IDs visible)
- [ ] Prompt injection patterns tested (OWASP LLM01): all blocked or logged
- [ ] Adversarial input testing completed (hallucination patterns, model extraction queries)
- [ ] No model weights or training data leaked via query responses
- [ ] Rate limiting tested under load (confirmed no token DoS)

#### Security Testing
- [ ] Code review completed (SAST: no high/critical findings)
- [ ] Dependency scan (no high/critical vulnerabilities)
- [ ] Container image scan (no high/critical vulnerabilities)
- [ ] Prompt injection testing (OWASP LLM01 patterns blocked)
- [ ] Adversarial input testing (hallucination detection, model robustness)
- [ ] Load testing (token budget, rate limiting, latency under stress)

#### PMO Team Validation
- [ ] 10 real recommendations reviewed by PMO team
- [ ] Grounding accuracy rated ≥80% ("citation matches portfolio data")
- [ ] Usefulness rated ≥7/10 (Likert scale)
- [ ] No concerns raised about hallucinations or unsupported claims
- [ ] Confidence in proceeding to P03 approval workflow

### P02 Go/No-Go Gate

**BLOCKING Items:**
1. ✅ Azure OpenAI endpoint access control verified (WI-SEC-003)
2. ✅ Grounding validation regex rules <5% false negative rate (WI-SEC-004)

**ADVISORY Items:**
- Input sanitization testing (WI-SEC-012)
- LLM rate limiting and token budget (WI-SEC-013)
- Calculation engine versioning (WI-SEC-014)
- Adversarial input testing (WI-SEC-025)

**Decision Authority:** AI/Prompt Eng + PMO Team + Security

**Sign-Off:**
```
P02 Ready for P03: ☐ Yes ☐ No, rework required

AI/Prompt Lead: _________________ Date: _________
PMO Lead: _________________ Date: _________
Security Lead: _________________ Date: _________
```

---

## Phase P03: Human Disposition & Escalation Workflow

**Objective:** Implement D0-D3 approval routing with escalation SOP and audit trail.

**Duration:** 4-6 weeks  
**Security Owner:** Security Team + Web Eng  
**Key Blocking Items:** WI-SEC-005, WI-SEC-006  
**Prerequisite:** P02 is complete and PMO team has validated recommendations

### Pre-P03 Checklist

#### Approver Authority
- [ ] D1 approver (manager) identified and confirmed: _________________ (name + email)
- [ ] D2 approver (sponsor) identified and confirmed: _________________ (name + email)
- [ ] Fallback D1 (if D1 unavailable >4h): _________________ (name + email)
- [ ] Fallback D2 (if D2 unavailable >8h): CISO _________________ (name + email)
- [ ] All approvers trained on approval workflow and decision criteria
- [ ] Approval SLA defined: D1 response within 24h (business hours); D2 within 48h

#### Incident Response & Escalation
- [ ] Security Team on-call schedule published (CISO + 2 ops, 24x7)
- [ ] Escalation decision tree documented:
  - Grounding validation fails → escalate to D1 with "validation required" flag
  - LLM unavailable → return templated response with "AI unavailable" flag
  - D1 approval timeout >4h → escalate to D2
  - D2 approval timeout >8h → escalate to CISO for incident review
  - Policy contradiction → escalate to Governance Board (quarterly meeting)
  - Urgent decision → escalate to CIO
- [ ] Incident contact info documented and tested
- [ ] Escalation incident runbook prepared and reviewed

#### Decision Record Storage
- [ ] SQL DB schema designed for decision records (fields: approver ID, decision, timestamp, reason, evidence version, claim validation results)
- [ ] Signing mechanism designed (HMAC or digital signature for tamper detection)
- [ ] Audit log retention defined (90-day hot, 7-year cold archive if Marketplace)
- [ ] Export capability designed (CSV, JSON, queryable via Log Analytics)

### P03 Implementation Acceptance Criteria

#### D0-D3 Routing & Approval Workflow
- [ ] Approval UI deployed to Azure App Service
- [ ] D0 recommendations marked as "Informational" (no approval required)
- [ ] D1 recommendations route to manager for approve/edit/reject/escalate action
- [ ] D2 recommendations route to sponsor for approve/reject/escalate action
- [ ] D3 decisions blocked and escalated to governance process
- [ ] Routing logic tested with 5+ recommendation scenarios
- [ ] Approval form UX validated by approvers (2+ usability rounds)

#### Approval Workflow Security
- [ ] Entra ID JWT verification on approval form access (token expiration <1 hour)
- [ ] Session timeout enforced at 15 minutes of inactivity
- [ ] CSRF token generated per form submission and validated
- [ ] SameSite cookie attribute set to "Strict"
- [ ] Rate limiting enforced (max 10 submissions/minute/user)
- [ ] No approval form resubmission (idempotency key validated)

#### Decision Record & Audit Trail
- [ ] Approval decision captured: approver ID (Entra ID), decision (approve/reject/edit), reason, timestamp, evidence version
- [ ] Recommendation evidence version captured (snapshot version, calculation rule version)
- [ ] Claim validation results captured (each claim: source ref, validation status)
- [ ] Decision record signed with HMAC or digital signature (key in Key Vault)
- [ ] Tamper detection verified (signature validation on audit trail export)
- [ ] All decision records immutable after creation (no edit/delete capability)

#### Escalation Workflow
- [ ] Escalation messages flow to Service Bus queue
- [ ] Logic Apps processes escalation and routes to appropriate team
- [ ] Email/Teams notifications sent to approvers with recommendation summary
- [ ] Escalation status tracked in audit log
- [ ] Dead-letter queue for failed escalations with retry logic (exponential backoff)
- [ ] Escalation SOP tested with 1 simulated incident (all steps verified)

#### PII & Information Disclosure Prevention
- [ ] Evidence display redacts PII (names → "PII-REDACTED", emails → "***@***.***")
- [ ] Approver can request unmasked data with audit log entry
- [ ] Unmasked data display requires explicit "I understand I'm viewing PII" confirmation
- [ ] Recommendation text does not expose confidential data (project codes, budget figures if restricted)
- [ ] Audit log does not contain sensitive data in decision reasons

#### Security Testing
- [ ] Code review completed (SAST: no high/critical findings)
- [ ] Dependency scan (no high/critical vulnerabilities)
- [ ] Container image scan (no high/critical vulnerabilities)
- [ ] OWASP ZAP scan (CSRF, session hijacking, XSS, SQL injection)
- [ ] Approval form security tested (JWT tampering, session timeout, rate limiting)
- [ ] Load testing for approval workflow (concurrent submissions, escalation queue throughput)

#### PMO Team Validation
- [ ] 3 approval cycles completed with real approvers
- [ ] Approvers rated UX ≥7/10 (Likert scale)
- [ ] No approval bottlenecks or unexpected delays detected
- [ ] Escalation workflow tested and incident lead confirmed it worked
- [ ] Confidence in proceeding to P04 (multi-tenant) or pilot deployment

### P03 Go/No-Go Gate

**BLOCKING Items:**
1. ✅ Named approvers confirmed and on-call schedule validated (WI-SEC-005)
2. ✅ Incident escalation SOP tested with simulated incident (WI-SEC-006)

**ADVISORY Items:**
- Approval workflow CSRF and session timeout (WI-SEC-015, WI-SEC-016)
- Approval decision record signing (WI-SEC-017)
- Service Bus dead-letter queue handling (WI-SEC-018)
- PII redaction in evidence display (WI-SEC-019)

**Decision Authority:** Security Team + D1/D2 Approvers + PMO

**Sign-Off:**
```
P03 Ready for Pilot/P04: ☐ Yes ☐ No, rework required

Security Lead: _________________ Date: _________
D1 Approver: _________________ Date: _________
D2 Approver: _________________ Date: _________
Incident Lead: _________________ Date: _________
```

---

## Phase P04: Multi-Tenant Architecture (Optional, Marketplace Prerequisite)

**Objective:** Extend MVP to multi-tenant with tenant isolation, audit trails per tenant.

**Duration:** 8-10 weeks  
**Security Owner:** Architecture + Security  
**Key Item:** WI-SEC-026 (Multi-tenant threat model)  
**Prerequisite:** P03 is complete and pilot deployment successful

### Pre-P04 Checklist

#### Tenant Isolation Design
- [ ] Tenant isolation architecture documented (separate DB, shared compute, or hybrid)
- [ ] Cross-tenant data access risks identified and mitigated
- [ ] Tenant routing logic designed (header-based, subdomain-based, or JWT claim)
- [ ] Shared resource risks analyzed (Cosmos DB partitioning, SQL DB schema, Key Vault)
- [ ] Network isolation strategy for multi-tenant (NSG rules, private endpoints per tenant)

#### Audit Log Per-Tenant Capability
- [ ] Audit log schema supports tenant ID as partition key
- [ ] Audit log export capable of tenant-scoped filtering
- [ ] Log retention policy supports per-tenant windows (some tenants >7 years, others 90 days)
- [ ] Fallback strategy if one tenant's audit log fills (does not affect other tenants)

### P04 Implementation Acceptance Criteria

#### Tenant Isolation Verification
- [ ] Multi-tenant threat model completed and reviewed by security team
- [ ] Shared infrastructure tested with 2+ mock organizations
- [ ] Cross-tenant data access attempts blocked (audit log captures attempts)
- [ ] Tenant routing verified (no tenant ID injection vulnerabilities)
- [ ] Fallback behavior defined if tenant isolation fails (block all requests, escalate)
- [ ] Load balancing does not leak tenant data (no session affinity to shared backend)

#### Audit Trail Per-Tenant
- [ ] Log Analytics queries can filter by tenant ID
- [ ] Export functionality scoped to tenant (org A cannot access org B's audit log)
- [ ] Retention policy enforcement per tenant (different windows if needed)
- [ ] Archive strategy per tenant (separate Blob Storage containers with tenant ID)

#### Security Testing
- [ ] Cross-tenant data access testing (attempted IDOR, parameter tampering, JWT claims manipulation)
- [ ] Shared resource security testing (Cosmos DB partition escalation, SQL DB schema disclosure)
- [ ] Multi-tenant load testing (no data leakage under high concurrency)

---

## Phase P05: Marketplace Publication Readiness (Optional)

**Objective:** Prepare for public Marketplace publication with SOC2 Type II, compliance audit.

**Duration:** 6-8 weeks (parallel with P03-P04)  
**Security Owner:** Compliance + Security  
**Key Item:** WI-SEC-027 (SOC2 readiness assessment), WI-SEC-028 (Publication checklist)  
**Prerequisite:** P03 is complete (P04 optional for first publication)

### Pre-P05 Checklist

#### Compliance & Audit Readiness
- [ ] SOC2 Type II scope defined (which services, which trust service criteria?)
- [ ] Audit log retention requirement for SOC2: 1 year minimum (confirmed in P01-P03)
- [ ] Evidence collection strategy (what artifacts support SOC2 controls?)
- [ ] Audit firm selected or internal audit team assigned
- [ ] Compliance gap analysis initiated

#### Secrets & Artifact Scanning
- [ ] Secrets scanning tool configured (GitGuardian, TruffleHog, or equivalent)
- [ ] All historical commits scanned for secrets
- [ ] CI/CD pipeline blocks commits containing secrets
- [ ] Container images scanned for embedded secrets
- [ ] Build artifacts signed and provenance verified

#### Incident Response & Customer Notification
- [ ] Incident response SOP approved by legal/compliance
- [ ] Customer notification templates prepared
- [ ] Incident severity levels defined (critical, high, medium, low)
- [ ] Incident response SLA committed (e.g., critical incident response within 1 hour)

### P05 Implementation Acceptance Criteria

#### SOC2 Type II Assessment
- [ ] SOC2 readiness assessment report produced
- [ ] Compliance gaps categorized by severity
- [ ] Remediation plan created with owner and due date
- [ ] Trust service criteria coverage mapped to controls:
  - Security (CC, SI, SC controls)
  - Availability (A controls)
  - Processing Integrity (PI controls)
  - Confidentiality (C controls)
  - Privacy (P controls, if applicable)

#### Security Artifacts
- [ ] No secrets found in code, configuration, or container images
- [ ] All vulnerabilities in dependencies remediated (zero high/critical)
- [ ] Build artifacts signed with valid certificate
- [ ] SBOM generated (CycloneDX or SPDX format)
- [ ] Vulnerability disclosure policy published

#### Legal & Compliance
- [ ] Privacy policy reviewed by legal (data handling, retention, deletion)
- [ ] Terms of Service reviewed by legal (incident response obligations, SLA)
- [ ] Data Processing Addendum (DPA) prepared if GDPR applicable
- [ ] Insurance/liability coverage reviewed for Marketplace liability

#### Marketplace Readiness
- [ ] Security checklist completed: ☐ Secrets ☐ Vulnerabilities ☐ Certificates ☐ Signed artifacts
- [ ] Publication checklist completed: ☐ Legal review ☐ Privacy policy ☐ TOS ☐ Support contact
- [ ] Incident response SOP tested with partner/customer (if applicable)
- [ ] Go/no-go decision made: Marketplace publication approved by CISO + Legal + Product

---

## Cross-Phase Security Coordination

### Incident Response Escalation Matrix

```
Incident Type          Severity  P01-P02 Escalation        P03 Escalation         P04+ Escalation
Data Retrieval Failure Critical  → Security Team          → D2 + Security Team    → Governance Board
Grounding Validation   High      → AI Team + Security     → Approver Review       → Approver Review
LLM Unavailable        High      → LLM Platform + Sec     → Return templated      → Return templated
Auth Failure (>5/min)  High      → Identity Team + Sec    → D1 + Security         → D1 + Security
Approval Timeout >4h   Medium    → Check approver status  → Escalate to D2        → Escalate to D2
D3 Escalation Needed   Medium    → Governance Process    → CIO + Board           → CIO + Board
Audit Log Tamper       Critical  → CISO + Incident       → CISO + Incident       → CISO + Incident
Data Exfiltration      Critical  → Data Owner + CISO     → CISO + Legal          → CISO + Legal
```

### Key Personnel & Contact Info

| Role | Name | Email | Phone | On-Call |
|------|------|-------|-------|---------|
| Security Lead | _____________ | _____________ | _____________ | 24x7 |
| Incident Lead | _____________ | _____________ | _____________ | 24x7 |
| D1 Approver | _____________ | _____________ | _____________ | Biz hours |
| D2 Approver | _____________ | _____________ | _____________ | Biz hours |
| Data Owner | _____________ | _____________ | _____________ | Biz hours |
| LLM Platform | _____________ | _____________ | _____________ | Biz hours |
| CISO | _____________ | _____________ | _____________ | 24x7 |

---

## Handoff Checklist (Phase 6)

**Before production deployment, confirm all items:**

- [ ] All [BLOCKING] security work items (WI-SEC-001 to WI-SEC-008) resolved and tested
- [ ] All phase go/no-go gates signed off by security lead and phase owner
- [ ] Assumptions A1-A6 validated by security reviewer
- [ ] Threat model completeness verdict: PASS ✅
- [ ] Deployment checklists completed for target phase (P01, P02, P03, P04, or P05)
- [ ] Incident escalation SOP published and tested
- [ ] Named approvers, incident lead, and security contact info confirmed
- [ ] Key Personnel table filled in and distributed to team
- [ ] Artifact signing ready (for P05 Marketplace publication)
- [ ] Security plan reviewed and approved by CISO

**Production Deployment Authority:** CISO Sign-Off

```
I confirm that the AI Command Center MVP security plan has been reviewed,
all assumptions validated, all blocking items resolved, and the system is
ready for production deployment through Phase _____.

CISO: _________________________ Date: __________

Security Lead: _________________________ Date: __________
```

