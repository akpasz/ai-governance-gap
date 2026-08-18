# 07 — Third-Party and Foundation Model Risk

**Framework section 7 of 8**
**Sources verified:** 17 August 2026

---

## 1. Why this matters

An institution deploying a system on a hosted frontier model has a dependency unlike any other in its technology estate.

It is not a software licence, because the artifact changes without a release the institution accepts. It is not a data feed, because the output is generated rather than transmitted and cannot be reconciled against a source. It is not conventional outsourcing, because there is no service the institution could straightforwardly bring in-house or move to a comparable provider without revalidating everything built on top.

The dependency is closer to a utility whose physical properties are subject to unilateral revision. The institution controls the prompt, the retrieval, the permissions, the workflow, and the evaluation. The provider controls the model, its training, its serving behaviour, its availability, and the decision to withdraw it.

That division is the actual risk, and it is not addressed by a vendor questionnaire.

---

## 2. Current authoritative position

> **SOURCE**

The revised guidance addresses vendor and other third-party products in a dedicated section. It states that the widespread use of customised vendor and third-party products — including data, parameter values, or complete models — can present unique challenges for validation and other model risk management activities, and that because certain components may be proprietary, banking organizations may not receive from the vendor the underlying code, data, or methodology they would have if a model were developed internally. It states that the principles of model risk management nevertheless remain applicable.

It identifies sound practice for vendor products as developing an understanding of the vendor model, including its conceptual soundness, design, development data, and performance, and conducting ongoing monitoring and outcome analysis to assess whether vendor models are accurate, remain fit for purpose, and continue to be reliable. It notes that such analysis can support overlays or adjustments to model output, and that where vendor models are customised, sound practice involves documenting, justifying, and evaluating those adjustments as part of validation.

**A change from the superseded guidance is material here.** The 2011 guidance included an explicit expectation that banking organizations maintain contingency plans for instances where a vendor model becomes unavailable or can no longer be supported. The revised guidance does not carry that expectation forward.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Applicability note

The vendor section above applies to models within the guidance's scope and therefore not to generative or agentic AI. It is nonetheless the most directly transferable material in the source, because it is the one place the guidance confronts the problem of governing something whose internals the institution cannot see. Separate third-party risk management obligations apply to vendor relationships independently of model risk scope and are outside this framework.

---

## 3. Boundary and gap

> **INTERPRETATION**

### The framework's position on contingency

The removal of the explicit contingency expectation is consistent with the revised guidance's broader move toward a principles-based posture, and it should not be read as a determination that contingency planning is unnecessary. But for this particular class of dependency, the framework takes a position that runs against the direction of the change:

> **Contingency planning is more important for a hosted frontier model dependency than it was for a conventional vendor model, not less, and institutions should maintain it notwithstanding its removal from the guidance.**

The reasoning is specific rather than general. A conventional vendor model, once licensed and installed, continues to function if the vendor fails. The institution has the artifact. Its contingency problem is support, not availability.

A hosted frontier model dependency has no such property. The institution has no artifact. If the provider withdraws the model, deprecates the version, changes terms, suffers an outage, or becomes unavailable for regulatory or geopolitical reasons, the capability stops. And unlike a conventional model, substitution is not a matter of swapping an equivalent component: every behavioural property established during validation was a property of a composition that included that specific model, so substitution invalidates the validation baseline and requires the work to be redone.

This is stated as a PROPOSED CONTROL and as a considered disagreement with the direction of a change in supervisory guidance. It is not a claim that the guidance requires contingency planning. It does not.

### Provider evidence and its ceiling

> **INTERPRETATION**

The source contemplates developing an understanding of a vendor model's conceptual soundness, design, development data, and performance. For a frontier model, an institution should attempt this and should expect it to stop short.

What is typically obtainable: model identity and version, published capability and safety evaluations, documented limitations, usage policies, data handling terms, availability commitments, and some description of training data provenance at a level of generality.

What is typically not obtainable: training data composition, training methodology, parameters, evaluation data, the reasoning behind behavioural changes between versions, and advance notice of what a version change will alter behaviourally.

The gap between these is not a diligence failure. It is a structural property of the relationship, and the correct treatment is to document what was sought, what was obtained, and what was refused or unavailable. An institution that records provider evidence without recording its limits has produced a misleading artifact.

**Provider evaluations are not institutional validation.** A provider's published benchmark results characterise the model on tasks of the provider's choosing. They say nothing about this institution's application, on this corpus, with these permissions, under this prompt. Per Section 04, they may inform foundation model characterisation; they cannot substitute for application validation.

### Concentration

> **INTERPRETATION**

Provider concentration compounds the aggregate materiality problem from Section 03. An institution with forty AI-enabled workflows on one provider does not have forty independent dependencies. It has one dependency instantiated forty times, and a single provider event — an outage, a policy change, a model withdrawal, a contractual dispute — affects all of them simultaneously.

Multi-provider strategies mitigate availability risk but not behavioural risk, because a system validated against one model is not validated against another. Genuine failover requires either maintaining a validated baseline on the alternate provider, which is expensive, or accepting that failover means degraded and unvalidated operation, which should be a documented and accepted decision rather than a discovery made during an incident.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

### Evidence to seek, and to record as unobtainable

For each foundation model dependency, record what was sought and what was obtained across:

- model identity and the version identification mechanism, including whether identifiers are stable or aliases
- version stability and change commitments
- change notification obligations, with notice period
- deprecation policy and notice period
- provider evaluation evidence, and its stated scope and limits
- known limitations, provider-disclosed
- data handling: retention, use for training, geographic processing, subprocessors
- availability commitments and their scope
- incident notification obligations and timeframes
- security posture and audit evidence available
- termination, exit, and data return terms

Where an item is unobtainable, record it as unobtainable. The register of what could not be obtained is as much a governance artifact as the evidence itself.

### Contractual verification

Verify against the executed agreement rather than the marketing material. Two terms are commonly assumed and frequently absent: an obligation to notify of material model changes, and a commitment to a stable version identifier for a defined period. Per MON-003, monitoring designs that rely on notification should be checked against whether notification is actually owed.

### Contingency

For each dependency, and scaled to tier:

- what happens on outage, and for how long the business can absorb it
- what happens on version deprecation, with the notice period and the revalidation work required
- what happens on withdrawal or termination
- whether an alternate provider or model is identified, and whether a validated baseline exists for it or the failover is explicitly accepted as degraded
- what manual or reduced-capability process operates in the interim
- who decides to invoke it

At Tier 4, an untested contingency should be treated as absent.

### Concentration assessment

Maintain a provider and model concentration view across the inventory. Assess combined exposure per MAT-005. Where concentration exceeds institutional appetite, record it as an accepted risk at an appropriate level rather than leaving it as an unexamined property of the estate.

### Customisation

Where the institution fine-tunes, adapts, or otherwise customises a provider model, document, justify, and evaluate the customisation as part of validation per the source, and treat the customised artifact as a distinct dependency with its own version identity and baseline.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

| Evidence | Demonstrates |
| --- | --- |
| Provider evidence register | What was sought and obtained |
| Unobtainable evidence register | What was refused or unavailable, and the resulting limits |
| Contractual term verification | Notification, versioning, and exit terms as executed |
| Version stability assessment | Whether the identifier is durable |
| Data handling assessment | Retention, training use, geography, subprocessors |
| Contingency plan per dependency | What happens when the model becomes unavailable |
| Contingency test record | That the plan works, at Tier 4 |
| Alternate provider baseline, or accepted degradation | Failover is validated or knowingly not |
| Concentration view with accepted exposure | Aggregate provider risk is visible and owned |
| Customisation record | Adaptations documented, justified, evaluated |

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Provider benchmarks filed as validation.** The most common substitution in this section. Real evidence, wrong claim.

**Data handling assumed rather than contracted.** Everyone believes the provider does not train on institutional data. Nobody has located the term.

**Version pinning believed.** The configuration names a model. The agreement contains no stability commitment and the identifier is an alias.

**Notification assumed.** The monitoring design depends on the provider announcing changes. No obligation exists.

**Exit plan asserting equivalence.** The plan names an alternate model. It does not acknowledge that switching invalidates every validation result and that no baseline exists on the alternate.

**Availability commitment mistaken for behavioural commitment.** The agreement guarantees uptime. It says nothing about the model continuing to behave as it did.

**Concentration invisible.** Forty workflows, one provider, no aggregate view, no accepted risk record.

**Subprocessor chain unexamined.** Data handling assessed at the provider and not beyond it.

**Contingency documented, never tested.** The plan exists. Nobody has established that the fallback process can carry the volume or that anyone knows how to invoke it.

**Unobtainable evidence recorded as satisfied.** A diligence checklist marks an item complete because it was asked, not because it was answered.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. What did you ask this provider for that you did not get? Show me the register.
2. Does your agreement obligate notification of material model changes? Quote the clause.
3. Is your model identifier contractually stable, or is it an alias?
4. Where is the term covering training use of your data? What does it actually say?
5. If this model were withdrawn tomorrow with ninety days' notice, what would you do, and how long would revalidation take?
6. Your contingency names an alternate model. Do you have a validation baseline on it, or is failover degraded operation?
7. How many workflows depend on this provider? What is their combined exposure? Who accepted that?
8. Has the contingency been tested? When, and what happened?
9. Which subprocessors handle your data, and how do you know?
10. What in your provider evidence is the provider's characterisation of itself rather than something you verified?

Question 10 usually reframes the whole file.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: TPR-001
  risk: >
    Provider-published evaluations may be recorded as institutional
    validation, overstating the evidence and leaving the application
    unvalidated.
  objective: >
    Maintain the distinction between provider characterisation and
    institutional validation.
  control: >
    Provider evidence is recorded in the foundation model
    characterisation per VAL-001 and explicitly marked as provider
    self-characterisation. It may not be cited as application
    validation evidence.
  evidence:
    - provider evidence register with source attribution
    - foundation model characterisation referencing it
    - separate application validation record
  owner: validation function
  frequency: at onboarding and provider evidence update
  trigger: new dependency, provider publication, version change
  severity: high
```

```yaml
- id: TPR-002
  risk: >
    Assumed contractual protections — change notification, version
    stability, data handling — may not exist in the executed agreement.
  objective: Verify assumed terms against the contract as executed.
  control: >
    Verify and record the actual contractual position on change
    notification, version stability, deprecation notice, data retention
    and training use, geographic processing, subprocessors, incident
    notification, and exit. Where a control elsewhere in this framework
    depends on a contractual term, record whether that term exists.
  evidence:
    - contractual term verification record with clause references
    - dependency map from controls to terms
    - gap register where assumed terms are absent
  owner: vendor relationship owner with legal
  frequency: at onboarding, renewal, and terms change
  trigger: new dependency, contract change, provider terms update
  severity: high
```

```yaml
- id: TPR-003
  risk: >
    Loss of a hosted foundation model may halt a capability with no
    fallback, since the institution holds no artifact and substitution
    invalidates the validation baseline.
  objective: >
    Maintain contingency for foundation model unavailability,
    deprecation, and withdrawal.
  control: >
    Per dependency and scaled to tier, document outage response,
    deprecation response including revalidation scope and duration,
    withdrawal response, alternate provider position, interim reduced
    capability process, and invocation authority. At Tier 4, test the
    contingency; an untested contingency is treated as absent.
  evidence:
    - contingency plan per dependency
    - revalidation scope and duration estimate
    - alternate baseline or accepted degradation record
    - test record at Tier 4
  owner: vendor relationship owner with system owner
  frequency: at onboarding and periodically
  trigger: new dependency, deprecation notice, contract change
  severity: high
  note: >
    The superseded 2011 guidance carried an explicit contingency
    expectation that the revised guidance does not. This control is the
    framework's position that contingency remains warranted for this
    dependency class, and is not asserted as a supervisory expectation.
```

```yaml
- id: TPR-004
  risk: >
    Provider concentration may create aggregate exposure exceeding the
    materiality of any individual system.
  objective: Make provider concentration visible and owned.
  control: >
    Maintain a provider and model concentration view across the
    inventory, assess combined exposure, and record acceptance at an
    appropriate level where concentration exceeds appetite.
  evidence:
    - concentration view
    - aggregate exposure assessment
    - risk acceptance record
  owner: AI governance function
  frequency: periodic
  trigger: new system onboarding, provider change
  severity: medium
```

```yaml
- id: TPR-005
  risk: >
    Evidence sought from a provider and not obtained may be recorded as
    diligence completed rather than as a documented limitation.
  objective: >
    Record the limits of obtainable provider evidence explicitly.
  control: >
    Maintain a register of evidence sought and not obtained, with the
    provider's response and the resulting limitation on the
    institution's ability to assess the dependency. Referenced in the
    validation limitations register per VAL-001.
  evidence:
    - unobtainable evidence register
    - provider responses
    - linkage to validation limitations
  owner: vendor relationship owner
  frequency: at onboarding and evidence refresh
  trigger: new dependency, provider evidence update
  severity: medium
```

---

## 9. Limitations

The contingency position in §3 is a considered disagreement with the direction of a change in supervisory guidance, and it is offered as such. Institutions may reasonably conclude that the agencies' move to a principles-based posture permits a lighter approach, and nothing here suggests that maintaining less contingency than this framework proposes constitutes a deficiency against any supervisory standard.

TPR-003 may be economically infeasible at the standard written. Maintaining a validated baseline on an alternate provider roughly doubles validation cost for a capability that may never be used. Institutions that decline should record the decision and its rationale rather than leaving the gap undocumented.

The framework does not address third-party risk management obligations arising outside model risk, which apply to these relationships independently and may impose requirements this section does not describe. Institutions should treat this section as additive to, not a substitute for, their third-party risk framework.

Provider terms and available evidence change frequently, and specific terms cited in any institution's register will age faster than most governance artifacts. Verification dates matter more here than elsewhere.

This section assumes a commercial hosted provider. Self-hosted open-weight models present a substantially different risk profile — the institution holds the artifact, which removes most of the contingency problem and replaces it with responsibility for serving, security, and update decisions the framework does not address here.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
