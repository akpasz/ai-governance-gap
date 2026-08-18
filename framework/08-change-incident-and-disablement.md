# 08 — Change, Incident, and Disablement

**Framework section 8 of 8**
**Sources verified:** 17 August 2026

---

## 1. Why this matters

Conventional change management governs code. For these systems, most of the behaviour-determining surface is not code.

A prompt is not code. A retrieval corpus is not code. A tool permission is a configuration entry. A policy statement embedded in a system instruction is text. Each of these can alter what the system does as profoundly as a logic change, and in most institutions none of them passes through the process that would catch a logic change.

The parallel problem applies to incidents. An incident process built for outages asks whether the service is available. The characteristic failure of these systems is that the service is entirely available and the output is wrong, which produces no alert, no ticket, and no incident until someone downstream notices a consequence.

And disablement — the ability to stop a system that is executing incorrectly — is the control most often documented and least often tested, in a class of systems where it is most likely to be needed at speed.

---

## 2. Current authoritative position

> **SOURCE**

The revised guidance states that all components of the model lifecycle benefit from model governance supported by clear policies and effective controls, that effective policies define risk management expectations and establish a framework for assessing the magnitude of model risk and applying practices commensurate with that risk, and that procedures support policy implementation by establishing a monitoring and control process and specifying resource allocation.

On model use it states that using a model beyond its intended purpose introduces additional uncertainty and risk, and that when extending a model's use beyond its original application, sound practice involves considering additional analysis of the new usage and its limitations, along with review of existing controls to manage the resulting risk.

On monitoring it states that an effective ongoing monitoring plan may include procedures for responding to issues that may occur, before and after a model is approved for use, and that a model no longer performing as expected may warrant overlays, adjustment, or redevelopment depending on the banking organization's policy on model deterioration.

On documentation it states that adequate documentation helps support effective model risk management, can help maximise the likelihood of continuity of operations including supporting the tracking of recommendations, responses, and exceptions, and can be used to help manage remediation efforts.

The guidance does not address incident response or system disablement as distinct topics.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Applicability note

As throughout, this material sits in guidance that does not apply to generative or agentic AI. Incident response and disablement are treated here as governance requirements the framework proposes, not as supervisory expectations. Separate operational resilience, business continuity, and incident reporting obligations may apply independently.

---

## 3. Boundary and gap

> **INTERPRETATION**

### The change surface is wider than the code

The governed change surface for these systems includes, at minimum: model and model version, prompt and system instruction, policy text, retrieval corpus content and scope, retrieval configuration, embedding model, tool definitions, tool permissions, system-of-record access, human checkpoint design, output constraints, evaluation corpus, and the population or use case served.

Most institutions govern the first and the last of these and few of the middle. A retrieval corpus updated by a content team, a prompt adjusted by a product owner, or a tool permission granted by an engineer are all behaviour-changing events that typically leave no governance trace.

### Two change origins, one taxonomy

Per Section 05, change arrives from two directions. Institution-initiated change can be classified in advance and routed through approval. Provider-initiated change cannot: it is detected rather than requested, and by the time it is detected it has already happened.

A change taxonomy that only handles requested change will therefore be silent on the class of change that most concerns this framework. Provider-initiated change needs its own path — detection, impact assessment, regression against baseline, and a decision to accept, mitigate, or disable — operating on the same classification scheme but entered from the other end.

### Incidents without failures

> **INTERPRETATION**

The incident types characteristic of these systems produce no operational signal:

- a fabricated figure or citation in an output already acted upon
- an incorrect communication sent to a customer
- a tool invoked outside its intended conditions with valid arguments
- a policy constraint silently dropped mid-workflow
- data surfaced to a party not entitled to see it, through retrieval rather than access control
- a constraint honoured at step one and absent by step five
- behavioural regression following a provider change
- prompt injection through retrieved content
- an action taken correctly on an incorrect premise

None of these page anyone. They surface through downstream rework, customer complaint, reconciliation break, audit sampling, or not at all. An institution whose incident process depends on system-generated alerts will not see them, which means detection design is part of incident management rather than separate from it.

### Disablement has structure

> **INTERPRETATION**

"Kill switch" understates the problem. Disablement for an agentic system has at least four distinct levels, and an institution that has only the last one will hesitate to use it:

1. **Revoke action authority** — the system continues to analyse and draft; it can no longer execute
2. **Revoke specific tool or system access** — narrower, where one integration is implicated
3. **Route to human** — every output requires approval before effect
4. **Full stop** — the system ceases to operate

Each raises the same operational questions: what happens to work in flight, what happens to partially completed multi-step workflows, whether actions already taken are reversed or left, what carries the volume in the interim, who holds the authority, and how quickly it can be exercised.

An untested disablement path is a documented intention. At Tier 4 it should be treated as absent, on the same reasoning as untested contingency in Section 07.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

### Change classification

> **PROVISIONAL — flagged for author review.** Thresholds are implementation parameters and should be set against the institution's existing change taxonomy.

| Class | Characterisation | Treatment |
| --- | --- | --- |
| **Minor** | No change to behaviour, permissions, population, or output type. Cosmetic or documentation-only. | Record; no revalidation |
| **Material** | Prompt or policy change, retrieval corpus or configuration change, model version change, tool configuration change, checkpoint design change, evaluation corpus change | Targeted regression against baseline; approval by system owner; tier re-check |
| **Major** | New population, new decision or transaction authority, new system-of-record access, new tool with action capability, model replacement, change in output type or use case | Full revalidation; scope re-determination per Section 01; tier re-assessment per Section 03; approval at tier-appropriate authority |

Two rules: any change granting or broadening action authority is Major regardless of technical size; and any change that would alter the scope determination in Section 01 triggers re-determination before, not after, deployment.

### Provider-initiated change path

Detected per MON-003, then: impact assessment, regression against the retained baseline, classification into the same taxonomy by observed behavioural effect rather than by the provider's description, and a documented decision to accept, mitigate, or disable. Where regression shows material behavioural movement and the system is Tier 3 or 4, the default should be to restrict pending assessment rather than to continue pending investigation.

### Incident management

Define AI-specific incident types explicitly, including those in §3, and ensure the incident taxonomy recognises them as incidents rather than defects. For each: detection route, containment including partial disablement, escalation with defined authority, investigation using the reconstruction record from MON-001, root cause reaching design rather than stopping at the output, remediation, retesting against baseline, closure, and lessons learned feeding the validation corpus.

The last point is the one that compounds: an incident that does not become a validation case will recur.

### Disablement

For each Tier 3 and Tier 4 system, document and test:

- the four disablement levels and which are available
- authority to invoke, including out of hours, with a named alternate
- time to effect
- in-flight work handling
- partial workflow state handling
- whether actions already taken are reversed, and by whom
- interim process and its capacity
- re-enablement criteria and authority

Test at Tier 4. Record the test result including time to effect.

Disablement authority must be exercisable against the preference of the business owner. Where the business owner disputes a restriction or disablement, the dispute routes to the escalation authority named under Section 02, and the system remains restricted while the dispute is resolved. Default-to-restrict is the point: a disablement authority that the owner of the system's revenue can override is not an independent control, and a dispute that suspends the restriction while it is argued has already decided the outcome.

### Documentation of exceptions

Per the source's observation on tracking recommendations, responses, and exceptions: maintain an exception register for systems operating outside their approved configuration, with expiry dates. Exceptions without expiry become the configuration.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

| Evidence | Demonstrates |
| --- | --- |
| Change register covering the full surface | Prompts, corpora, and permissions are governed, not just code |
| Change classification records | Changes were assessed, not just made |
| Regression results per material change | Behavioural impact was measured against baseline |
| Provider change response records | Detected changes were assessed and decided |
| Re-determination records where triggered | Scope and tier were revisited |
| AI-specific incident taxonomy | These failures are recognised as incidents |
| Incident records with reconstruction | What happened is establishable |
| Root cause reaching design | Analysis went past the output |
| Incidents converted to validation cases | Learning is retained mechanically |
| Disablement procedure per level | The options exist |
| Disablement test record with time to effect | The options work |
| Exception register with expiry dates | Deviations are temporary by construction |

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Change control covering code only.** The deployment pipeline is rigorous. The prompt is edited in a console.

**Corpus updates ungoverned.** A content team refreshes the retrieval corpus weekly. Nobody classifies it as a change.

**Provider change accepted by default.** A version change is detected, noted, and the system continues while someone investigates. The investigation has no deadline.

**Change classified by technical size.** A one-line permission grant is Minor because it is one line. It granted write access.

**Incident taxonomy without AI failure types.** A fabricated citation is logged as a data quality defect and closed by correcting the output.

**Root cause stopping at the output.** The finding is that the model produced an incorrect answer. No design cause is identified, so no design change follows.

**Incidents not fed back.** Each incident is remediated individually. The validation corpus never grows, and the same failure recurs in a different workflow.

**Kill switch as the only option.** Disablement is all-or-nothing, so it is never used, so degraded operation continues while a decision is deliberated.

**Disablement untested.** The runbook exists. Nobody knows the time to effect or what happens to in-flight work.

**Reversal assumed at disablement.** Stopping the system is confused with undoing what it did.

**Exceptions without expiry.** A temporary deviation approved eighteen months ago is now how the system runs.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. Who can change this system's prompt, and what process do they follow?
2. When did the retrieval corpus last change? Was that classified as a change?
3. Show me a change classified Material and the regression run that followed it.
4. The provider changed the model in March. What did you do, and how long did it take?
5. Which change in the last year should have triggered scope re-determination? Did it?
6. Show me an incident where the output was wrong but the system was fully available. How was it detected?
7. For your last AI incident, what was the root cause? Was it a design cause or a model cause?
8. Which of your validation cases originated in an incident?
9. Can you disable this system's action authority without stopping it entirely? Who can do that at 2am?
10. Has disablement been tested? What was the time to effect, and what happened to work in flight?
11. If you disable it, what undoes what it already did?
12. How many exceptions are currently open, and how many are past their expiry date?

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: CHG-001
  risk: >
    Behaviour-determining artifacts outside the code base — prompts,
    policies, retrieval corpora, tool permissions — may change without
    passing through change control.
  objective: >
    Bring the full behavioural change surface under governance.
  control: >
    Change control covers model and version, prompt and policy text,
    retrieval corpus and configuration, embedding model, tool
    definitions and permissions, system-of-record access, checkpoint
    design, output constraints, evaluation corpus, and served
    population. Each change classified before effect.
  evidence:
    - change register covering all surfaces
    - classification records
    - approval records by class
  owner: system owner
  frequency: per change
  trigger: any change to a governed surface
  severity: high
```

```yaml
- id: CHG-002
  risk: >
    Changes may be classified by technical size rather than by effect on
    authority, population, or scope status.
  objective: Ensure classification reflects consequence.
  control: >
    Any change granting or broadening action authority is Major
    regardless of technical size. Any change that would alter the
    Section 01 scope determination triggers re-determination before
    deployment. Material and Major changes require regression against
    the retained baseline.
  evidence:
    - classification rationale per change
    - regression results
    - scope re-determination records where triggered
  owner: second-line governance function
  frequency: per change
  trigger: material or major change
  severity: high
```

```yaml
- id: CHG-003
  risk: >
    Provider-initiated change may be accepted by default because it did
    not arrive through the change request path.
  objective: >
    Route detected provider change through assessment and decision.
  control: >
    On detection per MON-003: impact assessment, regression against
    baseline, classification by observed behavioural effect rather than
    provider description, and documented decision to accept, mitigate,
    or disable within a defined period. Where regression shows material
    movement at Tier 3 or 4, default to restriction pending assessment.
  evidence:
    - provider change detection record
    - regression comparison
    - classification and decision record with date
  owner: AI governance function
  frequency: per detected change
  trigger: provider change detection, regression variance
  severity: high
```

```yaml
- id: CHG-004
  risk: >
    Characteristic AI failures produce no operational signal and may not
    be recognised or handled as incidents.
  objective: >
    Ensure AI-specific failures enter incident management and generate
    design-level learning.
  control: >
    Incident taxonomy includes AI-specific types with defined detection
    routes. Investigation uses the reconstruction record per MON-001.
    Root cause must reach a design cause. Each incident is converted
    into a validation case in the corpus per VAL-002.
  evidence:
    - AI incident taxonomy with detection routes
    - incident records with reconstruction
    - root cause analyses reaching design
    - validation cases traceable to incidents
  owner: business owner with AI governance function
  frequency: per incident
  trigger: incident detection
  severity: high
```

```yaml
- id: CHG-005
  risk: >
    Disablement may be unavailable at the granularity needed, or
    documented but untested, so that a misbehaving system continues
    operating while a decision is deliberated.
  objective: Ensure graduated, exercisable disablement.
  control: >
    Document the available disablement levels — revoke action authority,
    revoke specific access, route to human, full stop — with invocation
    authority including out-of-hours alternates, time to effect,
    in-flight work handling, reversal responsibility, interim process,
    and re-enablement criteria. Test at Tier 4; an untested path is
    treated as absent.
  evidence:
    - disablement procedure by level
    - authority and alternate designation
    - test record with measured time to effect
    - in-flight and reversal handling record
  owner: system owner with business owner
  frequency: at onboarding and periodically
  trigger: new Tier 3 or 4 system, architecture change, periodic test
  severity: high
```

---

## 9. Limitations

The change classification thresholds are provisional and deliberately generic. Institutions with an existing change taxonomy should map to it rather than operate two schemes, and the mapping exercise will surface disagreements about what counts as material that are worth having explicitly.

Bringing prompts and retrieval corpora under formal change control has a real cost and will slow iteration, which is frequently the reason these systems were adopted. The framework's position is that the change surface determines behaviour and must therefore be governed, but institutions should expect tension between this control and delivery velocity, and should resolve it by tier rather than uniformly.

Disablement testing at Tier 4 may not be possible in production without business disruption. Testing in a production-equivalent environment is a reasonable substitute where the environment genuinely reflects production integration, which is a stronger condition than it appears.

The framework does not address regulatory incident reporting obligations, which vary by incident type, jurisdiction, and institution, and may impose notification requirements and timelines this section does not describe.

Reversal of actions already taken is treated here as an operational question and is not solved by this framework. For some action types — external communications, regulatory submissions, executed payments — reversal is not available at all, which is why Section 03 treats reversibility as an input to tiering rather than as a control that can be added afterwards.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
