# 06 — Effective Challenge and Human Oversight

**Framework section 6 of 8**
**Sources verified:** 17 August 2026

---

## 1. Why this matters

Two controls appear in almost every AI governance framework and are, in practice, the two least likely to be doing what the framework assumes.

The first is independent challenge. An institution records that its systems are challenged by a function with appropriate expertise. Whether that function can actually mount a technical challenge to a retrieval design, a tool permission model, or an evaluation methodology is a different question, and one that is rarely asked because asking it sounds like an accusation.

The second is human oversight. Almost every AI-enabled workflow of consequence has a human in it somewhere, and that human is frequently the control that justifies the system's tier, its validation posture, and its deployment approval. Whether the human is positioned to detect the failure they are nominally preventing is, again, rarely tested.

Both controls share a property that makes them dangerous: they are documented as present and their effectiveness is assumed. A framework that credits them without evidence has replaced a control with a description of a control.

---

## 2. Current authoritative position

> **SOURCE**

The revised guidance describes **effective challenge** as the critical analysis conducted by objective experts who evaluate model risk and effect appropriate changes throughout the model lifecycle, from model development to ongoing monitoring. It states that effective challenge is performed by individuals with the appropriate expertise to conduct a critical and objective challenge, sufficient independence to maintain objectivity, and the organisational standing and influence to effect any change.

This is a notable compression relative to the superseded 2011 guidance, which discussed independence mechanisms at considerably greater length, including compensation structures intended to reinforce it. The revised guidance instead states that the quality of the validation process depends on the rigour and effectiveness of the review rather than on the organisational structure of the banking organization's risk management function, and that technical knowledge and modelling expertise enable appropriate analysis, meaningful critique, and sound judgment about model performance and risk.

On governance more broadly, the guidance states that model risk management benefits from clear roles and responsibilities with well-defined accountability, including with respect to potential conflicts of interest such as misalignment of incentives between reporting lines. It states that sound governance practices delineate the individuals responsible for key activities throughout the lifecycle. Where internal audit forms part of model risk management practices, its role is generally to evaluate whether those practices are rigorous and effective and whether related policies are implemented accordingly, rather than to duplicate development or validation.

The guidance also notes that effective model use depends on a clear understanding of a model's limitations, and that users of model output benefit from understanding and communicating limitations, monitoring performance, and supplementing model output with complementary analysis.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

### Applicability note

As elsewhere, this material appears in guidance that does not apply to generative or agentic AI. The three attributes of effective challenge — expertise, independence, standing — are used here as a well-constructed starting point rather than an applicable standard.

---

## 3. Boundary and gap

> **INTERPRETATION**

### Competence is the binding constraint

Of the three attributes the source identifies, independence and standing are organisational questions an institution can address through structure. Expertise is not, and for these systems it is the one most likely to be absent.

The expertise required to challenge a quantitative model is real, hard-won, and largely non-transferable to this problem. A validator who can interrogate a survival model's hazard specification, assess variable selection, and reconstruct a back-test has skills that do not extend to assessing whether a tool permission model is over-broad, whether a retrieval corpus creates an injection surface, whether an evaluation suite discriminates, or whether a multi-step chain retains its constraints.

This is not a deficiency in those professionals. It is a different discipline that did not exist when most of them trained. Framing it as a competence gap in individuals produces defensiveness and no remediation; framing it as a competency the function must acquire produces a hiring, training, and sourcing question that an institution can actually answer.

The practical consequence is that an institution can satisfy the independence and standing requirements completely and still have no effective challenge, because the challenger cannot formulate the question that would expose the problem. A challenge function that reviews an AI system's documentation and finds it well-organised has performed a review, not a challenge.

### What a credible challenger must be able to contest

> **INTERPRETATION**

Challenge is only effective if the challenger can contest the choices that actually carry risk:

- architecture and task decomposition, including whether the decomposition is the source of a failure mode
- model selection, and what evidence supported it
- retrieval design, corpus scope, currency, and the injection surface it creates
- prompt and policy enforcement, and whether enforcement is testable or merely stated
- evaluation design, and specifically whether the validation suite discriminates
- tool permissions and action boundaries against effective configuration
- human checkpoint design and its tested effectiveness
- vendor evidence and its limits
- monitoring design, and what it would not detect
- change and version management
- the quality of the evidence itself, as distinct from its volume

An institution should be able to name who can do this. If the answer is a single individual, that is a concentration risk. If the answer is nobody, that is the finding.

### Human oversight is a design problem, not a checkbox

> **INTERPRETATION**

The distinction that matters:

```text
A human can review the output
                vs.
A human is positioned to detect and prevent the material error
```

The first is nearly always true and nearly always irrelevant. The second requires conditions that are frequently absent:

**An independent signal.** The reviewer needs some basis for judging correctness other than the output itself. A fluent, well-structured, confident wrong answer is indistinguishable from a right one without reference to the underlying evidence. A reviewer given only the output is not reviewing; they are reading.

**Time proportionate to the task.** Verifying a citation means opening the source. Checking a calculation means redoing it. A review budget of forty seconds per item does not permit either.

**Volume within human capacity.** Attention degrades with repetition, and the degradation is steepest precisely when the base rate of error is low, because the reviewer's prior becomes "this is fine."

**Authority to reject, and consequence when they do.** A reviewer whose rejections are routinely overridden, or whose throughput is measured while their accuracy is not, is subject to an incentive that will eventually dominate.

**Retained context.** In a multi-step or multi-agent workflow the reviewer often sees only the final output, with the qualifications, uncertainties, and exceptions raised at earlier stages already summarised away. They are reviewing a conclusion whose caveats have been removed.

Automation bias compounds all of these. A reviewer presented with a machine-generated recommendation is measurably more likely to accept it than to reach the same conclusion independently, and the effect strengthens as the system's observed accuracy rises. A system that is right ninety-eight percent of the time trains its reviewers not to catch the other two percent.

### The approval rate signal

> **INTERPRETATION**

A human gate with an approval rate approaching one hundred percent is either superfluous or ineffective, and the record cannot distinguish which. This is the single most available diagnostic for oversight quality and it is rarely examined, because a high approval rate reads as a well-performing system rather than as an uninformative control.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

### Challenge capability

- Name the individuals or function providing challenge for each Tier 3 and Tier 4 system, and record against the contestable areas in §3 which they can address
- Where capability gaps exist, record them and the plan to close them through hiring, training, or external sourcing, rather than treating the challenge as performed
- Preserve independence and standing per the source attributes: the challenger must not be the builder, and must have authority to require change
- Record challenge outcomes, including challenges raised and rejected, with reasoning. A challenge record containing no disagreement is evidence about the process, not about the system
- Apply the adversarial boundary question from Section 01: for contested design decisions, record the position not taken and who advanced it

### Human oversight design

For every checkpoint credited as a control, document:

- what the reviewer sees, and specifically what independent signal they have
- what failure mode the checkpoint exists to catch
- expected review time per item and the basis for that expectation
- production volume per reviewer per period
- reviewer qualification and training
- authority to reject and escalate, and the consequence of rejection
- what context from earlier stages is preserved and what is summarised away
- how the reviewer's own performance is measured

### Effectiveness testing

Per MAT-003, a checkpoint that reduces assessed tier requires evidence it works. Testing should introduce realistic errors of the type the checkpoint targets into the review queue under production conditions, and measure detection. Detection rates materially below expectation invalidate the tier reduction, not the test.

### Monitoring oversight quality

Track and analyse: approval rate, rejection rate and reasons, review time distribution, escalation rate, and post-review error discovery. Per MON-005, movement in these is a leading indicator of both system change and oversight degradation, and the two are distinguishable only by investigation.

### Where oversight cannot be made effective

Where a checkpoint cannot be designed to be effective — volume too high, no independent signal available, time not affordable — the honest response is to remove the tier credit rather than the checkpoint. The checkpoint may retain value as a sampling or audit mechanism. It does not justify treating the system as lower-authority than it is.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

| Evidence | Demonstrates |
| --- | --- |
| Named challenge function per system, with capability mapping | Challenge is assigned and its scope is known |
| Capability gap register with remediation plan | Gaps are acknowledged rather than assumed away |
| Challenge records including rejected challenges | Challenge occurred and had teeth |
| Checkpoint design record per credited gate | Oversight is designed, not incidental |
| Independent signal specification | The reviewer has a basis for judgement |
| Review time and volume data | Capacity is realistic |
| Effectiveness test results | The gate catches what it targets |
| Approval, rejection, and escalation rates over time | Oversight quality is monitored |
| Post-review error discovery record | What the gate missed is known |
| Reviewer performance measurement basis | Incentives are aligned to accuracy, not throughput |

---

## 6. Common near-misses

> **PROPOSED CONTROL**

**Challenge by review.** The challenge function read the documentation, found it complete, and signed. No design decision was contested.

**Challenge by the builder's own team.** Independence is documented at the function level; in practice the reviewers report to the programme delivering the system.

**Capability assumed from adjacency.** The model risk function performs the challenge because it is the model risk function. Nobody asked whether it can assess a tool permission model.

**The single expert.** One person can genuinely challenge these systems. They are also the reviewer, the escalation path, and on the design team. The control is a person, not a process.

**Reviewer without an independent signal.** The interface presents the system's output and asks for approval. The reviewer's only basis for judgement is the output's own plausibility.

**Confidence score as the signal.** The reviewer is shown the system's self-reported confidence. This is the system grading itself and being believed.

**Approval rate near one hundred percent, uninvestigated.** Read as evidence the system performs well.

**Throughput measured, accuracy unmeasured.** The reviewer's performance metric rewards the behaviour that defeats the control.

**Context stripped before review.** Uncertainties and exceptions raised at stage one have been summarised away by the time a human sees stage four.

**Gate credited without testing.** The checkpoint reduces the assessed tier. Nobody has established that a realistic error would be caught.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

1. Who challenged this system's retrieval design and tool permission model? What did they say?
2. Show me a challenge that was raised and rejected, and the reasoning.
3. Which of the contestable areas in this framework can your challenge function actually address? Which can it not?
4. If your one person who understands these systems left, what happens to challenge?
5. What does the reviewer see at this checkpoint? What independent signal do they have?
6. How many items does a reviewer handle per hour, and how long does verifying one properly take?
7. What is the approval rate at this gate? What does that tell you?
8. Has anyone introduced a realistic error into the review queue and measured whether it was caught?
9. How is the reviewer's performance measured — throughput, accuracy, or both?
10. What was flagged as uncertain at step one that the reviewer at step four never sees?
11. What would this reviewer be unable to detect no matter how carefully they worked?

Question 11 usually produces the design change.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
- id: CHA-001
  risk: >
    Challenge may be performed by individuals lacking the technical
    competence to contest the design decisions that carry the risk,
    satisfying independence and standing while providing no challenge.
  objective: >
    Ensure challenge capability is assessed against the areas requiring
    contest, and gaps are explicit.
  control: >
    Map named challenge resources against the contestable areas for each
    Tier 3 and Tier 4 system. Record capability gaps and remediation
    plans. Do not record challenge as performed for areas no available
    resource can address.
  evidence:
    - challenge capability mapping
    - capability gap register
    - remediation plan
  owner: second-line governance function
  frequency: at onboarding and periodically
  trigger: new system, capability change, personnel change
  severity: high
```

```yaml
- id: CHA-002
  risk: >
    Challenge may be documented without any design decision having been
    contested.
  objective: Ensure challenge is substantive and evidenced.
  control: >
    Record challenges raised, responses, and outcomes, including
    challenges rejected and the reasoning. For contested design
    decisions, record the position not taken and who advanced it.
  evidence:
    - challenge log with outcomes
    - rejected challenge records
    - contested decision records
  owner: challenge function
  frequency: at each validation and material change
  trigger: validation, material change, incident
  severity: medium
```

```yaml
- id: CHA-003
  risk: >
    A human checkpoint credited as a control may not position the
    reviewer to detect the error it exists to prevent.
  objective: Ensure credited oversight is designed to be effective.
  control: >
    Document per checkpoint: what the reviewer sees, the independent
    signal available, the target failure mode, expected and actual
    review time, volume per reviewer, authority to reject, and
    consequence of rejection.
  evidence:
    - checkpoint design record
    - independent signal specification
    - volume and time data
    - escalation authority record
  owner: business owner
  frequency: at design and on volume or design change
  trigger: new checkpoint, volume change, interface change
  severity: high
```

```yaml
- id: CHA-004
  risk: >
    Oversight effectiveness may degrade through automation bias, volume,
    or incentive misalignment without detection.
  objective: Monitor oversight quality as a control in its own right.
  control: >
    Track approval rate, rejection reasons, review time distribution,
    escalation rate, and post-review error discovery. Approval rates
    approaching totality trigger investigation. Reviewer performance
    measurement must include accuracy, not throughput alone.
  evidence:
    - oversight metric trend data
    - investigation records for approval rate anomalies
    - reviewer performance measurement basis
  owner: business owner, reviewed by second line
  frequency: periodic
  trigger: metric threshold breach, volume change
  severity: high
```

```yaml
- id: CHA-005
  risk: >
    Qualifications, uncertainties, and exceptions raised at early stages
    may be summarised away before reaching human review, so the reviewer
    approves a conclusion whose caveats have been removed.
  objective: Preserve material qualification across stages.
  control: >
    Identify qualification-bearing outputs at each stage and require
    their survival to the review point. Test qualification survival as
    part of validation for multi-stage workflows.
  evidence:
    - stage output specification identifying qualifiers
    - qualification survival test results
    - reviewer interface showing preserved context
  owner: interface accountable owner where stages cross components
  frequency: at design and on workflow change
  trigger: workflow change, stage addition
  severity: medium
```

---

## 9. Limitations

The competence argument in §3 is this framework's interpretation. The source identifies expertise as an attribute of effective challenge but does not characterise it as the binding constraint for these systems, and an institution with a well-resourced technology risk function may find independence or standing the harder problem.

CHA-001 requires an institution to record that it cannot challenge parts of its own systems. That is uncomfortable and will be resisted. The framework's position is that recording the gap is better than recording nominal challenge, but institutions should expect this control to generate friction disproportionate to its apparent size.

Effectiveness testing under CHA-003 requires introducing errors into a production review queue, which raises its own operational and ethical questions. Institutions should design this carefully, with reviewers informed that such testing occurs even if not when, and it may not be appropriate in all contexts.

The framework proposes no threshold for what approval rate constitutes a finding, because the appropriate rate depends entirely on the base error rate of the system, which varies. The signal is movement and implausibility, not a specific number.

Automation bias is well-documented in the general literature on human-automation interaction. This framework does not cite specific studies and institutions wishing to ground checkpoint design in that research should consult it directly.

This section assumes checkpoints can be redesigned when found ineffective. Where volume or economics preclude effective oversight, the framework's answer is to remove the tier credit, which may make the system uneconomic. That is the correct outcome and it will not be a welcome one.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
