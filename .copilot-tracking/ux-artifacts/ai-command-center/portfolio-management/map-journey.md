<!-- markdownlint-disable-file -->

# UX Artifact: Portfolio Management Journey

## Artifact Context

* Project: ai-command-center
* Subject: portfolio-management
* Mode: map-journey
* Status: partial
* Sources:
  * `.copilot-tracking/research/workshop-input/session-context.md`
  * `.copilot-tracking/research/workshop-input/businesstruth.txt`
  * `.copilot-tracking/research/workshop-input/ai-command-center-context-research.md`
  * `.copilot-tracking/prd-sessions/ai-command-center-prd.md`
  * `.copilot-tracking/brd-sessions/ai-command-center-brd.md`
  * `.copilot-tracking/research/workshop-input/lean-canvas.md`
  * `.copilot-tracking/dt/ai-command-center/responsible-ai-plan.md`
  * `.copilot-tracking/dt/ai-command-center/accessibility-experience-plan.md`
  * Microsoft 365 Copilot integration hypotheses are new Assumed additions in this revision; they are not findings from the workshop evidence.

## Observed

* None. The supplied artifacts describe required and reported behavior, but no direct stakeholder observation, usability study, measured baseline, or interaction telemetry is included.

## Reported

* Stakeholder business truth requires consolidated schedules, budgets, milestones, resources, and risks; risk detection for schedule, budget, resources, and dependencies; recommendations; what-if scenarios; and an executive dashboard.
* The approved-evidence research describes five affected role groups: portfolio leaders/executives, project managers, data owners/stewards, portfolio analysts, and operational or assurance teams.
* The PRD records four current experience flows: approved data reaches the portfolio view, a risk becomes a reviewed recommendation, an authorized manager compares a what-if scenario, and a failed release or incident is recovered.
* The workshop evidence reports fragmented reporting, slow manual coordination, late risk discovery, incomplete source context, repeated reconciliation, and unowned or inconsistent source data.
* These reported pains have no measured frequency, severity, cost, or affected volume in the supplied evidence.

## Assumed

* A portfolio manager or analyst will regularly begin at a portfolio health view and navigate from an alert or risk to evidence and disposition.
* Executives will use the same evidence package at a higher level of aggregation, rather than interact primarily with project-level detail.
* Users can distinguish approved facts, deterministic calculations, AI inference, assumptions, missing data, and recommendation authority.
* Excel or another structured source is available for MVP intake; the actual source set remains unknown.
* Role names and current approval forums correspond to D0-D3 authority, but named users and current permissions are unconfirmed.
* Microsoft 365 Copilot could summarize, prepare, and surface approved portfolio context in Teams or Outlook without changing the portfolio system. This is a workflow hypothesis, not a demonstrated benefit.
* Teams or Outlook notifications could place operational prompts near existing work forums, but it is unknown whether users prefer chat, email, or a project work queue.
* Copilot results could reduce time spent assembling context only if approved source content is accessible, grounded, and presented with evidence and uncertainty.

## Unresolved

* Which 2-3 data sources form the MVP inventory?
* What approved KPI and RAG baselines apply?
* What baseline proves current portfolio risk, reporting effort, or decision-cycle performance?
* What systems, protocols, identity mechanisms, and integration architecture are approved?
* What named people or roles hold D1, D2, incident, and change authority?
* What is the actual navigation sequence, task frequency, and preferred channel for each role?
* Which accessibility conformance level applies and what usability demands must be validated?
* Which target browsers, operating systems, assistive technologies, viewport states, and exported formats are in scope?
* Which surfaces use native controls, custom widgets, or upstream/Microsoft 365 dependencies, and who owns their accessibility contract?
* What are the target population, rollout sequence, and adoption criteria?
* Which responsible AI acceptance thresholds apply to grounding, stale evidence, privacy, fairness, authority enforcement, and notification burden?
* Which legal, regulatory, security, and organizational privacy constraints apply before Microsoft 365 integration?
* Are Microsoft 365 Copilot, Teams, and Outlook available and permitted for the approved data, and what licensing, permissions, residency, retention, and administrator controls apply?
* Which role currently uses Teams or Outlook for portfolio coordination, alert triage, meetings, approvals, and follow-up?
* Would a Copilot experience in Teams or Outlook reduce manual context assembly or create extra review burden, duplication, notification fatigue, or authority ambiguity?

## Scenario

* Users: portfolio leaders or executives, portfolio managers, project managers, data owners or stewards, portfolio analysts, and operational or assurance users.
* Starting context: an approved portfolio refresh, a detected risk, or a required portfolio decision.
* Intended outcome: a portfolio decision or disposition supported by current, evidence-linked information with accountable human authority and no unintended live-system change.

## Experience Outline

The experience is a controlled decision cycle rather than a conventional linear journey:

1. **Establish a trusted portfolio view** — approved sources are onboarded, validated, refreshed, and reconciled.
2. **Notice and investigate risk** — users see material portfolio or project risk, as-of time, quality gaps, and supporting evidence.
3. **Review and disposition a recommendation** — a portfolio analyst or manager validates deterministic findings and accepts, edits, rejects, or escalates a grounded AI draft.
4. **Compare a decision safely** — an authorized user adjusts a resource, milestone, or budget scenario and sees the baseline, delta, sensitivity, constraints, and non-modelled effects.
5. **Approve or record the decision** — D1 operational recommendations receive manager disposition; D2 material decisions require a named sponsor or delegated authority; D3 actions remain blocked.
6. **Monitor, recover, and learn** — changes, overrides, incidents, source issues, and outcomes retain an evidence trail for review and corrective action.

## Journey Stages

| Stage | User actions | Thoughts or questions | Pain points | Opportunities | Basis and source |
|---|---|---|---|---|---|
| Approved data refresh | Data owner or steward submits and approves a source; users wait for or inspect the refresh | Is this source trusted, complete, and current? | Fragmented sources, inconsistent definitions, and unowned or stale data can block or weaken the portfolio view | Use visible source status, lineage, as-of time, quality scorecards, material gaps, and quarantine/recovery messaging | Reported source-control needs: PRD Approved data reaches the portfolio view; AI command center context research Data cannot enter or publish |
| Portfolio overview | Executive or portfolio manager opens health, risk exposure, financial, and resource views | What changed, what matters, and what needs a decision? | Fragmented reporting and limited executive time can make triage slow | Provide role-specific summaries with evidence drill-down and clear exception prioritization | Reported: PRD Users and Personas; BRD Affected Stakeholders |
| Risk investigation | Analyst or manager opens a trigger and inspects schedule, budget, resource, dependency, or data evidence | Why is this risk flagged, what data supports it, and what is missing or conflicting? | Late discovery, incomplete context, repeated reconciliation, and low evidence visibility can delay action | Show deterministic evidence, data freshness, conflicts, missing values, calculation version, and an evidence trail | Reported: business truth; PRD risk journey; context research |
| Recommendation review | Analyst or authorized manager reviews the grounded draft and possible interventions | Can I trust this explanation, and does it match my authority and context? | Unsupported or out-of-authority AI output can create false confidence or require manual validation | Separate facts, calculation, inference, assumptions, options, risks, impact, and human disposition; reject unsupported drafts | Reported control requirement: PRD D1/D2 routing and recommendation grounding |
| What-if comparison | Authorized user selects a resource, timeline, or budget scenario | What changes, what trade-offs remain, and what is not modelled? | Scenario assumptions or omitted effects can mislead decisions; a live write could create unintended changes | Present baseline, delta, sensitivity, constraints, non-modelled effects, approval threshold, and read-only status | Reported: business truth and PRD what-if journey |
| Decision disposition | Manager or sponsor accepts, edits, rejects, escalates, or records a rationale | Who is authorized to decide, and what action is permitted? | Unclear decision owners or approval bypass can make routing unreliable | Make authority, permitted action, alternatives, non-action risk, decision state, and audit record explicit | Reported and partially supported assumption: context research D0-D3 authority |
| Follow-through and recovery | Operator, manager, or analyst records action, monitors outcome, or handles a failed refresh or release | Did the action work, and are the affected views or decisions still trustworthy? | Access violations, stale data, incorrect RAG ratings, failed releases, and unsupported claims require containment and recovery | Preserve evidence and snapshots; quarantine or block affected output; validate recovery; record corrective action | Reported: context research failure cases and PRD incident journey |

## Cross-Journey Findings

* The experience depends on a trusted data foundation before portfolio summaries or AI guidance become useful.
* Evidence visibility is repeated across the journey: source quality, calculation basis, AI grounding, scenario assumptions, authority, and decision rationale must remain inspectable.
* Human authority is a control point, not a late-stage review: D0-D2 routing and D3 blocking shape each recommendation and action.
* Reconciliation and coordination are likely pain points, but current-state frequency and severity require primary research.
* Recovery is part of the user experience because stale data, unsupported output, incorrect calculations, access issues, and failed changes can affect decisions.

## Key Pain Points

1. **Fragmented or untrusted portfolio data** — Reported in the workshop materials; no source inventory or measured reporting impact is supplied.
2. **Late risk detection** — Reported as a need, but the current detection latency is not measured.
3. **Slow manual reconciliation and coordination** — Reported in stakeholder and PRD role context; frequency and severity are unknown.
4. **Incomplete or conflicting evidence** — Supported by the requirement to show missing and conflicting inputs, quality failures, and visible gaps.
5. **Unclear AI confidence and authority** — The evidence requires separation of facts, inference, assumptions, and human disposition, but the specific interface and review burden remain unresolved.
6. **Decision delays from unclear approvers** — Named D1/D2/incident/change authorities are not documented.
7. **Risk of unintended live-system impact** — Production write-back is excluded by current evidence unless separately approved and controlled.
8. **Recovery and incident trust** — The supported response model requires quarantine, evidence preservation, escalation, and recovery validation, but targets and ownership are unresolved.

## Potential Microsoft 365 Copilot, Teams, and Outlook Experiences

These are bounded experience hypotheses. The workshop evidence supports the underlying portfolio needs, but not that Copilot, Teams, or Outlook currently save time or improve decisions.

| Experience | Potential end-user benefit | Existing-workflow fit | Evidence status | Guardrails and open validation |
|---|---|---|---|---|
| Copilot-assisted portfolio brief | Could help executives and portfolio managers prepare for a review by gathering approved facts, material risks, stale or missing inputs, and open decisions into a concise brief | Fits a meeting preparation or executive review flow in Microsoft 365, before or alongside the portfolio dashboard | Assumed benefit; the need for consolidated and executive summaries is Reported | It must cite the approved evidence, distinguish facts from calculations and AI inference, show as-of time and gaps, and offer links or actions to the portfolio view. Validate whether briefing time and review quality improve. |
| Teams risk or decision thread | Could help a project or portfolio manager keep alert context, evidence, discussion, ownership, and disposition together instead of switching across email and separate tools | Fits existing project or portfolio channels where cross-team coordination already occurs | Assumed benefit; the evidence reports coordination and fragmented reporting, but no Teams usage is supplied | It must not imply an approval or execute a change. D1/D2 authority and audit disposition must remain explicit. Validate channel preference and notification burden. |
| Outlook alert with evidence summary | Could help project managers triage a high-priority risk or stale data notice and open the relevant evidence package | Fits inbox-based triage if email is already part of an operating routine | Assumed benefit; the lean canvas mentions email alerts, but actual adoption and usefulness are unknown | Avoid sending sensitive or unsupported detail, expose only role-authorized content, and provide clear links. Measure triage accuracy, alert dismissal, and escalation. |
| Teams meeting recap and action capture | Could help participants turn a portfolio review into a traceable record of decisions, owners, and follow-up items | Fits existing portfolio review meetings and the evidence requirement for disposition and outcome records | Assumed benefit; no meeting process or Teams use is evidenced | The summary must not replace the controlled decision record or invent commitments. A qualified person must confirm owners and rationale. |
| Outlook pre-meeting package | Could provide a role-specific summary and questions for a sponsor or decision authority before a D2 review | Fits the cadence of executive or sponsor decision meetings | Assumed benefit; D2 human approval is Reported, while Outlook usage is not | The package must show alternatives and non-action risk, show approval scope, and direct the named approver to the authorized process. Validate whether it improves preparation or shortens deliberation. |
| Copilot in the command-center workflow | Could help analysts draft a bounded explanation or recommendation from approved, evidence-linked data | Fits analyst review before formal disposition, rather than acting autonomously | Potential use derived from Reported grounded-AI and human-review requirements; Copilot as the implementation mechanism is Assumed | Deterministic calculations must remain separate; unsupported output must be rejected; no live write-back or D3 action; all output needs evidence and disposition. Validate grounding and review time against the manual baseline. |

### What Is Supported

* The portfolio experience requires evidence-linked summaries, risk and exception triage, human disposition, auditability, and role-specific views.
* The evidence mentions email alerts and an internal web delivery model, but it does not establish Teams or Outlook as approved channels.
* The evidence requires that AI distinguish facts, calculations, inference, assumptions, risks, and impact, and that qualified humans retain authority.

### What Is Not Supported

* No evidence shows that Copilot reduces reporting effort, accelerates decisions, improves recommendation accuracy, or increases adoption.
* No evidence establishes that Teams or Outlook is where users coordinate or approve decisions.
* No evidence establishes licensing, permissions, approved connectors, data residency, retention, or Copilot ground-data scope.

## Validation Research Plan

### Participants

* 5-8 portfolio managers or PMO representatives for cross-project risk and decision routing.
* 5-8 project managers for alerts, project context, and follow-up work.
* 3-5 executives or portfolio leaders for review cadence, concise summaries, and drill-down needs.
* 3-5 portfolio analysts for evidence review, recommendation grounding, and what-if interpretation.
* 3-5 data owners or stewards for refresh, quality, lineage, and source status.
* 2-3 finance, security, privacy, legal, or compliance stakeholders for approval and data-handling constraints.
* Include named D1/D2 decision authorities and incident or change operators once identified.

### Field and Prototype Methods

1. **Contextual inquiry and workflow shadowing** — observe a representative portfolio review, risk triage, and data-refresh task without changing the operating process. Capture current tools, handoffs, meeting artifacts, time, interruptions, and workarounds.
2. **One-week or two-week diary study** — ask participants to record portfolio decisions, where they happened, what system or channel alerted them, and what manual context assembly was required.
3. **Scenario-based concept testing** — use realistic, redacted portfolio scenarios to compare the current dashboard and email workflow with bounded Copilot, Teams, and Outlook prototypes. Do not test live write-back or unapproved data access.
4. **Task-based usability study** — have users find a risk, verify evidence, identify missing inputs, prepare a decision package, and record a disposition. Measure success, time, error, confidence, and authority clarity.
5. **Comparative follow-up** — compare Copilot-assisted and manual preparation for the same content using controlled tasks and independent reviewer scoring. Randomize task order where feasible.
6. **Security and governance review** — confirm permissions, ground-data boundaries, retention, audit records, licensing, accessibility, and role enforcement before field use.

### Research Questions

* Where do users currently receive portfolio signals: dashboard, email, Teams, meeting, chat, document, or another channel?
* Which tasks are already handled inside Teams or Outlook, and which require the command-center portal?
* What context must be visible in an alert so that a user can decide whether to investigate?
* Does a Copilot summary help users find the evidence and authority they need, or does it add another layer to verify?
* Can users distinguish approved facts, deterministic calculations, Copilot inference, assumptions, missing data, and non-action risk?
* Which roles need a notification, brief, meeting recap, or decision package, and what would be excessive or distracting?
* Does a Teams thread or Outlook summary improve coordination, or duplicate work already performed in the project workbench?
* What approval, privacy, retention, and accessibility expectations apply before any ground-data or connector integration is approved?

### Evidence of Success

* Baseline and target values remain open; success requires pre-registered thresholds agreed with portfolio leadership.
* A qualifying result would include lower median time for a defined evidence-finding or briefing task, with no increase in critical user errors.
* A qualifying result would include improved correct identification of the risk, affected data, authority, and next permitted action in task-based tests.
* A qualifying result would include high grounding accuracy and low unsupported-claim rate against the approved evidence package; the actual thresholds require governance approval.
* A qualifying result would include successful evidence, permission, retention, and audit checks with no unapproved write-back or D3 action.
* A qualifying result would include acceptable participant confidence and reduced manual-context burden rather than higher notification or review burden.
* Negative or mixed evidence is itself useful: retain the workbench or email-only option if Teams or Outlook does not improve task completion or creates duplicate review.

## Responsible AI Experience Requirements

* **Reliability:** Separate approved facts, deterministic calculations, Dynamics 365 estimates, assumptions, and human judgment. Quarantine stale or incomplete evidence and never convert missing data to zero.
* **Human authority:** Revalidate named D1/D2 authority and keep D3 actions blocked. Require rationale for accept, edit, reject, or escalate.
* **Read-only behavior:** Display the scenario as read-only and prohibit live write-back or binding action.
* **Explainability:** Show source, owner, lineage, as-of time, estimate method, sensitivity, constraints, and non-modelled effects.
* **Privacy:** Apply least privilege and role-based field masking to CRM, relationship, finance, and employee information.
* **Security:** Permit only approved connectors and managed credentials. Test grounding, prompt-injection, unsupported-output, and connector-compromise risks.
* **Fairness:** Test whether missing or biased portfolio data changes priority across approved project or resource segments.
* **Recovery:** Preserve evidence and the last approved snapshot, support correction or appeal, and route incidents through containment and recovery review.
* **Monitoring:** Track unsupported-claim rates, stale evidence, authority bypass attempts, D3 blocks, review burden, and user correction actions.

These requirements come from the exercise-only [responsible AI plan](../../../dt/ai-command-center/responsible-ai-plan.md). They require independent human review and do not constitute compliance approval.

## Accessibility Experience Requirements

* **Keyboard and screen-reader operation:** Every option, evidence disclosure, chart alternative, authority state, and disposition action must be operable by keyboard and understandable through platform accessibility semantics.
* **Clear evidence hierarchy:** Present a concise option summary first, with progressive drill-down for source, assumptions, calculations, and estimated value.
* **Status without color:** Show stale, missing, conflicting, blocked, loading, and selected states with text and non-color cues.
* **Readable and reflowable layout:** Preserve content and control order at enlarged text, 320px reflow, and 200 percent zoom.
* **Predictable focus:** Return focus to the initiating control after drawers and dialogs close and maintain a logical focus sequence across states.
* **Plain, direct language:** Explain no-action loss, uncertainty, authority, and next permitted action without unexplained abbreviations or AI jargon.
* **Accessible updates:** Announce only meaningful loading, stale, corrected, submitted, and blocked changes; avoid repetitive or unexpected live-region messages.
* **Cognitive-load support:** Use familiar layouts, consistent labels, limited primary options, persistent context, and visible recovery guidance.
* **Accessible Microsoft 365 variants:** Briefings and notifications must expose the same evidence labels and authority context and must link to the authoritative in-product decision record.
* **Adequate verification:** Static scanning alone is insufficient for keyboard, announcement, reflow, or screen-reader acceptance. Use interaction probes and qualified manual AT review.

The recommended baseline is WCAG 2.2 AA, ARIA APG, and COGA. Section 508 and EN 301 549 remain pending regulatory or procurement confirmation. Details are in the exercise [accessibility experience plan](../../../dt/ai-command-center/accessibility-experience-plan.md).

## Validation Priorities

* Validate the end-to-end journey with portfolio managers and project managers, including task frequency and current workarounds.
* Observe how executives scan, drill down, challenge, and record portfolio decisions.
* Confirm the source inventory, owner responsibility, refresh cadence, and blocking quality thresholds.
* Confirm current-state reporting effort and decision-cycle time to establish an actual baseline.
* Test D0-D2 routing with named authorities and realistic scenarios.
* Validate recommendation review usability: can users distinguish evidence, assumptions, uncertainty, and authorized next steps?
* Test what-if scenarios for understandable trade-offs and no-write-back behavior.
* Define the accessibility conformance level and validate the role-specific experience against it.

## Human Review

This revision adds potential Microsoft 365 Copilot, Teams, and Outlook experiences, a proposed validation plan, responsible AI controls, and accessibility requirements. Review the benefit hypotheses, channel assumptions, participant set, success evidence, harms, mitigations, accessibility obligations, and governance constraints before acting on this draft.

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
