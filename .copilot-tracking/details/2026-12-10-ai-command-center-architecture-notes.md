---
title: AI Command Center MVP - Architecture Design Notes
date: 2026-12-10
phase: Planning
status: Draft for human review
audience: Architecture Review, Implementation Team
related_documents:
  - '.copilot-tracking/research/workshop-input/session-context.md'
  - '.copilot-tracking/prd-sessions/ai-command-center-prd.md'
  - '.copilot-tracking/brd-sessions/ai-command-center-brd.md'
  - '.copilot-tracking/plans/2026-12-10/ai-command-center-mvp-plan.md'
---

# AI Command Center MVP: Architecture Design Notes

## Executive Summary

The AI Command Center MVP implements a **permission-aware, deterministic-first decision-support service** focused on a single, bounded user job: help an authorized portfolio or project manager investigate an approved portfolio risk and receive a grounded, traceable recommendation for human disposition.

**Core architectural principles:**
- Deterministic calculations are separated from AI analysis
- All recommendations cite approved evidence with explicit uncertainty
- D0-D3 routing preserves human authority for consequential decisions
- Least-privilege access controls data retrieval
- Complete audit trails enable incident recovery

**MVP scope boundary:** One approved evidence source, one authorized reviewer job, and one risk type. Schedule risk is the working solution-review example selected for the architecture diagram; the implementation plan still marks formal risk selection as unresolved.

**Review status:** Draft for human review. This note does not approve the product boundary, API, identity model, or publication route.

---

## Phase-by-Phase Architecture Approach

### Phase P01: Establish the MVP Source and Permission Contract

**Solution Approach:**
Establish the MVP data contract for one source. The source system, owner, and schedule schema remain unapproved until the P01 gate is complete.

**Key Activities:**
1. **Source Selection & Contract** (P01-T01)
   - Select one structured source meeting governance requirements
   - Document: owner, purpose, classification, schema, lineage, authorized roles, refresh method
   - Explicit rule: missing/conflicting fields remain visible, never silently converted to zero
   - Quality rule: blocking failures quarantine batch, preserve prior snapshot

2. **Permission-Aware Retrieval Layer** (P01-T02)
   - Implement identity-aware authorization boundary
   - Evaluate: source-level, portfolio-level, project-level, field-level access
   - Represent: denied, stale, missing, conflicting evidence separately
   - Log: source IDs, snapshot version, auth result, retrieval time, denial reason

**Major Trade-offs:**
| Decision | Option A | Option B | Selected | Rationale |
|----------|----------|----------|----------|-----------|
| **Data Source Type** | Pre-approved fixture (test-only) | Live business source | Not selected | The source and owner are unresolved; select after the P01 evidence and governance review |
| **Auth Mechanism** | Build custom RBAC | Leverage existing org identity | Not selected | The PRD leaves the identity provider and enforcement mechanism unresolved |
| **Stale Data Handling** | Automatic refresh + cache invalidation | Manual review gate | Manual review gate | Preserves human authority over data quality; avoids autonomous data decisions |

**Cloud Architecture:**
- **Azure App Service** or **Azure Container Apps**: permission retrieval microservice (read-only, stateless)
- **Azure Key Vault** (candidate): manage secrets or certificates if needed; identity federation belongs to the identity provider selected at the P01 gate
- **Azure SQL Database** or **Cosmos DB**: versioned source snapshot storage with audit trail
- **Application Insights**: telemetry for retrieval latency, auth failures, data freshness

**Well-Architected Concerns (P01):**
- **Security**: Least-privilege identity, field-level RBAC, encrypted transport, audit logging
- **Reliability**: Snapshot versioning prevents data loss; manual review gates prevent silent failures
- **Cost Optimization**: Read-only retrieval minimizes compute; scheduled refresh batching reduces overhead
- **Operational Excellence**: Clear ownership model, documented source contract, auth decision logging

---

### Phase P02: Implement Deterministic Evidence and Grounded Responses

**Solution Approach:**
Separate deterministic risk calculation engine from AI recommendation drafting. Each risk trigger produces versioned calculation evidence; AI uses only that evidence to draft grounded recommendations with explicit uncertainty marking.

**Key Activities:**
1. **Deterministic Risk Evidence** (P02-T01)
   - Build risk calculation engine using approved, versioned business rules
   - Input: approved source snapshot + selected risk type (e.g., schedule slippage % threshold)
   - Output: calculation result, trigger reason, missing/conflicting input flags, rule version, as-of timestamp
   - Constraint: never produce Green/zero rating without approved rule; flag missing data explicitly

2. **Grounded AI Recommendation** (P02-T02)
   - Receive deterministic evidence + approved source facts
   - Structured response: [trigger | facts | evidence citations | calc result | assumptions | gaps | options | impact | risks | decision owner]
   - Validate: every factual claim maps to evidence or deterministic result
   - Reject unsupported, confidential, or out-of-authority claims; escalate for human review

**Major Trade-offs:**
| Decision | Option A | Option B | Selected | Rationale |
|----------|----------|----------|----------|-----------|
| **Calculation Engine** | Extend existing planning system | Custom deterministic service | Custom service | Isolates MVP from production planning tool complexity; enables independent versioning and rollback |
| **AI Model** | Fine-tuned model on org data | Foundation model + prompt engineering | Grounded foundation model is the proposed direction; provider unresolved | Avoids confidential-data fine-tuning while preserving evidence traceability |
| **Evidence Citation** | Implicit (via IDs) | Evidence references with source links | Evidence references required; exact format unresolved | Supports verification against approved source records |

**Cloud Architecture:**
- **Azure OpenAI** (or equivalent) + **prompt engineering framework** (Guidance, LiteLLM): grounded response generation with configurable tokens, temperature, citation patterns
- **Azure Functions** (candidate): orchestrate calculation, evidence retrieval, and AI drafting if the hosting decision supports it
- **Azure Logic Apps** (candidate): internal failure handling only; D0-D3 disposition remains synchronous in the application, with no external notification workflow selected
- An approved configuration and audit store (technology unresolved): retain versioned calculation rules and attributable decision records
- **Application Insights + Log Analytics**: LLM token usage, grounding failures, latency per step

**Well-Architected Concerns (P02):**
- **Security**: Sensitive evidence never logged; LLM input filtered for PII; output validated against approved source schema
- **Reliability**: Calculation version pinning enables rollback; grounding failure triggers escalation, not retry with degraded context
- **Cost Optimization**: Token budget per request; cache approved facts to reduce redundant LLM calls; batch recommendations during off-peak
- **Performance Efficiency**: Response-time and concurrency targets are unapproved; establish them from an approved pilot workload

---

### Phase P03: Add Human Disposition and Escalation

**Solution Approach:**
Implement D0-D3 routing with explicit confirmation gates. D1 and D2 decisions require named reviewer approval and audit recording; D3 actions are blocked and escalated to authorized process.

**Key Activities:**
1. **D0-D3 Disposition Routing** (P03-T01)
   - D0: Informational output, user validation required before reuse
   - D1: Operational recommendation, project/portfolio manager accept/edit/reject/escalate
   - D2: Material portfolio decision, named sponsor or delegated authority approval
   - D3: Prohibited autonomous execution, escalate to formal governance process
   - Config-based routing until named approvers confirmed

2. **Decision Record & Audit Trail**
   - Capture: reviewer identity, decision rationale, evidence version, disposition time, resulting action
   - Persist: attributable decision history and linked escalation/incident records in an approved audit store; technology and retention remain unresolved
   - Export: decision record available for portfolio analytics, incident investigation, compliance audit

**Major Trade-offs:**
| Decision | Option A | Option B | Selected | Rationale |
|----------|----------|----------|----------|-----------|
| **Approval Flow** | Async workflow (email + response) | Synchronous UI with confirmation modal | Sync UI | MVP validates human UX; async adds complexity for minimal pilot value |
| **Escalation Trigger** | Automated routing by severity | Manual manager escalation | Manual manager escalation | Preserves organizational authority; avoids unintended escalation loops |
| **Rollback Authority** | Same as approval authority | Dedicated escalation/incident team | Not selected | The accountable incident authority must be named before pilot operation |

**Cloud Architecture:**
- **Azure App Service** or **Azure Container Apps**: D0-D3 routing engine + UI backend
- An approved identity or configuration store: resolve approver roles without embedding named approvers in code; technology remains unresolved
- Synchronous in-application disposition is the planning preference; asynchronous notifications and external side effects are not selected
- Reporting and long-term archive services are not MVP dependencies; retention and analytics requirements remain open

**Well-Architected Concerns (P03):**
- **Security**: Verify the authorized reviewer and retain an attributable disposition record; identity provider remains unresolved
- **Reliability**: Keep disposition synchronous and preserve a safe escalation path when an authority cannot be confirmed
- **Operational Excellence**: Define D1/D2 review and incident ownership before pilot; no SLA is approved
- **Compliance**: RBAC audit logs, decision record retention per org policy, encryption at rest for audit archive

---

## Product Boundary and Provisional Publication Model

### Product Boundary

The core product is an internal portfolio decision-support service. It owns approved snapshot intake, permission-aware retrieval, deterministic risk evidence, grounded recommendation drafting and validation, human disposition, and the decision record. The selected source system, identity provider, model provider, and Microsoft 365 environment remain outside the product boundary.

The MVP does not write to systems of record, execute D3 actions, or act as an autonomous portfolio-management agent. The Method 7 Dynamics 365 opportunity-pipeline flow is an experience exercise, not the approved MVP source contract. The approved source and formal risk job remain subject to the implementation plan's P01 and P02 decisions.

### Provisional Marketplace Model

For solution review only, use an API-backed hosted service as the provisional product model. If external distribution is pursued later, a SaaS-backed Microsoft Marketplace offer is a candidate model, not an approved offer type or commitment. Internal pilot use remains the current boundary.

A Microsoft 365 Copilot agent may be a companion experience for briefings and links into the primary product. It would call the same core API, preserve the user's identity and permissions, and would not become a separate source of truth or authority. The agent, its API integration, and its distribution route are all unapproved assumptions.

Organizational Agent Store distribution and public Microsoft Marketplace distribution are distinct possible routes. No route is selected. Detailed publication planning, offer validation, pricing, monetization, Partner Center configuration, package preparation, certification, and rollout belong to the **Partner Workshop Publishing Follow-Up**, not this solution review.

## API, Identity, Permission, and Data Contracts

These are logical contracts for architecture review, not endpoint definitions, wire schemas, or selected protocols.

| Contract | Required behavior and information | Status |
|----------|-----------------------------------|--------|
| Source onboarding and refresh | Identify source owner, purpose, classification, schema, lineage, authorized audience, validation, freshness, refresh, and retention. Reject activation when owner or classification is missing; quarantine blocking failures and retain the prior approved snapshot. | Required by the BRD/PRD; source, schema, and connector are unresolved. |
| Risk-review request | Carry the acting user's identity and authorized portfolio/project/field scope, the approved snapshot context, and the selected risk job. | Permission-aware retrieval is required; request schema and API protocol are not selected. |
| Evidence and calculation response | Preserve approved facts and citations, source and snapshot versions, as-of time, calculation/rule version, and separate missing, stale, denied, or conflicting states. | Required behavior; response schema remains to be approved. |
| Grounded recommendation | Separate facts, deterministic results, inference, options, assumptions, impacts, risks, non-action risk, decision owner, and evidence references. Reject or escalate unsupported or out-of-authority claims. | Required behavior; model provider and exact payload schema are unresolved. |
| Disposition command and record | Include the acting reviewer, D0-D3 class, accepted/edited/rejected/escalated outcome, rationale, evidence version, time, and resulting action record. D1/D2 require the authorized human; D3 remains blocked. | Required behavior; named approvers and API contract are unresolved. Writes are limited to the Command Center's decision record, not source systems. |

### Identity and Permission Contract

The service must preserve the caller's identity through retrieval and evaluate source-, portfolio-, project-, and field-level authorization before evidence reaches calculation or AI components. If identity or authorization cannot be evaluated, return no protected content and raise an escalation state. Revalidate D1/D2 authority at disposition and record the reviewer identity and rationale.

Group-based least privilege and role segregation are requirements. Entra ID and managed identity are architecture recommendations only; the identity provider, delegated-token flow, service identity, tenant setup, and authorization enforcement mechanism remain unresolved. The potential Microsoft 365 agent is assumed to use the same delegated user context and core authorization checks, rather than holding independent source credentials.

### Data Contract

Only an owner-approved source and contract may enter the curated dataset. The source contract must record purpose, owner, classification, schema, lineage, authorized roles, quality rules, freshness, refresh, and retention. Snapshots and calculation, model, source, and configuration versions must remain attributable. Missing or conflicting values are visible, never silently replaced with zero or Green. No retention period, residency region, physical schema, or database technology is approved.

## Architecture Assumptions, Decisions, and Owners

Owner names are not present in the source artifacts. The following are accountable roles for review, not assignments to named individuals.

| Area | Assumption or unresolved decision | Accountable owner | Status or gate |
|------|-----------------------------------|-------------------|----------------|
| Source and risk job | Use schedule risk as the solution-review example. The approved source, owner, connector, and formal risk selection remain open; the Method 7 Dynamics 365 exercise is not adopted as the MVP source. | Data owner/steward and portfolio owner | Resolve P01 source contract and P02 risk decision before implementation. |
| API and hosting | Use a logical core API boundary. Endpoint shape, protocol, versioning, hosting topology, and deployable split are not selected. | Solution architect and API lead | Open architecture decision before implementation design. |
| Identity and authorization | Enforce user-context permissions and D1/D2 authority. Entra ID is proposed but not confirmed. | Identity/security lead, data owner, and PMO sponsor | Resolve identity and access gates in P01/P03. |
| Data and audit | Preserve versioned approved snapshots and attributable decision records. Storage, retention, residency, and archive rules remain open. | Data owner/steward, privacy, and security | Resolve before source activation and pilot. |
| AI and grounding | Use bounded evidence and reject unsupported claims. Azure OpenAI is proposed, not selected; output schema and validation acceptance remain open. | AI owner and security reviewer | Resolve P02 model and grounding decisions. |
| Human authority | D1 manager and D2 sponsor/delegated authority roles are required; named people and fallback authority are not confirmed. | Portfolio PMO and executive sponsor | Resolve before P03 pilot operation. |
| Marketplace and companion agent | Treat an API-backed hosted service, a possible SaaS-backed Marketplace offer, and an optional Microsoft 365 Copilot agent as provisional solution assumptions only. | Product sponsor, Microsoft 365 product owner, and Partner Workshop Publishing Follow-Up | No distribution route or offer decision is approved; defer detailed publication work as stated above. |

No Microsoft IQ service, integration, or requirement is identified in the session context, implementation plan, BRD/PRD, or Method 7 experience draft. No Microsoft IQ component is included in this architecture; revisit only if an approved scope change names a specific capability.

---

## Architecture Design Summary

### Core Layers

`
┌─────────────────────────────────────────────────────┐
│  User Experience (D0/D1/D2/D3 Disposition UI)      │
│  Decision Record & Audit Trail                     │
├─────────────────────────────────────────────────────┤
│  Disposition Routing Engine (P03)                  │
│  - D1/D2 approval workflow                         │
│  - Escalation handling                             │
├─────────────────────────────────────────────────────┤
│  Grounded Response Generation (P02-T02)            │
│  - LLM + prompt engineering                        │
│  - Evidence validation & citation                  │
├─────────────────────────────────────────────────────┤
│  Deterministic Calculation Engine (P02-T01)        │
│  - Versioned risk rules                            │
│  - Missing data flagging                           │
├─────────────────────────────────────────────────────┤
│  Permission-Aware Retrieval (P01-T02)              │
│  - Identity & RBAC evaluation                      │
│  - Source snapshot access                          │
├─────────────────────────────────────────────────────┤
│  Data Contract & Source Management (P01-T01)       │
│  - Versioned snapshots                             │
│  - Quality quarantine rules                        │
└─────────────────────────────────────────────────────┘
`

### Technology Stack (Recommended for Azure-first org)

The entries below are candidate technologies from the earlier architecture exploration, not selected implementation decisions. The PRD leaves source protocols, identity systems, cloud placement, and enforcement technology unresolved.

| Component | Recommended | Rationale |
|-----------|-------------|-----------|
| **API/Orchestration** | Azure Container Apps + OpenAPI spec | Stateless microservices, easy deployment, OpenAPI standardization |
| **Identity** | Entra ID + Managed Identity (candidate) | Verify tenant, delegated access, and authorization enforcement before selection |
| **Data Storage** | Cosmos DB + SQL Database (candidates) | Storage technology, residency, retention, and schema remain unresolved |
| **AI/LLM** | Azure OpenAI + LangChain/Guidance (candidates) | Provider approval and the grounding contract remain unresolved |
| **Approval Workflow** | In-application disposition flow (planning preference) | Logic Apps and Power Automate remain alternatives; no asynchronous Microsoft 365 workflow is confirmed |
| **Audit/Compliance** | Application Insights + Log Analytics | Candidate operational telemetry; authoritative decision records require a separately approved store |
| **Incident Response** | Azure Advisor + custom health checks | Proactive cost/performance alerting |

---

## Phased Delivery & Success Criteria

| Phase | Key Deliverable | Go/No-Go Gate |
|-------|-----------------|---------------|
| **P01** | Approved source contract and permission-aware retrieval | Data owner, source purpose, classification, and access rules are approved |
| **P02** | Deterministic risk evidence and grounded recommendations | Risk rule and grounding behavior meet approved acceptance criteria |
| **P03** | D0-D3 disposition, confirmation, and audit record | Named authority checks pass; D3 and production write-back remain blocked |
| **P04** | Representative tenant pilot | Pilot evidence validates permissions, uncertainty, human disposition, and no-write-back behavior |
| **P05** | Provisional publication-readiness assessment only | Record whether further organization or public distribution work should be considered; do not submit or publish |

---

## Remaining Assumptions and Constraints

### Assumptions (MVP Design is Predicated On)
1. A suitable structured source can be selected; its availability and owner are not verified.
2. The organization can name D1/D2 approvers before pilot use.
3. An organizational identity provider can satisfy the permission requirements; Entra ID is a candidate, not a decision.
4. Grounded recommendations can meet pilot needs without confidential-data fine-tuning.
5. Incident ownership and escalation for AI-specific failures will be approved before pilot use.

### Known Unknowns (Require Validation)
1. Source schema, connector, refresh frequency, and data owner.
2. Named D1/D2 approvers and incident authority.
3. Identity provider, API protocol, hosting topology, storage, retention, and residency.
4. KPI baselines, success metrics, budget, staffing, and delivery timeline.
5. Whether to pursue organizational or public distribution, and any route-specific requirements. Defer this decision and its detailed publication work to the Partner Workshop Publishing Follow-Up.

---

## Next Steps

1. **Confirm P01 Prerequisites** (Pre-implementation Decision Gate)
   - [ ] Identify and approve one MVP data source
   - [ ] Confirm data owner and authorized reviewer roles
   - [ ] Confirm the identity provider and delegated authorization approach; Entra ID remains a candidate
   - [ ] Confirm the risk trigger and threshold with the portfolio owner; do not treat an unapproved threshold as a requirement

2. **Architecture Review Handoff**
   - [ ] Review the product boundary and API, identity, permission, and data contracts with accountable owners
   - [ ] Record accepted assumptions, unresolved decisions, and named owners
   - [ ] Assign P04 pilot and P05 readiness owners; route detailed publication work to the Partner Workshop Publishing Follow-Up

3. **Implementation Kickoff** (Subject to P01 Gate Approval)
   - Begin P01-T01: Source contract formalization
   - Begin P01-T02: Permission-aware retrieval prototype

---

---

## Companion Documents

This architecture design is part of a comprehensive planning artifact set. See related documents for implementation guidance and decision gates:

- **[Architecture & Implementation Index](./2026-12-10-ai-command-center-index.md)** – Navigation guide linking all planning artifacts
- **[Implementation Details & Decision Gates](./2026-12-10-ai-command-center-implementation-details.md)** – Concrete tasks, pre-implementation checklist, risk mitigation, and go/no-go criteria for each phase
- **[Planned Architecture Diagrams](./2026-12-10-ai-command-center-architecture-diagram.md)** – Mermaid C4 system-context, container, and component views for human review
- **[Implementation Plan](../plans/2026-12-10/ai-command-center-mvp-plan.md)** – Source of phase order, dependencies, gates, and the P05 publication-readiness-only boundary
- **[Product Requirements (PRD)](../prd-sessions/ai-command-center-prd.md)** – Functional requirements, D0-D3 routing model, grounding guardrails
- **[Business Requirements (BRD)](../brd-sessions/ai-command-center-brd.md)** – Business rules, stakeholder needs, evidence-backed decisions
- **[Session Context](../research/workshop-input/session-context.md)** – Use case, evidence boundary, output roots, success criteria

**Last Updated:** 2026-12-10  
**Status:** Draft for human review  
**Next Review:** Validate the product boundary, API/identity/data assumptions, accountable owners, and publication model before implementation planning proceeds
