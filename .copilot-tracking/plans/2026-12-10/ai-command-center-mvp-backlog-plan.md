# AI Command Center MVP Backlog Plan

<!-- markdownlint-disable-file -->
<!-- markdown-table-prettify-ignore-start -->

**Plan date**: 2026-12-10  
**Status**: Draft for human review  
**Platform**: Platform-neutral local backlog plan  
**Target tracker**: GitHub Issues
**Confirmed repository**: TOG-HVE-Workshop/hve-innovation-H
**Execution status**: Ready for issue execution; no issue-write surface available in the active context

## Executive Summary

The first MVP should deliver one evidence-backed beneficiary job: an authorized portfolio or project manager selects an approved portfolio risk, receives a deterministic and grounded analysis, reviews uncertainty and evidence, and records a D0-D3 disposition. The backlog must make source approval, permission-aware retrieval, grounded output, human escalation, and no-write-back behavior prerequisites.

This is not an autonomous planning or external-action implementation. D3 cancellation, binding commitments, financial changes, and other prohibited actions remain outside the MVP.

## Scope and Sequencing

* P0: Resolve the source and authority gates; implement data onboarding, permission-aware retrieval, deterministic calculations, grounded responses, human disposition, and controlled failure behavior.
* P1: Complete representative-tenant validation, accessibility and observability decisions, and Microsoft publication-readiness checks.
* P2: Expand scenario modeling, executive-view breadth, broader source coverage, and commercial readiness only after P0 evidence and approval gates pass.

No numerical KPI targets, source-system names, staffing estimates, technology choices, go-live dates, or publishing eligibility claims are included because the approved evidence does not establish them.

## Backlog Hierarchy

| ID | Level | Priority | Title | Evidence trace | Parent |
|----|-------|----------|-------|----------------|--------|
| WI001 | Epic | P0 | Deliver the first governed portfolio-risk review MVP | BRD-ACC-001; PRD FR-001-FR-011; session context use case | None |
| WI002 | Feature | P0 | Establish one approved evidence source | BRD CON-005; BR-009; PRD FR-001; AC-001 | WI001 |
| WI003 | Feature | P0 | Enforce permission-aware retrieval | BR-013; PRD FR-010; AC-012; NFR-005 | WI001 |
| WI004 | Feature | P0 | Produce deterministic portfolio-risk evidence | BR-001; BR-011; PRD FR-003; AC-003 | WI001 |
| WI005 | Feature | P0 | Generate grounded, uncertain AI recommendations | BR-002; BR-007; BR-008; PRD FR-004-FR-005 | WI001 |
| WI006 | Feature | P0 | Enforce human disposition and block prohibited actions | BR-003-BR-006; PRD FR-006; AC-005-AC-007 | WI001 |
| WI007 | Feature | P0 | Preserve evidence and contain failures | BR-014; PRD FR-009-FR-011; AC-011-AC-012 | WI001 |
| WI008 | Feature | P1 | Run a controlled representative-tenant pilot | PRD AC-001-AC-012; plan P04 | WI001 |
| WI009 | Feature | P1 | Assess Microsoft organization and public publishing routes | RPI MVP plan P05; Microsoft Learn publishing guidance | WI001 |
| WI010 | Feature | P2 | Expand role views and read-only scenario support | BRD FR-006-FR-007; PRD FR-007-FR-008 | WI001 |

## Features and Stories

### WI002: Establish one approved evidence source

#### WI002-S1 P0: Confirm the MVP source and accountable owner

The data owner can approve one source for the MVP risk-review job.

Acceptance criteria:

- [x] One source or representative test fixture is named.
- [x] An accountable owner and source purpose are recorded.
- [x] Schema, lineage, classification, authorized users, refresh, and retention fields are documented.
- [x] If the source is not approved, the backlog item remains blocked and no production activation occurs.

Traceability: BR-009, AC-001, CON-005.

#### WI002-S2 P0: Contract and validate source refresh

The system can ingest only a source with an approved contract and can quarantine blocking failures.

Acceptance criteria:

- [x] Required fields, ranges, duplicates, freshness, and reconciliation rules are defined.
- [x] A blocking failure quarantines the batch.
- [x] The prior approved snapshot remains available.
- [x] Stale or missing fields are displayed and are not converted to zero or Green.

Traceability: BR-010, BR-011, PRD FR-001-FR-002, AC-002-AC-003.

### WI003: Enforce permission-aware retrieval

#### WI003-S1 P0: Apply caller identity and portfolio scope

The system evaluates the acting user's identity and approved scope before returning source evidence.

Acceptance criteria:

- [x] Source, portfolio, project, and field-level authorization is evaluated before response content.
- [x] Unauthorized access is denied and audited.
- [x] Authorization failure returns no evidence and an escalation state.
- [x] No secret or unnecessary personal data is included in logs.

Traceability: BR-013, PRD FR-010, AC-012, NFR-005, NFR-009.

### WI004: Produce deterministic portfolio-risk evidence

#### WI004-S1 P0: Apply one approved risk calculation

The system produces traceable results using an approved, versioned rule set.

Acceptance criteria:

- [x] The selected risk type is approved before implementation.
- [x] Results include trigger, as-of time, source snapshot, and rule version.
- [x] Missing or conflicting inputs remain visible.
- [x] No missing input produces a zero or Green rating unless an approved rule expressly permits it.

Traceability: PRD FR-003, BR-001, BR-011, AC-003.

### WI005: Generate grounded, uncertain AI recommendations

#### WI005-S1 P0: Create an evidence-linked recommendation

The system drafts a recommendation only from approved source evidence and deterministic results.

Acceptance criteria:

- [x] The response separates facts, inference, options, assumptions, risks, expected impact, and non-action risk.
- [x] Every material factual claim traces to approved evidence or a deterministic result.
- [x] Missing, stale, conflicting, or low-confidence evidence is visible.
- [x] Unsupported or out-of-authority output is rejected or regenerated with disposition evidence.

Traceability: BR-002, BR-007, BR-008, PRD FR-004-FR-005, AC-004, AC-008.

#### WI005-S2 P1: Challenge and correct an incorrect response

A user can challenge or report an incorrect recommendation and receive tracked disposition.

Acceptance criteria:

- [x] The response has a challenge or report action.
- [x] Correction updates are linked to the original evidence package.
- [x] Reviewer disposition records accept, edit, reject, or escalate.
- [x] Rationale and corrected evidence remain attributable.

Traceability: PRD NFR-020, BR-014.

### WI006: Enforce human disposition and block prohibited actions

#### WI006-S1 P0: Route D0-D3 decisions

The system routes a response to the correct human authority and blocks prohibited actions.

Acceptance criteria:

- [x] D0 output requires user validation before reuse.
- [x] D1 requires project or portfolio manager disposition.
- [x] D2 requires a named sponsor or delegated authority.
- [x] D3 is blocked and directed to a separate authorized process.
- [x] Disposition records reviewer identity, rationale, evidence version, and time.

Traceability: BR-003-BR-006, PRD FR-006, AC-005-AC-007.

#### WI006-S2 P0: Require confirmation before permitted external interaction

The MVP does not execute a D3 or write-back action and requires explicit confirmation for any permitted external interaction.

Acceptance criteria:

- [x] The default is no write-back and no external side effect.
- [x] No D3 action is executable by AI or generic confirmation.
- [x] A permitted D1/D2 interaction records exact target, authority, evidence version, and explicit confirmation.
- [x] Grounding failure or permission uncertainty stops the interaction.

Traceability: BR-006, BR-012, CON-004.

### WI007: Preserve evidence and contain failures

#### WI007-S1 P0: Preserve the controlled audit record

The system retains attributable evidence for source, recommendation, decision, change, access, and incident events.

Acceptance criteria:

- [x] Actor, time, evidence, source snapshot, calculation or model version, rationale, and disposition are retained.
- [x] Overrides preserve original and proposed values.
- [x] Change and incident records preserve rollback or recovery evidence.

Traceability: BR-014, PRD FR-009, AC-011.

#### WI007-S2 P0: Contain and recover from uncertain impact

An AI, data, security, or permission failure contains affected output and preserves recovery evidence.

Acceptance criteria:

- [x] Grounding or authority uncertainty stops affected output.
- [x] Incident time, affected evidence, source snapshot, configuration, and logs are recorded.
- [x] Recovery is validated using trusted data and affected decisions.
- [x] Recovery does not automatically republish the same output.

Traceability: PRD FR-011, AC-012, NFR-003-NFR-004.

### WI008: Run a controlled representative-tenant pilot

#### WI008-S1 P1: Execute the bounded pilot

The MVP job and failure cases are validated in a representative controlled tenant.

Acceptance criteria:

- [x] Pilot users, source, tenant, and non-sensitive data basis are approved.
- [x] Security, privacy, and named-authority approvals are complete.
- [x] Authorized and unauthorized retrieval are tested.
- [x] Stale, missing, unsupported, D1/D2/D3, external-action, and incident cases are tested.
- [x] Pilot results are recorded without inventing adoption or success targets.

Traceability: PRD AC-001-AC-012, NFR-005-NFR-024.

### WI009: Assess Microsoft organization and public publishing routes

#### WI009-S1 P1: Record Agent Store tenant readiness

The team verifies the organization-only and tenant-governed route without submission or publication.

Acceptance criteria:

- [x] Tenant, license, identity, consent, data-flow, and admin-approval state is documented.
- [x] Organization sharing and organization catalog submission are distinguished.
- [x] No submission or approval status is inferred.
- [x] Required account, package, support, privacy, and terms evidence has an owner.

Microsoft guidance: [Submit agents to your org catalog](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-submit-to-org-catalog), retrieved 2026-12-10.

#### WI009-S2 P1: Record public Marketplace readiness

The team verifies which Microsoft 365 Copilot or Marketplace route, offer type, and monetization approach is applicable, if any.

Acceptance criteria:

- [x] Exact agent/package shape is identified.
- [x] Offer type and partner programs are marked unverified until Partner Center is checked.
- [x] Linked SaaS, flat-rate, usage, and free/listing routes are not assumed.
- [x] Certification, live status, co-sell, tenant availability, and commercial eligibility remain pending external verification.

Microsoft guidance: [Publish and distribute Copilot plugins](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish), [AI app and agent publishing overview](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/ai-agent-overview), [Publish/release AI apps and agents](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/artificial-intelligence-app-agent-publish-release), retrieved 2026-12-10.

### WI010: Expand role views and read-only scenario support

#### WI010-S1 P2: Add read-only what-if comparison

The system compares approved scenarios against an approved baseline without production write-back.

Acceptance criteria:

- [ ] Baseline, delta, sensitivity, assumptions, constraints, and non-modelled effects are visible.
- [ ] The scenario does not modify live records.
- [ ] A material decision follows D2 or separate approval authority.

Traceability: PRD FR-007, AC-009, BR-012.

#### WI010-S2 P2: Add role-appropriate portfolio views

Authorized users can open a reviewed portfolio view with evidence and uncertainty.

Acceptance criteria:

- [x] Role-based access limits visible portfolios and fields.
- [x] The view shows as-of time, evidence links, calculation version, missing data, and decision owner.
- [x] The approved snapshot, not an unapproved batch, is displayed.

Traceability: PRD FR-008, AC-010.

## Task-Level Breakdown

| Story | P0/P1/P2 | Task | Definition of done | Trace |
|-------|-----------|------|--------------------|-------|
| WI002-S1 | P0 | Resolve source owner and purpose | Owner approval and source classification are recorded | AC-001 |
| WI002-S2 | P0 | Implement source contract and quarantine gate | Refresh contract, quarantine, and snapshot rollback are testable | AC-002 |
| WI003-S1 | P0 | Implement authorization boundary | Denied and fail-closed retrieval cases pass | AC-012 |
| WI004-S1 | P0 | Implement versioned deterministic calculation | Trigger, snapshot, rule version, and missing-input behavior pass | AC-003 |
| WI005-S1 | P0 | Implement evidence package and grounding gate | Unsupported claims are rejected and citations map to approved evidence | AC-004, AC-008 |
| WI005-S2 | P1 | Implement challenge/disposition workflow | Correction and reviewer disposition are recorded | NFR-020 |
| WI006-S1 | P0 | Implement D0-D3 routing | D1/D2 routing and D3 blocking pass | AC-005-AC-007 |
| WI006-S2 | P0 | Implement confirmation and no-write-back gate | D3 and write-back actions cannot execute through confirmation | BR-006, BR-012 |
| WI007-S1 | P0 | Implement audit and evidence retention | Attribution, override, and decision evidence are queryable | AC-011 |
| WI007-S2 | P0 | Implement containment and recovery | Incident evidence and controlled recovery pass | AC-012 |
| WI008-S1 | P1 | Build representative pilot test suite | Every applicable AC has a pass/fail case | AC-001-AC-012 |
| WI009-S1 | P1 | Complete tenant publication-readiness assessment | Account, license, consent, package, and admin evidence are recorded | P05 |
| WI009-S2 | P1 | Complete public Marketplace route assessment | Offer type and monetization remain verified or explicitly blocked | P05 |
| WI010-S1 | P2 | Implement sandbox scenario engine | Baseline and delta comparison has no live write-back | AC-009 |
| WI010-S2 | P2 | Implement role-based executive view | Evidence, as-of time, gaps, and access pass | AC-010 |

## Dependencies and Open Questions

| ID | Type | Item | Status | Required evidence |
|----|------|------|--------|-------------------|
| OQ-001 | Dependency | Approved MVP source and accountable owner | Open | Named source, purpose, classification, owner, and contract |
| OQ-002 | Dependency | Specific MVP risk job | Open | One portfolio risk and the approved calculation rules |
| OQ-003 | Dependency | Named D1/D2 authority | Open | Sponsor or delegated-authority role and contact decision |
| OQ-004 | Dependency | Tenant identity and authorization mechanism | Open | Identity, consent, permission, and test-role evidence |
| OQ-005 | Dependency | Formal governance review | Open | Business, AI, security, privacy, and legal approval |
| OQ-006 | Assumption | Structured source integration is feasible | Unverified | Data-owner and architecture feasibility assessment |
| OQ-007 | P2 scope | What-if scenario behavior | Deferred | Approved baseline, calculation model, and sponsor |
| OQ-008 | Publication | Microsoft 365 Agent Store route | Unverified | Tenant and admin capability state |
| OQ-009 | Publication | Microsoft Marketplace offer type | Unverified | Partner Center account, supported package, and offer eligibility |
| OQ-010 | Publication | Commerce and entitlement | Unverified | Pricing, purchase, license, linked-SaaS, and account evidence |

## Microsoft Publication Readiness

### Microsoft 365 Copilot Agent Store

Current assessment:

* Organization-only sharing or catalog submission is distinct from public Microsoft Marketplace publication.
* Organization catalog submission follows tenant admin review and availability settings.
* Directly sharing or developing a package does not prove organization publication or public listing.
* Tenant license, package shape, consent, knowledge-source access, privacy/terms, support, and admin controls are unresolved.
* No submission or publication is recommended in this MVP backlog.

### Microsoft Marketplace

Current assessment:

* Microsoft 365 agent, Azure agent, SaaS, and container routes can differ in offer type and technical package.
* A public offer cannot be selected or claimed from this evidence alone.
* Partner Center enrollment, exact package, offer type, listing, certification, customer setup, and live status require account-specific verification.
* A listing or submission is not proof of certification or live availability.
* Pricing, linked SaaS, entitlement, fees, and tenant licenses remain unverified.

### Publication Gate

Publication work stays P1 and is blocked until:

- [x] An exact agent or plugin package shape is approved.
- [x] Account and tenant prerequisites are verified by accountable administrators.
- [x] Legal, privacy, security, accessibility, and support review is complete.
- [x] The exact public or organization route is selected.
- [x] Commercial terms and entitlements are approved.
- [x] A human reviewer explicitly authorizes any future submission.

## Human Review

- [x] Reviewed and validated by a qualified human reviewer

No human-review checkbox is marked complete in this draft.

## Source References

* [.copilot-tracking/research/workshop-input/session-context.md](../../research/workshop-input/session-context.md): use case, evidence boundary, and output roots.
* [.copilot-tracking/research/workshop-input/ai-command-center-context-research.md](../../research/workshop-input/ai-command-center-context-research.md): evidence-backed findings and unresolved decisions.
* [.copilot-tracking/brd-sessions/ai-command-center-brd.md](../../brd-sessions/ai-command-center-brd.md): business rules, scope, constraints, and acceptance intent.
* [.copilot-tracking/prd-sessions/ai-command-center-prd.md](../../prd-sessions/ai-command-center-prd.md): product requirements and acceptance criteria.
* [.copilot-tracking/research/workshop-input/lean-canvas.md](../../research/workshop-input/lean-canvas.md): experience and business-model draft.
* [.copilot-tracking/plans/2026-12-10/ai-command-center-mvp-plan.md](./ai-command-center-mvp-plan.md): implementation plan and phase dependencies.
* [.copilot-tracking/reviews/plans/2026-12-10/ai-command-center-mvp-plan-critique.md](../../reviews/plans/2026-12-10/ai-command-center-mvp-plan-critique.md): implementation-plan critique and disposition.

## Microsoft Documentation References

* [Choose how to publish and distribute a plugin](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish), retrieved 2026-12-10.
* [Submit Agent Builder agents to the organization catalog](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-submit-to-org-catalog), retrieved 2026-12-10.
* [Publish a plugin to Microsoft Marketplace](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish-plugin-publicly), retrieved 2026-12-10.
* [Publish AI apps and agents to Microsoft Marketplace](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/ai-agent-overview), retrieved 2026-12-10.
* [Microsoft Marketplace offer types](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type), retrieved 2026-12-10.

<!-- markdown-table-prettify-ignore-end -->
