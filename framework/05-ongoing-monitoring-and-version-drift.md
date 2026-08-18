# 05 — Ongoing Monitoring and Version Drift

**Framework section 5 of 8**
**Sources verified:** 17 August 2026

---

## 1. Why this matters

Every governance framework for models assumes a stable artifact in a changing environment. The model is fixed; the world moves; monitoring detects the divergence.

For a system built on a provider-hosted foundation model, that assumption inverts. The environment may be stable while the artifact changes, and it changes on a schedule the institution does not set, in ways the institution may not be told about, without a single line of the institution's own code being modified.

This is the governance problem that most distinguishes these systems, and it is not adequately answered by any control an institution would apply to a model it built. An institution can validate its application thoroughly, monitor its outputs diligently, and still be running something materially different from what it approved, with no event in its own change management record to indicate that anything happened.

The practical question a second line should be asking is not whether the system was validated. It is: **what exactly did you validate, and can you establish that it is what produced this output?**

---

## 2. Current authoritative position

> **SOURCE**

The revised guidance describes ongoing model monitoring as an evaluation of the extent to which a model is performing as expected given potential changes in products, exposures, activities, clients, data relevance, or market conditions. A model that no longer performs as expected may warrant overlays, adjustment, or redevelopment, depending on the banking organization's policy regarding model deterioration.

It states that an effective ongoing monitoring plan may also include regularly assessing model limitations at the development stage and over time, along with procedures for responding to issues that may occur before and after a model is approved for use. The frequency and scope of monitoring reports will depend on the nature of the model, the availability of new data or modelling approaches, and model materiality.

On outcomes analysis, the guidance describes comparison of model outputs to corresponding real-world outcomes, noting that outcomes analysis may identify material errors or persistent deviations outside established performance thresholds, in which case adjustment, recalibration, or redevelopment may be warranted. It observes that validation can reveal performance deterioration over time and inform judgments about acceptable performance ranges.

On vendor products, the guidance states that sound practice involves conducting ongoing monitoring and outcome analysis to assess whether vendor models are accurate, remain fit for purpose, and continue to be reliable.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Applicability note

As in Sections 03 and 04, this material appears in guidance that does not apply to generative or agentic AI. The monitoring concepts are used as a starting point. The specific problem addressed below — a critical component changing under provider control — is not contemplated by the source.

---

## 3. Boundary and gap

> **INTERPRETATION**

### Two classes of change

The source treats change as something the institution does to a model, or something the environment does to the model's relevance. For these systems there is a third class, and it is the governing one.

**Institution-initiated change.** The bank alters its prompt, retrieval corpus, tool permissions, or workflow logic. This is ordinary change management. It has a ticket, an owner, and an approval.

**Provider-initiated change.** The provider updates, replaces, reconfigures, or deprecates the underlying model, or alters serving behaviour. The institution's code is unchanged. There is no institution-generated ticket and no internal owner for the provider-side event, and — depending on the provider and the contractual arrangement — there may be no advance notification. Providers increasingly offer version identifiers, deprecation schedules, and change communications, and the framework's argument does not depend on their absence. It depends on a narrower point: **notification is evidence of change awareness; it is not evidence that the institution's controls detected and assessed the change.** The system's behaviour may move without any signal originating inside the institution.

Provider-initiated change is not covered by conventional change management for a structural reason: change management is triggered by someone requesting a change. Nobody at the bank requested this one.

### Drift here is silent

Model deterioration in a conventional setting usually announces itself: predictions diverge from outcomes, error rates rise, back-testing fails. There is a signal.

Behavioural change in a generative system frequently produces no signal at all. The system remains available, latency is normal, outputs remain fluent and well-formed, and users report nothing. What changed is a distribution of behaviour — a slightly higher rate of unsupported claims, a different threshold for declining, a shift in how a constraint is honoured at step five of a chain. None of that appears in an availability dashboard, and none of it appears in user feedback until the consequences accumulate.

The corollary is that monitoring designed around failure detection will not detect it. Detecting behavioural change requires a retained baseline and deliberate re-measurement, which is precisely why Section 04 makes baseline retention a completion criterion for validation rather than an optional artifact.

### Version identity is often unavailable

Institutions frequently believe they have pinned a model version when they have pinned an alias that the provider is free to repoint. The distinction between a stable version identifier and a family label that resolves to whatever is current is the difference between a reproducible dependency and an unreproducible one, and it is not always evident from the API surface.

Where a provider does not expose a stable, durable version identifier, that is a limitation to be documented, not a gap to be filled with a plausible-looking field. Section 02's INV-005 requires this; this section requires acting on it.

### The strong posture

> **PROPOSED CONTROL**

The framework's position:

> **A consequential output that cannot be associated with the material system, model version, and configuration that produced it represents an incomplete evidentiary record.**

This is a proposed control, not a regulatory requirement. No supervisory source states it. It is offered because the alternative — accepting that an institution cannot establish what produced a decision affecting a customer, a filing, or a financial record — is difficult to defend on its own terms, independent of what any framework requires.

Where complete reconstruction is technically unavailable, the framework does not treat the requirement as satisfied by approximation. It requires instead that the limitation be documented explicitly, its risk assessed and accepted by an authority competent to accept it, compensating controls identified where feasible, and a remediation target established where the limitation is material.

An institution that documents an unreproducible dependency, accepts the risk at the right level, and works toward remediation is in a defensible position. One that records a model family name in a version field is not, and the difference is invisible in the inventory.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

### Reconstruction record

For every consequential output — scaled to tier per Section 03, and mandatory at Tiers 3 and 4 — capture:

- provider and model identity, with the version identification mechanism stated
- model version, or an explicit record that a stable version identifier is unavailable
- deployment version
- prompt or policy version
- retrieval corpus version and, where feasible, the specific passages retrieved
- tool versions and the tool calls made, with arguments
- system configuration
- evaluation suite version last run against this configuration
- timestamp
- material input and reference identifiers
- human approval state, including who approved and when

The purpose is not audit theatre. It is to make the question "what produced this" answerable at the moment it is asked, which is typically months later and under pressure.

### Reconstruction states

Classify each consequential system's reconstruction capability into one of three states, and treat the state as a monitored attribute rather than a one-time assessment:

**State A — reconstructable.** The full stack in the record above is identifiable for any consequential output.

**State B — partially reconstructable.** Some elements are unavailable. Per MON-002: identify what is missing, assess the consequence, establish compensating controls where feasible, obtain risk acceptance at an appropriate level, and set a remediation target where the gap is material.

**State C — non-reconstructable.** The institution cannot establish what materially produced a consequential output. This triggers mandatory escalation to the authority named under Section 02 and a documented reassessment of whether continued use at the current tier is appropriate. At Tier 4, State C defaults to restriction pending that reassessment, consistent with Section 08.

### Version and change detection

- Identify the version identification mechanism the provider actually offers, and record whether it is stable or an alias
- Monitor provider release channels, deprecation notices, and change communications, with a named owner
- Where contractual notification exists, verify it operates; where it does not, treat its absence as a monitored risk per Section 07
- Detect unannounced change through periodic re-measurement against the retained baseline, not through notification alone

### Behavioural monitoring

Against the baseline from VAL-003:

- scheduled regression re-runs of the validation corpus, at a frequency scaled to tier
- output distribution monitoring on production traffic — length, refusal rate, citation rate, tool invocation rate, escalation rate
- failure and exception rates
- tool call anomalies: unexpected tools, unexpected arguments, unexpected sequences, retry patterns
- policy violation counts
- human override and rejection rates, which are among the earliest available signals of behavioural change
- customer complaints and downstream rework, mapped back to the system

Each monitored dimension needs a threshold, a named owner, and a defined response. A dashboard without thresholds is an artifact rather than a control.

### Triggers for re-measurement

Re-run the baseline on: any detected or announced provider change; any institution-initiated change classified material or major per Section 08; threshold breach on any monitored dimension; a scheduled interval set by tier; and an incident.

### Deprecation and forced migration

Maintain awareness of the provider's deprecation posture and record, for each system, what happens when the current model is withdrawn. Forced migration is a change the institution did not choose and cannot decline, and it collapses the timeline available for revalidation. This connects to contingency planning in Section 07.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

| Evidence | Demonstrates |
| --- | --- |
| Reconstruction record for a selected historical output | The strong posture is met in practice, not just in policy |
| Version identification mechanism assessment | Whether the pinned identifier is stable or an alias |
| Documented reproducibility limitations by dependency | Where reconstruction is unavailable and why |
| Risk acceptance for each documented limitation | Accepted at an appropriate level, not absorbed silently |
| Remediation plan for material limitations | The gap is being closed, with a date |
| Retained baseline and regression run history | Behavioural change can be detected |
| Monitoring thresholds with named owners | Monitoring is a control, not a display |
| Provider change log and institutional response | Announced changes were noticed and acted on |
| Override and escalation rate trend | Early signal is being tracked and analysed |
| Deprecation posture record | Forced migration has been anticipated |

The first row is the test. An institution should be able to select an output from six months ago and reconstruct the system state that produced it, or state precisely why it cannot.

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Alias mistaken for a version.** The configuration pins a model name that the provider repoints at will. The record shows a version; the dependency floats.

**Monitoring the application, not the behaviour.** Availability, latency, error rate, and throughput are monitored comprehensively. Nothing measures whether the system's answers changed.

**Regression suite without a retained baseline.** The validation corpus is re-run and the results look reasonable. There is no stored prior result to compare against, so "reasonable" is a judgement rather than a measurement.

**Notification relied upon where none is contracted.** The monitoring plan assumes the provider will announce material changes. The agreement contains no such obligation, and nobody has checked.

**Dashboard without thresholds.** Metrics are collected and displayed. No threshold triggers anything, no owner is named, and no response is defined.

**Override rate tracked but never analysed.** Human reviewers reject fifteen percent of outputs, up from four. The number is in a report. No one has asked what changed.

**Reconstruction assumed from logs.** The system logs its outputs but not the configuration that produced them. The output is recoverable; the state is not.

**Version recorded at deployment, not at execution.** The record shows what was configured when the system went live, not what actually served a given request.

**Material limitation absorbed as a technical constraint.** Reconstruction is unavailable, everyone involved knows, and it has never been written down, assessed, or accepted by anyone with the authority to accept it.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. Take this output from six months ago. Show me the model version, prompt version, and retrieval corpus that produced it.
2. Is your pinned model identifier a stable version or an alias the provider can repoint? Who verified that?
3. How would you find out if the provider changed the model? Name the mechanism.
4. Does your agreement obligate the provider to notify you of material model changes? Has anyone read it for that specific term?
5. When did you last re-run the validation corpus, and what did you compare the results against?
6. Which monitored metric has a threshold, an owner, and a defined response? Show me one that fired and what happened.
7. Your human override rate moved. What analysis was performed?
8. What happens to this system when the provider deprecates the current model? What is the notice period, and what is the plan?
9. Where can you not reconstruct? Who accepted that risk, at what level, and when?
10. What behavioural change would this monitoring not detect?

Question 10 is the one that separates a monitoring plan from a monitoring aspiration.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: MON-001
  risk: >
    A consequential output may not be associable with the system, model
    version, and configuration that produced it, leaving the institution
    unable to establish what generated a decision.
  objective: >
    Ensure consequential outputs are reconstructible to system state.
  control: >
    Capture the full reconstruction record at execution time — provider
    and model identity, versions across the stack, retrieval corpus,
    tool calls, configuration, timestamp, input references, and human
    approval state. Mandatory at Tiers 3 and 4.
  evidence:
    - reconstruction record schema
    - sample reconstruction of a historical output
    - retention period and storage assurance
  owner: system owner
  frequency: continuous at execution
  trigger: every consequential output
  severity: high
```

```yaml
- id: MON-002
  risk: >
    Where reconstruction is technically unavailable, the limitation may
    be absorbed silently rather than assessed and accepted.
  objective: >
    Ensure reproducibility limitations are explicit, accepted, and
    remediated where material.
  control: >
    Document each dependency where reconstruction is unavailable, assess
    the resulting risk, obtain acceptance at a level competent to accept
    it, identify compensating controls, and set a remediation target
    where the limitation is material. Substituting a proxy identifier
    for an unavailable one is not acceptable.
  evidence:
    - reproducibility limitation register
    - risk assessment and acceptance record
    - compensating controls
    - remediation plan with target date
  owner: system owner, accepted by risk authority
  frequency: at onboarding and on dependency change
  trigger: new dependency, provider change, periodic review
  severity: high
```

```yaml
- id: MON-003
  risk: >
    Provider-initiated model change may alter behaviour with no event
    in the institution's own change management record.
  objective: Detect provider-initiated change.
  control: >
    Named owner monitors provider release, deprecation, and change
    channels. Version identification mechanism assessed for stability.
    Detection does not rely on notification alone; periodic
    re-measurement against the retained baseline provides independent
    detection.
  evidence:
    - named monitoring owner
    - version mechanism assessment
    - provider change log with institutional response
    - regression run history
  owner: AI governance function
  frequency: continuous monitoring, periodic re-measurement by tier
  trigger: provider announcement, scheduled interval, threshold breach
  severity: high
```

```yaml
- id: MON-004
  risk: >
    Behavioural drift may occur without producing any failure signal,
    so that monitoring designed around failure detection misses it.
  objective: Detect behavioural change absent a failure signal.
  control: >
    Scheduled regression against the retained baseline from VAL-003,
    supplemented by production distribution monitoring on refusal rate,
    citation rate, tool invocation, escalation, and override rate. Each
    dimension carries a threshold, a named owner, and a defined response.
  evidence:
    - baseline comparison results by run
    - distribution monitoring with thresholds
    - threshold breach records and responses
  owner: system owner, reviewed by second line
  frequency: by tier
  trigger: scheduled interval, provider change, material change, incident
  severity: high
```

```yaml
- id: MON-005
  risk: >
    Early behavioural signals such as rising human override rates may be
    recorded without being analysed.
  objective: Ensure leading indicators trigger investigation.
  control: >
    Override, rejection, and escalation rates trended against baseline,
    with a defined variance threshold triggering investigation and a
    documented conclusion.
  evidence:
    - override and escalation trend data
    - investigation records
    - conclusions and actions
  owner: business owner
  frequency: periodic
  trigger: variance threshold breach
  severity: medium
```

```yaml
- id: MON-006
  risk: >
    Provider deprecation may force migration on a timeline that does not
    permit revalidation.
  objective: Anticipate forced migration.
  control: >
    Record the provider's deprecation posture and notice period for each
    dependency, and maintain a migration plan identifying the revalidation
    required and its duration. Links to contingency planning in Section 07.
  evidence:
    - deprecation posture record
    - notice period, contractual or observed
    - migration plan with revalidation scope
  owner: vendor relationship owner
  frequency: periodic
  trigger: provider deprecation announcement, contract renewal
  severity: medium
```

---

## 9. Limitations

The strong evidentiary posture in §3 is this framework's position and not a supervisory requirement. An institution may reasonably conclude that full reconstruction is disproportionate for lower-tier systems, and the framework accommodates that through tiering. What it does not accommodate is treating the requirement as met when it is not.

MON-001 as written may not be achievable against all providers with current tooling. Where it is not, MON-002 is the applicable control, and an institution meeting MON-002 honestly is in a better position than one recording nominal compliance with MON-001.

Baseline regression detects change relative to the corpus. It does not detect change in behaviour on inputs unlike the corpus, and a provider change could plausibly affect production traffic in ways the corpus does not surface. The framework does not claim regression testing is sufficient, only that it is necessary.

Distribution monitoring thresholds are institution-specific and this framework proposes none. Setting them too tight produces alert fatigue and the monitoring is abandoned; too loose and it detects nothing. The initial thresholds will be wrong and should be revised against observed variance rather than defended.

Retention periods for reconstruction records are not specified here. They interact with recordkeeping obligations that vary by use case and are outside this framework's scope.

This section assumes the institution has a retained validation baseline. Where Section 04 was not performed to that standard, most of this section is not executable, and the honest position is that behavioural change cannot currently be detected.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
