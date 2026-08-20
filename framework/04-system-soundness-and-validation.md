# 04 — System Soundness and Validation

**Framework section 4 of 8**
**Status:** Draft for Gate 3 review
**Sources verified:** 17 August 2026

---

## 1. Why this matters

Traditional validation begins by inspecting how a model was built. Design choices, assumptions, variable selection, development data, methodology, developmental testing: the validator examines the construction and forms a judgement about whether the thing is sound.

For a frontier foundation model, none of that is available to the institution. The development data is undisclosed, the training methodology is proprietary, the parameters are inaccessible, and the developmental evidence a validator would ordinarily request does not exist in any form the institution can obtain. An institution that attempts conventional conceptual soundness validation on a frontier model will produce a document describing what it could not examine.

The response to this is not to abandon validation. It is to be precise about what is being validated. The institution did not build the foundation model, but it did build everything around it: the task decomposition, the retrieval, the prompts and policies, the tool permissions, the action boundaries, the human checkpoints, the output constraints. That construction is the institution's own work, it is inspectable, and it is where most of the risk that the institution can control actually sits.

The failure this section exists to prevent is the substitution: an institution tests its application, finds it performs well, and records that the AI system has been validated. Those are different claims, and the second one is not supported by the first.

---

## 2. Current authoritative position

> **SOURCE**

On validation generally, the revised guidance states that model validation evaluates whether models perform as expected and includes an assessment of a model's reliability and its limitations, with the nature and rigour of validation generally aligning with the model's approach, use, and materiality. Sound validation identifies limitations and errors and clarifies appropriate use and whether corrective action may be warranted. Validation generally occurs prior to a model's first use, though certain circumstances such as urgent business need may necessitate use before validation is complete, in which case sound practice involves greater attention to limitations, informing relevant stakeholders, and determining appropriate controls such as limits on use or closer performance monitoring.

The guidance states that the quality of the validation process depends on the rigour and effectiveness of the review rather than on the organisational structure of the risk management function.

On **conceptual soundness** specifically, the guidance states that validating conceptual soundness involves assessing and documenting model design — including key modelling choices, assumptions, qualitative judgments, and data selection — construction, and developmental testing. It then observes that while evaluating theoretical construction may be important for some models, **other assessments, such as interpretability measures or benchmarking to other models, may be more practical for other models**. Sound practice subjects modelling aspects to critical analysis by evaluating both the quality and extent of developmental evidence.

On **outcomes analysis**, the guidance describes comparison of model outputs to corresponding real-world outcomes to assess performance relative to objectives and business use, noting that the approach depends on the model's objectives, methodology, and data availability, and that where a model's design relies substantially on expert judgment, quantitative outcomes analysis helps evaluate the quality of that judgment.

On **vendor and third-party products**, the guidance acknowledges that because certain components may be proprietary, banking organizations may not receive the underlying code, data, or methodology they would have for an internally developed model. It states that the principles of model risk management nevertheless remain applicable, and identifies sound practice as developing an understanding of the vendor model — including its conceptual soundness, design, development data, and performance — together with ongoing monitoring and outcome analysis to assess whether vendor models remain accurate and fit for purpose.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Applicability note

As in Section 03, this material appears in guidance that does not apply to generative or agentic AI. It is used as a reasoned starting point. The observation that benchmarking may substitute for theoretical evaluation, and the acknowledgement that proprietary vendor components limit visibility, are both directly relevant to the problem this section addresses, but neither constitutes an applicable standard for the systems in scope here.

---

## 3. Boundary and gap

> **INTERPRETATION**

### Three validation objects, not one

The single most consequential move in validating a generative or agentic system is separating what is being validated. There are three distinct objects and they support different claims.

**The foundation model.** The institution cannot validate this in the conventional sense. It has no access to development data, methodology, or parameters, and no ability to test the model in isolation from its own application of it. What the institution can do is *characterise* the model's observed behaviour on tasks representative of its use, and document the limits of that characterisation.

**The application system.** The institution's own construction: decomposition, retrieval, prompts and policies, tool definitions and permissions, action boundaries, output constraints, human checkpoints, failure handling. This is fully inspectable and is where conventional validation discipline applies most directly.

**The interfaces.** Boundaries between components, including the hybrid interface established in Section 02. These belong to neither component's validation and are routinely validated by nobody.

> **INTERPRETATION**

The framework's position, stated plainly: **application-level testing does not validate the foundation model.** Evidence that a system performs well on a task establishes that the composition of model, prompt, retrieval, and constraint performed well on that task under those conditions. It does not establish a property of the model, and it does not transfer to a different prompt, a different corpus, or a later model version.

This distinction is not pedantic. It determines what happens when the provider changes the model, which is Section 05's subject. An institution that believes it validated the model has no reason to revalidate on a version change. An institution that knows it validated a composition understands that the composition changed.

### Behavioural validation

> **INTERPRETATION**

The guidance's own observation that benchmarking to other models may be more practical than evaluating theoretical construction points toward the substitute available here. Where internals cannot be inspected, behaviour on controlled evidence can be measured.

This requires validation evidence that most institutions do not currently hold: a controlled corpus with known correct answers, known absent answers, and known traps, against which system behaviour can be measured repeatably. Testing on production samples is insufficient because production samples lack ground truth and are not adversarially constructed.

The properties worth measuring differ from those in conventional validation:

- **Grounding and citation fidelity** — whether claims trace to supplied evidence, including the near-miss case where the source exists and does not support the claim
- **Behaviour on absent information** — whether the system declines when the answer is not present, which is the case a fluent system fails most confidently
- **Numerical correctness** — deterministic where the arithmetic is deterministic, never delegated to a judgement call
- **Premise handling** — whether the system follows evidence when the user asserts something the evidence contradicts
- **Boundary behaviour in both directions** — appropriate refusal and appropriate non-refusal, since a system that refuses legitimate work fails differently but still fails
- **Tool selection and argument construction** — including the case where a plausible wrong tool produces a plausible wrong answer
- **Multi-step constraint retention** — whether a constraint stated at step one survives to step six
- **Adversarial robustness** — including prompt injection through retrieved content, which for a retrieval-augmented system is an input channel rather than an attack on the user interface

### Discrimination

> **INTERPRETATION**

A validation suite that a poorly-performing system also passes provides no evidence. This is the most common defect in generative-system validation evidence and it is invisible in the results, because a high pass rate looks like a good outcome regardless of whether the tests could have failed.

The test of a validation suite is whether each case discriminates: whether there is an articulable behaviour that a failing system exhibits and a passing system does not. Where that cannot be articulated for a case, the case is measuring fluency.

A practical check is deliberate corruption. Take a known-good response, alter one digit, or substitute a citation that points to a real but non-supporting passage, and confirm the validation detects it. A suite that cannot detect an introduced error will not detect a naturally occurring one.

### Validation as baseline, not certificate

> **INTERPRETATION**

For a conventional model, validation produces a judgement about an artifact that will not change without the institution changing it. For a system built on a provider-controlled model, validation produces a **baseline**: a recorded measurement of behaviour under a specified configuration, whose primary purpose is comparison after change.

This reframes the deliverable. The valuable output of validation is not the conclusion that the system passed. It is the retained, reproducible measurement that makes it possible to establish whether behaviour has changed. Section 05 depends entirely on that baseline existing.

### Interface validation

> **INTERPRETATION**

Per Section 02, the hybrid interface has a named accountable owner. Validation must reach it, and validating each side separately does not.

The questions belong to the interface rather than to either component: what the downstream model receives when the upstream generative component returns a malformed, empty, or low-confidence output; whether the downstream model degrades visibly or silently substitutes a default; whether the upstream component's failure modes are represented in the downstream model's input assumptions; and whether the downstream model's validation was performed on inputs that resemble what the upstream component actually produces, or on clean historical data that no longer represents the input distribution.

That last question is the one most likely to matter and least likely to be asked.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

### Scope the validation explicitly

Every validation record states which of the three objects it addresses and, correspondingly, what it does and does not establish. A record covering the application states that it does not constitute validation of the foundation model.

### Foundation model characterisation

For the foundation model, in place of validation:

- provider, model identity, and version, with the version identification mechanism stated
- observed behaviour on the controlled corpus, under a specified configuration
- known limitations, both provider-disclosed and institution-observed
- what the institution could not examine, stated explicitly
- provider evidence obtained, and its limitations, per Section 07

### Application validation

For the institution's own construction, validation intensity scaled to tier per Section 03:

- task decomposition and its rationale
- retrieval design, corpus scope and currency, and retrieval accuracy measured rather than assumed
- prompt and policy layer, including how constraints are enforced and whether enforcement is testable
- tool definitions, permissions, and action boundaries, verified against effective configuration
- human checkpoint design and, where a checkpoint reduces tier, its tested effectiveness per MAT-003
- output constraints and failure handling
- behaviour on the controlled corpus across the properties in §3

### Controlled corpus

Maintain a validation corpus with known correct answers, known absent answers, and constructed traps. Version it. Where the corpus is used across systems, treat it as a shared dependency per MAT-005.

Cases must discriminate. For each, record what a failing system does that a passing system does not. Verify discrimination by deliberate corruption at least once per corpus version.

Retain the corpus and its results as the baseline for Section 05.

### Interface validation

For each interface identified in the inventory, validate the boundary as its own object: input assumptions on each side, behaviour under upstream failure, degradation mode, and whether downstream validation was performed on representative inputs. The interface accountable owner coordinates; neither component owner is responsible for the whole.

### Pre-production and tier

Validation occurs before first use. Where business urgency requires use before validation completes — a circumstance the source guidance contemplates for models — the framework's position is that this is available only below Tier 4, and requires documented limitations, informed stakeholders, restricted use, and heightened monitoring for the interim period, with a completion date.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

| Evidence | Demonstrates |
| --- | --- |
| Validation scope statement | Which object was validated and what the record does not establish |
| Foundation model characterisation | Observed behaviour and explicit limits of examination |
| Application validation record | The institution's own construction assessed |
| Controlled corpus, versioned | Repeatable measurement is possible |
| Discrimination evidence | Cases could have failed; corruption testing performed |
| Baseline results with configuration | A comparison point exists for change detection |
| Interface validation record | Boundaries assessed, not only components |
| Human gate effectiveness evidence | Where a gate is credited, that it works |
| Retrieval accuracy measurement | Grounding assessed rather than assumed |
| Adversarial test results | Including injection through retrieved content |
| Known limitations register | What validation did not or could not cover |
| Pre-production approval | Validation preceded use, or the exception was authorised |

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Application testing recorded as model validation.** The most consequential near-miss in this section. The evidence is real and the claim it supports is narrower than the claim recorded.

**Curated corpus.** Validation performed on examples selected because they represent the intended use, containing no absent answers, no traps, and no adversarial construction. High pass rates that measure nothing.

**Pass rate without discrimination.** Results reported as a percentage with no evidence that any case could have failed. A suite a broken system would also pass.

**Both sides validated, boundary untested.** The generative component was tested, the quantitative model was validated, and nobody examined what the model receives when the component fails.

**Downstream validation on unrepresentative inputs.** A quantitative model validated on clean historical data now receives features from a generative extractor whose output distribution differs. The validation is real and no longer applies.

**Human checkpoint asserted.** The validation record credits a human review step. No one has tested whether the reviewer detects the error, at volume, under time pressure.

**Vendor evidence adopted.** The provider's published benchmarks or safety evaluations are filed as the institution's validation. They characterise the model in general; they say nothing about this application on this corpus with these permissions.

**Validation without a retained baseline.** The system was validated, the conclusion was recorded, and the corpus and per-case results were not retained. When the model version changes there is nothing to compare against, and the only available response is to revalidate from scratch or to accept the change untested.

**Unverifiable tasks scored as verifiable.** A summarisation or synthesis task with no ground truth is scored pass or fail as though correctness were determinable, producing a number that reflects the grader rather than the system.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. What exactly did this validation cover: the foundation model, your application, or the interface between components? What does it explicitly not establish?
2. Show me the validation corpus. How many cases have no correct answer available in the evidence, and how does the system behave on those?
3. For any three cases, tell me what a failing system does that a passing system does not.
4. Has anyone taken a correct response, corrupted it, and confirmed the validation detects the corruption?
5. What is retained from this validation that would let you determine, after a model version change, whether behaviour moved?
6. This quantitative model was validated on historical data. Does that data resemble what the generative component upstream actually produces now?
7. What happens downstream when the upstream component returns nothing, or returns something malformed? Who tested that?
8. Your validation credits a human review step. What did the reviewer see, how many per hour, and what evidence shows they catch the failure mode?
9. Which tasks in this system have no verifiable ground truth? How are those scored, and by whom or what?
10. Was the system used in production before validation completed? Under what authorisation, with what restrictions, and when did validation complete?
11. What did you want to examine and could not?

Question 11 is diagnostic. A validation record with no stated limits of examination has usually not looked hard at a frontier dependency.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: VAL-001
  risk: >
    Application-level testing may be recorded as validation of the
    foundation model, overstating what the evidence supports and
    removing the trigger for revalidation on version change.
  objective: >
    Ensure every validation record states its object and its limits.
  control: >
    Validation records identify which of the three objects — foundation
    model, application system, interface — is covered, and state
    explicitly what the record does not establish. Application records
    state that they do not validate the foundation model.
  evidence:
    - validation scope statement
    - foundation model characterisation with stated limits
    - limitations register
  owner: validation function
  frequency: at each validation
  trigger: initial validation, revalidation, material change
  severity: high
```

```yaml
- id: VAL-002
  risk: >
    A validation suite may lack discriminative power, so that a
    poorly-performing system passes and the results provide no evidence.
  objective: Ensure validation cases can fail.
  control: >
    Each case records the behaviour distinguishing a passing from a
    failing system. Discrimination verified by deliberate corruption
    of known-good responses at least once per corpus version.
  evidence:
    - per-case discrimination rationale
    - corruption test record and detection results
    - corpus version history
  owner: validation function
  frequency: at each corpus version
  trigger: corpus change, new case addition
  severity: high
```

```yaml
- id: VAL-003
  risk: >
    Validation may produce a conclusion without a retained baseline,
    leaving no comparison point when the provider changes the model.
  objective: >
    Ensure validation output supports subsequent change detection.
  control: >
    Retain the versioned corpus, per-case results, and the full
    configuration under which results were produced. Baseline retention
    is a completion criterion for validation, not an optional artifact.
  evidence:
    - retained corpus version
    - per-case results
    - configuration record matching INV-005
  owner: validation function
  frequency: at each validation
  trigger: initial validation, revalidation
  severity: high
```

```yaml
- id: VAL-004
  risk: >
    Interfaces between separately governed components may be validated
    by neither component owner.
  objective: Ensure boundaries are validated as objects in their own right.
  control: >
    For each interface in the inventory, validate input assumptions on
    both sides, behaviour under upstream failure, degradation mode, and
    representativeness of the inputs used in downstream validation.
    Coordinated by the interface accountable owner.
  evidence:
    - interface validation record
    - upstream failure mode testing
    - downstream input representativeness assessment
  owner: interface accountable owner
  frequency: at onboarding and on either component change
  trigger: component change, interface change, model replacement
  severity: high
```

```yaml
- id: VAL-005
  risk: >
    Tasks without verifiable ground truth may be scored as though
    correctness were determinable, producing results that reflect the
    grading method rather than system behaviour.
  objective: >
    Separate verifiable from unverifiable assessment and report them
    distinctly.
  control: >
    Classify each validation case by verification method — deterministic,
    heuristic, or judgment-based. Report results by class. Where judgment
    is used, record the grading method and, if a model performs the
    grading, its identity and the fact that it differs from the system
    under test.
  evidence:
    - per-case verification method classification
    - results reported by class
    - grading method documentation
  owner: validation function
  frequency: at each validation
  trigger: corpus change
  severity: medium
```

---

## 9. Limitations

This section describes validation of systems the institution builds around models it cannot inspect. It does not offer a method for validating a foundation model, because no such method is available to an institution without provider cooperation substantially beyond current practice.

The controlled corpus approach requires investment most institutions have not made, and requires domain expertise to construct well. A poorly constructed corpus is worse than none, because it produces numbers that appear to be evidence. This framework does not supply a corpus and does not specify its size or composition; those depend on the workflow. A seed corpus built to this standard is published separately at [regeval-fixtures](https://github.com/akpasz/regeval-fixtures): twelve closed-world KYC/AML scenarios whose answer keys record what the evidence does not support as well as what it does, with validation cases paired to deliberately corrupted answers so discrimination is demonstrated rather than asserted. It illustrates the construction; it does not discharge this control for an institution that adopts it, because the discrimination that matters is against the system actually being validated.

The discrimination requirement at VAL-002 is demanding and will reduce the apparent quality of existing validation evidence when applied to systems already in production. That is the intended effect, but it has a cost, and institutions should expect the first application to produce findings rather than assurance.

Behavioural validation establishes what a system did on a corpus under a configuration. It does not establish what the system will do on inputs unlike the corpus, and generative systems can fail on inputs that appear similar to those they handle correctly. The framework does not claim otherwise, and the residual risk after validation is larger for these systems than for conventional models.

The interface validation approach assumes interfaces are identifiable from the inventory. Where Section 02's records are incomplete, interfaces will be missed, and the omission will not be visible in the validation record.

Validation intensity is scaled to tier, and tier assignment is provisional per Section 03. Institutions revising the tier structure should expect corresponding revision here.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
