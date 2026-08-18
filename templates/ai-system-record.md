# AI System Record

Template for the inventory record required by INV-001. See
`framework/02-inventory-and-system-definition.md`.

**Every AI-enabled workflow gets a record.** Materiality governs the depth of
the record, not whether it exists. For a Tier 1 system, sections A, C, D, E and
J alone may be sufficient. For Tier 3 and 4, complete all sections.

For hybrid workflows, complete section C for **each** material component and
complete section F for **each** interface. Do not record a single status for a
workflow whose components differ.

---

## A. Identity

| Field | Value |
| --- | --- |
| System ID | |
| Name | |
| Business process supported | |
| Purpose (what it is for) | |
| Date recorded | |
| Record owner | |
| Last reviewed | |

## B. Business context

| Field | Value |
| --- | --- |
| Decision or activity affected | |
| Populations affected (customers, counterparties, employees) | |
| Records or systems affected | |
| Business owner | |
| Technical owner | |
| Risk owner | |

## C. Components

Repeat for each material component.

| Field | Value |
| --- | --- |
| Component ID | |
| Component name | |
| Component class | `quantitative_model` / `non_generative_ai` / `generative_ai` / `agentic_ai` / `deterministic_rule` / `retrieval_system` / `data_transformation` / `human_decision` / `external_service` / `other` |
| Governance status | `model_risk_scope` / `outside_model_risk_scope` / `institution_specific_governance` / `not_applicable` / `determination_pending` |
| Scope determination date | |
| Determination made by | |
| Receiving governance owner (if out of scope) | |
| Acceptance recorded by, date | |
| Contested? Counter-position and who advanced it | |

> INV-003: an out-of-scope status without a named receiving owner and recorded
> acceptance is an incomplete control, not a completed determination.

## D. System boundary

| Field | Value |
| --- | --- |
| Workflow start point | |
| Workflow end point | |
| Human decision points | |
| Systems of record affected | |
| External services | |
| Upstream dependencies | |
| Downstream consumers | |

## E. Authority and permissions

Record **effective** authority as configured in production, not intended
authority as described in design documents (INV-004).

| Field | Value |
| --- | --- |
| Tools invocable | |
| Systems accessible (read) | |
| Systems writable | |
| Actions initiable without human gate | |
| Actions requiring human approval | |
| Actions prohibited by policy | |
| Credential / identity mechanism | |
| Escalation path | |
| Last reconciled against production config | |
| Divergences found | |

## F. Interfaces

Repeat for each interface between components with differing governance status.

| Field | Value |
| --- | --- |
| Interface ID | |
| Components connected | |
| Data crossing the boundary | |
| Transformations applied | |
| **Interface accountable owner** | |
| **Escalation authority / tiebreaker** | |
| Upstream failure modes and downstream handling | |
| Downstream validation performed on representative inputs? | |

## G. Lifecycle identity

| Field | Value |
| --- | --- |
| Provider | |
| Model identity | |
| Model version | |
| Version identifier stable or alias? | |
| Deployment version | |
| Prompt / policy version | |
| Retrieval corpus version | |
| Embedding model and version | |
| Tool versions | |
| Evaluation suite version last run | |
| Effective date | |
| Retirement date | |
| Change owner | |

> Where the provider does not expose a stable version identifier, record that
> explicitly. Do not substitute a model family name (INV-005, MON-002).

## H. Materiality and tier

| Field | Value |
| --- | --- |
| Purpose assessment | |
| Exposure assessment | |
| Authority assessment | |
| Reversibility of permitted actions (tested?) | |
| **Assigned tier** | 1 / 2 / 3 / 4 |
| Tier rationale | |
| Human gate credited in tier? Effectiveness tested? | |
| If immaterial: conditions for becoming material, and who monitors | |
| Last re-assessed, trigger | |

## I. Status

| Field | Value |
| --- | --- |
| Validation status and date | |
| Baseline retained? Location | |
| Monitoring status | |
| Open exceptions and expiry dates | |
| Contingency documented? Tested? | |
| Disablement path documented? Tested? Time to effect | |
| Open incidents | |

## J. Change history

| Date | Change | Class (minor/material/major) | Regression run | Approved by | Scope re-determined? |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
