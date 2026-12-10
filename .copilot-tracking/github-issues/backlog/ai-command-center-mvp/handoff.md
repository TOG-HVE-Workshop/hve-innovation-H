# GitHub MVP Issue Handoff

<!-- markdownlint-disable-file -->
<!-- markdown-table-prettify-ignore-start -->

## Destination

* Repository: TOG-HVE-Workshop/hve-innovation-H
* Platform: GitHub Issues
* Autonomy: Partial
* Mode: Create initial MVP parent and P0 child issues
* Human review: Checked in the source backlog plan

## Human Review

- [x] Reviewed and validated by a qualified human reviewer

## Operations

Parents are created before children. Sub-issue links run after both endpoints exist.

### IS001: Create epic

Operation: Create
Title: Deliver the first governed portfolio-risk review MVP
Labels: Needs Review
Body:

Build one evidence-backed portfolio-risk review job for authorized portfolio or project managers. The MVP must use approved data, deterministic calculations, grounded AI output, permission-aware retrieval, clear uncertainty, human disposition, and no external write-back.

## Scope

* One approved evidence source and one approved MVP risk job
* Deterministic risk evidence
* Grounded recommendations with source citations
* Permission-aware retrieval
* D0-D3 disposition routing
* Explicit human confirmation for permitted external interaction
* Audit evidence and controlled failure containment

## Acceptance Criteria

- [ ] The one MVP source is approved and contracted.
- [ ] One specific portfolio-risk job is approved.
- [ ] Retrieval is permission-aware and fail-closed.
- [ ] Deterministic calculations are traceable and versioned.
- [ ] AI responses cite approved evidence and expose uncertainty.
- [ ] D0-D3 authority routing is enforced.
- [ ] D3 and write-back actions cannot execute through AI or generic confirmation.
- [ ] The representative pilot passes the applicable PRD acceptance criteria.

## Open Decisions

* Approved source and source owner
* Approved MVP risk type
* Named D1/D2 authority
* Identity and tenant mechanism
* Architecture, accessibility, and success-measure decisions
* Microsoft 365 and Marketplace route eligibility

## Source Traceability

* PRD: PRD-ACC-001
* BRD: BRD-ACC-001
* BR: BR-001 through BR-014
* FR: FR-001 through FR-011
* AC: AC-001 through AC-012

### IS002: Create source and refresh feature

Operation: Create
Title: [P0] Establish and validate one approved evidence source
Labels: Needs Review
Body:

Establish one approved source for the MVP risk-review job, including source purpose, ownership, classification, lineage, validation, refresh, and retention.

## Acceptance Criteria

- [ ] One source or representative fixture is named.
- [ ] An accountable owner and source purpose are recorded.
- [ ] Required fields, ranges, duplicates, freshness, and reconciliation rules are defined.
- [ ] Blocking failures quarantine the batch.
- [ ] The prior approved snapshot remains available.
- [ ] Missing or conflicting fields remain visible and are not converted to zero or Green.

## Source Traceability

* BRD: CON-005, BR-009, BR-010, BR-011
* PRD: FR-001, FR-002
* AC: AC-001, AC-002, AC-003

### IS003: Create permission-aware retrieval feature

Operation: Create
Title: [P0] Enforce permission-aware evidence retrieval
Labels: Needs Review
Body:

Return only evidence that the acting identity is authorized to retrieve for the selected source, portfolio, project, and field scope.

## Acceptance Criteria

- [ ] Caller identity is preserved.
- [ ] Source, portfolio, project, and field-level authorization is evaluated before retrieval.
- [ ] Unauthorized access is denied and audited.
- [ ] Authorization failure fails closed and returns an escalation state.
- [ ] Evidence IDs, snapshot versions, authorization results, and denial categories are auditable without secrets.

## Source Traceability

* PRD: FR-010
* BR: BR-013
* AC: AC-012
* NFR: NFR-005, NFR-009

### IS004: Create deterministic risk feature

Operation: Create
Title: [P0] Produce deterministic portfolio-risk evidence
Labels: Needs Review
Body:

Calculate a selected portfolio risk using approved, versioned rules and expose missing or conflicting inputs.

## Acceptance Criteria

- [ ] The selected risk job and calculation rule are approved.
- [ ] Trigger, as-of time, source snapshot, and rule version are retained.
- [ ] Missing or conflicting inputs remain visible.
- [ ] Missing relevant data cannot become zero or Green without an approved rule.

## Source Traceability

* BRD: BR-001, BR-011
* PRD: FR-003
* AC: AC-003

### IS005: Create grounded recommendation feature

Operation: Create
Title: [P0] Generate grounded and uncertainty-aware recommendations
Labels: Needs Review
Body:

Draft an evidence-linked recommendation that separates facts, inference, options, assumptions, risks, impact, and non-action risk.

## Acceptance Criteria

- [ ] Material factual claims map to approved evidence or deterministic results.
- [ ] Missing, stale, conflicting, or low-confidence data is displayed.
- [ ] Unsupported or out-of-authority output is rejected or regenerated with disposition evidence.
- [ ] The response includes a trigger, evidence, assumptions, alternatives, expected impact, risks, and decision owner.

## Source Traceability

* BRD: BR-002, BR-007, BR-008
* PRD: FR-004, FR-005
* AC: AC-004, AC-008

### IS006: Create human disposition feature

Operation: Create
Title: [P0] Route D0-D3 decisions to accountable humans
Labels: Needs Review
Body:

Enforce D0-D3 authority routing and preserve the reviewer disposition.

## Acceptance Criteria

- [ ] D0 output requires user validation before reuse.
- [ ] D1 recommendations require project or portfolio-manager disposition.
- [ ] D2 recommendations require a named sponsor or delegated authority.
- [ ] D3 actions are blocked and directed to a separate authorized process.
- [ ] Disposition records reviewer identity, rationale, evidence version, and time.

## Source Traceability

* BRD: BR-003 through BR-006
* PRD: FR-006
* AC: AC-005 through AC-007

### IS007: Create no-write-back and confirmation feature

Operation: Create
Title: [P0] Prevent D3 execution and require confirmation for permitted external interaction
Labels: Needs Review
Body:

Make no-write-back the MVP default and prevent destructive, binding, financial, or write-back actions from executing through AI or generic confirmation.

## Acceptance Criteria

- [ ] No live record is changed by the MVP by default.
- [ ] D3 actions cannot execute through confirmation.
- [ ] A permitted D1/D2 interaction records exact target, authority, evidence version, and explicit confirmation.
- [ ] Grounding failure or permission uncertainty stops the action.

## Source Traceability

* BRD: BR-006, BR-012, CON-004
* PRD: Data and AI guardrails

### IS008: Create controlled failure and audit feature

Operation: Create
Title: [P0] Preserve evidence and contain uncertain-impact failures
Labels: Needs Review
Body:

Preserve controlled audit evidence and contain AI, data, security, or permission failures until they are recovered and revalidated.

## Acceptance Criteria

- [ ] Source, calculation, recommendation, override, access, decision, incident, and recovery evidence are attributable.
- [ ] Grounding or permission uncertainty stops affected output.
- [ ] Incident records preserve source snapshots, logs, and configuration versions.
- [ ] Recovery validates trusted data and affected decisions before republishing.

## Source Traceability

* BRD: BR-014
* PRD: FR-009, FR-011
* AC: AC-011, AC-012

## Sub-Issue Links

* IS001 parent of IS002
* IS001 parent of IS003
* IS001 parent of IS004
* IS001 parent of IS005
* IS001 parent of IS006
* IS001 parent of IS007
* IS001 parent of IS008

## Explicitly Deferred

* P1 representative-tenant pilot
* P1 Microsoft organization and public publication readiness
* P2 what-if and expanded executive-view work

## Execution State

* Status: Handoff prepared
* Live issue keys: None
* Mutations performed: None
* Reason: No GitHub issue-write or sub-issue-write surface is available in the active context

<!-- markdown-table-prettify-ignore-end -->
