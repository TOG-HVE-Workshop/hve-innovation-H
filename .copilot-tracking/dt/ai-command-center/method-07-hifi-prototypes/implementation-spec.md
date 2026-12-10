# Method 7 Implementation Specification Exercise

## Functional Objective

Build a scrappy functional proof that a named approver can compare four read-only portfolio options, see D1/D2/D3 authority, and review evidence-backed short- and long-term impacts.

## Recommended Architecture Approach

* Deterministic option calculations in an approved service.
* Dynamics 365 pipeline records imported through an approved integration.
* Estimated opportunity value calculated as pipeline-stage probability multiplied by estimated revenue.
* Time horizon read from Expected Close Date.
* AI or Copilot content limited to explanation and preparation of approved evidence.
* No live write-back by default.
* Disposition recorded in the command-center audit store only after named-authority validation.

## Core States

* Loading approved snapshot.
* Snapshot stale or incomplete.
* Evidence valid and authority confirmed.
* D1 operational manager disposition required.
* D2 named sponsor approval required.
* D3 action blocked.
* Scenario read-only.
* Disposition accepted, edited, rejected, or escalated.

## Data Displays

* Annualized cost.
* One-time effort.
* No-action loss.
* Estimated opportunity value.
* Expected close date.
* Source, owner, lineage, and as-of date.
* Facts, calculations, estimates, assumptions, and human judgment separated.

## Technical Trade-Offs

| Approach | Advantage | Risk | Exercise disposition |
|---|---|---|---|
| Direct Dynamics 365 connector | Fresh pipeline evidence | Permissions and refresh complexity | Preferred for test |
| Scheduled data export | Lower runtime dependency | Stale evidence risk | Fallback test |
| AI-written brief | Fast preparation | Unsupported claims | Use only with strict grounding |

## Responsible AI Controls

* **Grounding:** Permit only approved source retrieval and reject unsupported output.
* **Reliability:** Quarantine stale or blocking-failure data and retain the last approved snapshot.
* **Authority:** Revalidate named D1/D2 approver identity at disposition and enforce D3 blocking at UI and service layers.
* **Transparency:** Record source, lineage, owner, as-of time, estimate method, assumptions, and non-modelled effects.
* **Privacy:** Apply least privilege, field masking, role-appropriate views, and sensitive-content redaction.
* **Security:** Allow only approved connectors, use managed credentials, and test prompt-injection and connector compromise paths.
* **Fairness:** Test whether missing or biased source data changes priority across approved project or resource segments.
* **Recovery:** Preserve evidence and snapshots, provide rollback, support correction or appeal, and run incident review.
* **Telemetry:** Measure grounding failures, stale-evidence encounters, authority bypass attempts, D3 blocks, review burden, and unsupported-output rejection.

## Accessibility Controls

* Use semantic structure and native controls before custom widgets or ARIA wrappers.
* Validate keyboard traversal, focus visibility and obscuration, focus return, live-region announcements, and assistive-technology names and roles.
* Use APG interaction contracts for any custom grid, combobox, disclosure, dialog, tabs, or menu behavior.
* Add 200 percent zoom, 320px reflow, and text-spacing test states to the rendered test suite.
* Verify contrast, target size, reading sequence, chart alternatives, error identification, and timeout behavior.
* Ensure options and evidence remain perceivable with the chart, source labels, and visual status cues unavailable or removed.
* Plan real-screen-reader and representative-user validation rather than treating axe results as a conformance verdict.

## Human Review

- [ ] Reviewed and validated by a qualified human reviewer
