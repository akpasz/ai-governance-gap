# 01 — Scope and Boundary

**Framework section 1 of 8**
**Sources verified:** 17 August 2026
**Status of primary sources:** current

---

## Reading conventions

This document separates three layers throughout. The distinction is load-bearing and is used in every section of this framework.

| Label | Meaning |
| --- | --- |
| **SOURCE** | What an authoritative document actually says. Traceable to a cited primary source. |
| **INTERPRETATION** | What that source reasonably implies or leaves open. Our reading, not the agencies'. |
| **PROPOSED CONTROL** | What this repository recommends institutions consider. Neither a requirement nor an agency position. |

Where a passage is unlabelled, it is exposition and carries no authority.

---

## 1. Why this matters

Before an institution can govern an AI-enabled workflow, it has to determine which governance regime applies to it. That determination is now harder than it was, and getting it wrong is expensive in both directions.

Get it wrong in one direction and a generative system is pushed into a model risk management process built for quantitative models, where the validation questions do not fit, the evidence the process demands does not exist, and the exercise consumes validator time without reducing risk. Get it wrong in the other direction and a system that materially affects customers, money, records, or regulated processes is treated as a productivity tool because it sits outside the model inventory.

The second failure can be particularly consequential, and it has a characteristic shape. The model risk function reviews the boundary and concludes, correctly, that the system is out of scope. The first line assumes that a review took place and that the system was cleared. Nobody is wrong on their own terms, and the system executes into the systems of record with no owner. The pattern follows structurally from a scope boundary that shifts without a corresponding reassignment of ownership.

This section exists to make the boundary determination explicit, documented, and reviewable, so that "out of scope for model risk management" is recorded as a routing decision with a destination rather than as an exit.

---

## 2. Current authoritative position

> **SOURCE**

On 17 April 2026, the Board of Governors of the Federal Reserve System, the Office of the Comptroller of the Currency, and the Federal Deposit Insurance Corporation jointly issued revised interagency supervisory guidance on model risk management. The Federal Reserve issued it as SR 26-2; the OCC issued it as Bulletin 2026-13.

The revised guidance **supersedes and replaces** two prior issuances:

- SR 11-7, *Guidance on Model Risk Management* (4 April 2011)
- SR 21-8, *Interagency Statement on Model Risk Management for Bank Systems Supporting Bank Secrecy Act/Anti-Money Laundering Compliance* (9 April 2021)

The OCC additionally rescinded OCC Bulletin 2011-12, OCC Bulletin 2021-19, OCC Bulletin 1997-24 and its appendix, and the "Model Risk Management" booklet of the *Comptroller's Handbook*.

Four elements of the revised guidance define the boundary this framework addresses.

**Definition of "model."** The guidance defines a model as a *complex* quantitative method, system, or approach applying statistical, economic, or financial theories to process input data into quantitative estimates. It expressly excludes simple arithmetic calculations such as those found in spreadsheets, and deterministic rule-based processes and software where no statistical, economic, or financial theories underpin the design or use.

This is narrower than the 2011 definition, which referred to quantitative methods applying statistical, economic, financial, or mathematical theories, techniques, and assumptions. Two changes matter: the addition of "complex," and the removal of "mathematical" from the list of theories.

**Exclusion of generative and agentic AI.** A footnote to the definition states that generative AI and agentic AI models are novel and rapidly evolving and are therefore not within the scope of the guidance. The same footnote states that a banking organization's risk management and governance practices should guide the determination of appropriate governance and controls for tools, processes, or systems not covered by the document. It further states that the principles described in the guidance apply to traditional statistical and quantitative models **and to non-generative, non-agentic AI models**.

**Enforceability.** The guidance states that it does not set forth enforceable standards or prescriptive requirements, and that non-compliance will not result in supervisory criticism. A footnote preserves the backstop: supervisory action may result for violations of law or unsafe or unsound practices stemming from insufficient management of model risk.

**Applicability threshold.** The guidance is expected to be most relevant to banking organizations with over $30 billion in total assets. It may nonetheless be relevant to organizations at or below that threshold with significant model risk exposure arising from the prevalence and complexity of their models, or from activities outside the scope of traditional community banking. The OCC bulletin separately notes that the guidance is applicable to all community banks, subject to the limitations discussed in the guidance.

**Materiality construct.** The guidance establishes that model purpose, together with model exposure, determines model materiality. Model exposure refers to the significance of model output to business decisions and tends to be greater for models affecting larger portfolios or having larger business impact; it can be measured quantitatively. Model purpose is a qualitative consideration concerning the nature and importance of the model, and models developed to help meet regulatory requirements or manage financial risk exposures are generally considered to carry greater risk.

**Forthcoming.** The agencies stated they plan to issue in the near future a request for information addressing model risk management generally and, in particular, banks' use of AI, including generative AI, agentic AI, and AI-based models. As of the verification date above, that request for information has not been issued.

### Primary sources

| Source | Issuer | Date | Type | Status |
| --- | --- | --- | --- | --- |
| [SR 26-2 and attachment](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) | Federal Reserve | 17 Apr 2026 | Supervisory guidance | Current |
| [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html) | OCC | 17 Apr 2026 | Supervisory guidance | Current |
| [SR 11-7](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm) | Federal Reserve / OCC | 4 Apr 2011 | Supervisory guidance | **Superseded** |
| SR 21-8 / BSA-AML Statement | Fed / OCC / FDIC | 9 Apr 2021 | Interagency statement | **Superseded** |

Readers building on this document should quote the primary sources directly rather than relying on the paraphrases above.

---

## 3. Boundary and gap

> **INTERPRETATION**

The revised guidance draws a line but does not draw a map. Four things follow from it that the text does not itself resolve.

**The exclusion is categorical, not risk-based.** A generative system falls outside the guidance because of what it is, not because of what it does. A retrieval-augmented drafting assistant with no ability to affect records and an agentic workflow with authority to write to a system of record are both outside. Everything else in the revised guidance is calibrated by materiality; this boundary is not. The institution therefore has to supply the risk calibration that the guidance supplies for models but not for these systems.

**The exclusion appears transitional in context.** The stated basis is that these technologies are novel and rapidly evolving, and the agencies have signalled a request for information addressing AI and model risk management. The guidance does not state that the exclusion is permanent, and it does not establish an expiration or transition date. It should therefore be treated neither as a permanent exemption nor as an automatically expiring provision. What the text does not say is that the excluded systems carry low risk; an institution reading the exclusion as a risk determination is reading something absent from the source.

**Neither "generative AI" nor "agentic AI" is defined.** The guidance uses both terms without definition. For clear cases this does not matter. For hybrid architectures it matters a great deal, and hybrid architectures are increasingly the norm.

**Non-generative, non-agentic AI remains squarely inside.** This is the branch most often lost in summary coverage, and it is the one that makes the boundary operable. A gradient-boosted fraud model, a neural network credit scorecard, a clustering-based transaction monitoring model: these are AI, and the guidance says its principles apply to them.

> **INTERPRETATION**

The practical consequence is that an institution now has at least three routing outcomes rather than two, and the third has no default owner:

1. In scope for model risk management — traditional quantitative models and non-generative, non-agentic AI models
2. Out of scope as trivial — simple arithmetic, deterministic rule-based processing with no statistical, economic, or financial theory underpinning it
3. Out of scope as generative or agentic — governed by the institution's own risk management and governance practices

Outcome 3 is where this framework applies. It is not an exemption. The guidance is explicit that governance practices should still determine appropriate controls, and separate obligations arising from consumer protection, fair lending, privacy, information security, BSA/AML, third-party risk, operational risk, recordkeeping, and safety and soundness are untouched by a model risk scoping decision. Determining which of those apply to a given use case is an institution-specific legal and compliance question outside the scope of this repository.

### Hybrid and embedded systems

> **INTERPRETATION**

The hardest cases are not systems that are clearly generative or clearly quantitative. They are systems that are both. Three recurring patterns:

**Generative component feeding a quantitative model.** A language model extracts features from unstructured documents; those features become inputs to a conventional scorecard producing a quantitative estimate.

Our interpretation, for the purposes of this framework, is that a quantitative model which independently satisfies the guidance's model definition does not cease to be an in-scope model merely because a generative component supplies inputs to it. The generative component is not thereby brought within the revised guidance. The interface between the two — input quality, failure modes, and the absence of a stable contract between a generative extractor and a downstream model — requires separate governance treatment that neither determination supplies on its own.

This is a framework design choice, not a determination made by the agencies. The guidance does not address this architecture. An institution's second line may reach a different and equally defensible conclusion, and where it does, the institution's reading governs its inventory.

**Quantitative model invoked by an agentic workflow.** An agent calls a pricing or risk model as a tool. The model does not leave scope because an agent called it. The workflow does not enter scope because it called a model. Both determinations hold simultaneously, and the interface between them belongs to whichever governance regime the institution assigns the workflow.

**Generative output shaping a quantitative process.** A model summarises evidence and a human uses that summary when overriding or accepting a quantitative model's output. Nothing changes about the model's scope status, but the override channel has become partly generative, and the model's outcomes analysis is now measuring a process that includes an ungoverned component.

In each pattern the correct answer is that a single system yields more than one scope determination for its parts. Recording one verdict for the whole is where institutions lose the thread.

---

## 4. Proposed governance approach

> **PROPOSED CONTROL**

Treat scope determination as a documented, owned, reviewable decision attached to the AI-enabled workflow, not as a one-time triage performed at intake.

Four propositions follow.

**Determine scope at the workflow level, then decompose.** The unit of determination is the AI-enabled business workflow. Where the workflow contains components with differing scope status, record each component's status separately. A workflow-level verdict alone will hide an in-scope model inside an out-of-scope wrapper, or the reverse.

**Route, do not exit.** Every out-of-scope determination must name the governance regime that receives the system and the individual accountable within it. An out-of-scope determination with no named destination is a control failure regardless of whether the determination itself was correct.

**Apply materiality after routing, not instead of it.** The scope question and the materiality question are separate. Answering "out of scope" tells you which framework applies; it tells you nothing about how much control the system warrants. Materiality assessment follows in section 03 of this framework.

**Re-determine on material change.** Scope status is not permanent. Adding tool authority to a decision-support system, adding a generative component to a scorecard, or replacing a rule-based step with a model can move a system across the boundary without any change to its business description.

### Decision aid

> **PROPOSED CONTROL**
> The following is a proposed governance decision aid. It is not regulatory law, not an agency position, and not a substitute for the institution's own scope policy. It reflects our reading of the revised guidance as of the verification date.

```
Start: an AI-enabled workflow or component
        │
        ▼
Does it produce quantitative estimates by applying
statistical, economic, or financial theories?
        │
        ├── NO ─────────────────────────────────────┐
        │                                            │
       YES                                           │
        │                                            │
        ▼                                            │
Is it a generative or agentic AI model?              │
        │                                            │
        ├── NO ──► Likely IN SCOPE for MRM.          │
        │          Includes non-generative,          │
        │          non-agentic AI models.            │
        │          Route to model risk function.     │
        │                                            │
       YES                                           │
        │                                            │
        ▼                                            ▼
Is it simple arithmetic or deterministic       Is it generative
rule-based processing with no underlying       or agentic?
statistical/economic/financial theory?               │
        │                                            │
       YES ──► OUT OF SCOPE (trivial).              YES
        │      Route to standard technology /        │
        │      operational governance.               │
        │                                            │
        ▼                                            ▼
       NO ──────────────────────────────────► OUT OF SCOPE
                                              (generative / agentic).
                                              THIS FRAMEWORK APPLIES.
                                              Route to named AI
                                              governance owner.
                                              Proceed to materiality
                                              assessment (§03).
        │
        ▼
Does the workflow contain components with
differing scope status?
        │
       YES ──► Record each component separately.
               Do not issue a single verdict.
```

Two guardrails on the aid. It classifies systems, not risk; a Tier 1 assistive tool and a high-authority execution agent exit at the same node. And it assumes the institution's own model risk policy may define scope more broadly than the guidance does, in which case institutional policy governs.

---

## 5. Evidence a bank should be able to produce

> **PROPOSED CONTROL**

For any AI-enabled workflow in production, an institution should be able to produce, on request:

- A scope determination record identifying the workflow, its components, and the scope status of each
- The date of determination, the individual who made it, and the basis
- The governance regime and named accountable owner to which each out-of-scope component was routed, with evidence of acceptance by that owner
- The determination's review trigger conditions and last review date
- Where a determination was contested or revised, the record of the change and its rationale
- For hybrid systems, the component decomposition and the reasoning that produced differing verdicts

The acceptance evidence is the item most often missing. A routing decision that the receiving function never acknowledged is not a routing decision.

---

## 6. Common near-misses

> **PROPOSED CONTROL**

Evidence that looks sufficient at a distance and is not:

**The determination with no destination.** A record stating the system is out of scope for model risk management, with no named receiving function. This is the dominant failure and it is invisible in an inventory that only tracks scope status.

**The stale determination.** A determination made at intake and never revisited, on a system that has since gained tool permissions or been pointed at a new customer population.

**The whole-system verdict on a hybrid architecture.** One scope status recorded for a workflow containing an in-scope scorecard and an out-of-scope generative component.

**The out-of-scope-therefore-unregulated inference.** A determination that treats exit from model risk guidance as exit from all obligations. Consumer protection, fair lending, privacy, BSA/AML, and third-party risk obligations do not turn on model risk scope.

**The policy-guidance conflation.** A determination applying the guidance's definition when the institution's own model risk policy defines scope more broadly. The institution's policy governs its own inventory.

**The superseded citation.** Scope policy, validation templates, or system documentation still citing SR 11-7 or SR 21-8. Both were superseded on 17 April 2026. This is worth a deliberate sweep; the citations are usually embedded in templates rather than in the policy text itself.

**The threshold misread.** An institution at or below $30 billion in assets concluding the guidance is irrelevant, where its model use is prevalent or complex or its activities fall outside traditional community banking.

---

## 7. Implementation questions

> **PROPOSED CONTROL**

Questions a governance, validation, or audit function can ask directly:

1. Show me the scope determination for this workflow. Who made it, when, and on what basis?
2. Does your model risk policy define scope more broadly than the revised guidance? If so, which definition did this determination apply?
3. This workflow was determined out of scope. Which function owns it now, and can that function's owner confirm they accepted it?
4. Does this workflow contain any component that produces quantitative estimates? Was that component assessed separately?
5. What would have to change about this system for its scope status to change? Is that condition monitored?
6. When was this determination last reviewed? What triggered the review, or what triggers one?
7. How many workflows in the inventory carry an out-of-scope determination with no named receiving owner?
8. Do any current policies, templates, or system documents cite SR 11-7 or SR 21-8?
9. For a system at the boundary, what was the argument on the other side, and who made it?

Question 9 is the one that distinguishes a determination from a formality. A boundary case with no recorded counter-argument was probably not assessed.

---

## 8. Control examples

> **PROPOSED CONTROL**

```yaml
id: SCOPE-001
risk: >
  An AI-enabled workflow is determined out of scope for model risk
  management and no other function assumes ownership, leaving it
  in production without governance.
objective: >
  Ensure every out-of-scope determination results in an accepted
  transfer of ownership to a named function and individual.
control: >
  Scope determination record requires a named receiving owner and
  a recorded acceptance before the system may enter production.
evidence:
  - scope determination record
  - named receiving function and individual
  - acceptance confirmation from receiving owner
  - pre-production gate sign-off
owner: ai_governance_function
frequency: event-driven (at determination and at material change)
trigger: new system, material change, periodic review
severity: high
```

```yaml
id: SCOPE-002
risk: >
  A hybrid workflow receives a single scope verdict, concealing an
  in-scope quantitative component inside an out-of-scope wrapper.
objective: >
  Ensure scope is determined per component for workflows containing
  mixed architectures.
control: >
  Scope determination requires component decomposition where the
  workflow contains any component producing quantitative estimates.
evidence:
  - component inventory
  - per-component scope status
  - decomposition rationale
owner: ai_governance_function
frequency: event-driven
trigger: new system, architecture change
severity: high
```

```yaml
id: SCOPE-003
risk: >
  Scope status becomes stale as a system gains capability, and the
  system crosses the boundary without reassessment.
objective: >
  Detect capability changes that alter scope status.
control: >
  Defined re-determination triggers monitored as part of change
  management, including addition of tool authority, addition or
  removal of generative components, and change in output type.
evidence:
  - re-determination trigger definition
  - change records mapped to triggers
  - re-determination outcomes
owner: system_owner
frequency: event-driven
trigger: change classified material or major (see §07)
severity: medium
```

---

## 9. Limitations

This section addresses U.S. federal banking supervisory guidance only. It does not address state supervision, non-bank financial regulation, the EU AI Act, UK regulatory expectations, or any non-U.S. regime. Institutions operating across jurisdictions face obligations this framework does not cover.

The decision aid in §4 is a proposed governance instrument. It has not been reviewed or endorsed by any supervisory agency. Where an institution's own model risk policy defines scope differently, institutional policy governs.

The interpretations in §3, particularly the treatment of hybrid and embedded systems, are our reading of guidance text that does not address those cases directly. Reasonable practitioners may reach different conclusions, and an institution's second line may take a more conservative position. Where this framework's reading and an institution's own reading diverge, the institution's reading governs its inventory.

Nothing here constitutes legal advice or a complete account of obligations applicable to any AI-enabled workflow. Determining which consumer protection, fair lending, privacy, information security, BSA/AML, third-party risk, or recordkeeping obligations attach to a given use case is an institution-specific question requiring legal and compliance input.

The agencies have signalled a forthcoming request for information addressing AI in model risk management. If that request for information is issued, or if guidance follows it, this section will require revision. See `CHANGELOG.md` and `sources/source-register.yaml` for verification status.

---

*Sources verified 17 August 2026. This document reflects primary sources as of that date and is not automatically maintained.*
