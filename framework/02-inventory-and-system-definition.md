# 02 — Inventory and System Definition

**Framework section 2 of 8**
**Status:** Revised draft for Gate 2 review
**Sources verified:** 17 August 2026

---

## 1. Why this matters

A governance framework cannot control what an institution cannot identify.

For traditional model risk management the inventory object is comparatively stable. A model has a defined purpose, inputs, methodology, outputs, owner, validation status, and lifecycle. Generative and agentic systems make that unit of inventory less obvious.

A single AI-enabled workflow may contain a foundation model, a retrieval system, a prompt or policy layer, deterministic business rules, external tools, quantitative models, human decision points, and writes to systems of record. Treating all of that as one "AI model" obscures which component is responsible for which behaviour. Treating each component as an isolated technology obscures the workflow-level risk.

The inventory therefore needs to represent both the **components** from which an AI-enabled system is constructed and the **workflow** in which those components operate.

The objective is not a second model inventory under a different name. It is a governance record that makes scope, ownership, dependencies, authority, and evidence inspectable.

### Inventory is universal; materiality governs depth

Section 01 established that scope determines which governance framework applies and materiality determines how much control a system warrants, in that order. That ordering has a direct consequence for inventory that is easy to invert.

**Every AI-enabled workflow gets a record. Materiality determines how deep the record goes, never whether it exists.**

Inverting this — recording only workflows already assessed as material — produces an inventory that cannot tell you what you failed to assess. A system that nobody evaluated for materiality is indistinguishable from a system that does not exist. The inventory becomes a record of governance already performed rather than a record of systems in operation, which is the opposite of its purpose.

A minimal record for a low-materiality system may be short: identity, purpose, owner, component classification, governance status, and permissions. The depth scales with materiality under Section 03. The existence of the record does not.

---

## 2. Current authoritative position

> **SOURCE**

The revised guidance defines a model as a complex quantitative method, system, or approach applying statistical, economic, or financial theories to process input data into quantitative estimates. It excludes simple arithmetic calculations, such as those found within spreadsheets, and deterministic rule-based processes and software where no statistical, economic, or financial theories underpin their design or use.

A footnote to that definition states that generative AI and agentic AI models are novel and rapidly evolving and are therefore not within the scope of the guidance. The same footnote states that a banking organization's risk management and governance practices should guide the determination of appropriate governance and controls for tools, processes, or systems not covered by the document, and that the principles described in the guidance apply to traditional statistical and quantitative models and to non-generative, non-agentic AI models.

On inventory specifically, the guidance observes that maintaining a comprehensive set of information for models under development or in use is common industry practice, that the level of information in an inventory may vary to reflect differing model complexity and overall model usage, and that an effective inventory includes sufficient information to understand model risks so as to support model risk management at both the individual and aggregate levels.

The guidance also states that model risk management practices should be tailored to the banking organization's model risk profile and the size and complexity of its operations.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Primary-source implication for inventory

The guidance establishes a model boundary and describes inventory expectations for models within it. It does not prescribe an inventory schema for generative or agentic AI systems outside that boundary. Determining what constitutes a governable system record for those technologies is left to the institution.

---

## 3. Boundary and gap

> **INTERPRETATION**

The central inventory failure is using a single classification field for an architecture containing components with different governance statuses.

Consider:

```text
Document
   ↓
Generative extractor
   ↓
Quantitative scorecard
   ↓
Decision
   ↓
System of record
```

A single status such as `AI system: out of scope` loses information that matters.

Consistent with Section 01: the quantitative scorecard may independently satisfy the model definition in the revised guidance. The generative extractor does not thereby become an in-scope model merely because it supplies an input to that scorecard. The workflow connecting them nevertheless creates an interface requiring governance that neither component-level determination supplies.

This is the framework's design choice, not an agency determination. An institution may reach a different conclusion after applying its own legal, compliance, risk, and supervisory interpretation, and where it does, the institution's reading governs its inventory.

The inventory therefore requires **component-level records plus a workflow-level record**.

### The three-record rule for hybrid systems

For a hybrid system containing both an AI component outside the model risk guidance and a quantitative model that independently meets the model definition, the minimum inventory representation is three linked records:

| Record | Purpose |
| --- | --- |
| **Component record — generative or agentic component** | Identify the excluded AI component, provider, version, function, permissions, dependencies, and governance owner |
| **Component record — quantitative model** | Preserve the quantitative model's existing model risk identity, scope status, owner, validation status, and applicable controls |
| **Workflow and interface record** | Document how the components interact, what data crosses the boundary, what transformations occur, what can fail, who owns the interface, and what happens when either component changes |

The framework's position is that these are never collapsed into a single hybrid record: the separation exists so that changing one component cannot silently change the identity, validation status, or ownership of another.

### Interface accountability

> **PROPOSED CONTROL**

A hybrid workflow should use a **shared responsibility, single-point accountability** model.

Each component owner remains accountable for risks and controls within their own domain. The interface between components must nevertheless have one explicitly designated accountable owner with sufficient authority to coordinate the boundary.

| Responsibility | Accountable party |
| --- | --- |
| Generative or agentic component behaviour | AI system owner |
| Quantitative model methodology, validation, and performance | Quantitative model owner |
| Cross-component interface | Named interface accountable owner |
| Unresolved ownership or governance dispute | Named escalation authority |

The interface owner is responsible for maintaining the interface record, documenting the data crossing the boundary and the transformations applied, identifying dependencies, coordinating cross-component change impact assessment, ensuring that monitoring and evidence span the boundary, and escalating unresolved issues.

Accountability is matched by documented decision rights. The interface owner holds authority to escalate unresolved component-level findings to the named escalation authority, and to restrict or prevent production use of the workflow where material interface risk remains unaddressed. Without these rights the designation is a record rather than a control, and the predictable outcome is an interface owner who identifies a material issue that both component owners can decline to own.

The interface owner does **not** inherit responsibility for either underlying component. This distinction matters: assigning the interface to a component owner creates accountability that exceeds authority, since neither component owner controls the other side.

Equally, the model should not be described as joint accountability. Two equally accountable owners reliably becomes no finally accountable owner, which is the failure the interface record exists to prevent. A named escalation authority should be identified before production use, so that an unresolved dispute cannot itself become the governance gap.

This is a proposed governance design, not a regulatory requirement or agency determination.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

Every AI-enabled workflow should have a system record. The record identifies:

### A. Business purpose

- business process supported
- decision or activity affected
- business owner
- affected customers, counterparties, employees, or records
- materiality rationale and assessed tier (see Section 03)

### B. System boundary

- workflow start and end points
- components within the workflow
- external services
- human decision points
- systems of record affected
- upstream and downstream dependencies

### C. Component classification

Each component carries an explicit classification rather than inheriting the workflow's.

```yaml
component_class:
  - quantitative_model
  - non_generative_ai
  - generative_ai
  - agentic_ai
  - deterministic_rule
  - retrieval_system
  - data_transformation
  - human_decision
  - external_service
  - other
```

This taxonomy is a proposed inventory convention, not a regulatory classification.

### D. Governance status

Each component separately records:

```yaml
governance_status:
  - model_risk_scope
  - outside_model_risk_scope
  - institution_specific_governance
  - not_applicable
  - determination_pending
```

`outside_model_risk_scope` never means no governance required. Consistent with Section 01's routing principle, it must be accompanied by a named receiving owner and recorded acceptance.

`determination_pending` is a real and reportable state. A population of systems sitting in it is a governance metric, not a data quality problem.

### E. Authority and permissions

For an agentic component the record identifies:

- tools it can invoke
- systems it can access
- actions it can initiate
- actions requiring human approval
- actions prohibited by policy
- maximum permitted authority
- credential or identity mechanism
- escalation path

The inventory should describe **effective** authority as configured in production, not intended authority as described in policy. Where the two differ, the difference is the finding.

### F. Lifecycle identity

Where applicable:

- model or provider
- model version
- deployment version
- prompt or policy version
- retrieval configuration
- tool versions
- evaluation suite version
- effective date
- retirement date
- change owner

Where a provider does not expose a stable version identifier, the record should say so explicitly rather than inventing one. An unreproducible dependency that is documented as unreproducible is a known limitation; one that is documented with a fabricated identifier is a false record.

### G. Contested determinations

Consistent with Section 01's adversarial boundary question: where a component's classification or governance status was contested, the record should capture the competing position and who advanced it. A boundary case with no recorded counter-argument was not assessed.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

Evidence sufficient for an unfamiliar reviewer to reconstruct the system boundary:

| Evidence | Demonstrates |
| --- | --- |
| System architecture diagram | What components exist and how they interact |
| Workflow description | What the system actually does |
| Component register | Which technologies participate |
| Scope determination | Why each component received its governance classification |
| Ownership record | Who is accountable for the system and each material component |
| Permission matrix | What the system can actually do |
| Permission reconciliation | That documented authority matches production configuration |
| Data-flow record | What information crosses component boundaries |
| Version and configuration record | What was deployed at a given point in time |
| Change history | What changed and when |
| Approval and acceptance record | Who accepted the governance determination |
| Dependency register | Which external systems or providers can affect behaviour |
| Contested-determination record | What the counter-argument was, where one existed |

For a hybrid system the evidence should answer:

> Which component is governed under which regime, who owns the boundary between them, and what happens if either component changes?

If the institution cannot answer those from its records, the inventory is incomplete.

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Near-miss 1 — "AI application" as the inventory object.** A single record reading `System: Customer Credit Assistant / Technology: Generative AI / Owner: Digital Banking / Status: Approved`. It does not identify whether the system contains a quantitative model, what the agent can execute, what data it accesses, or which component was actually reviewed.

**Near-miss 2 — Provider name substituted for system identity.** A record identifying provider and model name with no workflow definition. The provider's model identity does not define the institution's use case.

**Near-miss 3 — Scope determination without receiving owner.** `Model Risk: Out of Scope` with no governance function named as having accepted responsibility. The classification may be correct while the control is incomplete.

**Near-miss 4 — Hybrid system collapsed into one status.** A generative extractor feeding a quantitative scorecard recorded only as `System classification: Generative AI`. The scorecard's independent model identity has disappeared from the inventory.

**Near-miss 5 — Intended permissions rather than effective permissions.** Documentation states human approval is required before execution; the production configuration permits the agent to write directly to the system of record. The inventory has recorded policy, not authority. This is the near-miss least likely to be caught by document review and most likely to matter, because it is invisible in every artifact except the running configuration.

**Near-miss 6 — Version field without reproducibility.** The inventory records provider and model family but cannot establish which model version, prompt configuration, retrieval corpus, or tool configuration was active when a consequential output was generated. The record looks complete and cannot support reconstruction.

**Near-miss 7 — Materiality used as an inventory filter.** Only workflows already assessed as material appear in the inventory. The population of unassessed systems is unknown and unknowable from the record.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. What exactly is the inventory object here: the model, the agent, the workflow, or the business process?
2. Show me every component that can materially affect the outcome.
3. Which components are individually within model risk scope?
4. Which are outside it, and where did their governance responsibility go?
5. For this hybrid system, where is the interface between the generative component and the quantitative model documented, and who owns it?
6. What can the agent actually do in production, as opposed to what the policy says it should do? When was that last verified against the running configuration?
7. What configuration identifies the system as it existed when a consequential decision was made?
8. What happens to the inventory if the foundation model changes?
9. What happens if a new tool, data source, or system-of-record permission is added?
10. Which change would trigger a new scope determination?
11. Who accepted the current scope determination, and what evidence shows that acceptance?
12. For any contested classification, what was the argument on the other side and who made it?
13. How many systems currently sit in `determination_pending`, and for how long?

Question 11 is deliberately distinct from asking who performed the assessment. Performing a determination and accepting responsibility for its governance destination are separate activities, and only the second one closes the control.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: INV-001
  risk: >
    AI-enabled workflows may operate without a complete system boundary
    record, leaving components, permissions, and dependencies unidentified.
  objective: >
    Establish an authoritative inventory record for every AI-enabled
    workflow, with depth proportionate to assessed materiality.
  control: >
    Maintain a system record identifying business purpose, workflow
    boundary, components, owners, dependencies, permissions, and
    governance status. Record creation is not conditional on materiality;
    materiality governs the depth of the record.
  evidence:
    - approved system record
    - architecture diagram
    - component register
    - ownership record
  owner: AI system business owner
  frequency: at onboarding and material change
  trigger: new deployment or material architectural change
  severity: high
```

```yaml
- id: INV-002
  risk: >
    Hybrid architectures may collapse components with different governance
    statuses into a single inventory classification.
  objective: Preserve component-level governance identity.
  control: >
    For hybrid workflows, maintain separate records for each material
    component and a linked workflow and interface record.
  evidence:
    - component records
    - quantitative model inventory reference
    - interface record with named owner
    - data-flow diagram
  owner: AI governance owner
  frequency: at onboarding and material change
  trigger: component addition, removal, replacement, or interface change
  severity: high
```

```yaml
- id: INV-003
  risk: >
    Governance responsibility may become ambiguous following an
    out-of-scope determination.
  objective: >
    Ensure every system has an accountable governance destination.
  control: >
    Require documented acceptance by the receiving governance owner
    whenever a system or component is determined to be outside model
    risk scope.
  evidence:
    - scope determination
    - receiving-owner acceptance
    - governance routing record
  owner: second-line governance function
  frequency: at initial determination and re-determination
  trigger: scope reassessment
  severity: high
```

```yaml
- id: INV-004
  risk: >
    Documented permissions may diverge from effective production
    configuration, so that an agent holds authority the inventory does
    not record and no control addresses.
  objective: >
    Ensure recorded authority matches authority as configured in the
    production environment.
  control: >
    Periodic reconciliation of the documented permission matrix against
    effective production configuration, including tool access, system
    credentials, write permissions, and human approval gates. Divergences
    raised as findings rather than corrected silently in the record.
  evidence:
    - documented permission matrix
    - extracted production configuration
    - reconciliation record with date and performer
    - divergence findings and resolution
  owner: system owner, verified by second line
  frequency: periodic, and on any permission change
  trigger: >
    scheduled review, permission change, tool addition, credential
    change, or incident
  severity: high
```

```yaml
- id: INV-005
  risk: >
    Version and configuration records may be insufficient to reconstruct
    the system state under which a consequential output was produced.
  objective: >
    Ensure the inventory supports reconstruction of system state at a
    point in time, or documents explicitly where it cannot.
  control: >
    Capture the full configuration set — model version, prompt or policy
    version, retrieval corpus version, tool versions, evaluation suite
    version — with effective dates. Where a provider does not expose a
    stable version identifier, record that limitation explicitly rather
    than substituting a proxy.
  evidence:
    - configuration record with effective dates
    - documented reproducibility limitations by dependency
    - sample reconstruction for a selected historical output
  owner: system owner
  frequency: continuous, with periodic verification
  trigger: any configuration change
  severity: medium
```

---

## 9. Limitations

This inventory model is a proposed governance design, not a supervisory requirement. It does not establish that any institution must maintain a separate AI inventory, nor does it determine which existing governance function should own a given system.

The framework does not resolve every legal or regulatory classification question arising from a particular AI-enabled workflow. Consumer protection, fair lending, privacy, information security, third-party risk, operational risk, recordkeeping, BSA/AML, and other obligations may apply independently of model risk scope.

The hybrid treatment is deliberately bounded. The framework's position is that an independently qualifying quantitative model retains its applicable model risk status even when a generative component supplies inputs to it. That position should not be generalised to architectures the framework does not address, and an institution's own documented interpretation governs.

The interface accountability model in §3 assumes the institution can designate an owner with genuine authority to coordinate across two governance domains. Where organisational structure does not permit this, naming an owner without that authority produces a record rather than a control, and the institution should escalate the structural constraint rather than record nominal ownership.

The reconciliation control at INV-004 assumes the institution can extract effective production configuration in a form comparable to its documented permission matrix. Where deployment tooling does not support this, the control as written is not executable and the institution should document the gap rather than record the reconciliation as performed.

An inventory record is evidence of governance structure, not evidence that the underlying system is safe, accurate, effective, or fit for purpose. Those questions belong to the validation, monitoring, challenge, and control sections that follow.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
