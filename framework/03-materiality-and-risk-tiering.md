# 03 — Materiality and Risk Tiering

**Framework section 3 of 8**
**Status:** Draft for Gate 3 review
**Sources verified:** 17 August 2026

---

## 1. Why this matters

Section 01 determined which governance framework applies. Section 02 established what gets recorded. Neither answers how much control a given system warrants.

That question cannot be deferred. An institution that applies its heaviest controls uniformly will find the business routing around governance within two quarters, because the cost of compliance for a meeting-summarisation tool becomes indistinguishable from the cost for a system that writes to the general ledger. An institution that applies its lightest controls uniformly discovers the problem only after something executes.

Both failures produce the same visible artifact: a governance framework that exists on paper and does not bind. The difference is which direction the gap runs.

The revised guidance supplies a materiality construct for models. That construct is a better starting point than anything this framework could invent, and it transfers to generative and agentic systems more cleanly than might be expected. It does not, however, capture the dimension that most distinguishes an agent from a model, which is that an agent's output can be an action rather than an estimate.

---

## 2. Current authoritative position

> **SOURCE**

The revised guidance describes model risk as influenced by a model's inherent risk, exposure, purpose, and use.

**Inherent risk** reflects factors including the assumptions made in developing the model, the model's complexity, the quality of inputs, and data constraints. Inherent risk increases with complexity and with the criticality or number of assumptions required.

**Model exposure** refers to the significance of the model output to the banking organization's business decisions, and tends to be greater for models affecting larger portfolios or having larger business impact. The guidance notes that exposure can be measured quantitatively, for example by portfolio size.

**Model purpose** is a qualitative consideration involving the nature and importance of the model. The guidance observes that models developed to help meet regulatory requirements, or to manage a banking organization's financial risk exposures, are generally considered to carry greater risk than models not used for such purposes.

The guidance then states that **model purpose, together with model exposure, determines model materiality**, and that assessing risk based on model materiality is an important consideration for sound model risk management.

For models a banking organization deems immaterial on the basis of exposure and purpose, the guidance indicates that model risk management may consist of identifying those models and monitoring model performance and the conditions under which their use may become material in the future. Models deemed of higher materiality warrant more comprehensive and rigorous oversight.

The guidance also states that even a fundamentally sound model producing accurate outputs consistent with its design objective can exhibit high model risk if it is misapplied or misused, and that sound practice involves assessing model risk both individually and in aggregate. Aggregate risk reflects interactions and dependencies among models, reliance on common assumptions, data, or methodologies, and other factors that could adversely affect several models and their outputs simultaneously.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Applicability note

The materiality construct above appears in guidance that, by its own terms, does not apply to generative or agentic AI. It is used here as a well-reasoned starting point rather than as an applicable standard, and nothing in this section should be read as asserting that the guidance governs the systems this framework addresses.

---

## 3. Boundary and gap

> **INTERPRETATION**

The framework adopts purpose and exposure as its starting dimensions. This is a deliberate adaptation, not a direct transfer: the source construct was developed for models within the revised guidance's scope and does not itself establish a materiality methodology for the systems addressed here. The framework borrows the structure because the structure is well reasoned, not because it applies. Adapted, the dimensions carry over naturally — a generative system supporting a regulatory filing carries a purpose consideration that a meeting-notes tool does not, and a system operating across an entire retail portfolio carries an exposure consideration that a pilot on forty cases does not.

What the construct does not capture is that exposure was defined against a specific assumption: that the model produces an estimate, and something else — a person, a process, a downstream system — converts that estimate into a consequence. Exposure measures how significant the output is to the decision. It presumes a decision distinct from the output.

For an agentic system that assumption can fail. When a system writes to a system of record, submits a filing, sends a customer communication, or releases a payment, the output is not consumed by a decision. The output is the decision, and the consequence occurs at the moment of generation.

This is not a difference of degree in exposure. It is a structural difference in where the control point sits, and it produces two consequences the source construct does not address.

**Detection moves after the fact.** For a model, an error in the estimate can in principle be caught between estimate and consequence. For an agentic execution the error and the consequence are simultaneous, so detection is necessarily retrospective and the relevant control is reversibility rather than review.

**Materiality becomes mutable by configuration.** The guidance's treatment of immaterial models — identify them, monitor the conditions under which they may become material — assumes those conditions change slowly, through portfolio growth or expanded use. For an agentic system the condition that changes materiality is often a permission, and permissions change in a configuration file without a business decision, a project, or a governance touchpoint. A Tier 1 system becomes a Tier 3 system when someone grants it write access.

> **INTERPRETATION**

The framework's position is therefore to retain purpose and exposure as the materiality determinants, consistent with the source construct, and to treat **authority** as a separate dimension that modulates required control intensity.

```text
Purpose  ×  Exposure   →   Materiality        (source construct)
                    +
             Authority   →   Control tier      (framework extension)
```

Materiality tells you how much the system matters. Authority tells you how much can happen before anyone looks. Two systems of identical materiality warrant different controls when one drafts and the other executes.

### Reversibility

> **INTERPRETATION**

Authority without reversibility is the compounding case. A system that can post an entry that is straightforwardly reversed carries a different risk from one whose actions propagate — a filing submitted to a regulator, a communication sent to a customer, a payment released, a record consumed downstream before the error is found.

Reversibility should be assessed as an attribute of the action, not of the system, and assessed empirically rather than assumed. "Reversible" frequently means "reversible in the primary system," which is not the same as reversible in effect once the action has been observed by a counterparty or replicated into a downstream store.

### Aggregate materiality

> **INTERPRETATION**

The guidance's aggregate-risk concept applies with unusual force here, and for a reason specific to these architectures. Ten separately immaterial models are usually ten independent systems. Ten separately immaterial generative workflows are frequently one foundation model, one prompt pattern, and one retrieval corpus, differing only in the business process they serve.

A common-mode failure in that shared substrate does not affect ten systems independently. It affects one thing that appears in the inventory ten times. Assessing materiality only per-workflow will miss this entirely, and the inventory structure established in Section 02 is what makes the shared dependency visible.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

### Materiality assessment

Assess purpose and exposure per the source construct, recording:

- **Purpose:** what the system supports, whether it bears on regulatory obligations, financial risk management, customer treatment, or financial reporting, and the qualitative importance of that function
- **Exposure:** population affected, portfolio or transaction volume, financial magnitude, frequency of operation, and duration of effect
- **Inherent risk:** architectural complexity, number of components, dependency on assumptions, input quality, and whether outputs are verifiable against ground truth

### Authority assessment

Assess separately, based on effective production configuration rather than documented intent, per INV-004:

- what the system can initiate without a human gate
- what systems of record it can write to
- what external communications it can send
- what financial actions it can take
- reversibility of each permitted action, assessed empirically
- the time between action and the earliest realistic detection

### Control tiers

> **PROVISIONAL — flagged for author review.** Tier boundaries are an implementation parameter. The structure below is a recommendation; the specific thresholds should be set against the institution's own risk appetite and existing control taxonomy.

| Tier | Characterisation | Control posture |
| --- | --- | --- |
| **1 — Assistive** | Output consumed by a person for internal purposes. No action authority. No customer-facing output. No input to a decision affecting customers, money, or records. | Inventory record, ownership, acceptable-use constraints, incident route |
| **2 — Decision support** | Output materially informs a decision affecting customers, money, records, or regulatory obligations. A human performs the action. | Tier 1, plus grounding and accuracy validation, human-checkpoint design, monitoring of output quality, change assessment |
| **3 — Controlled execution** | Can invoke tools or initiate actions within defined bounds. Material actions require a human gate. | Tier 2, plus permission reconciliation, tool-use validation, action logging with reconstruction capability, defined disablement path |
| **4 — Autonomous execution** | Can materially affect customers, transactions, records, or regulated processes without a per-instance human gate. | Tier 3, plus pre-production adversarial validation, continuous monitoring, reversibility testing, named escalation authority, tested kill path |

Two rules govern assignment.

**Assign on effective authority, not intended authority.** Where documented and configured permissions diverge, the configured permission determines the tier until the divergence is resolved.

**A human gate reduces tier only where the human can realistically detect the error.** A gate that presents a reviewer with a hundred plausible outputs an hour, under time pressure, with no independent signal of which one is wrong, is a logging mechanism rather than a control. This is developed in Section 06; for tiering purposes, an untested gate does not reduce the tier.

### Tier decision aid

No quantitative thresholds are supplied, deliberately; any figure offered here would be arbitrary. The following non-numeric aid operationalises assignment without inventing them:

```text
Does the output bear on a consequential decision —
customers, money, records, or regulated processes?
        │
        NO ──► Tier 1
        │
       YES
        ▼
Does a person perform the resulting action?
        │
       YES ──► Tier 2
        │
        NO
        ▼
Is every material action behind a per-instance human
gate whose effectiveness has been tested?
        │
       YES ──► Tier 3
        │
  NO / UNTESTED
        ▼
Tier 4, unless a lower tier is specifically justified
and the justification recorded
```

Where an answer is unclear, resolve upward. Uncertainty about what a system can do is itself an authority finding: resolve it through the INV-004 reconciliation before assigning any tier below 4.

### Aggregate assessment

Maintain a view of shared dependencies across the inventory — foundation model, provider, prompt pattern, retrieval corpus, tool set — and assess whether the aggregate exposure of systems sharing a dependency exceeds the materiality of any one of them. Where it does, the shared dependency warrants controls at the aggregate tier rather than at the tier of its individual consumers.

### Re-assessment triggers

Tier is not durable. Re-assess on: any permission change, addition of a tool or system-of-record access, extension to a new population, change in human gate design, change in action reversibility, foundation model replacement, or material growth in volume. Consistent with Section 01, some of these also trigger re-determination of scope.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

| Evidence | Demonstrates |
| --- | --- |
| Materiality assessment record | Purpose and exposure evaluated and documented |
| Authority assessment record | What the system can do, verified against configuration |
| Reversibility assessment | Which actions can be undone, tested rather than assumed |
| Assigned tier with rationale | The link between assessment and control obligation |
| Human gate design record | Where gates exist and what they are expected to catch |
| Gate effectiveness evidence | That the gate has been tested against realistic error, where a gate reduces tier |
| Aggregate dependency view | Shared substrate across the inventory and its combined exposure |
| Re-assessment history | That tier has been revisited on trigger events |
| Immaterial-system monitoring record | For systems assessed immaterial, that the conditions for becoming material are monitored |

The last row is the one most often absent. Classifying a system as immaterial is a conclusion with an obligation attached: knowing when it stops being true.

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Tier assigned from intended use.** The design document describes a drafting assistant; the production service account holds write credentials to the origination system. The tier reflects the document.

**Workflow tier masking a component.** A workflow assessed Tier 2 overall contains one step with unreviewed write authority. The aggregate characterisation is defensible and the component is not.

**Human gate credited without evidence.** A gate reduces the assessed tier, and no one has established that the reviewer can detect the failure mode the gate exists to catch, at production volume, under production time pressure.

**Immaterial with no monitoring.** A system is assessed immaterial and the assessment closes. The conditions under which it would become material are neither defined nor monitored, so the classification cannot expire.

**Pilot exemption that hardens.** A system operates under reduced controls on the basis of limited release. The population grows, the exemption is never revisited, and no trigger existed to revisit it.

**Aggregate blindness.** Fourteen Tier 1 and Tier 2 workflows share one foundation model, one retrieval corpus, and one prompt pattern. Each assessment is individually correct. The combined exposure of the shared dependency has never been assessed.

**Reversibility asserted.** An action is recorded as reversible because it can be reversed in the primary system, without regard to downstream propagation, external observation, or the interval before detection.

**Materiality collapsed into tier.** A single composite score merges purpose, exposure, and authority. It is no longer possible to see that a low-exposure system holds high authority, which is the combination the separation exists to expose.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. Show me the purpose and exposure assessment for this system, separately from its tier.
2. What can this system do in production right now, and when was that verified against configuration rather than documentation?
3. Which of its actions are reversible? Who has tested that, and what did the test cover — the primary system only, or downstream propagation?
4. This system is Tier 2 because of a human checkpoint. What does the reviewer see, how many do they see per hour, and what evidence shows they detect the error this gate exists to catch?
5. For a system assessed immaterial: what would make it material, and who is watching for that?
6. How many systems in the inventory depend on this same foundation model, retrieval corpus, or prompt pattern? What is their combined exposure?
7. What is the interval between this system acting and the earliest realistic detection of an error?
8. Which configuration change would move this system to a higher tier without any business decision being taken?
9. When was this tier last re-assessed, and what triggered it?
10. For a contested tier assignment, what was the argument for the higher tier and who made it?

Question 8 is the one that most often surfaces the gap between the governance record and the running system.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: MAT-001
  risk: >
    Control intensity may be applied uniformly rather than proportionately,
    producing either unsustainable overhead that the business routes around
    or insufficient control on high-authority systems.
  objective: >
    Assign every AI-enabled workflow a control tier derived from documented
    materiality and authority assessments.
  control: >
    Materiality (purpose and exposure) and authority assessed and recorded
    separately, with tier derived from both. Composite scoring that
    obscures either dimension is not acceptable.
  evidence:
    - materiality assessment record
    - authority assessment record
    - assigned tier with rationale
  owner: AI system business owner, reviewed by second line
  frequency: at onboarding and on trigger events
  trigger: new system, permission change, population change, model replacement
  severity: high
```

```yaml
- id: MAT-002
  risk: >
    A tier may be assigned from documented intent while the production
    configuration grants broader authority.
  objective: Ensure tier reflects effective rather than intended authority.
  control: >
    Tier assignment requires evidence from the permission reconciliation
    at INV-004. Where documented and configured permissions diverge, the
    configured permission governs the tier until resolved.
  evidence:
    - permission reconciliation record
    - tier assignment referencing that record
    - divergence findings and resolution
  owner: second-line governance function
  frequency: at tier assignment and on permission change
  trigger: permission change, tool addition, credential change
  severity: high
```

```yaml
- id: MAT-003
  risk: >
    A human checkpoint may reduce an assessed tier without evidence that
    the reviewer can detect the failure the checkpoint addresses.
  objective: >
    Ensure human gates credited in tiering are demonstrably effective.
  control: >
    Where a human gate reduces assessed tier, require documented gate
    design and evidence of effectiveness against realistic error at
    production volume. An untested gate does not reduce tier.
  evidence:
    - gate design record
    - effectiveness testing under production conditions
    - review volume and time-per-item data
    - override and escalation rates
  owner: business owner, validated by second line
  frequency: at tier assignment and periodically
  trigger: gate design change, volume change, tier review
  severity: high
```

```yaml
- id: MAT-004
  risk: >
    Systems assessed immaterial may become material without detection,
    because the conditions for that transition were never defined.
  objective: >
    Ensure immaterial classifications carry defined and monitored
    expiry conditions.
  control: >
    An immaterial assessment must specify the conditions under which the
    system would become material and identify who monitors them.
  evidence:
    - immaterial assessment with stated conditions
    - monitoring assignment
    - periodic confirmation that conditions remain unmet
  owner: AI governance function
  frequency: periodic
  trigger: scheduled review, volume growth, permission change
  severity: medium
```

```yaml
- id: MAT-005
  risk: >
    Individually immaterial systems sharing a common foundation model,
    retrieval corpus, or prompt pattern may present material aggregate
    exposure to a single common-mode failure.
  objective: Assess materiality in aggregate as well as individually.
  control: >
    Maintain a shared-dependency view across the inventory and assess
    combined exposure for each shared dependency. Where aggregate
    exposure exceeds individual materiality, apply controls at the
    aggregate tier.
  evidence:
    - shared dependency register
    - aggregate exposure assessment
    - controls applied at dependency level
  owner: AI governance function
  frequency: periodic
  trigger: new system onboarding, dependency change
  severity: medium
```

---

## 9. Limitations

The tier structure is provisional and offered as a starting point. Tier boundaries, and particularly the line between decision support and controlled execution, should be set against the institution's own risk appetite and reconciled with any existing control taxonomy. An institution with a mature operational risk tiering scheme may be better served extending it than adopting this one.

The extension of the source materiality construct with an authority dimension is this framework's interpretation. The revised guidance does not address agentic execution, and it does not apply to the systems this section concerns. Nothing here should be read as asserting that the guidance requires an authority assessment.

The framework does not specify quantitative thresholds — transaction values, population sizes, financial magnitudes — because they are institution-specific and any figure offered here would be arbitrary. This means the tiering cannot be applied mechanically, and two reasonable institutions will draw the lines differently.

Gate effectiveness testing as contemplated in MAT-003 is more demanding than most institutions currently perform, and the evidence it requires may not exist for systems already in production. Where it does not, the honest position is that the tier reduction is unsupported rather than that the control is satisfied.

Aggregate assessment depends on the shared-dependency view being maintainable, which depends in turn on component-level inventory records being complete. Where Section 02's inventory is partial, aggregate materiality cannot be assessed reliably and should be reported as unknown rather than estimated.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
