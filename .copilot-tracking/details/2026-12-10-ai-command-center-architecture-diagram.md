<!-- markdownlint-disable-file -->
---
title: AI Command Center MVP Architecture Diagram
description: Planned logical C4 views of the AI Command Center MVP and its documented, assumed, and unresolved flows
date: 2026-12-10
status: Draft for human review
related_documents:
  - ../research/workshop-input/session-context.md
  - ../plans/2026-12-10/ai-command-center-mvp-plan.md
  - ../brd-sessions/ai-command-center-brd.md
  - ../prd-sessions/ai-command-center-prd.md
  - ../dt/ai-command-center/method-07-hifi-prototypes/implementation-spec.md
  - ./2026-12-10-ai-command-center-architecture-notes.md
---

## Scope and Evidence

These are planned logical C4 views of the schedule-risk MVP, not diagrams of a deployed system. The workshop session context identifies the business use case and evidence boundary; the implementation plan narrows MVP delivery to one approved source, one risk-review job, and human disposition. The selected risk for this diagram is project schedule risk, as confirmed for this task.

The approved source, its owner, connector, identity provider, model endpoint, deployable split, and persistence technology remain undecided. Labels and notes mark these as assumptions or TBD rather than selecting technologies. Microsoft 365 is shown only as an optional assumption; no integration contract or runtime flow is approved. No network, subscription, or deployment boundary is drawn because the source artifacts do not establish one.

## C4 Legend

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart LR
    person_legend(["`**Name**
*[Person]*
Description`"])
    sys_legend["`**Name**
*[Software System]*
Description`"]
    ctr_legend("`**Name**
*[Container]*
Description`")
    cmp_legend["`**Name**
*[Component]*
Description`"]
    ext_legend["`**Name**
*[External System]*
Description`"]
    ext_legend_store[("`**Name**
*[External Data Store]*
Description`")]
    infra_legend["`**Name**
*[Infrastructure Node]*
Description`"]

    subgraph deploy_legend["`**Parent Name** *[Deployment Node]*`"]
        subgraph deploy_nested_legend["`**Nested Name**
*[Deployment Node]*`"]
            ctr_legend_i("`**Name**
*[Container Instance]*
Description`")
        end
    end

    subgraph bnd_legend["`**Name**
*[Software System]*`"]
        ctr_legend_store[("`**Name**
*[Internal Data Store]*
Description`")]
    end

    %% Layout only: chains the entries into a single row
    person_legend ~~~ sys_legend
    sys_legend ~~~ ctr_legend
    ctr_legend ~~~ cmp_legend
    cmp_legend ~~~ ext_legend
    ext_legend ~~~ ext_legend_store
    ext_legend_store ~~~ infra_legend
    infra_legend ~~~ deploy_legend
    deploy_legend ~~~ bnd_legend

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef infrastructure fill:#b0c4de,stroke:#7b899b,color:#000000

    class person_legend person
    class sys_legend system
    class ctr_legend,ctr_legend_i,ctr_legend_store container
    class cmp_legend component
    class ext_legend,ext_legend_store external
    class infra_legend infrastructure

    style deploy_legend fill:none,stroke:#2e6295,color:#2e6295
    style deploy_nested_legend fill:none,stroke:#2e6295,color:#2e6295
    style bnd_legend fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

Legend labels and shapes follow the C4 Mermaid renderer convention. Solid arrows show documented planned flows; dashed arrows show the optional Microsoft 365 assumption. Longer arrow stems control layout and do not imply additional network hops or protocols.

## Level 1: System Context

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_portfolio_manager(["`**Portfolio or Project Manager**
*[Person]*
Reviews and dispositions an approved risk`"])
        person_data_steward(["`**Data Owner or Steward**
*[Person]*
Approves source purpose and refresh`"])
        ext_project_schedule_source["`**Approved Project Schedule Source**
*[External System]*
Placeholder; exact source, owner, and connector TBD`"]
    end

    subgraph layout_center[" "]
        sys_ai_command_center["`**AI Command Center MVP**
*[Software System]*
Prepares grounded schedule-risk recommendations for human disposition`"]
    end

    subgraph layout_bottom[" "]
        ext_org_identity_provider["`**Organization Identity Provider**
*[External System]*
Provider and authentication flow TBD; Entra ID is proposed`"]
        ext_foundation_model_service["`**Foundation Model Service**
*[External System]*
Provider TBD; Azure OpenAI is proposed`"]
        ext_microsoft_365_surface["`**Microsoft 365 Surface**
*[External System]*
Optional assumption; integration is not approved`"]
    end

    person_portfolio_manager --->|"`reviews an approved schedule risk`"| sys_ai_command_center
    person_data_steward --->|"`onboards or refreshes approved schedule evidence`"| sys_ai_command_center
    ext_project_schedule_source --->|"`provides an approved schedule snapshot (connector TBD)`"| sys_ai_command_center
    sys_ai_command_center ---->|"`checks caller and approver identity with (provider and flow TBD)`"| ext_org_identity_provider
    sys_ai_command_center ---->|"`requests grounded recommendation drafting from (provider TBD)`"| ext_foundation_model_service
    sys_ai_command_center -.->|"`may provide a reviewed briefing or link (assumption; integration TBD)`"| ext_microsoft_365_surface

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class person_portfolio_manager,person_data_steward person
    class sys_ai_command_center system
    class ext_project_schedule_source,ext_org_identity_provider,ext_foundation_model_service,ext_microsoft_365_surface external

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
```

## Level 2: Containers

The application and its store are logical containers inside the product boundary. Their deployment arrangement, runtime, database technology, and operational ownership are not confirmed.

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_portfolio_manager(["`**Portfolio or Project Manager**
*[Person]*
Reviews and dispositions an approved risk`"])
        person_data_steward(["`**Data Owner or Steward**
*[Person]*
Approves source purpose and refresh`"])
        ext_project_schedule_source["`**Approved Project Schedule Source**
*[External System]*
Placeholder; exact source, owner, and connector TBD`"]
    end

    subgraph layout_center[" "]
        subgraph sys_ai_command_center["`**AI Command Center MVP**
*[Software System]*`"]
            ctr_command_center_app("`**AI Command Center Application**
*[Container]*
Logical application; runtime and deployable split TBD`")
            ctr_snapshot_decision_store[("`**Snapshot and Decision Store**
*[Container]*
Stores approved snapshots and decision records; technology TBD`")]
        end
    end

    subgraph layout_bottom[" "]
        ext_org_identity_provider["`**Organization Identity Provider**
*[External System]*
Provider and authentication flow TBD; Entra ID is proposed`"]
        ext_foundation_model_service["`**Foundation Model Service**
*[External System]*
Provider TBD; Azure OpenAI is proposed`"]
        ext_microsoft_365_surface["`**Microsoft 365 Surface**
*[External System]*
Optional assumption; integration is not approved`"]
    end

    person_portfolio_manager --->|"`uses to review and disposition a risk`"| ctr_command_center_app
    person_data_steward --->|"`submits source approval or refresh details`"| ctr_command_center_app
    ext_project_schedule_source --->|"`provides an approved schedule snapshot (connector TBD)`"| ctr_command_center_app
    ctr_command_center_app -->|"`reads and writes approved snapshots and decision records`"| ctr_snapshot_decision_store
    ctr_command_center_app ---->|"`checks caller and approver identity with (provider and flow TBD)`"| ext_org_identity_provider
    ctr_command_center_app ---->|"`requests grounded recommendation drafting from (provider TBD)`"| ext_foundation_model_service
    ctr_command_center_app -.->|"`may provide a reviewed briefing or link (assumption; integration TBD)`"| ext_microsoft_365_surface

    %% Layout only: places optional dependencies below the internal containers.
    ctr_snapshot_decision_store ~~~ ext_microsoft_365_surface

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class person_portfolio_manager,person_data_steward person
    class ctr_command_center_app,ctr_snapshot_decision_store container
    class ext_project_schedule_source,ext_org_identity_provider,ext_foundation_model_service,ext_microsoft_365_surface external

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
    style sys_ai_command_center fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Level 3: Application Components

The component view expands only the logical application container. It keeps deterministic calculations separate from AI drafting, validates recommendations against approved evidence, and records human dispositions. The repository component groups the documented snapshot and decision-record persistence responsibility; its implementation is TBD.

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_portfolio_manager(["`**Portfolio or Project Manager**
*[Person]*
Reviews and dispositions an approved risk`"])
        person_data_steward(["`**Data Owner or Steward**
*[Person]*
Approves source purpose and refresh`"])
        ext_project_schedule_source["`**Approved Project Schedule Source**
*[External System]*
Placeholder; exact source, owner, and connector TBD`"]
    end

    subgraph layout_center[" "]
        subgraph ctr_command_center_app["`**AI Command Center Application**
*[Container]*`"]
            cmp_portfolio_review_experience["`**Portfolio Review Experience**
*[Component]*
Shows evidence, uncertainty, and disposition states`"]
            cmp_source_contract_intake["`**Source Contract and Snapshot Intake**
*[Component: P01]*
Validates approved schedule snapshots and quarantines blocking failures`"]
            cmp_permission_aware_retrieval["`**Permission-Aware Retrieval**
*[Component: P01]*
Returns only evidence authorized for the caller`"]
            cmp_deterministic_risk_engine["`**Deterministic Risk Engine**
*[Component: P02]*
Applies versioned schedule-risk rules`"]
            cmp_grounded_recommendation_generator["`**Grounded Recommendation Generator**
*[Component: P02]*
Drafts recommendations from approved evidence and calculations`"]
            cmp_grounding_validator["`**Grounding Validator**
*[Component: P02]*
Rejects unsupported or out-of-authority claims`"]
            cmp_disposition_router["`**Disposition Router**
*[Component: P03]*
Routes D0-D3 and blocks D3 execution`"]
            cmp_decision_audit_recorder["`**Decision and Audit Recorder**
*[Component: P03]*
Records reviewer, rationale, evidence version, and disposition`"]
            cmp_snapshot_decision_persistence["`**Snapshot and Decision Persistence**
*[Component]*
Reads approved snapshots and writes snapshots and decision records`"]
        end
    end

    subgraph layout_bottom[" "]
        ctr_snapshot_decision_store[("`**Snapshot and Decision Store**
*[Container]*
Stores approved snapshots and decision records; technology TBD`")]
        ext_org_identity_provider["`**Organization Identity Provider**
*[External System]*
Provider and authentication flow TBD; Entra ID is proposed`"]
        ext_foundation_model_service["`**Foundation Model Service**
*[External System]*
Provider TBD; Azure OpenAI is proposed`"]
        ext_microsoft_365_surface["`**Microsoft 365 Surface**
*[External System]*
Optional assumption; integration is not approved`"]
    end

    person_portfolio_manager ---->|"`reviews evidence and submits a disposition through`"| cmp_portfolio_review_experience
    person_data_steward ---->|"`submits source approval or refresh details through`"| cmp_source_contract_intake
    ext_project_schedule_source ---->|"`provides an approved schedule snapshot (connector TBD)`"| cmp_source_contract_intake
    cmp_source_contract_intake -->|"`persists accepted snapshots and quarantine state through`"| cmp_snapshot_decision_persistence
    cmp_portfolio_review_experience -->|"`requests an authorized risk review from`"| cmp_permission_aware_retrieval
    cmp_portfolio_review_experience -->|"`submits a proposed disposition to`"| cmp_disposition_router
    cmp_permission_aware_retrieval -->|"`reads approved snapshots through`"| cmp_snapshot_decision_persistence
    cmp_permission_aware_retrieval -------->|"`checks caller permissions with (provider and flow TBD)`"| ext_org_identity_provider
    cmp_permission_aware_retrieval -->|"`supplies authorized facts and citations to`"| cmp_grounded_recommendation_generator
    cmp_permission_aware_retrieval -->|"`supplies approved inputs to`"| cmp_deterministic_risk_engine
    cmp_deterministic_risk_engine -->|"`provides versioned calculation evidence to`"| cmp_grounded_recommendation_generator
    cmp_grounded_recommendation_generator ------>|"`requests grounded drafting from (provider TBD)`"| ext_foundation_model_service
    cmp_grounded_recommendation_generator -->|"`submits a draft for evidence validation to`"| cmp_grounding_validator
    cmp_grounding_validator -->|"`passes a validated draft or failure state to`"| cmp_disposition_router
    cmp_disposition_router ---->|"`revalidates approver identity with (provider and flow TBD)`"| ext_org_identity_provider
    cmp_disposition_router -->|"`records the disposition through`"| cmp_decision_audit_recorder
    cmp_decision_audit_recorder -->|"`persists decision and audit records through`"| cmp_snapshot_decision_persistence
    cmp_snapshot_decision_persistence -->|"`reads and writes approved snapshots and decision records`"| ctr_snapshot_decision_store
    cmp_portfolio_review_experience --------->|"`may provide a reviewed briefing or link (assumption; integration TBD)`"| ext_microsoft_365_surface

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class person_portfolio_manager,person_data_steward person
    class ctr_snapshot_decision_store container
    class cmp_portfolio_review_experience,cmp_source_contract_intake,cmp_permission_aware_retrieval,cmp_deterministic_risk_engine,cmp_grounded_recommendation_generator,cmp_grounding_validator,cmp_disposition_router,cmp_decision_audit_recorder,cmp_snapshot_decision_persistence component
    class ext_project_schedule_source,ext_org_identity_provider,ext_foundation_model_service,ext_microsoft_365_surface external

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
    style ctr_command_center_app fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Boundaries and Assumptions

| Area | Representation | Evidence status |
|---|---|---|
| Product boundary | AI Command Center MVP and its logical application/store | Planned system boundary; deployed ownership is not yet verified |
| Source boundary | Approved project schedule source outside the product | Source is required; exact system, owner, connector, and data contract remain TBD |
| Identity boundary | Organization identity provider outside the product | Least-privilege checks are required; Entra ID is a recommendation, not a confirmed integration |
| Model boundary | Foundation model service outside the product | Grounded recommendation generation is planned; provider and request contract remain TBD |
| Microsoft 365 | Optional surface with a dashed assumed relationship | Candidate briefing/workflow touchpoint only; integration and direction require validation |
| Storage | Snapshot and decision store inside the product boundary | Versioned snapshots and audit records are required; persistence technology and operational deployment are undecided |
| Network and deployment | Not drawn | No confirmed VNet, private-endpoint, subscription, region, or deployment topology is present in the selected design evidence |

No write-back from the MVP to the schedule source is shown; the plan and requirements prohibit production write-back by default. P04 pilot and P05 publication readiness are not depicted as runtime components because they are release activities, not confirmed application integrations.

## Source References

* [Workshop session context](../research/workshop-input/session-context.md)
* [Implementation plan](../plans/2026-12-10/ai-command-center-mvp-plan.md)
* [Business requirements](../brd-sessions/ai-command-center-brd.md)
* [Product requirements](../prd-sessions/ai-command-center-prd.md)
* [Method 7 experience and implementation draft](../dt/ai-command-center/method-07-hifi-prototypes/implementation-spec.md)
* [Architecture design notes](./2026-12-10-ai-command-center-architecture-notes.md)

Notation follows C4 model concepts (Simon Brown, CC BY 4.0) and Mermaid flowchart syntax (MIT); the design content is based on the referenced project artifacts.
