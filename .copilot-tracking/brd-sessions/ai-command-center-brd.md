---
brd_id: BRD-ACC-001
title: AI Command Center Business Requirements
status: draft
version: 0.1.0
owners: []
reviewers: []
created_date: 2026-12-10
last_updated: 2026-12-10
business_goal_ids: []
business_goal_smart_status: deferred
fr_to_ac_coverage_threshold_pct: 80.0
diagram_format: mermaid
lineage:
  supersedes: []
  superseded_by: []
last_brd_id: null
requirement_id_prefixes:
  fr: FR
  ac: AC
  nfr: NFR
  con: CON
  br: BR
license: CC-BY 4.0 (Microsoft HVE-Core)
---

# AI Command Center Business Requirements

**BRD-ACC-001** | Status: Draft | Version: 0.1.0 | Last Updated: 2026-12-10

## Executive Summary

The AI Command Center initiative proposes an internal, governed portfolio decision-support capability. It is intended to consolidate approved project, schedule, financial, resource, milestone, risk, and dependency information; identify potential portfolio risks; draft grounded recommendations; support sandboxed what-if comparisons; and provide reviewed executive portfolio insights.

The evidence establishes the requirement for separate deterministic calculations and AI analysis, with qualified humans retaining decision authority. The solution must prevent unsupported or out-of-authority output, preserve evidence and approval records, and avoid production write-back by default.

The initiative has no approved KPI baselines, target values, delivery dates, funding model, named MVP sources, or technology commitments in the supplied evidence. These items remain unresolved decisions or assumptions rather than approved requirements.

## Evidence Classification

### Evidence-backed facts

* The capability is an internal decision-support function for portfolio leaders, project managers, and data owners.
* It may consolidate approved portfolio data, calculate controlled metrics, explain patterns, recommend interventions, run sandboxed comparisons, and publish reviewed executive insights.
* Deterministic services calculate numbers; AI may explain and recommend but may not invent inputs or silently change calculations.
* D0 is informational, D1 is an operational recommendation, D2 is a material portfolio decision, and D3 is prohibited from autonomous execution.
* Data intake requires an owner, purpose, classification, schema, lineage, authorized users, validation, retention, and security/privacy review.
* Blocking data quality failures quarantine the batch. Missing data is not converted to zero.
* Unsupported or out-of-authority AI output must be rejected.
* What-if scenarios must not alter live project records by default.
* AI, data, security, and access incidents require containment, evidence preservation, recovery validation, and post-incident action.

### Assumptions

* Excel and other structured sources are technically suitable intake formats, subject to owner, classification, and integration review.
* An approved, bounded set of portfolio data sources can be connected for an MVP.
* A human review function can operate within the documented D0-D3 routing model.
* Existing organizational forums and roles will provide the required named authorities, but the evidence does not confirm current staffing or authority assignments.

### Proposed decisions

* Select a deterministic, configuration-first planning baseline with bounded AI recommendation and scenario functions.
* Select 2-3 MVP data sources.
* Approve KPI and RAG baselines.
* Approve the funding, PMO operating model, and staffing.
* Approve data residency, security, privacy, integration, and rollout requirements.

## Business Context

The initiative is intended to give multi-project organizations a controlled portfolio view, earlier risk visibility, traceable recommendations, and safer decision simulation.

The approved evidence does not establish a current-state customer fact, measured problem baseline, external competitive position, or quantified benefit. It documents desired capabilities and the operating controls required to support them. The existing workshop canvas contains estimates, but they are not sufficient as approved requirements.

## Affected Stakeholders

| Stakeholder | Evidence-backed need | Engagement decision |
|-------------|----------------------|---------------------|
| Portfolio leaders and executives | Reviewed portfolio health, risk exposure, financial performance, and intervention options | Confirm decision rights and KPI outcomes |
| Portfolio managers | Cross-project visibility, controlled recommendations, and portfolio action tracking | Confirm workflow, authority, and baselines |
| Project managers | Project data maintenance and disposition of operational recommendations | Confirm input and review responsibilities |
| Data owners | Data purpose, ownership, classification, lineage, quality, and authorized use | Approve sources and data contracts |
| Data stewards | Refresh, reconciliation, exception handling, and quality controls | Confirm refresh and exception workflows |
| Portfolio analysts | Controlled health calculations and evidence packages for review | Confirm calculation and recommendation workflows |
| Product and engineering teams | Operable product, integrations, change, rollback, and evidence logs | Confirm architecture and delivery boundaries |
| Security, privacy, and legal reviewers | Approvals for classification, access, privacy, incidents, and retention | Approve formal production controls |
| Incident and change authorities | Containment, release approval, rollback, and corrective action | Confirm event processes and escalation targets |

## Business Problem

The workshop evidence identifies the need to consolidate dispersed project information and improve portfolio visibility, risk detection, recommendation quality, decision simulation, and executive reporting. It also identifies that these activities require controlled evidence, human authority, auditability, and data quality gates.

The current-state frequency, severity, cost, and affected volume of these problems are not documented. No baseline or quantified pain statement should be assumed.

## Measurable Outcomes

No KPI baseline or target is approved by the available evidence. The following outcome areas are evidence-backed, but their measures and thresholds require owner approval:

* Earlier and consistent portfolio risk visibility.
* Traceable, reviewable recommendation quality.
* Human disposition of D1 and D2 recommendations.
* Data freshness and blocking quality-failure handling.
* Complete audit evidence for decisions, overrides, changes, incidents, and model behavior.
* Reduced manual or fragmented reporting, only after a current-state baseline is established.
* User adoption and role-based engagement, only after target groups and measurement definitions are approved.

## Scope

The BRD scope includes:

* Data intake from approved structured sources, including spreadsheets and existing project, schedule, financial, resource, risk, or reporting systems.
* Data ownership, classification, lineage, validation, refresh, reconciliation, retention, and disposal controls.
* Deterministic portfolio metrics, trigger explanations, missing-data flags, and versioned calculation rules.
* Automated portfolio risk identification for schedule, budget, resource, milestone, dependency, and delivery conditions.
* Grounded AI drafts that distinguish facts, inference, assumptions, risks, options, and expected impacts.
* D0, D1, and D2 review routing and D3 action blocking.
* Sandboxed what-if scenario comparison without default write-back.
* Executive and role-specific portfolio views, control reports, evidence links, and decision records.
* Access provisioning, change control, incident response, monitoring, assurance, and corrective action.

## Non-Goals

The following are outside scope unless separately approved through the organization's formal governance process:

* Autonomous approval, cancellation, funding, contracting, invoicing, hiring, termination, or resource reassignment.
* Binding commitments or changes to financial records by AI.
* Automated write-back to systems of record.
* Use of unapproved public AI services or consumer accounts for organizational, customer, or personal data.
* Training or fine-tuning on confidential data without a separate privacy, security, and intellectual-property assessment.
* Use as the sole basis for individual performance, disciplinary, compensation, or employment decisions.
* External market or competitive product positioning.
* Combining currencies, cost bases, or schedule conventions without documented normalization.

## Business Rules

| ID | Business rule | Evidence status | Enforceability |
|----|---------------|-----------------|----------------|
| BR-001 | Deterministic services must calculate dates, cost, margin, utilization, dependency, and RAG metrics using approved, versioned rules | Evidence-backed | Mandatory |
| BR-002 | AI may explain and recommend but must not invent inputs or silently change calculations | Evidence-backed | Mandatory |
| BR-003 | D0 output requires user validation before reuse | Evidence-backed | Mandatory |
| BR-004 | D1 recommendations require project or portfolio manager disposition | Evidence-backed | Mandatory |
| BR-005 | D2 recommendations require named sponsor or delegated-authority approval | Evidence-backed | Mandatory |
| BR-006 | D3 actions are blocked from autonomous execution | Evidence-backed | Mandatory |
| BR-007 | Material recommendations must include trigger, evidence, assumptions, alternatives, expected impact, risks, and decision owner | Evidence-backed | Mandatory |
| BR-008 | Unsupported or out-of-authority AI output must be rejected | Evidence-backed | Mandatory |
| BR-009 | Every source must have an accountable owner, purpose, classification, lineage, authorized audience, validation rules, refresh, and retention | Evidence-backed | Mandatory |
| BR-010 | A blocking data quality failure quarantines the batch | Evidence-backed | Mandatory |
| BR-011 | Missing relevant data must not produce a Green or zero result without an explicit approved rule | Evidence-backed | Mandatory |
| BR-012 | What-if scenarios must not write to production by default | Evidence-backed | Mandatory |
| BR-013 | User access must follow group-based least privilege and role-based segregation | Evidence-backed | Mandatory |
| BR-014 | Changes and decisions must have logged approvals, evidence, versions, rollback or recovery capability, and audit trail | Evidence-backed | Mandatory |

## Functional Requirements

| ID | Requirement | Actor | Trigger | Expected outcome | Business goal |
|----|-------------|-------|---------|------------------|---------------|
| FR-001 | Import approved project, schedule, financial, resource, milestone, risk, issue, and dependency data from authorized structured sources | Data steward | Approved source refresh or onboarding | The system produces a reconciled, time-stamped portfolio dataset or records why publication is blocked | BG-TBD |
| FR-002 | Apply versioned deterministic portfolio calculations and expose missing or conflicting inputs | Portfolio analyst | Approved snapshot or material project event | Users receive calculated health, triggers, as-of information, and overrideable decisions | BG-TBD |
| FR-003 | Detect schedule, budget, resource, dependency, and delivery risks at portfolio scale | Portfolio manager | Approved refresh or material event | Potential risks are represented with source evidence and appropriate severity context | BG-TBD |
| FR-004 | Draft grounded AI recommendations that separate facts, inference, options, assumptions, risks, and impacts | Portfolio analyst | Approved snapshot or material alert | A reviewer receives a bounded, evidence-linked draft or a rejection | BG-TBD |
| FR-005 | Route recommendations according to D0-D3 authority | System | Recommendation generated | D0 is user-validated, D1 is routed to project or portfolio management, D2 requires named sponsor approval, and D3 is blocked | BG-TBD |
| FR-006 | Compare what-if scenarios against an approved baseline | Analyst or portfolio manager | Scenario request | The system shows baseline, delta, sensitivity, assumptions, constraints, and non-modelled effects without live write-back | BG-TBD |
| FR-007 | Publish role-appropriate executive and operational portfolio views | Authorized user | Approved snapshot or formal review | The view shows portfolio health, evidence, as-of time, gaps, and decision actions | BG-TBD |
| FR-008 | Preserve decision, override, change, access, incident, source, model, and configuration evidence | System | Decision or system event | Authorized reviewers can retrieve the complete controlled record | BG-TBD |
| FR-009 | Quarantine and escalate affected data or actions on controlled failure | System or incident lead | Blocking quality, safety, security, privacy, or authority failure | The affected batch or action is blocked and the correct owner or incident process is notified | BG-TBD |

## Constraints

| ID | Constraint | Imposing source | Affected boundary | Non-negotiability | Impact |
|----|------------|-----------------|-------------------|-------------------|--------|
| CON-001 | The supplied SOP and governance documents are drafts requiring formal business, AI, security, privacy, and legal approval | Approved evidence | Scope, operations, compliance | Production use may not treat the drafts as final policy | Formal approval gates and tailoring are required |
| CON-002 | Named owners and approvers must exist before production operation | Governance and SOP | Organization, authority | Actions cannot proceed without accountable authority | D1/D2 routing and incident ownership need confirmation |
| CON-003 | AI authority is limited to information and draft recommendations in the documented decision classes | Governance policy | Solution behavior | D3 and other prohibited actions cannot be automated | Action boundaries must be enforced |
| CON-004 | Production write-back requires separately approved integration, authority, and rollback design | Governance policy | Integration, release | It is not an MVP default | MVP remains read-only or sandboxed |
| CON-005 | Approved data use requires purpose, classification, authorized audience, and retention rules | Governance and SOP | Data, privacy, operations | Data cannot enter the curated set without these controls | Data contracts precede source activation |

## Process Model

```mermaid
flowchart LR
    A[Approved source] --> B[Onboard owner and contract]
    B --> C[Refresh and validate]
    C --> D{Blocking failure?}
    D -->|Yes| E[Quarantine and notify owner]
    D -->|No| F[Publish approved snapshot]
    F --> G[Deterministic calculation]
    G --> H[Bounded AI explanation and options]
    H --> I{Decision class}
    I -->|D0| J[User validates]
    I -->|D1| K[Manager accepts, edits, rejects, or escalates]
    I -->|D2| L[Named sponsor approves]
    I -->|D3| M[Block action]
    J --> N[Publish and record]
    K --> N
    L --> N
```

## Acceptance Criteria

| ID | Given | When | Then | Covers |
|----|-------|------|------|--------|
| AC-001 | A source lacks an accountable owner or approved classification | An onboarding request is submitted | The system does not move the source to the production curated dataset | FR-001, BR-009 |
| AC-002 | A refresh has a blocking validation failure | Validation completes | The system quarantines the batch and preserves the prior approved snapshot for rollback | FR-001, FR-009, BR-010 |
| AC-003 | Required portfolio data is missing or stale | A health rating is calculated | The system does not convert missing data to zero and displays the missing or stale status | FR-002, BR-011 |
| AC-004 | An approved snapshot has a D0 informational request | The system generates a summary or explanation | The output traces factual claims to approved inputs and requires user validation before reuse | FR-004, FR-005, BR-002 |
| AC-005 | A D1 operational recommendation is generated | A reviewer receives it | The system requires project or portfolio manager accept, edit, reject, or escalate disposition with rationale | FR-005, BR-004 |
| AC-006 | A D2 material recommendation is generated | The recommendation is ready for disposition | The system routes it to a named sponsor or delegated authority and does not permit action without approval | FR-005, BR-005 |
| AC-007 | A D3 action is requested | The system evaluates it | The system blocks the action and directs it to the separate authorized process | FR-005, BR-006 |
| AC-008 | An AI factual claim lacks approved source support or an action exceeds authority | Grounding or authority checks run | The system rejects or regenerates the draft and records the disposition | FR-004, FR-009, BR-008 |
| AC-009 | A what-if scenario is run | A user compares options against the approved baseline | The system shows baseline, delta, sensitivity, assumptions, constraints, and non-modelled effects without changing live records | FR-006, BR-012 |
| AC-010 | An approved snapshot and evidence package are published | An executive view is opened | The view shows evidence links, as-of time, calculation version, material gaps, and decision owner | FR-007, BR-002 |
| AC-011 | A decision, override, release, incident, or access event occurs | The event is completed | The system preserves attributable evidence, owner, version, rationale, approval or disposition, and recovery or action record | FR-008, BR-014 |
| AC-012 | An unauthorized access attempt occurs | The access control check runs | The system denies access based on role and portfolio scope and records the controlled audit event | FR-008, BR-013 |

## Traceability Matrix

### FR-to-AC Coverage

| Functional requirement | Acceptance criteria | Covered |
|------------------------|---------------------|---------|
| FR-001 | AC-001, AC-002 | Yes |
| FR-002 | AC-003 | Yes |
| FR-003 | No numerical acceptance criterion is approved | Pending |
| FR-004 | AC-004, AC-008 | Yes |
| FR-005 | AC-004 through AC-007 | Yes |
| FR-006 | AC-009 | Yes |
| FR-007 | AC-010 | Yes |
| FR-008 | AC-011, AC-012 | Yes |
| FR-009 | AC-002, AC-008 | Yes |

FR-to-AC coverage: 8 of 9 functional requirements have acceptance criteria, or 88.9 percent. FR-003 requires approved risk definitions and thresholds.

### FR-to-BG Alignment

No approved business goal IDs or SMART baselines are available. FR-to-BG alignment is deferred rather than represented as complete.

### BR-to-FR Enforcement

| Business rule | Enforcing requirement |
|---------------|-----------------------|
| BR-001 | FR-002 |
| BR-002 | FR-002, FR-004, FR-007 |
| BR-003 through BR-006 | FR-005 |
| BR-007 | FR-004 |
| BR-008 | FR-004, FR-009 |
| BR-009 through BR-011 | FR-001, FR-002 |
| BR-012 | FR-006 |
| BR-013 and BR-014 | FR-008 |

## Risks and Assumptions

### Key Assumptions

| ID | Assumption | Evidence status | Impact if false | Mitigation | Source |
|----|------------|-----------------|-----------------|------------|--------|
| A-001 | Approved structured sources can support an MVP | Untested | Scope and feasibility estimates may change | Complete source and owner feasibility review | Session context and RPI research |
| A-002 | The named organizational roles and decision forums can enforce D0-D3 routing | Partially supported | The governance workflow may not operate in practice | Confirm RACI and authorities before design approval | Governance policy |
| A-003 | A deterministic core can be built before bounded AI functions | Evidenced in approved operating principles | The bounded AI-first alternative may not meet governance constraints | Prototype against approved source, calculation, and audit rules | SOP and process evidence |
| A-004 | Existing tools or approved integrations can provide needed data | Untested | Additional integration or manual processes may be required | Produce an integration inventory and data-contract assessment | Session unknowns |

### Research Finding Dispositions

| Gap ID | Evidence IDs | Affected targets | Disposition | Rationale | Primary research artifact |
|--------|--------------|------------------|-------------|-----------|---------------------------|
| GAP-001 | C1, C2, C4-C6 | Scope and functional requirements | Incorporated | Approved internal capability and operating controls are established | .copilot-tracking/research/workshop-input/ai-command-center-context-research.md |
| GAP-002 | C3-C6 | Outcomes and success metrics | Retained-assumption | Existing estimates are not approved baselines or targets | Same research artifact |
| GAP-003 | C4-C6 | D0-D3 and guardrails | Incorporated | Operating authority and guardrails are explicit in the evidence | Same research artifact |
| GAP-004 | C4-C6 | Formal approval and production constraints | Deferred | The documents are drafts and require formal organizational review | Same research artifact |
| GAP-005 | C4-C6 | Source set and data architecture | Deferred | The evidence has no approved MVP source inventory or architecture | Same research artifact |

### Risk Register

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Draft SOP or policy requirements are interpreted as final approved policy | Medium | High | Require business, AI, security, privacy, and legal review before production use |
| Missing or stale data produces an incorrect portfolio view | Medium | High | Use owner-approved data contracts, refresh gates, reconciliation, quarantine, and visible as-of gaps |
| Unsupported or overconfident AI output reaches decision makers | Medium | High | Require evidence grounding, authority checks, reviewer disposition, and rejection logging |
| Decision classes or named approvers are not enforceable in existing processes | Medium | High | Confirm RACI, authorization integration, and workflow tests before release |
| Simulation assumptions omit material effects | Medium | Medium | Display assumptions, constraints, sensitivity, and non-modelled effects |
| Source, model, or rule changes alter behavior without adequate evaluation | Medium | High | Require comparative evaluation and change approval |
| Security, privacy, access, retention, or incident controls are incomplete | Medium | High | Complete control tests, access recertification, incident tabletop exercise, and formal assurance |

## Open Questions

| ID | Question or gap | Why it matters | Owner | Target date | Status | Rationale for deferral | Target phase | Source |
|----|-----------------|----------------|-------|-------------|--------|------------------------|--------------|--------|
| OQ-001 | Which 2-3 approved sources establish the MVP portfolio dataset? | Determines integration scope and data-contract work | Data owners | TBD | Open | Not resolved by supplied evidence | PRD | Session context |
| OQ-002 | What is the approved KPI and RAG baseline? | Defines verifiable business outcomes and acceptance thresholds | Portfolio owner | TBD | Open | The evidence explicitly identifies thresholds as a configurable draft | Implementation | SOP-03 and governance |
| OQ-003 | What funding, chargeback, budget, and staffing model applies? | Determines delivery and operating commitment | CFO and portfolio owner | TBD | Open | Existing cost estimates are assumptions | PRD | Session context |
| OQ-004 | What baseline proves current portfolio risk or reporting performance? | Enables measurable outcome and benefit targets | Portfolio operations | TBD | Open | No current-state metric baseline is supplied | PRD | Session unknown |
| OQ-005 | What rollout sequence, go-live date, and role coverage apply? | Defines adoption and change-management scope | Executive sponsor | TBD | Open | Timeline and rollout strategy are unresolved | Implementation | Session unknown |
| OQ-006 | What named roles are accountable for D1, D2, D3, incident, and change decisions? | Establishes enforceable authority | Executive sponsor | TBD | Open | Governance names forums but not individual approvers | Implementation | Governance RACI |
| OQ-007 | What technology, integration, data residency, and security architecture is approved? | Determines feasibility and operational controls | CIO and architecture | TBD | Open | Context excludes implementation commitments | PRD | Session context |
| OQ-008 | What event severity and response targets apply to incidents? | Determines operational acceptance and assurance | Security and incident lead | TBD | Open | The evidence requires escalation but not final targets | Operations | SOP-09 and policy P-10 |

## Glossary

| Term | Definition |
|------|------------|
| D0 | Informational output that a user must validate before reuse |
| D1 | Operational recommendation requiring project or portfolio manager disposition |
| D2 | Material portfolio decision requiring named sponsor or delegated-authority approval |
| D3 | Prohibited autonomous action |
| Deterministic calculation | A versioned rule or calculation that produces numbers without generative model inference |
| Grounded output | AI output whose factual claims trace to approved source records or deterministic outputs |
| Approved snapshot | A reconciled, time-stamped portfolio dataset published after data quality gates |

## Sign-Off

### Human Review Checkbox

* [ ] Reviewed and validated by a qualified human reviewer

No approval checkbox above is marked complete in this draft.

### Approval Checklist

* Business Sponsor: TBD - Approves business case and strategic alignment.
* Product Owner: TBD - Approves requirement completeness and feasibility.
* Technical Lead: TBD - Approves technical feasibility and constraints.
* Quality Lead: TBD - Approves quality criteria and acceptance test coverage.
* Legal/Compliance: TBD - Approves policy and regulatory compliance when required.

Approval date: TBD
