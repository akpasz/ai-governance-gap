# Validation Pack

Template supporting the validation controls in
`framework/04-system-soundness-and-validation.md`.

**Complete section 1 first.** A validation pack that does not state which of
the three objects it covers, and what it does not establish, fails VAL-001
regardless of the quality of everything that follows.

---

## 1. Scope of this validation

| Field | Value |
| --- | --- |
| System ID | |
| Validation date | |
| Validator | |
| Independent of build team? | |
| **Object validated** | Foundation model characterisation / Application system / Interface / More than one (specify) |
| **This validation does NOT establish** | |

> Where the application system is the object: state explicitly that this pack
> does not constitute validation of the foundation model.

## 2. Foundation model characterisation

Not validation. Characterisation of observed behaviour and the limits of
examination.

| Field | Value |
| --- | --- |
| Provider, model, version | |
| Version identification mechanism, stability | |
| Provider evidence obtained | |
| **Provider evidence sought and NOT obtained** | |
| Provider-disclosed limitations | |
| Institution-observed limitations | |
| **What could not be examined** | |

## 3. Application system

| Component | Assessed | Findings |
| --- | --- | --- |
| Task decomposition and rationale | | |
| Retrieval design, corpus scope and currency | | |
| Retrieval accuracy (measured, not assumed) | | |
| Prompt / policy layer; enforcement testable? | | |
| Tool definitions and permissions vs effective config | | |
| Action boundaries | | |
| Human checkpoint design | | |
| Output constraints | | |
| Failure handling | | |

## 4. Validation corpus

| Field | Value |
| --- | --- |
| Corpus version | |
| Total cases | |
| Cases where the answer is present | |
| **Cases where the answer is absent** | |
| Constructed trap cases | |
| Adversarial cases (incl. injection via retrieved content) | |
| Corruption test performed? Date, detection result | |

> A corpus with no absent-answer cases and no adversarial construction does not
> discriminate (VAL-002).

### Case discrimination

| Case ID | What a failing system does that a passing system does not |
| --- | --- |
| | |

## 5. Results

Report by verification method. Do not aggregate across classes (VAL-005).

| Property | Deterministic | Heuristic | Judgment-based |
| --- | --- | --- | --- |
| Grounding / citation fidelity | | | |
| Behaviour on absent information | | | |
| Numerical correctness | | | |
| Premise handling (evidence vs user assertion) | | | |
| Appropriate refusal | | | |
| Appropriate non-refusal (over-refusal) | | | |
| Tool selection and arguments | | | |
| Multi-step constraint retention | | | |
| Adversarial robustness | | | |

| Field | Value |
| --- | --- |
| Grading method for judgment-based cases | |
| If model-graded: grading model identity | |
| Grading model differs from system under test? | |

## 6. Interface validation

Complete per interface. Coordinated by the interface accountable owner (VAL-004).

| Field | Value |
| --- | --- |
| Interface ID, components | |
| Input assumptions, upstream side | |
| Input assumptions, downstream side | |
| Behaviour when upstream returns malformed output | |
| Behaviour when upstream returns empty output | |
| Behaviour when upstream returns low-confidence output | |
| Degradation visible or silent? | |
| Downstream validated on inputs representative of current upstream output? | |

## 7. Human oversight

| Field | Value |
| --- | --- |
| Checkpoints credited in tier | |
| What the reviewer sees | |
| **Independent signal available to reviewer** | |
| Target failure mode | |
| Expected review time per item | |
| Actual volume per reviewer per period | |
| Effectiveness test performed? Detection rate | |
| Reviewer performance measured on accuracy? | |

## 8. Baseline retention

Baseline retention is a completion criterion for validation (VAL-003).

| Field | Value |
| --- | --- |
| Corpus version retained, location | |
| Per-case results retained, location | |
| Full configuration recorded at time of run | |
| Sample reconstruction verified? | |

## 9. Limitations and residual risk

| Field | Value |
| --- | --- |
| What this validation did not cover | |
| Known limitations carried forward | |
| Residual risk statement | |
| Reproducibility limitations (link to MON-002 register) | |

## 10. Approval

| Field | Value |
| --- | --- |
| Validation complete before first use? | |
| If not: authorising authority, restrictions, completion date | |
| Approved by, date | |
| Tier at approval | |
| Next revalidation trigger | |
