# Method 5 Concept Selection

## Primary Concept

**Options First Decision**

Purpose: Help an authorized decision maker compare permitted portfolio choices quickly while seeing short-term cost, no-action risk, long-term value, evidence state, and approval authority.

Validation target:

* Can a representative named approver identify the options and the correct authority within 30 seconds?
* Can the approver distinguish short-term impact, long-term estimate, and no-action risk?
* Can the approver see which outputs are permitted without inferring that an action occurred?

## Supporting Concept

**Evidence Aware Tradeoff** provides drill-down for CRM value, calculation basis, assumptions, and source freshness.

## Responsible AI Requirements

* Label Dynamics 365 weighted opportunity value and Expected Close Date as estimates, not confirmed outcomes.
* Separate approved facts, deterministic calculations, CRM estimates, assumptions, relationship context, and human judgment.
* Keep D1/D2 authority and D3 blocking visible before disposition controls.
* Require an evidence-linked rationale for accept, edit, reject, or escalate actions.
* Disable live write-back and show the scenario as read-only.
* Reject unsupported AI claims and preserve audit provenance.
* Apply role-based access and avoid exposing sensitive CRM or relationship information.
* Include stale, missing, conflicting, and non-modelled-effect states rather than representing unknowns as zero.

## Accessibility Requirements

* Give every option, impact, evidence state, and disposition control a clear accessible name and reading order.
* Ensure options can be inspected and actions completed by keyboard alone.
* Preserve visible focus and return focus to the initiating option or control after detail panels and dialogs close.
* Do not use color alone for status, selected state, authority, stale data, or D3 blocking.
* Make estimates and uncertainties understandable in plain language and accessible text, not only chart features.
* Preserve usability at enlarged text, 320px reflow, and 200 percent zoom.
* Announce loading, stale, updated, and blocked states without unexpected or repetitive live-region interruptions.
* Make charts and visual summaries available as text or data alternatives.
* Avoid short timeouts for reviewing or dispositioning decisions; provide an extension or re-authentication path when necessary.

## Human Review

- [ ] Reviewed and validated by a qualified human reviewer
