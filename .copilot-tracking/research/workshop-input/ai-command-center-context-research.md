<!-- markdownlint-disable-file -->
# AI Command Center Context Research

| Field              | Value        |
|--------------------|--------------|
| Date               | 2026-12-10   |
| Researcher / agent | rpi-research |
| Output mode        | analysis     |

## Executive Summary

* Bottom line: The approved evidence defines an internal, governed portfolio decision-support capability, not an autonomous planning or external AI product.
* Why this matters: The application must combine approved portfolio data, deterministic calculations, grounded AI analysis, human approval, auditability, and no-write-back behavior as separate, controlled functions.
* Research status: Complete for context discovery within the approved internal evidence boundary.
* Confidence and uncertainty: High for the requested capabilities and operating controls. Medium or low for data sources, KPI baselines, architecture, funding, rollout, and operational targets because the evidence identifies them as decisions or unknowns.

## What You May Not Know

The governing documents describe the application as an operating control system. This changes the initial interpretation of "AI" from a model that acts directly to a system that prepares evidence, explains patterns, drafts recommendations, and compares scenarios while accountable humans retain authority.

The evidence is not a production approval. The SOP and governance documents are drafts for business, AI, security, privacy, and legal review. Named owners and approvers must tailor and formally approve them before production use.

## Findings

### The product is an internal governed portfolio decision-support platform

The intended system consolidates approved schedule, financial, resource, milestone, risk, issue, and dependency information. It produces controlled metrics and alerts, grounds AI explanations and recommendation drafts in approved evidence, supports sandboxed scenario comparison, and publishes reviewed executive outputs.

* Questions: Q1, Q2
* Evidence state: Evidence-backed finding
* Evidence: C1, C2, C4, C6
* Confidence and limits: High confidence for the function and internal scope. No external market or competitor evidence was approved or analyzed.

The executive operating model explicitly separates deterministic calculations from AI interpretation and reserves consequential decisions for qualified humans. AI may explain, challenge, and recommend, but it must not invent inputs or silently change calculations.

### Five affected user groups interact with different parts of the control flow

Portfolio leaders and executives need reviewed portfolio health, risk exposure, financial performance, and intervention options. Project managers maintain project data and disposition operational recommendations. Data owners approve data purpose, classification, lineage, quality, and access. Portfolio analysts review calculations and recommendation evidence. Product, engineering, security, privacy, and incident teams operate, change, protect, and assure the platform.

* Questions: Q3
* Evidence state: Evidence-backed finding
* Evidence: C1, C3, C4, C6
* Confidence and limits: High confidence for affected roles and responsibilities. The exact organizational names, staffing model, and RACI assignments remain to be confirmed.

### The MVP has five coherent capabilities

The evidence supports data import and consolidation, cross-project risk detection, grounded recommendation drafting, sandboxed what-if simulation, and executive portfolio presentation.

* Questions: Q1, Q4
* Evidence state: Evidence-backed finding
* Evidence: C2, C4, C5, C6
* Confidence and limits: High confidence for the capability set. Feasibility depends on source availability, integration access, KPI definitions, and technology decisions not supplied by the evidence.

### Data cannot enter or publish without controlled quality gates

Each source requires an accountable owner, data contract, classification, lineage, authorized purpose, validation rules, refresh cadence, and retention requirements. Blocking quality failures quarantine the batch. Missing data is not converted to zero, the prior approved snapshot remains available for rollback, and executive views show the as-of time and material gaps.

* Questions: Q5, Q6
* Evidence state: Evidence-backed finding
* Evidence: C4, C5, C6
* Confidence and limits: High confidence for the control intent. Specific validation thresholds, source inventory, and quality targets require owner approval.

### Decision authority is classed from informational to prohibited

D0 information may be delivered directly but still requires user validation. D1 operational recommendations require project or portfolio manager disposition. D2 material decisions require a named sponsor or delegated authority. D3 cancellation, binding commitments, financial changes, and other prohibited actions cannot execute autonomously.

* Questions: Q3, Q5
* Evidence state: Evidence-backed finding
* Evidence: C4, C5, C6
* Confidence and limits: High confidence for the control hierarchy. Named decision owners and final escalation rules are not documented.

### AI recommendations require a bounded evidence package and auditable disposition

The system should generate drafts that distinguish approved facts, deterministic calculations, inference, options, assumptions, risks, and expected impact. Unsupported or out-of-authority outputs must be rejected. Material recommendations must include alternatives and non-action risk and record accept, edit, reject, or escalate decisions with rationale.

* Questions: Q4, Q5
* Evidence state: Evidence-backed finding
* Evidence: C4, C5, C6
* Confidence and limits: High confidence for guardrail requirements. Grounding thresholds, model cards, test suites, and approved knowledge sources remain unspecified.

### What-if simulation is read-only by default

The approved baseline, assumptions, constraints, calculation version, and approval threshold must be visible in a scenario. Outputs must show the baseline, delta, sensitivity, constraints, and non-modelled effects. Production write-back is excluded unless separately authorized with controlled integration and rollback design.

* Questions: Q4, Q6
* Evidence state: Evidence-backed finding
* Evidence: C4, C5, C6
* Confidence and limits: High confidence for no-write-back behavior. Scenario calculation methods and financial/schedule/resource models are unresolved.

### Failure cases require containment, evidence preservation, and human recovery

Known failure modes include unowned or unclassified sources, failed quality gates, stale or missing data, unsupported AI claims, out-of-authority recommendations, incorrect calculations or RAG ratings, access violations, failed releases, AI/data/security incidents, and incorrect or harmful AI recommendations. The response must quarantine or block affected data or actions, preserve evidence and source snapshots, escalate through named authority, validate recovery, and conduct corrective review.

* Questions: Q5, Q7
* Evidence state: Evidence-backed finding
* Evidence: C4, C5, C6
* Confidence and limits: High confidence for the response classes. Exact incident severity, response targets, contacts, retention periods, and service-level objectives require formal approval.

### A configuration-first MVP is credible, but an AI-first implementation is counter-evidenced

A deterministic, configuration-first design would calculate approved metrics first, then expose AI only for explanation and recommendation drafting. This directly matches the operating rule and limits model error to a bounded layer. An autonomous or model-led design is weakened by the explicit prohibition on silent calculation changes, D3 actions, unsupported claims, and material decisions without named human approval.

* Questions: Q8
* Evidence state: Evidence-backed finding
* Evidence: C4, C5, C6
* Confidence and limits: High confidence that governance requires a deterministic core and human authority. It does not establish the preferred technology stack or build sequence.

## Recommendation and Alternatives

* Recommendation or decision state: Treat an evidence-backed, deterministic portfolio-data core with bounded AI and controlled scenario workflows as the planning baseline.
* Rationale: It directly preserves the approved operating rule, decision classes, quality gates, human authority, audit trail, and no-write-back default in C4, C5, and C6.
* What could change this result: Approved source inventory, an integration architecture, KPI baselines, model-risk requirements, or formal funding and rollout decisions could alter sequencing or MVP scope.

| Option                                      | Benefits                                                        | Costs and risks                                  | Evidence | Disposition |
|---------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------|----------|-------------|
| Deterministic core plus bounded AI          | Matches governance, traceable calculations, safer human review | Significant rules engineering and integration work | C4-C6    | Recommended |
| Rules and dashboards without AI             | Lower model risk, easier initial deployment                     | Reduced explanation, prioritization, and simulation | C2-C6    | Viable staged alternative |
| Autonomous AI planning and write-back       | Potentially faster operations                                    | Prohibited for D3; difficult to assure; conflict with D1/D2 authority | C4-C6 | Rejected |
| External SaaS or multi-tenant product       | Faster package adoption                                         | Outside evidence boundary and contrary to internal cost-center model | C1-C3   | Deferred |

## Scope and Questions

* Goal: Establish evidence-backed context for a follow-on lean-canvas and delivery plan.
* Audience and use: Portfolio leaders, PMO, project managers, data owners, product/engineering teams, security/privacy, and governance reviewers.
* In scope: Approved business capabilities, operating procedures, controlled process flows, governance rules, affected roles, failure responses, guardrails, and known alternatives.
* Out of scope: External benchmarks, competitive products, implementation architecture, vendor selection, detailed financial estimation, and operational rollout.
* Decision and evidence criteria: Approved internal sources, traceable evidence IDs, explicit separation of facts, assumptions, and unknowns, and no unsupported external claims.
* Requested output: Context-discovery analysis.

| ID | Question | Source | Status |
|----|----------|--------|--------|
| Q1 | What business capability should the system provide? | Explicit context and businesstruth | Answered |
| Q2 | Who owns or is served by the capability? | Governance and context | Answered |
| Q3 | Which users require controlled access or decisions? | Governance RACI and SOP roles | Answered |
| Q4 | Which MVP features and guardrails are documented? | Approved evidence sources | Answered |
| Q5 | Which business rules, constraints, failure cases, and escalation paths apply? | SOP, process, and governance | Answered |
| Q6 | Which inputs and integration boundaries are known? | Approved evidence and unknown register | Partially answered |
| Q7 | What assurance, incident, access, and disposal controls apply? | SOP and governance | Answered |
| Q8 | What design approach is credible within the evidence boundary? | Contrarian synthesis | Answered |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|---------------------------|----------|------------------|
| D1 | Confirm named MVP data sources and integration interfaces | Proposed | Evidence: data owners and architecture decision | Source owner, format, freshness, and authority are required to size planning | C4, C6 | Material to scope and architecture |
| D2 | Approve KPI and RAG baselines | Proposed | Evidence: portfolio and data owners | The evidence says RAG thresholds are configurable, not universal | C4, C6 | Material to acceptance criteria |
| D3 | Confirm funding and PMO operating model | Proposed | Evidence: executive and finance sponsors | Existing canvas cost and funding estimates are assumptions | C3 | Material to budget and staffing |
| D4 | Confirm production rollout, data residency, security, and privacy requirements | Proposed | Evidence: named owners and formal review | The draft documents are not corporate approval or legal opinion | C4-C6 | Blocks production readiness |

### D1: Confirm the MVP source set

Which 2-3 approved sources should establish the first portfolio dataset?

* A: Select high-value portfolio sources with accountable owners and stable interfaces
* B: Defer source selection until architecture and data-owner feasibility are complete

This decision is needed before detailed integration and acceptance planning.

### D2: Approve KPI and RAG baselines

Should the December 2026 RAG threshold example be the configurable starting point for the MVP?

* A: Use it as a temporary configurable baseline, subject to owner testing
* B: Reopen KPI definition and retain "Insufficient" until formal thresholds are approved

Evidence calls this a draft starting point and says severity, age, and exposure should be added before production approval.

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| High | Constraint | SOP and governance documents are drafts, not approved policy or legal opinion | Production controls cannot be treated as final | Executive, AI, security, privacy, and legal review | Named owners |
| High | Open question | MVP data-source identity and integration interfaces | Blocks data contracts and delivery estimate | Data owner inventory and feasibility check | Data owners |
| High | Open question | KPI, RAG, acceptance baselines, and targets | Prevents objective success measurement | Sponsor-approved metric catalogue | Portfolio owner |
| High | Risk | Stale, missing, conflicting, or low-quality portfolio data | Incorrect metrics or decisions | Source contracts, freshness SLO, reconciliation, and fallback behavior | Data owners |
| High | Risk | Unsupported or overconfident AI output | Bad recommendation or user trust failure | Grounding tests, citation checks, rejection thresholds, and reviewer training | AI owner |
| High | Risk | D1/D2 authority or D3 boundary is unclear | Unauthorized consequential recommendation | Named approvers and enforcement tests | Executive sponsor |
| Medium | Open question | Technology stack, cloud/on-premise model, and data residency | Blocks architecture decisions | Architecture assessment | CIO and architecture |
| Medium | Open question | Funding, staffing, and chargeback model | Blocks team and roadmap commitment | Executive budget decision | CFO and portfolio owner |
| Medium | Risk | Simulation assumptions are incomplete or non-modelled effects are hidden | Misleading trade-off analysis | Baseline, sensitivity, constraints, and non-modelled-effects disclosure | Portfolio analyst |
| Medium | Further research | External integration standards and vendor constraints | May materially affect architecture | Approved external scope and source owner | Architecture |

## Planning Readiness and Next Step

| Field                            | Record |
|----------------------------------|--------|
| Research disposition             | Executed |
| Decision participation           | Agent-owned for ordinary context research; unresolved source, KPI, funding, and approval decisions remain explicit |
| Planning Readiness               | Ready for bounded planning, Not ready for production implementation |
| Research depth and helpers       | One complete balanced cycle: Wider, Deeper, and Contrarian waves; no subagent used |
| Blockers                         | Named data sources, KPI baselines, formal governance approval, architecture, funding, and rollout decisions |
| Output mode and planning support | Analysis; supports planning only for bounded MVP discovery and architecture questions |
| Continuation owner               | Standalone research |
| Required gates or confirmations  | Context discovery complete; production approval gates remain pending |
| Next action                      | /rpi-plan with an explicit bounded MVP scope and the listed approval dependencies |
| Primary evidence file            | .copilot-tracking/research/workshop-input/ai-command-center-context-research.md |

## Research Record

### Method and Boundaries

| Field                            | Record |
|----------------------------------|--------|
| Research posture and provenance  | Balanced; selected for approved, bounded internal context discovery |
| Helper lane effort               | None |
| Completion basis                 | One complete three-wave cycle covered the requested users, rules, constraints, failure cases, guardrails, alternatives, and open decisions |
| Explicit limits or deadline      | External benchmarks and competitive products excluded; no implementation or review |
| Codebase and external scope      | Workshop-input evidence and existing canvas artifacts; no external search |
| Initial candidate areas          | session-context.md, businesstruth.txt, SOP DOCX, process DOCX, governance DOCX, lean canvas, update summary |
| Evidence root                    | .copilot-tracking/research/workshop-input |
| Constraints and excluded sources | No external benchmark, no autonomous-action claim, no unsupported cost or market assumption |
| Prior knowledge                  | Existing workshop canvas and summaries were reused as working context and checked against primary approved sources |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|-------------------------------|----------------------------|
| Instruction | copilot-tracking-location.instructions.md | Matching .copilot-tracking path | Selected; resolved the tracking root |
| Instruction | copilot-tracking.instructions.md | Matching workshop tracking path | Selected; governed artifact and evidence ownership |
| Instruction | markdown.instructions.md | Matching Markdown output | Selected; applied Markdown conventions |
| Instruction | writing-style.instructions.md | Matching Markdown output | Selected; applied professional writing style |
| Skill | rpi-research | Explicit /rpi-research invocation | Selected; owns this research cycle |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|----------------------|-----------------------------------|---------------------------------|--------------------------------|
| Intake | Locate latest session context | One unambiguous session-context artifact found | Scope resolved to AI Command Center |
| Intake | Read approved evidence and output roots | Context identified workshop-input and its four approved sources | Evidence boundary preserved |
| Scope | Include external evidence? | Context excluded external benchmarks and competitors | No external sources used |
| Participation | Material intake choice? | Inputs sufficiently identified | Continued with agent-owned context decisions |
| Output | Requested mode | Explicit context discovery, not planning or implementation | Analysis mode retained |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: Balanced; approved internal sources; external and implementation work excluded.

##### Wave 1: Wider

* Focus and questions: Map the use case, customer segments, five core capabilities, evidence location, and approved output root.
* Evidence: C1 established scope and roots. C2 established the five capabilities and example what-if decisions.
* Reflection: Established the high-level product concept and identified the approved organizational roles. Evidence needed: operating procedures and governance boundaries.

##### Wave 2: Deeper

* Focus and questions: Extract the SOP gates, RACI, decision classes, simulation rules, incident handling, access, retention, and assurance controls.
* Evidence: C4 established data intake, refresh, RAG, recommendation, simulation, executive review, access, release, incident, retention, and assurance procedures. C5 established minimum process gates. C6 established scope, principles, decision authority, and prohibited actions.
* Reflection: Moved from feature interpretation to controlled operating behavior. Prior caveats in C3 were tested against C4-C6; funding, cost, FTE, and timeline claims remain assumptions rather than approved facts.

##### Wave 3: Contrarian

* Focus and questions: Challenge AI-first, external-product, autonomous, and write-back interpretations.
* Evidence: C4-C6 reject autonomous D3 actions, unsupported claims, write-back without authority, and silent calculation changes. C6 excludes several high-risk uses unless separately approved.
* Reflection: Counter-evidence strengthened the deterministic-and-bounded-AI interpretation and weakened external or autonomous alternatives.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Internal governed capability | C1, C2, C4-C6 | Accepted | Consistent across context, SOP, process, and policy sources | Planning baseline is internal decision support |
| Five MVP capabilities | C2, C4-C6 | Accepted | Stated directly and reinforced by procedures | Scope should include intake, risk, recommendations, simulation, and dashboard |
| Existing cost and FTE estimates | C3 | Deferred | Existing canvas and summary present these as assumptions or estimates | Do not treat as approved fact |
| External SaaS classification | C1-C3 | Rejected | Context and governance classify it as internal decision support | External model is outside scope |
| Autonomous execution | C4-C6 | Rejected | Explicitly prohibited or reserved for human authority | Design must enforce D0-D3 |

* Another complete three-wave cycle needed: No
* Trigger or stop basis: Scope coverage saturated for approved internal evidence; remaining gaps require owner decisions or approved external architecture sources
* Readiness or revalidation effect: Context discovery is complete; detailed planning remains ready but must inherit the unresolved approval dependencies

### Evidence Log

* Helpers: None

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C1 | Use case, audience, evidence boundaries, and output roots | .copilot-tracking/research/workshop-input/session-context.md: Workshop Session Context | 2026-12-10 | view/glob | High | Primary session context |
| C2 | Five business capabilities and what-if examples | .copilot-tracking/research/workshop-input/businesstruth.txt: full text | 2026-12-10 | view | High | Stakeholder-provided business truth |
| C3 | Existing canvas synthesis, assumptions, estimates, and unresolved unknowns | .copilot-tracking/research/workshop-input/lean-canvas.md: full artifact | 2026-12-10 | view | Medium | Working analysis; not an original approved requirement record |
| C4 | SOP operating rules, source controls, D0-D3 authority, AI recommendation guardrails, incident handling, access, retention, and assurance | .copilot-tracking/research/workshop-input/sops/AI_Command_Center_Standard_Operating_Procedures.docx: SOP-01 to SOP-11 | 2026-12-10; v0.1 draft | Word COM extraction | High for draft intent | Documents require formal approval |
| C5 | Minimum controlled process flows, human oversight, no-write-back simulation, incident containment, and access lifecycle | .copilot-tracking/research/workshop-input/process-diagrams/AI_Command_Center_Process_Diagrams.docx: sections 1-9 | 2026-12-10; v0.1 draft | Word COM extraction | High for draft intent | Visual operating baseline |
| C6 | Internal scope, operating principles, prohibited uses, RACI, P-01-P-12 controls, and proposed assurance targets | .copilot-tracking/research/workshop-input/policies/AI_Command_Center_Governance_Policies.docx: sections 1-5 | 2026-12-10; v0.1 draft | Word COM extraction | High for draft intent | Formal approval remains required |

#### Contradictions and Conflicts

* No material contradiction was found within the approved sources. The existing canvas includes cost, FTE, timeline, and market differentiation estimates that are not established by the original source evidence. These are recorded as assumptions or deferred items, not validated findings.

### Artifact Self-Check

* [ ] The user-facing sections explain the result, scope, findings, alternatives, decisions, risks, readiness, and next action without requiring the Research Record.
* [ ] Every question is answered or names the smallest missing evidence, and every material result has one canonical evidence state.
* [ ] Findings keep their explanation, evidence state, confidence, and counter-evidence together.
* [ ] Every codebase finding has a C# ID and workspace-relative location.
* [ ] Every executed cycle records Wider, Deeper, and Contrarian waves in order and a re-entry decision.
* [ ] Method, posture, roots, constraints, extensions, participation, limits, and prior knowledge are recorded.
* [ ] Analysis mode preserves decision state without forcing implementation recommendations.
* [ ] Decision groups and unresolved evidence dependencies are recorded.
* [ ] Research disposition, Planning Readiness, blockers, continuation owner, gates, next action, and residual uncertainty are complete.
* [ ] The stop reason, no speculation, no secrets, no external scope expansion, and research-only write boundary are documented.
* Checked sections: Executive Summary, What You May Not Know, Findings, Recommendation and Alternatives, Scope and Questions, Decisions and Feedback, Risks and Open Questions, Planning Readiness and Next Step, Research Record, Evidence Log
* Missing or limited sections: External competitive research; production architecture; approved baselines and targets; formal policy approval
