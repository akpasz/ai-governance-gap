# 09 — Limits of the Model-Risk Analogy

**Framework synthesis**
**Sources verified:** 17 August 2026

---

## Purpose

Sections 01 through 08 build a governance baseline by adapting concepts developed for quantitative models. That adaptation works more often than might be expected, which is why the framework uses it.

This section records where it does not work, and what follows.

Each entry follows the same structure: the assumption traditional model governance makes, why it fails for generative and agentic systems, the practical consequence, and the control this framework proposes in response. Every proposed control is drawn from the preceding sections; nothing new is introduced here.

The entries are ordered roughly by how much of the framework depends on them.

---

## 1. The artifact is stable and the institution controls it

**Traditional assumption.** A validated model is a fixed thing. It changes when the institution changes it, through a process the institution controls, producing an event in the institution's own records.

**Why it breaks.** A hosted foundation model can be updated, replaced, reconfigured, or withdrawn by the provider. The institution's code is unchanged. There is no request, no institution-side ticket, and no approval; notification, where the provider offers it, is awareness rather than assessment.

**Consequence.** Conventional change management is structurally blind to the class of change that most affects these systems, because change management is triggered by someone asking for a change and nobody asked for this one. An institution can hold a complete and accurate change register while running something materially different from what it approved.

**Proposed response.** Provider-initiated change treated as a distinct change class with its own detection-first path (§08, CHG-003). Independent detection through periodic re-measurement rather than reliance on notification (§05, MON-003). Verification that assumed notification obligations actually exist in the executed agreement (§07, TPR-002).

---

## 2. Deterioration produces a signal

**Traditional assumption.** A model that stops performing announces it. Predictions diverge from outcomes, error rates move, back-tests fail. Monitoring detects the divergence.

**Why it breaks.** Behavioural change in a generative system frequently produces no signal. The service is available, latency is normal, outputs remain fluent and well-formed. What moved is a distribution — a slightly higher rate of unsupported claims, a different threshold for declining, a constraint honoured less reliably at step five.

**Consequence.** Monitoring built around failure detection will not detect the failure. Availability dashboards, error rates, and user feedback are all silent, and the first indication is usually accumulated downstream consequence.

**Proposed response.** A retained validation baseline as a completion criterion for validation rather than an optional artifact (§04, VAL-003), against which scheduled regression and production distribution monitoring can detect movement (§05, MON-004). Override and escalation rates monitored as leading indicators (§05, MON-005).

---

## 3. The output is an estimate that something else acts on

**Traditional assumption.** A model produces a quantitative estimate. A person or a downstream process converts it into a consequence. Exposure measures how significant the estimate is to that decision.

**Why it breaks.** For an agentic system the output can be the action. When the system writes to a system of record, sends a communication, or releases a payment, there is no interval between estimate and consequence in which an error could be caught.

**Consequence.** The source materiality construct — purpose together with exposure — remains sound but does not capture the dimension that most distinguishes these systems. Detection becomes retrospective by necessity, and the relevant control shifts from review to reversibility.

**Proposed response.** Authority assessed as a dimension separate from materiality, modulating control intensity (§03). Reversibility assessed per action and tested rather than assumed (§03). Graduated disablement that can revoke action authority without stopping the system (§08, CHG-005).

---

## 4. Developmental evidence exists and can be examined

**Traditional assumption.** Conceptual soundness validation inspects design choices, assumptions, variable selection, development data, and developmental testing.

**Why it breaks.** For a frontier model none of this is available. Training data composition, methodology, and parameters are proprietary and will not be disclosed. The institution cannot examine the construction of the component carrying most of the capability.

**Consequence.** An institution attempting conventional conceptual soundness validation produces a document describing what it could not examine. Worse, it may conclude that because it tested the system and the system performed, the model has been validated.

**Proposed response.** Three separate validation objects — foundation model, application system, interface — with every validation record stating which it covers and what it does not establish (§04, VAL-001). Foundation model characterisation replacing validation, with the limits of examination stated explicitly. Behavioural validation against a controlled corpus as the available substitute, consistent with the guidance's own statement that assessments such as benchmarking to other models may be more practical for some models than evaluating theoretical construction (quoted in §04).

---

## 5. Ground truth is available

**Traditional assumption.** Outcomes analysis compares model outputs to real-world outcomes. There is a right answer, and it eventually arrives.

**Why it breaks.** Many generative tasks have no verifiable correct output. A synthesis, a summary, a drafted narrative: these can be better or worse without being right or wrong, and no outcome arrives later to settle it. Where a grader is used, the result reflects the grader.

**Consequence.** Back-testing has no direct equivalent. Results reported as pass rates on unverifiable tasks are measurements of the grading method presented as measurements of the system.

**Proposed response.** Validation cases classified by verification method — deterministic, heuristic, or judgment-based — with results reported separately by class, and grading methods documented including the identity of any model performing grading (§04, VAL-005).

---

## 6. A validation suite that passes is evidence

**Traditional assumption.** Testing against a suite and passing demonstrates the model works.

**Why it breaks.** Generative systems are fluent by construction. A suite assembled from representative examples, with no absent answers and no adversarial construction, will be passed by a system that fabricates confidently. The pass rate looks identical either way.

**Consequence.** Validation evidence can be entirely real and demonstrate nothing, and the defect is invisible in the results.

**Proposed response.** Per-case discrimination rationale — what a failing system does that a passing system does not — and verification by deliberate corruption of known-good responses at least once per corpus version (§04, VAL-002). Cases covering absent information specifically, since that is where a fluent system fails most confidently.

---

## 7. A human in the loop is a control

**Traditional assumption.** Human review of model output catches errors before they have effect.

**Why it breaks.** A fluent, well-structured, confident wrong answer is indistinguishable from a right one without reference to the underlying evidence. A reviewer with no independent signal, insufficient time, high volume, and an accuracy-blind performance metric is not positioned to detect anything. Automation bias strengthens as the system's observed accuracy rises, so the better the system performs the less likely the reviewer is to catch the exception.

**Consequence.** Human oversight is frequently the control justifying a system's tier, its validation posture, and its approval, while being the control least likely to operate as assumed. Approval rates near totality are read as evidence the system performs well rather than as evidence the gate is uninformative.

**Proposed response.** Checkpoint design documented including the independent signal available, expected and actual review time, and volume (§06, CHA-003). Effectiveness tested against realistic introduced error before a checkpoint may reduce assessed tier (§03, MAT-003). Oversight quality monitored as a control in its own right, with approval rate anomalies triggering investigation (§06, CHA-004). Where oversight cannot be made effective, the tier credit is removed rather than the checkpoint.

---

## 8. Risk sits at the level of the model

**Traditional assumption.** The model is the unit of risk, the unit of validation, and the unit of inventory.

**Why it breaks.** For these systems risk emerges from composition. The same foundation model with a different prompt, corpus, tool set, or permission model is a different risk. And a single workflow may contain components with genuinely different governance statuses — an excluded generative component and an independently qualifying quantitative model.

**Consequence.** A single inventory status for a hybrid workflow conceals an in-scope model inside an out-of-scope wrapper, or the reverse. Neither component owner is responsible for the boundary between them, so nobody validates it.

**Proposed response.** Component-level inventory with a workflow record, and the three-record rule for hybrid systems (§02, INV-002). Shared responsibility with single-point accountability for the interface, with a named escalation authority (§02). Interface validated as an object in its own right, including behaviour under upstream failure and whether downstream validation used representative inputs (§04, VAL-004).

---

## 9. Independent review means competent review

**Traditional assumption.** Effective challenge requires expertise, independence, and standing. Institutions address this structurally.

**Why it breaks.** Independence and standing are organisational questions. Expertise is not, and the expertise required to challenge a retrieval design, a tool permission model, an evaluation suite's discriminative power, or a multi-step chain's constraint retention is a different discipline from quantitative model validation. An institution can satisfy independence and standing completely and have no effective challenge, because the challenger cannot formulate the question that would expose the problem.

**Consequence.** Challenge degrades into review. Documentation is found complete and no design decision is contested.

**Proposed response.** Challenge capability mapped against the areas requiring contest, with gaps recorded rather than assumed away (§06, CHA-001). Challenge records including challenges raised and rejected, since a challenge log containing no disagreement is evidence about the process rather than the system (§06, CHA-002).

---

## 10. Individual assessment is sufficient

**Traditional assumption.** Models are assessed individually, with aggregate risk arising from interactions and shared assumptions among distinct models.

**Why it breaks.** Ten separately immaterial generative workflows are frequently one foundation model, one prompt pattern, and one retrieval corpus, differing only in the business process served. They are not ten independent systems; they are one thing appearing in the inventory ten times.

**Consequence.** A common-mode failure or a single provider event affects the whole population simultaneously. Per-workflow materiality assessment, however diligent, will not surface this.

**Proposed response.** Shared-dependency view maintained across the inventory with combined exposure assessed, and controls applied at the aggregate tier where aggregate exposure exceeds individual materiality (§03, MAT-005). Provider concentration made visible and accepted at an appropriate level (§07, TPR-004).

---

## 11. The institution holds the artifact

**Traditional assumption.** A licensed vendor model, once installed, keeps working if the vendor fails. The contingency problem is support.

**Why it breaks.** A hosted model dependency leaves the institution holding nothing. Withdrawal, deprecation, outage, or termination stops the capability. And substitution is not component swapping: every behavioural property established during validation belonged to a composition including that model, so switching invalidates the baseline.

**Consequence.** Forced migration collapses the timeline available for revalidation, and an exit plan naming an alternate model without a validated baseline on it is a plan for degraded, unvalidated operation.

**Proposed response.** Contingency maintained per dependency and tested at Tier 4, with the revalidation scope and duration estimated in advance (§07, TPR-003). Deprecation posture and notice periods recorded (§05, MON-006). This is the one place the framework takes a position running against the direction of a change in supervisory guidance, and it is marked as such in §07.

---

## 12. Behaviour is determined by code

**Traditional assumption.** What a system does is determined by its code, and change control over code is change control over behaviour.

**Why it breaks.** Prompts, policy text, retrieval corpora, embedding models, and tool permissions all determine behaviour and none of them is code. They are typically edited by different people through different paths, most of which leave no governance trace.

**Consequence.** An institution can hold rigorous deployment controls and a complete change register while its systems change behaviour weekly.

**Proposed response.** Change control extended across the full behavioural surface, with classification by consequence rather than technical size, and any change granting or broadening action authority treated as Major regardless of how small it is (§08, CHG-001, CHG-002).

---

## What this list does not resolve

Four problems are named in this framework and not solved by it.

**Foundation model validation.** No method is available to an institution without provider cooperation substantially beyond current practice. The framework substitutes characterisation and is explicit that this is a substitution.

**Residual risk on unlike inputs.** Behavioural validation establishes what a system did on a corpus. Generative systems can fail on inputs that appear similar to those they handle correctly, and the framework does not claim otherwise. Residual risk after validation is larger for these systems than for conventional models.

**Reversal.** For external communications, regulatory submissions, and executed payments, reversal is not available. The framework treats reversibility as an input to tiering rather than as a control that can be added later, which is a way of managing the problem rather than solving it.

**Economics of effective oversight.** Where volume or margin preclude a genuinely effective human checkpoint, the framework's answer is to remove the tier credit, which may make the system uneconomic. That is the correct answer and it is not a solution.

---

## A note on the direction of travel

The revised guidance excludes generative and agentic AI on the stated basis that these technologies are novel and rapidly evolving, and the agencies have signalled a request for information addressing model risk management and banks' use of AI. That request had not been issued as of the verification date of this repository.

If it is issued, and particularly if guidance follows it, several positions in this framework will need revision, and some may be superseded. The framework is dated deliberately and its source register records verification dates for that reason.

Nothing in this section should be read as asserting that current supervisory guidance requires any of the controls proposed. It does not. The framework's argument is narrower: that the analogy to traditional model governance carries further than it might appear, that it breaks in identifiable places, and that an institution which knows where it breaks is in a better position than one applying it uniformly or abandoning it entirely.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
