# Responsible AI Experience Plan: AI Command Center

**Exercise context:** AI-assisted design exercise only. This is not a production approval or compliance determination.

## 1. Intended Experience

The named approver experience presents options, short-term impact, no-action risk, long-term portfolio opportunity value, evidence freshness, and D1/D2/D3 authority. It supports read-only what-if comparison and requires a human to accept, edit, reject, or escalate a recommendation.

The plan covers the options-first concept, Dynamics 365 opportunity evidence, deterministic portfolio calculations, Copilot or generated explanations, Teams and Outlook preparation aids, and audit logging.

## 2. AI System Boundary and NIST Scope

### In Scope

* Retrieval or access to approved portfolio, project, opportunity, schedule, budget, resource, and relationship data.
* Deterministic calculations and scenario comparison.
* Grounded summarization or explanation of approved evidence.
* D0-D3 routing metadata and human disposition capture.
* Teams, Outlook, and Copilot-assisted preparation that links to the authoritative command-center record.

### Out of Scope

* Autonomous approval or rejection.
* Live write-back or resource reassignment by AI.
* Contract, funding, hiring, cancellation, or binding action by AI.
* D3 action execution.
* Use of unapproved client, personal, security, or confidential data.
* Use of relationship assumptions as confirmed facts.

## 3. Prohibited Uses Gate

No prohibited use was identified in the exercise concept. The intended experience is internal decision support, excludes consequential autonomous decisions, and requires human authority. This conclusion requires legal, regulatory, and organizational review before production use.

## 4. Risk Classification

Using the NIST AI RMF 1.0 default profile:

* **Safety and reliability:** Activated. Incorrect estimates, stale data, or scenario omissions could cause poor resource or portfolio decisions.
* **Rights, fairness, privacy:** Activated conditionally. CRM and portfolio data may contain sensitive relationship, employee, financial, or access-controlled information. Differential treatment or biased prioritization across projects or people may occur.
* **Security and explainability:** Activated. AI output may be unsupported or exposed through prompt injection, connector compromise, excessive access, or unclear evidence provenance.

**Suggested exercise depth:** Comprehensive because two or more indicators activate.

## 5. Potential Harms

| ID | Potential Harm | Stakeholders | NIST Characteristic | Likelihood | Impact |
|---|---|---|---|---|---|
| H-01 | An inaccurate or stale estimate changes a material portfolio decision | Approvers, project teams, finance, clients | Valid and Reliable | Medium | High |
| H-02 | CRM estimated revenue or close date is presented as confirmed outcome | Sponsor, portfolio manager, finance | Valid and Reliable; Explainable | Medium | High |
| H-03 | Automation bias causes the approver to accept a recommendation without reviewing evidence | Approvers | Explainable and Accountable | Medium | High |
| H-04 | Relationship context exposes sensitive client or employee information | Clients, employees, managers | Privacy-Enhanced | Medium | High |
| H-05 | A decision or prioritization disproportionately disadvantages projects or teams due to incomplete or biased data | Project teams, resource managers | Fair with Harmful Bias Managed | Medium | High |
| H-06 | Unsupported Copilot or Teams output spreads through email or meeting channels | Approvers, teams, governance | Explainable and Accountable | Medium | High |
| H-07 | Prompt or connector manipulation injects false evidence or instructions | Approvers, security, operations | Secure and Resilient | Medium | High |
| H-08 | Excessive access reveals portfolio or CRM information outside the user's authority | Stakeholders, executives, clients | Privacy-Enhanced; Secure | Medium | High |
| H-09 | Scenario sensitivity or non-modelled effects are omitted | Approvers, finance, program teams | Valid and Reliable | High | High |
| H-10 | An AI-produced rationale or meeting recap invents decisions or ownership | Teams, approvers, audit | Accountable and Transparent | Medium | High |
| H-11 | A human reviewer becomes fatigued by excessive alerts or repetitive evidence | Operational managers, approvers | Valid and Reliable | Medium | Medium |
| H-12 | Telemetry or audit data includes sensitive content or weakens user privacy | Users, clients, auditors | Privacy-Enhanced | Medium | Medium |

## 6. Responsible AI Requirements

### Evidence and Grounding

* Separate facts, deterministic calculations, Dynamics 365 estimates, assumptions, relationship context, Copilot inference, and sponsor judgment.
* Tag every opportunity value and close date with source, owner, stage probability, estimated revenue, lineage, as-of time, and CRM freshness.
* Calculate estimated value as pipeline stage probability multiplied by estimated revenue only as an explicitly labelled estimate.
* Recalculate or invalidate stale or incomplete evidence rather than converting missing data to zero.
* Reject unsupported claims and include a reason code when output cannot be grounded.

### Human Authority

* Preserve D0 informational, D1 operational, D2 sponsor, and D3 blocked classifications.
* Identify the named approver or delegated authority before displaying disposition controls.
* Require a rationale for accept, edit, reject, or escalate decisions.
* Disable execution and live write-back in the experience.
* Revalidate authority at disposition time rather than relying only on the initial session context.

### Decision Quality

* Always show annualized cost, one-time effort, no-action loss, expected opportunity value, and time horizon for comparable options.
* Display scenario constraints, assumptions, sensitivity, data gaps, and non-modelled effects.
* Do not present a single composite risk or value score as the sole basis for action.
* Compare at least action now, smaller interim action, defer, and no action for material decisions.

### Privacy, Security, and Access

* Apply least-privilege access to CRM, portfolio, employee, finance, and relationship attributes.
* Enforce field-level masking and role-appropriate summaries.
* Use approved integration identity and secrets management; never permit user-supplied credentials or unbounded public AI services.
* Preserve source provenance, audit history, and access logs with appropriate retention and redaction.
* Treat Teams, Outlook, meeting, and Copilot content as derived views, not the decision authority record.

### Fairness and Stakeholder Impact

* Before prioritizing projects or resources, test whether missing or biased data changes outcomes across approved cohorts or project categories.
* Record affected project, function, resource, or organizational scope; do not infer protected characteristics from this exercise.
* Provide an appeal or correction path for incorrect project data or prioritization.

### Reliability and Incident Response

* Quarantine stale or blocking-failure batches and keep the last approved snapshot available.
* Validate model, data, integration, and configuration versions for any changed result.
* Define rollback for generated briefs and failed integrations.
* Preserve evidence and containment context for unsupported output, incorrect calculations, and incident response.

## 7. Mitigation and Control Plan

| Control ID | Prevent / Detect / Respond | Control | Addresses | Coverage Target |
|---|---|---|---|---|
| C-01 | Prevent | Separate evidence classes and block unsupported output | H-02, H-03, H-06 | Full |
| C-02 | Prevent | Read-only scenario engine with no live write-back | H-01, H-09 | Full |
| C-03 | Prevent | Named D1/D2 authority check and D3 enforcement | H-03, H-10 | Full |
| C-04 | Detect | CRM and portfolio freshness, lineage, and reconciliation checks | H-01, H-02, H-09 | Partial until source SLAs exist |
| C-05 | Prevent | Least privilege, field masking, and role-based retrieval | H-04, H-08, H-12 | Partial until access model is approved |
| C-06 | Detect | Unsupported-claim, grounding, and PII-sensitive-content tests | H-04, H-06, H-07 | Partial |
| C-07 | Prevent | Approved-connector allowlist and prompt-injection filtering | H-06, H-07 | Partial |
| C-08 | Detect | Scenario sensitivity, missing-data, and non-modelled-effects warnings | H-01, H-09 | Full |
| C-09 | Detect | Fairness and outcome impact testing across approved project and resource segments | H-05 | Partial |
| C-10 | Prevent/Respond | Human rationale, correction, appeal, and audit disposition | H-03, H-10 | Full |
| C-11 | Respond | Quarantine, preserve evidence, escalate, recover, and post-review | H-01, H-06, H-07 | Partial until incident targets are approved |
| C-12 | Detect | Notification, alert, and review-burden measurement | H-11 | Partial |

## 8. Evidence Register

| Evidence ID | Threat or Control | Evidence Expected | Verification | Status |
|---|---|---|---|---|
| E-01 | C-01, C-02 | Grounding tests and no-write-back test results | Human and automated review | Gap |
| E-02 | C-03 | Named-authority RACI and authorization test cases | Governance and IAM review | Gap |
| E-03 | C-04 | CRM data contract, field lineage, refresh cadence, and reconciliation results | CRM owner and data steward review | Gap |
| E-04 | C-05 | Role matrix, access test cases, masking tests, and audit logs | Security and privacy review | Gap |
| E-05 | C-06 | Red-team prompts, PII tests, unsupported-claim tests, and grounding scores | AI assurance review | Gap |
| E-06 | C-08 | Scenario test set, sensitivity checks, and non-modelled-effects inventory | Portfolio and finance review | Gap |
| E-07 | C-09 | Approved cohort or project-category impact test plan and results | Fairness and business review | Gap |
| E-08 | C-10 | Disposition workflow, rationale, correction, appeal, and audit evidence | Governance review | Gap |
| E-09 | C-11 | Incident tabletop, rollback, preservation, and recovery validation | Operations and incident lead review | Gap |
| E-10 | C-12 | Alert and review-burden pilot results | Human factors or user research | Gap |

## 9. Tradeoffs

| Tradeoff | Proposed Exercise Disposition | Residual Risk |
|---|---|---|
| Conciseness versus transparency | Use a concise summary plus visible drill-down and evidence labels | Some users may ignore drill-down; retain evidence links and warnings |
| Freshness versus availability | Prefer approved fresh CRM evidence; clearly quarantine stale or unavailable evidence | Decision delay if a source is unusable |
| Deterministic control versus flexible explanation | AI may explain or prepare; it may not calculate or execute silently | Grounding and authority failures require rejection and review |
| Productivity versus notification burden | Add Teams or Outlook aids only after the command-center task is validated | Duplicate review, channel fatigue, or missed approvals |
| Relationship context versus privacy | Use role-authorized approved records; label relational judgment as unconfirmed | Useful context may be hidden or require extra verification |

## 10. Proposed Experience Updates

* Mark Dynamics 365 value and Expected Close Date as CRM estimates, not confirmed results.
* Add evidence-class and source labels to every option and recommendation.
* Add missing, stale, conflicting, and non-modelled-effect states.
* Add named authority and permitted-action status before disposition controls.
* Add rationale capture, source links, and audit disposition.
* Disable live write-back and D3 actions at the interaction and service layers.
* Gate Copilot, Teams, and Outlook summaries behind grounding, access, and channel-policy checks.
* Add a correction or appeal route for incorrect CRM, project, or relationship data.
* Add measurable tests for unsupported claims, stale evidence, authority bypass, PII exposure, and review burden.

## 11. Open Questions Requiring Human Review

* Which named roles own and approve CRM field mappings and freshness targets?
* Which legal, privacy, security, fairness, and data-retention rules apply to production use?
* Which project and resource categories require fairness or outcome impact testing?
* What quantitative acceptance thresholds apply to grounding, false positives, false negatives, latency, and stale data?
* How should sensitive relationship context be represented without unauthorized exposure?
* What incident severity and response targets apply?
* Which Copilot, Dynamics 365, Teams, and Outlook capabilities are licensed and authorized?

## 12. Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive Responsible AI planning tool only. It does not provide legal, regulatory, compliance, or certification advice and does not replace qualified human reviewers. Independently review all classifications, harms, controls, evidence, and mitigations before use. Outputs do not constitute legal approval, compliance certification, or regulatory sign-off.

- [ ] Reviewed and validated by a qualified human reviewer
