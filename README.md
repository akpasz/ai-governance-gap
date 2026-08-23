# ai-governance-gap

**A proposed governance and control baseline for generative and agentic AI in banking.**

*Sources verified 17 August 2026. See [LIMITATIONS.md](LIMITATIONS.md) before use.*
*Primary jurisdiction: U.S. banking organizations. Other regimes impose different or additional obligations.*

---

## The problem

On 17 April 2026, the Federal Reserve, OCC, and FDIC issued revised interagency
guidance on model risk management ([SR 26-2](https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm) /
[OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html)).
It supersedes SR 11-7, which had governed model risk management since 2011, and
SR 21-8, the 2021 interagency statement on BSA/AML model risk.

A footnote to the revised definition of "model" states that generative AI and
agentic AI models are novel and rapidly evolving and are therefore not within
the scope of the guidance. The same footnote states that a banking
organization's own risk management and governance practices should guide the
determination of appropriate governance and controls for tools, processes, or
systems the guidance does not cover, and that its principles do apply to
traditional statistical and quantitative models and to non-generative,
non-agentic AI models.

The exclusion does not remove governance responsibility. It removes the
framework.

That distinction has a practical consequence with a recognisable shape. The
model risk function reviews an AI-enabled workflow and concludes, correctly,
that it is out of scope. The first line assumes a review took place and the
system was cleared. Nobody is wrong on their own terms, and a system that
writes to a system of record ends up with no owner.

This repository is an attempt at a baseline for those systems.

## What this provides

A governance framework an institution can use to take an AI-enabled workflow
and answer: what is it, what can it do, what can go wrong, what evidence
supports its use, who owns it, who challenges it, how is it monitored, what
happens when the underlying model changes, and when must it be switched off.

It treats the workflow — not the foundation model alone — as the governance
object, separates component responsibility from interface accountability, and
treats provider-driven behavioural change as a first-class control problem.
Its validation standard is discrimination: evidence that can show what a
failing system does that a passing one does not.

- **8 framework sections** plus a synthesis, each with source analysis,
  interpretation, proposed controls, evidence requirements, near-misses,
  implementation questions, and stated limitations
- **36 proposed controls**, tiered by system authority and materiality —
  seven adapt concepts present in current guidance, twenty-nine are
  framework-originated, and each carries a `basis` field saying which
- **2 templates**, **1 checklist**, **2 synthetic worked examples**
- A **source register** recording what is current, superseded, and rescinded
- **Related work** - [regeval](https://github.com/akpasz/regeval) is an
  evaluation engine that ran the corpus below and reports what its verifiers
  could and could not detect among the corpus's declared defects.
- **Related work** - [regeval-fixtures](https://github.com/akpasz/regeval-fixtures) is a
  synthetic validation corpus built to the discrimination standard proposed in
  Section 04. Separate repository, same author, published openly.

## What this does not provide

Regulatory guidance. Legal advice. Compliance certification. Supervisory
endorsement. Any claim that these controls are required by anything. Nor does this
framework propose bringing generative or agentic AI within the revised
guidance: it proposes a separate baseline for the systems that guidance
expressly excludes.

[LIMITATIONS.md](LIMITATIONS.md) sets this out in full, including the four
positions this framework takes that a competent reviewer could reasonably
reject.

## Reading conventions

Every substantive statement carries one of four classifications. The
distinction is load-bearing, because the most dangerous failure in regulatory
AI writing is a practitioner's recommendation gradually becoming
indistinguishable from a regulatory obligation.

| Label | Meaning |
| --- | --- |
| **SOURCE** | What an authoritative document actually says |
| **INTERPRETATION** | What that source reasonably implies or leaves open — this framework's reading |
| **PROPOSED CONTROL** | What this framework recommends institutions consider |
| **EXAMPLE** | Illustrative and synthetic |

## Four principles

Recurring throughout, and the substance of the framework's argument.

**Route, don't exit.** An out-of-scope determination should identify the
governance destination, the accountable owner, and evidence that the owner
accepted it. Out of scope is a routing decision, not a governance exemption. A
determination with no named destination is a control failure regardless of
whether the determination was correct.

**Component decomposition.** One workflow can carry more than one governance
status. A generative extractor feeding a quantitative scorecard is two
components with different statuses plus an interface belonging to neither. A
single verdict for the whole conceals an in-scope model inside an out-of-scope
wrapper, or the reverse.

**Materiality after routing.** Scope determines which framework applies.
Materiality determines how much control the system warrants. In that order, and
never merged. A consequence: materiality governs the depth of a governance
record, never whether the record exists.

**The adversarial boundary question.** For any determination at a boundary, ask
what the argument on the other side was and who made it. A boundary case with
no recorded counter-argument was not assessed.

## Where to start

| If you are | Start here |
| --- | --- |
| Determining whether this applies to a system | [framework/01](framework/01-scope-and-boundary.md) |
| Building an AI inventory | [framework/02](framework/02-inventory-and-system-definition.md), [templates/ai-system-record.md](templates/ai-system-record.md) |
| Deciding how much control a system needs | [framework/03](framework/03-materiality-and-risk-tiering.md) |
| Validating a generative or agentic system | [framework/04](framework/04-system-soundness-and-validation.md), [templates/validation-pack.md](templates/validation-pack.md) |
| Worried about the provider changing the model | [framework/05](framework/05-ongoing-monitoring-and-version-drift.md) |
| Assessing whether your challenge function can challenge | [framework/06](framework/06-effective-challenge-and-human-oversight.md) |
| Preparing something for production | [checklists/pre-production-checklist.md](checklists/pre-production-checklist.md) |
| Sceptical, and want the argument tested | [framework/09](framework/09-limits-of-the-model-risk-analogy.md) |

## Contents

**Framework**
1. [Scope and Boundary](framework/01-scope-and-boundary.md) — which governance regime applies, with a decision aid and treatment of hybrid architectures
2. [Inventory and System Definition](framework/02-inventory-and-system-definition.md) — the three-record rule, interface accountability, effective vs intended permissions
3. [Materiality and Risk Tiering](framework/03-materiality-and-risk-tiering.md) — the source materiality construct extended with an authority dimension
4. [System Soundness and Validation](framework/04-system-soundness-and-validation.md) — three validation objects, behavioural validation, discrimination, baseline retention
5. [Ongoing Monitoring and Version Drift](framework/05-ongoing-monitoring-and-version-drift.md) — provider-initiated change, silent drift, the strong evidentiary posture
6. [Effective Challenge and Human Oversight](framework/06-effective-challenge-and-human-oversight.md) — competence as the binding constraint; oversight as a design problem
7. [Third-Party and Foundation Model Risk](framework/07-third-party-and-foundation-model-risk.md) — evidence ceilings, contractual verification, contingency, concentration
8. [Change, Incident, and Disablement](framework/08-change-incident-and-disablement.md) — the change surface beyond code, incidents without failures, graduated disablement
9. [Limits of the Model-Risk Analogy](framework/09-limits-of-the-model-risk-analogy.md) — synthesis: twelve places the analogy does not transfer, and four problems it does not solve

**Controls** — [baseline](controls/control-baseline.md) (by tier) · [matrix](controls/control-matrix.yaml) (machine-readable)

**Templates** — [AI system record](templates/ai-system-record.md) · [validation pack](templates/validation-pack.md)

**Checklists** — [pre-production](checklists/pre-production-checklist.md)

**Examples** — [research agent](examples/research-agent.md) · [KYC workflow, hybrid](examples/kyc-workflow.md)

**Claims** — [claim register](claims/claim-register.yaml) (material claims classified and traced)

**Sources** — [register](sources/source-register.yaml) · [verification discipline](sources/README.md)

## A note on sources

Every regulatory claim here traces to a primary source retrieved from the
issuing agency, recorded in [sources/source-register.yaml](sources/source-register.yaml)
with a status field and a verification date.

The agencies have signalled a request for information addressing model risk
management and banks' use of AI, including generative and agentic AI. It had
not been issued as of the verification date. If it has been issued since, parts
of this repository need revision.

## Contributing

Stale citations are the highest-value contribution. Substantive disagreement
with the framework's interpretations is welcome and will be engaged on the
merits. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[CC BY 4.0](LICENSE). Use it, adapt it, incorporate it into internal material.
Attribution requested; endorsement not implied.

---

Developed by [Kishor Akshinthala](https://www.linkedin.com/in/kishorakshinthala/), a financial-services technology and AI
practitioner focused on the practical governance, evaluation, and deployment of
AI in regulated environments.
