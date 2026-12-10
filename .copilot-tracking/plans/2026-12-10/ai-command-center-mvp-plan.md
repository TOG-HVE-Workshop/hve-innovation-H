# RPI Plan: AI Command Center MVP

<!-- markdownlint-disable-file -->

## Task Metadata

* Task ID: ai-command-center-mvp
* Task slug: ai-command-center-mvp
* Plan date: 2026-12-10

## Executive Summary

* Bottom line: Build a lightweight MVP for one evidence-backed job: help an authorized portfolio or project manager investigate an approved portfolio risk and receive a grounded recommendation for human disposition.
* Why this matters: The evidence requires deterministic portfolio facts, traceable AI responses, permission-aware access, visible uncertainty, human escalation, and confirmation before consequential or external actions.
* Planning result: Partially complete and Not ready for implementation because the approved evidence source and specific risk job are still unresolved.
* Confidence and uncertainty: High confidence for MVP control behavior. Medium or low confidence for the source set, architecture, KPI baselines, named approvers, tenant configuration, licensing, and external publishing.

### What You May Not Know

* The MVP is a controlled decision-support job, not an autonomous portfolio-management agent. D3 actions remain blocked.
* The supplied SOP and governance documents are drafts requiring formal review. They inform the plan but are not yet approved policy or legal requirements.
* Microsoft 365 Agent Store organizational publishing and public Marketplace distribution are distinct. Organization submission follows tenant admin review; public Marketplace publication requires a supported package, Partner Center enrollment, certification, and listing-live status.
* No numerical success target or rollout baseline is approved. Acceptance criteria below test required behavior without inventing customer metrics.

## Phase Checklist

### Before

```mermaid
flowchart LR
  accTitle: Before: Existing portfolio inputs and workshop materials
  accDescr: The current evidence exists without a bounded MVP implementation.
  subgraph Evidence["Approved workshop evidence"]
    Inputs["Candidate source contract
    unchanged"]
    Rules["Draft SOP and governance rules v0.1
    unchanged"]
  end
  subgraph Gaps["MVP gaps"]
    Retrieval["Permission-aware retrieval
    missing · P01"]
    Grounding["Grounded response layer
    missing · P02"]
    Review["Human escalation and confirmation
    missing · P03"]
  end
  Rules -->|constrain| Retrieval
  Retrieval -->|needs evidence| Grounding
  Grounding -->|requires disposition| Review
  classDef missing stroke-dasharray: 6 4,stroke-width:2px
  class Retrieval,Grounding,Review missing
```

### After

```mermaid
flowchart LR
  accTitle: After: Bounded MVP risk-review flow
  accDescr: The MVP converts an approved source view into a grounded, permission-aware human-review workflow and a provisional publication-readiness record.
  subgraph Service["MVP service"]
    Source["Confirmed source contract
    existing"]
    Retrieval["Permission-aware retrieval
    grounded evidence
    changed · P01 P02"]
    Generate["Grounded response and uncertainty
    changed · P02"]
    Confirm["Human escalation and confirmation
    changed · P03"]
  end
  subgraph Experience["MVP experience"]
    User["Portfolio or project manager
    existing"]
    Review["Review and disposition record
    new · P03"]
  end
  subgraph Release["Release readiness"]
    Pilot["Representative tenant pilot
    new · P04"]
    Publish["Provisional publication checklist
    new · P05"]
  end
  Source -->|provides approved data| Retrieval
  Retrieval -->|provides cited evidence| Generate
  Generate -->|requests disposition| Confirm
  User -->|asks about an approved risk| Retrieval
  Confirm -->|records decision| Review
  Review -->|provides pilot evidence| Pilot
  Pilot -->|produces readiness evidence| Publish
  classDef changed stroke-width:3px
  classDef new stroke-dasharray: 6 4,stroke-width:2px
  class Retrieval,Generate,Confirm changed
  class Review,Pilot,Publish new
```

Key: arrows point from an acting part to the part it acts on. Thick borders mark changed parts; dashed borders mark new parts.

<!-- rpi:phase id=P01 -->
### [ ] P01: Establish the MVP source and permission contract

Goals:
* Establish one approved evidence source and one authorized reviewer job before implementation decisions expand.
* Ensure the system can distinguish approved data, denied data, missing data, stale data, and conflicting data.

Dependencies:
* An accountable data owner and at least one named authorized reviewer.
* A data source inventory and an approved purpose for the MVP job.

Changes in the map: establishes `Source` and changes `Retrieval`.

<!-- rpi:task id=P01-T01 -->
#### [ ] P01-T01: Select and contract one evidence-backed source

Goals:
* Produce an implementation-ready source contract for the one MVP risk-review job.

Requirements:
* FR-001, BR-009, BR-010, BR-011, AC-001, AC-002.
* Contract must record source owner, purpose, classification, schema, lineage, freshness, retention, authorized roles, refresh method, and blocking quality rules.
* Contract must specify that missing or conflicting fields remain visible and are never silently converted to zero or Green.
* A blocking quality failure must quarantine the batch and retain the prior approved snapshot.

Details:
* The MVP user job is a portfolio or project manager reviewing a specific approved portfolio risk and deciding whether to accept, edit, reject, or escalate the evidence-backed recommendation.
* Prefer an approved structured source. A fixture is permitted only in test and pilot environments with non-sensitive data and a separate classification; it does not satisfy source activation or owner approval.
* The source selection remains unresolved until a data owner confirms it.

References:
* [BRD-ACC-001 business rules and scope](../../brd-sessions/ai-command-center-brd.md)
* [PRD-ACC-001 source and guardrail requirements](../../prd-sessions/ai-command-center-prd.md)
* [.copilot-tracking/research/workshop-input/ai-command-center-context-research.md](../../research/workshop-input/ai-command-center-context-research.md)

Dependencies:
* None.

<!-- rpi:task id=P01-T02 -->
#### [ ] P01-T02: Define permission-aware retrieval rules

Goals:
* Return only evidence the acting user is authorized to retrieve and show why access or evidence is incomplete.

Requirements:
* FR-010, BR-013, AC-012, NFR-005, NFR-009.
* Retrieval must preserve caller identity and evaluate source, portfolio, project, and field-level authorization before content reaches the response layer.
* Denied, stale, missing, and conflicting evidence must be represented separately and never substituted silently.
* If authorization cannot be evaluated, return no content and an escalation state.

Details:
* Implement a least-privilege authorization boundary around retrieval. The MVP may use an existing identity mechanism, but the mechanism and tenant setup require confirmation.
* Log source evidence IDs, source snapshot version, authorization result, retrieval time, and denial reason category without logging secrets or unnecessary personal data.

References:
* [Governance policy evidence](../../research/workshop-input/ai-command-center-context-research.md)
* [MVP source and access requirements](../../prd-sessions/ai-command-center-prd.md)

Dependencies:
* P01-T01.

<!-- rpi:phase id=P02 -->
### [ ] P02: Implement deterministic evidence and grounded responses

Goals:
* Separate approved deterministic calculations from AI drafting.
* Produce a response that users can verify, challenge, and disposition.

Dependencies:
* P01 source contract and permission-aware retrieval.

Changes in the map: changes `Retrieval` and `Generate`.

<!-- rpi:task id=P02-T01 -->
#### [ ] P02-T01: Add deterministic risk evidence

Goals:
* Produce traceable, versioned risk evidence for the selected user job.

Requirements:
* FR-003, BR-001, BR-011, AC-003, NFR-013.
* Calculations must use approved, versioned rules and expose missing or conflicting inputs.
* A missing relevant input must not produce a zero or Green rating without an approved rule.

Details:
* Use the approved source snapshot and the selected risk type. Do not add a second calculation engine or silently normalize currencies or calendar rules.
* Preserve trigger, as-of time, source snapshot, rule version, and non-modelled limitations.

References:
* [Context research finding on deterministic calculations](../../research/workshop-input/ai-command-center-context-research.md)
* [BRD business rule catalog](../../brd-sessions/ai-command-center-brd.md)

Dependencies:
* P01-T02 and approved risk-rule/selected-risk decision PD-2.

<!-- rpi:task id=P02-T02 -->
#### [ ] P02-T02: Draft a grounded recommendation

Goals:
* Return a structured recommendation that cites source evidence and explicitly marks uncertainty.

Requirements:
* FR-004, FR-005, BR-002, BR-007, BR-008, AC-004, AC-008, NFR-017.
* Separate approved facts, deterministic calculations, inference, options, assumptions, risks, and expected impacts.
* Every material factual claim must map to approved evidence or a deterministic result.
* Unsupported, confidential, or out-of-authority output must be rejected or regenerated with a recorded disposition.

Details:
* Recommended response shape: trigger, approved facts, evidence citations, calculation result, assumptions, missing or conflicting information, options, expected impact, risks, non-action risk, and required decision owner.
* Treat grounding failure, citation mismatch, or unsupported claim as a proposed grounding rule pending AI-owner approval. Return an uncertainty and escalation state rather than a confident unsupported answer.

References:
* [SOP-04 and governance grounding rules](../../research/workshop-input/ai-command-center-context-research.md)
* [PRD AI guardrails](../../prd-sessions/ai-command-center-prd.md)

Dependencies:
* P01-T02 and P02-T01.

<!-- rpi:phase id=P03 -->
### [ ] P03: Add human disposition and escalation

Goals:
* Ensure no prohibited or consequential external action occurs without the required authority and explicit confirmation.
* Preserve an auditable decision record.

Dependencies:
* P02 grounded response.

Changes in the map: adds `Confirm` and `Review`.

<!-- rpi:task id=P03-T01 -->
#### [ ] P03-T01: Implement D0-D3 disposition routing

Goals:
* Route informational and operational decisions to the correct reviewer and block prohibited actions.

Requirements:
* FR-006, BR-003, BR-004, BR-005, BR-006, AC-005, AC-006, AC-007, NFR-006, NFR-007.
* D0 output requires user validation before reuse.
* D1 output requires project or portfolio manager accept, edit, reject, or escalate disposition.
* D2 output requires a named sponsor or delegated authority.
* D3 content must be blocked and directed to a separate authorized process.

Details:
* Until named approvers are confirmed, maintain D1/D2 routing as configuration placeholders and do not claim an end-to-end approval workflow is complete.
* D1/D2 authorization requires reviewer identity, rationale, evidence version, disposition time, and resulting action record.

References:
* [BRD business rules BR-003 through BR-007](../../brd-sessions/ai-command-center-brd.md)
* [PRD D0-D3 requirements](../../prd-sessions/ai-command-center-prd.md)

Dependencies:
* P02-T02.

<!-- rpi:task id=P03-T02 -->
#### [ ] P03-T02: Require confirmation before external actions

Goals:
* Prevent the MVP from sending messages, changing records, invoking transactions, or contacting external systems without explicit confirmation.

Requirements:
* FR-005, FR-006, BR-006, BR-012, AC-007, NFR-007, NFR-014.
* The MVP must default to no write-back and no external side effects.
* D3 destructive, financial, binding, or write-back actions must be blocked and routed to a separate authorized process; they must not be made executable by confirmation.
* Confirmation may cover the disposition metadata of an approved D1 or D2 record, not execution of a D3 action.
* Grounding failure or permission uncertainty must stop the action and offer escalation.

Details:
* The confirmation record must identify the exact action, target, evidence version, authority, and user confirmation. A generic "continue" response is not sufficient for consequential actions.
* External actions remain out of MVP scope until a separately approved integration, authority, rollback, and audit design exists.

References:
* [SOP and governance no-write-back constraints](../../research/workshop-input/ai-command-center-context-research.md)
* [BRD non-goals and constraints](../../brd-sessions/ai-command-center-brd.md)

Dependencies:
* P03-T01 and named D1/D2 authority decision PD-1.

<!-- rpi:task id=P03-T03 -->
#### [ ] P03-T03: Contain failures and preserve recovery evidence

Goals:
* Stop an affected output or action and preserve enough evidence for escalation and recovery.

Requirements:
* FR-011, BR-014, AC-012, NFR-003, NFR-004, NFR-014.
* On grounding failure, permission uncertainty, or incident impact uncertainty, contain affected output or data and escalate.
* Preserve incident time, affected evidence, source snapshots, model and configuration versions, logs, disposition, and corrective action.
* Recovery requires validation of data and decision trust, not only service availability.

Details:
* A failure record must identify the incident owner, containment state, affected evidence, and recovery status.
* Do not restore an affected output automatically after recovery; require controlled revalidation.

References:
* [Context research failure and incident findings](../../research/workshop-input/ai-command-center-context-research.md)
* [PRD incident and reliability requirements](../../prd-sessions/ai-command-center-prd.md)

Dependencies:
* P02-T02 and P03-T02.

<!-- rpi:phase id=P04 -->
### [ ] P04: Validate one representative tenant pilot

Goals:
* Verify grounded answers, permissions, uncertainty, escalation, and no-write-back behavior in a representative controlled tenant.

Dependencies:
* P01-P03 implementation and a human-designated pilot group.

Changes in the map: adds `Pilot`.

<!-- rpi:task id=P04-T01 -->
#### [ ] P04-T01: Run representative task and failure tests

Goals:
* Demonstrate the MVP user job and blocking failure behavior with approved evidence.

Requirements:
* FR-001 through FR-006, FR-010, FR-011, BR-009 through BR-014, AC-001 through AC-012, NFR-005 through NFR-020.
* Pilot test cases must include authorized and unauthorized retrieval, stale and missing evidence, grounded and unsupported answers, D1/D2 routing, D3 blocking, and an attempted external action.
* Pilot success is task completion with evidence and human disposition, not a numerical adoption claim.

Details:
* Use approved or representative non-sensitive data with a named owner and classification. Define pilot users, tenant, and sandbox external target before testing.
* Map tests to AC-001 through AC-012: source activation, refresh quarantine, missing-data handling, D0-D3 routing, grounded rejection, sandbox scenarios, evidence publication, audit evidence, access revocation, and incident containment.
* A pilot case fails if denied evidence is disclosed, a D3 action can execute, a missing field becomes zero or Green, a confirmation can trigger write-back, or incident impact is uncertain without containment.
* Record evidence, observed behavior, failure disposition, reviewer identity, and residual risk.

References:
* [PRD acceptance criteria](../../prd-sessions/ai-command-center-prd.md)
* [BRD open questions and risks](../../brd-sessions/ai-command-center-brd.md)

Dependencies:
* P03-T03, confirmed tenant and identity mechanism, named pilot users, approved non-sensitive data, security/privacy approval, and sandbox external target.

<!-- rpi:phase id=P05 -->
### [ ] P05: Prepare Microsoft distribution readiness only

Goals:
* Preserve distinct organization, public Marketplace, licensing, and tenant-readiness paths.
* Produce a provisional, evidence-linked readiness checklist without submission or publication.

Dependencies:
* P04 pilot evidence and account/tenant owner confirmation.

Changes in the map: adds `Publish`.

<!-- rpi:task id=P05-T01 -->
#### [ ] P05-T01: Choose a provisional tenant or public route

Goals:
* Record whether the MVP is suitable for organization-only Agent Store submission or public plugin/agent Marketplace readiness.

Requirements:
* NFR-005, NFR-006, NFR-008, NFR-021, NFR-022, NFR-023, NFR-024, NFR-025.
* Organization catalog sharing, organization catalog submission, and public Marketplace publication must remain separate outcomes.
* No route or offer type may be claimed before account, package, tenant, licensing, and Partner Center state are verified.
* External Microsoft submission or publication remains blocked until the exact package, listing, permissions, backend, consent, privacy, terms, and support details are validated.

Details:
* Compare direct or shared pilot distribution for a representative tenant only. Do not submit to an organization catalog or public store as part of this plan.
* Public route: assess a supported plugin or agent package through Partner Center and the Microsoft 365 and Copilot program only after account and tenant verification.
* Do not infer a linked-SaaS entitlement or pricing route from organization sharing or a public Marketplace listing.

References:
* [Microsoft 365 publish and distribute guidance](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish)
* [Agent Builder organization catalog submission](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-submit-to-org-catalog)
* [Public plugin publication](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish-plugin-publicly)
* [Microsoft Marketplace AI agent publishing overview](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/ai-agent-overview)
* [AI app and agent publish/release guide](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/artificial-intelligence-app-agent-publish-release)

Dependencies:
* P04-T01, exact package decision, and Microsoft account/tenant administrators.

<!-- rpi:task id=P05-T02 -->
#### [ ] P05-T02: Draft the publication-readiness record

Goals:
* Capture package, legal, security, privacy, support, tenant, licensing, pricing, and Partner Center verification owners.

Requirements:
* NFR-005, NFR-008, NFR-021, NFR-022, NFR-023, NFR-024, NFR-025.
* Record exact package or agent route, intended audience, experiences, identity, backend, consent, required licenses, account status, offer type, and monetization decisions.
* Leave all human review checkboxes unchecked until accountable reviewers complete their work.
* State "not verified" instead of inferring Partner Center, certification, co-sell, entitlement, or tenant availability.

Details:
* Assign a Partner Center administrator, tenant administrator, product owner, security/privacy reviewer, accessibility reviewer, legal reviewer, and finance owner.
* Defer any public offer type or linked-SaaS monetization decision until current account-specific and route-specific evidence is available.

References:
* [Microsoft 365 admin agent management](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/agent-registry)
* [Partner Center offer type guide](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type)

Dependencies:
* P05-T01.

## User Decisions and Requirements

### Confirmed User Direction

* MVP scope is the AI Command Center's first evidence-backed user job.
* Grounded responses must cite approved sources.
* Retrieval must be permission-aware.
* Responses must show clear uncertainty.
* Human escalation is required.
* External actions require confirmation.
* Marketplace and Copilot Agent Store readiness must be addressed without publishing.
* Publication claims stay provisional until Microsoft guidance and account/tenant evidence are verified.
* Sponsor or delegated authority is the current preference for material disposition, but no named person or role has been approved.

### Planning Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Planning impact |
|-------|---------------------------|--------|-------|---------------------------|----------|-----------------|
| PD-1 | Confirm the one MVP source and a named authorized reviewer | Unresolved | Data owner and sponsor | The user named “Executive Decision Maker” as the source, but no approved system or governed dataset was identified | Workshop context and BRD OQ-001/OQ-006 | Blocks P01 and P03 |
| PD-2 | Confirm the MVP risk type and representative job | Proposed | Portfolio owner | A specific portfolio risk is required to constrain calculation and test coverage | Workshop context and PRD jobs | Blocks P02-T01 acceptance |
| PD-3 | Keep P05 readiness-only and exclude submission or publication | Confirmed | User | The user confirmed no publishing and the current plan preserves tenant/Marketplace readiness only | Microsoft Learn publishing guidance | P05 remains outside implementation scope |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Planning execution and readiness | Partial. The plan is credible for planning, but implementation readiness is Blocked until the approved source, selected risk job, and named authorities are confirmed. |
| Decision participation | Agent-owned for ordinary planning; PD-1 and PD-2 require accountable-owner confirmation. PD-3 is confirmed with no submission or publication. |
| Blockers | No approved evidence source was identified; “Executive Decision Maker” is a stakeholder, not a source. The specific risk job, named approver, tenant, and identity mechanism also remain unresolved. |
| Latest critique | [.copilot-tracking/reviews/plans/2026-12-10/ai-command-center-mvp-plan-critique.md](../../reviews/plans/2026-12-10/ai-command-center-mvp-plan-critique.md) with Revise verdict |
| Relevant research | [.copilot-tracking/research/workshop-input/ai-command-center-context-research.md](../../research/workshop-input/ai-command-center-context-research.md) |
| Plan | `.copilot-tracking/plans/2026-12-10/ai-command-center-mvp-plan.md` |
| Changes-record role | `.copilot-tracking/changes/2026-12-10/ai-command-center-mvp-changes.md` is implementation evidence |
| Continuation owner | User |
| Required gates or confirmations | Human review, source approval, named authorities, tenant verification, and Partner Center account verification remain pending |
| Next action | Resolve PD-1 and PD-2, then resolve PD-3 or retain the no-publication route; run `/rpi-implement` only after required gates pass |

## Goals

* Implement one authorized portfolio or project-manager risk-review job with grounded evidence and clear uncertainty.
* Prevent unauthorized retrieval, unsupported output, D3 execution, and external side effects.
* Preserve human disposition and auditable evidence.
* Validate one representative tenant pilot without commercial or public-publishing claims.
* Produce a provisional organization and public-distribution readiness checklist.

## Scope and Non-Goals

### In Scope

* One approved source and one evidence-backed risk-review job.
* Permission-aware retrieval and source contracts.
* Deterministic risk evidence and bounded AI drafting.
* D0-D3 disposition and confirmation gates.
* One controlled pilot and publication-readiness assessment.

### Non-Goals

* Broad portfolio calculation coverage.
* Autonomous approval or external writes.
* Production source integration before owner approval.
* Numerical performance, adoption, cost, or ROI targets.
* Marketplace submission, Partner Center configuration, Agent Store publication, entitlement purchase, or public launch.

## Functional Requirements

* FR-001: Onboard and inventory an approved project or structured data source with purpose, owner, schema, classification, lineage, authorized users, validation, refresh, and retention.
* FR-002: Refresh a portfolio snapshot and quarantine blocking quality failures.
* FR-003: Run versioned deterministic project health calculations and expose missing or conflicting inputs.
* FR-004: Draft a grounded AI recommendation that separates facts, inference, options, assumptions, risks, and impacts.
* FR-005: Reject unsupported or out-of-authority AI output.
* FR-006: Route D0-D3 outcomes to the required human authority.
* FR-007: Run a sandboxed what-if scenario without live write-back.
* FR-008: Publish a role-appropriate executive or operational view.
* FR-009: Preserve decision, override, change, access, incident, and outcome evidence.
* FR-010: Provision, review, and revoke role-based access.
* FR-011: Contain and recover from AI, data, or security incidents.
* FR-012: Plan-origin confirmation: record named authority, exact D1/D2 disposition, target, evidence version, and explicit confirmation before a permitted action or external interaction.

## Non-Functional Requirements

* NFR-005: Authorization must evaluate the acting user and evidence scope before response content is returned.
* NFR-006: D1/D2 dispositions must record reviewer identity, rationale, evidence version, and time.
* NFR-007: D3 and consequential external actions must be blocked without approved authority and explicit confirmation.
* NFR-008: Security, privacy, encryption, retention, and identity mechanisms require documented approvals.
* NFR-009: The system must minimize collected and displayed data and preserve source classification and retention.
* NFR-013: Source contracts, calculation rules, prompts, models, and configuration changes must be versioned and attributable.
* NFR-014: Failed changes or external integration attempts must trigger rollback or containment.
* NFR-017: Missing, stale, conflicting, or low-confidence evidence must remain visible.
* NFR-020: A rejected or incorrect response must be challengeable and linked to tracked disposition.
* NFR-021: Accessibility conformance remains TBD until an approved standard and target are named.
* NFR-022: Integration protocols and source formats remain TBD until owners approve them.
* NFR-023: Tenant, data residency, and deployment architecture remain TBD.
* NFR-024: Cloud and data-residency requirements remain TBD until owners approve them.
* NFR-025: Plan-origin publication control: submission or publication requires verified account, exact package, tenant, licensing, legal, support, and privacy evidence.

  * Objective threshold or evaluation condition: Required behavior is pass/fail on explicit test cases; no numerical latency or adoption target is asserted.
  * Operating condition or verification approach: Representative tenant pilot and source-contract review.

## Risks and Open Questions

| Priority | Type | Risk, question, or planning item | Affected work | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|---------------|--------|------------------------------------|-------|
| High | Open question | Which one approved source and risk job are in the MVP? | P01-T01, P02-T01 | Source contract and tests cannot be finalized | Data owner selection and named sponsor approval | User |
| High | Open question | Who is the named D1/D2 reviewer and delegated sponsor? | P03-T01 | Human routing cannot be configured or tested | Approved RACI or sponsor decision | Sponsor |
| High | Risk | The supplied governance documents are drafts | P03-P05 | Production and publication claims could be premature | Formal business, AI, security, privacy, and legal review | Named reviewers |
| High | Risk | Retrieval could expose unauthorized portfolio or field data | P01-T02 | Security and privacy harm | Authorization tests with two representative roles and denied fields | Security owner |
| High | Risk | AI output could be unsupported or overconfident | P02-T02 | Incorrect decisions and trust loss | Grounding tests and forced missing-evidence cases | AI owner |
| High | Risk | Public or tenant readiness could be overstated | P05 | Non-compliant claims or wasted submission effort | Account-specific Microsoft and Partner Center verification | Tenant/Partner administrator |
| Medium | Open question | Which package and publishing route should be implemented? | P05-T01 | Monetization and implementation architecture remain uncertain | Select organization-only pilot or public Marketplace package after route review | Product owner |
| Medium | Open question | What identity and entitlement mechanism applies? | P01-T02, P05 | Tenant access and protected retrieval may fail | Tenant identity, consent, license, and backend verification | Tenant administrator |
| Medium | Risk | User may mistake an AI draft for an approved decision | P02-P03 | Human review could be bypassed | Explicit uncertainty, disposition state, and confirmation UI | Product owner |

## Dependencies

* Approved or representative MVP source and source owner.
* Named portfolio/project reviewer and D1/D2 sponsor.
* Existing or confirmed tenant identity and authorization mechanism.
* Security, privacy, legal, and human-review approval for the draft controls.
* Microsoft 365 tenant eligibility and Admin Center role verification.
* Exact package or agent route and account-specific Partner Center state if public distribution is pursued.
* Representative non-sensitive data for pilot testing.

## Sources

* [Session context](../../research/workshop-input/session-context.md): use case, evidence boundary, approved output roots, target segments, and unresolved success metrics.
* [Latest context research](../../research/workshop-input/ai-command-center-context-research.md): evidence-backed findings, guardrails, alternatives, and planning readiness.
* [BRD](../../brd-sessions/ai-command-center-brd.md): business scope, business rules, constraints, risks, dependencies, and open questions.
* [PRD](../../prd-sessions/ai-command-center-prd.md): target users, journeys, functional/non-functional requirements, guardrails, and acceptance criteria.
* [Microsoft plugin publishing guidance](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish): distribution methods, public submission, and submission-versus-published states.
* [Agent Builder organization catalog submission](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-submit-to-org-catalog): tenant submission, admin review, and Agent Store listing behavior.
* [Public plugin publication](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish-plugin-publicly): Partner Center route, package validation, certification, and customer setup.
* [Microsoft Marketplace AI agent overview](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/ai-agent-overview): Azure and Microsoft 365/Copilot offer categories and commercial program distinctions.
* [AI app and agent publish/release guide](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/artificial-intelligence-app-agent-publish-release): SaaS, container, and Microsoft 365 agent publishing and monetization routes.
* [Partner Center offer-type guide](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type): current offer categories and the need to verify exact offer eligibility.

## Critique Disposition

* Critique setting and provenance: standard; default because no deep or skip direction was supplied.
* Critique status: Complete.
* Latest critique and verdict: [.copilot-tracking/reviews/plans/2026-12-10/ai-command-center-mvp-plan-critique.md](../../reviews/plans/2026-12-10/ai-command-center-mvp-plan-critique.md) with Revise verdict.
* Earlier critiques: none.
* Finding dispositions:
  * PC-001 resolved: P01-T01 no longer depends on P01-T02.
  * PC-002 resolved: task IDs reuse authoritative PRD/BRD text and plan-origin FR-012 is explicit.
  * PC-003 resolved: P04-T01 maps explicit pilot conditions and acceptance IDs.
  * PC-004 resolved: P03-T02 prohibits D3 execution and write-back.
  * PC-005 resolved: P01 and P04 cover quarantine and prior-snapshot behavior.
  * PC-006 open: source, risk, named authority, identity, tenant, and pilot gates remain owner decisions.
  * PC-007 resolved: P03-T03 adds containment and P04-T01 maps incident recovery.
  * PC-008 resolved: P05 excludes submission and publication.
  * PC-009 resolved: BRD/PRD links and evidence labels are corrected.
* Limitations: PD-1 through PD-3 source, authority, and route decisions remain open.

## Artifact Self-Check

* [ ] Executive Summary and What You May Not Know are synchronized with the detailed plan.
* [ ] Phase objectives and tasks cover one MVP user job.
* [ ] Requirements cite the BRD and PRD identifiers and use implementation-ready conditions.
* [ ] Grounding, permissions, uncertainty, escalation, and confirmation-before-external-action are explicit.
* [ ] Microsoft organization and public publishing routes are separated and provisional.
* [ ] No implementation or publication has been performed.
* [ ] Supporting artifacts are linked.
* [ ] Human review and external approval remain unchecked.

* Checked sections: Task Metadata, Executive Summary, Phase Checklist, confirmed direction, scope, requirements, risks, dependencies, sources
* Missing or limited sections: Approved source owner, named risk job, approved KPI targets, exact architecture, exact agent/package route, and account-specific Microsoft readiness

## Follow-Up Items

* None.

## Handoff

* The implementation changes record will be `.copilot-tracking/changes/2026-12-10/ai-command-center-mvp-changes.md`.
* No implementation or publication occurs in this planning phase.
