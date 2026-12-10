# Accessibility Experience Plan: AI Command Center

**Project:** ai-command-center  
**Status:** draft for qualified human review  
**Planning mode:** exercise-only / implementation planning  
**Sources:** existing design-thinking artifacts, UX journey draft, PRD, BRD, RAI plan

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive accessibility planning tool only. It does not adjudicate WCAG, ARIA, COGA, Section 508, or EN 301 549 conformance and does not replace qualified accessibility expertise, assistive-technology testing, or legal or procurement review. Validate all requirements and evidence against the target release, real users, and applicable jurisdictional obligations.

- [ ] Reviewed and validated by a qualified human reviewer

## 1. Scope and Surfaces

### Delivery Surfaces

| Surface | Route or component | Interaction states | Ownership |
|---|---|---|---|
| web | Portfolio overview | default, focus, loading, error, empty | Project owns |
| web | Decision-option comparison | default, selected, expanded, stale, error | Project owns |
| web | Evidence and scenario drill-down | closed, open, focused, updated, empty | Project owns |
| web | Authority and disposition panel | default, D1, D2, D3 blocked, submitted, corrected | Project owns |
| web | Data refresh and recovery states | loading, success, quarantined, stale, failed | Project owns |
| web | Microsoft 365-derived briefing preview | loading, reviewed, corrected, rejected | Project owns; external content is rendered by project UI |
| documents | Exported portfolio or decision report | open, paginated, print, export failure | Project owns |
| desktop? | In-scope only if the final product includes a desktop shell | TBD | Upstream dependency or project ownership TBD |
| mobile? | In-scope only if the final product includes mobile delivery | TBD | TBD |

### Audience and User Needs

No specific disability or demographic cohort is confirmed by the supplied evidence. The exercise should support general user needs implied by the content and workflow:

* Keyboard and screen-reader users need to understand every option, impact, evidence source, authority state, and permitted action.
* Users who rely on clear language and predictable structure need a consistent hierarchy and plain explanations of cost, risk, uncertainty, and expected value.
| Users who need to control interaction speed need no unexpected movement, no time pressure to complete disposition, and sufficient notice before any timeout.
* Users with low vision or limited color perception need meaningful text and shape cues in addition to color.
* Users with limited memory or attention need a focused step sequence, visible progress, persistent context, and clear recovery.
* Users using zoom or reflow need all options and evidence controls to remain usable at narrow widths and enlarged text.

These needs are planning hypotheses, not evidence of an affected cohort. Validate them with representative users.

## 2. Framework Selection

Exercise-only recommended baseline:

* **WCAG 2.2 AA:** enabled; target for the web and document experience.
* **ARIA APG:** enabled; target for options, disclosures, dialogs, status updates, and any tabs or menus.
* **COGA:** enabled; cognitive-load controls complement WCAG and inform user needs.
* **Section 508:** disabled pending an approved procurement or U.S. delivery obligation.
* **EN 301 549:** disabled pending an approved European-market or public-procurement obligation.

The selected target is an exercise baseline, not a conformance claim.

## 3. User Needs

1. **Understand the choice:** As a named approver, I need each permitted option, its short-term impact, no-action risk, long-term estimate, and evidence state, so I can compare choices without first assembling scattered context.
2. **Know my authority:** As an authorized decision maker, I need a clear D1/D2/D3 state and permitted actions, so I do not attempt or imply an action outside my authority.
3. **Judge evidence quality:** As an approver or analyst, I need source, freshness, confidence, assumptions, and non-modelled effects, so I do not mistake estimates or relationship context for confirmed facts.
4. **Complete actions by keyboard:** As a keyboard or assistive-technology user, I need predictable focus, operable controls, and clear announcements, so I can inspect, compare, and disposition a decision independently.
5. **Avoid information overload:** As a decision maker, I need concise option summaries with progressive disclosure, so I can see key facts first and inspect detail only when needed.
6. **Avoid mistaken submission:** As an authorized user, I need clear review, confirmation, undo or edit opportunity where permitted, and visible consequences, so an irreversible or sensitive action is not triggered accidentally.
7. **Recover safely:** As a project or portfolio manager, I need stale, missing, quarantined, and failed states explained in plain language, so I know whether to wait, correct source data, or escalate.

## 4. Proposed Accessibility Requirements

### Perceivable

* Use text and non-color cues for option status, authority, evidence state, risk, and recommendations.
* Provide descriptive text alternatives or accessible summaries for charts, diagrams, or visual portfolio indicators.
* Meet text, control, and state contrast requirements on every theme and state.
* Support text resize, reflow to narrow viewports, and increased text spacing without loss or clipping.
* Preserve a meaningful reading and focus order for cards, evidence tables, action panels, and live updates.
* Do not use color alone to communicate stale, missing, conflicting, high-risk, or blocked states.

### Operable

* Make every control operable through keyboard alone; do not use drag-only or hover-only interactions.
* Maintain visible focus with a two-dimensional contrast target; do not remove or obscure focus indicators.
* Use logical focus order and return focus to a stable control after closing a dialog or evidence drawer.
* Preserve standard APG keyboard behavior for any grid, combobox, disclosure, dialog, tabs, or menu pattern.
* Do not trap focus and ensure Escape, Tab, arrow-key, and activation behavior matches the pattern contract.
* Avoid unexpected live-region announcements during unrelated updates.
* Provide pause or suppression controls for any animated or auto-updating portfolio content.
* Avoid arbitrary short timeouts for review and disposition; warn and allow extension or re-authentication when a timeout is necessary.
* Ensure target size is sufficient and no essential control depends on precise pointer use.

### Understandable

* Give the portfolio overview, decision view, and evidence drill-down descriptive titles and purpose summaries.
* Use consistent labels for action now, interim action, defer, no action, accept, edit, reject, and escalate.
* Explain values and units, calculation methods, time horizons, and no-action loss in plain language.
* Label estimates as estimates, not confirmed outcomes.
* Group options and evidence into predictable sections; show only the most important information first and provide progressive detail.
* Keep validation, stale-data, permission, and disposition messages close to the action that caused them.
* State what happened, why it happened, and which next action is permitted after a submission or failed refresh.
* Avoid unexplained acronyms and unexplained AI terminology.

### Robust

* Use semantic HTML and platform accessibility APIs rather than custom ARIA when native controls can express the behavior.
* Apply valid ARIA roles, names, states, and relationships only where native semantics are insufficient.
* Announce submitted, stale, error, loading, and authority changes according to impact; use live regions sparingly.
* Ensure Copilot, Teams, and Outlook content has the same source, evidence, and authority labels as the primary experience.
* Ensure exported reports retain headings, tables, reading order, and alternative text.

### COGA-Oriented Controls

* Use familiar layouts and consistent visual hierarchy across portfolio, evidence, scenario, and disposition surfaces.
* Keep the primary choice visible and make the action relationship clear before detail panels open.
* Use short labels and direct verbs, but preserve enough context to avoid ambiguous abbreviations.
* Present four or fewer primary options first; use grouped secondary detail for more complex choices.
* Avoid requiring users to remember data between screens or drawers.
* Provide a clear return path and preserve context after drill-down or error recovery.
* Summarize key tradeoffs in one consistent format across views and channels.

## 5. Standards Mapping and Evidence Methods

| Area | WCAG/APG focus | Adequate verification |
|---|---|---|
| Option cards and status cues | 1.3.1, 1.4.1, 1.4.3, 1.4.11 | Static scan plus interaction and visual-state review |
| Disclosures and evidence drill-down | 1.3.1, 2.1.1, 2.4.3, 4.1.2 | Keyboard interaction probe and accessibility-tree check |
| Dialog or approval panel | 1.3.1, 2.1.2, 2.4.3, 4.1.2, 4.1.3 | Keyboard probe, focus return check, live-region review, manual AT pass |
| Option selection and actions | 2.1.1, 2.4.3, 2.4.7, 2.5.3, 3.3.2 | Keyboard and name-in-label review; manual AT verification |
| Loading and evidence updates | 4.1.3, 2.2.2 | Live-region or accessibility-tree assertion and manual AT pass |
| Charts or visual summaries | 1.1.1, 1.3.1, 1.4.1 | Text alternative and data table/manual review |
| Zoom and reflow | 1.4.4, 1.4.10, 1.4.12 | Rendered probe at 200 percent, 320px reflow, and text-spacing states |
| Page structure and titles | 1.3.1, 2.4.2, 2.4.6, 1.3.2 | Static structure scan plus manual reading-order review |
| Exported reports | 1.1.1, 1.3.1, 1.3.2, 2.4.2 | Human document review and exported-format test |

Static axe or DOM results inform but do not alone close interaction, announcement, or adaptive-rendering controls. Real assistive-technology evidence requires a qualified manual pass or configured real-AT evidence through the repository runbook.

## 6. Plan Risks

**Recommended assessment tier:** Comprehensive.

Reasons:

* The experience includes AI-generated summaries, recommendations, and possible Copilot, Teams, and Outlook surfaces.
* It uses potentially complex option cards, drawers, dialogs, live updates, and charts.
* Authority and disposition actions have high consequence if controls are unclear or bypassable.
* Static checks cannot decide keyboard, screen-reader announcement, and adaptive-rendering behaviors.
* A qualified human accessibility review has not occurred.

Residual risks include:

* Unapproved framework or conformance obligation.
* Unknown target devices and assistive technology stacks.
* Unknown named user populations and use environments.
* Data and chart semantics not yet available for accessible alternatives.
* No product implementation exists for runtime verification.

Escalations:

* **RAI Planner:** required because AI-generated surfaces are in scope.
* **COGA blocking controls:** required because cognitive-load and decision-comparison concerns are in scope.
* **SSSC/EAA/VPAT:** raise only if VPAT or EAA procurement evidence becomes an explicit requirement.

## 7. Implementation Follow-Up Questions

Ask these only if the answer is not already established in the repository:

1. Which surface will ship first: web, Microsoft 365 integration, mobile, desktop, or document export?
2. Which regulatory, contractual, or procurement accessibility obligation applies, and by which date?
3. Which WCAG conformance level is the production target: A, AA, AAA, or another approved level?
4. Which browser, operating system, screen reader, and magnification combinations are supported?
5. What is the target viewport and at what zoom, reflow, and text-spacing states must the experience remain usable?
6. Which controls are native components, custom widgets, Dynamics 365 embeds, or upstream dependencies whose accessibility contract differs?
7. Which options and evidence updates are announced immediately, which require user activation, and where should announcements be suppressed?
8. How should a user return from evidence drill-down to the exact option and focus location?
9. What is the explicit D1/D2/D3 authority matrix and how does each surface prevent actions outside it?
10. What happens when a CRM estimate, a portfolio calculation, or an AI summary is stale, missing, conflicting, or unsupported?
11. Are any charts or diagrams essential; what tables or text alternatives are required?
12. Is an exported document in scope, and who owns tagging and reading order?
13. What training or communication is required for approvers to understand estimate labels and uncertainty?
14. Which users are available for keyboard, screen-reader, zoom/reflow, and cognitive-load validation?

## 8. Draft Updates

Update the UX journey and concept artifacts with:

* An accessibility and inclusive-use section that names planned needs without inventing disabled cohorts.
* A requirement that option, evidence, and authority information remain available by keyboard and assistive technology.
* A requirement that estimates and uncertain data be labelled independently of outcome actions.
* A requirement that focus returns predictably after evidence drawer, dialog, or error recovery closes.
* A requirement that stale, missing, conflicting, and blocked states expose text and state semantics rather than relying on color.
* A requirement that Microsoft 365-derived content is not the authority record and does not bypass keyboard, screen-reader, or decision controls.
* A requirement that a representative AT, keyboard, zoom/reflow, and cognitive-load test suite runs before accessibility acceptance.

## 9. Evidence Register Seed

| Evidence ID | Surface | Framework | Criterion or pattern | Status | Winning method | Adequacy |
|---|---|---|---|---|---|---|
| EV-A11Y-001 | web | wcag-22 | 1.3.1 | pending | not yet assigned | pending |
| EV-A11Y-002 | web | wcag-22 | 2.1.1 | pending | keyboard interaction probe | informs |
| EV-A11Y-003 | web | wcag-22 | 2.4.3 | pending | keyboard interaction probe | informs |
| EV-A11Y-004 | web | wcag-22 | 4.1.2 | pending | accessibility-tree or manual AT pass | informs |
| EV-A11Y-005 | web | wcag-22 | 4.1.3 | pending | live-region probe or manual AT pass | informs |
| EV-A11Y-006 | web | wcag-22 | 1.4.10 | pending | reflow probe | informs |
| EV-A11Y-007 | web | wcag-22 | 1.4.11 | pending | contrast or non-text contrast probe | decides for machine-visible cases |
| EV-A11Y-008 | web | wcag-22 | 2.2.1 | pending | manual timing and timeout review | informs |
| EV-A11Y-009 | web | wcag-22 | 3.3.1 / 3.3.3 | pending | manual task and form validation review | informs |
| EV-A11Y-010 | documents | wcag-22 | 1.1.1 / 1.3.1 | pending | human document review | decides only with qualified method |
| EV-A11Y-011 | web | aria-apg | option/selection widgets | pending | keyboard and accessibility-tree pass | informs |
| EV-A11Y-012 | web | coga | clear purpose, clear steps, familiar hierarchy | pending | representative-user review and task analysis | informs |

## 10. Work-Item Seeds

* Define accessibility acceptance criteria for the options-first named-approver view.
* Add keyboard, focus, live-region, and assistive-technology states to the implementation test plan.
* Add zoom, reflow, text spacing, contrast, and target-size regression checks.
* Define accessible chart and data-table fallbacks for portfolio risk views.
* Define accessible stale, missing, conflicting, error, loading, and blocked states.
* Add accessible focus and confirmation behavior to evidence drawers and D1/D2/D3 disposition panels.
* Add accessibility validation for Copilot, Teams, Outlook, and exported document surfaces.
* Establish a qualified-human testing plan for WCAG, AT, COGA, and document output.

## 11. Human Review Checklist

- [ ] Confirm delivery surfaces and assistive-technology scope.
- [ ] Confirm applicable framework and conformance obligations.
- [ ] Confirm D1/D2/D3 authority and keyboard interaction model.
- [ ] Confirm evidence and chart alternatives.
- [ ] Confirm timeout and re-authentication behavior.
- [ ] Confirm representative-user validation plan.
- [ ] Confirm implementation owners and test evidence.

## 12. Unresolved Decisions

* Applicable legal or contractual conformance obligation.
* Target browsers, operating systems, assistive technologies, and viewport states.
* Final surface inventory and upstream ownership.
* Real data and chart semantics.
* D1/D2/D3 focus and notification behavior.
* Export and document accessibility ownership.
* Microsoft 365 integration availability and accessible behavior.
