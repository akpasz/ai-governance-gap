# Limitations

Read this before using anything else in this repository.

## What this is not

**Not regulatory guidance.** Nothing here is issued by, endorsed by, or
reviewed by any supervisory agency.

**Not legal advice.** Determining what obligations apply to a specific system
at a specific institution requires legal and compliance input this repository
cannot provide.

**Not a compliance certification.** Following this baseline does not
demonstrate compliance with anything. No supervisory framework requires these
controls.

**Not a claim that generative or agentic AI is unregulated.** The revised
guidance places these systems outside its own scope. It does not place them
outside consumer protection, fair lending, privacy, information security,
BSA/AML, third-party risk, operational risk, recordkeeping, or safety and
soundness obligations, all of which apply independently of model risk scope.

**Not a claim that all AI falls outside model risk governance.** The revised
guidance states that its principles apply to traditional statistical and
quantitative models and to non-generative, non-agentic AI models. A machine
learning model that is neither generative nor agentic is inside, not outside.

**Not a claim that application testing validates a foundation model.** This is
stated repeatedly in `framework/04` and restated here because it is the
substitution most likely to be made.

**Not a substitute for institution-specific risk assessment.** Where an
institution's own policy defines scope, materiality, or control requirements
differently, the institution's policy governs.

## Jurisdiction

This repository addresses U.S. federal banking supervisory guidance only. It
does not address state supervision, non-bank financial regulation, the EU AI
Act, UK regulatory expectations, or any non-U.S. regime. Institutions operating
across jurisdictions face obligations this framework does not cover.

## Positions this framework takes that others may not

Four are worth surfacing explicitly, because they are interpretations that a
competent reviewer could reasonably reject:

1. **Hybrid scope** (`framework/01`, `framework/02`). That an independently
   qualifying quantitative model retains its model risk identity when a
   generative component supplies its inputs, and that the generative component
   is not thereby brought into scope. The guidance does not address this
   architecture.

2. **Authority as a dimension** (`framework/03`). That the purpose-and-exposure
   materiality construct requires extension with an authority dimension for
   agentic systems. This is an addition to the source construct, not a reading
   of it.

3. **The strong evidentiary posture** (`framework/05`). That a consequential
   output which cannot be associated with the system state that produced it
   represents an incomplete evidentiary record. No source states this.

4. **Contingency** (`framework/07`). That contingency planning remains warranted
   for hosted foundation model dependencies notwithstanding that the explicit
   expectation was not carried forward into the revised guidance. This is a
   considered disagreement with the direction of a supervisory change and is
   marked as such.

## Author interest

The author is the founder and chief executive of CAIBots, a company that
builds agentic AI systems for regulated industries. Several of this
framework's positions, if adopted, would raise governance expectations for
vendors in that category, including the author's — the strong evidentiary
posture, the tested-disablement requirement, and the contingency position all
increase what a bank should ask of an agentic AI vendor. Readers should
nonetheless weigh the framework's positions with that interest in view. This
is the only mention of the company in this repository, by design.

## Practical limits

**The controls are demanding.** Several — INV-004, MAT-003, VAL-002, VAL-003,
MON-001 — will produce findings rather than assurance when applied to systems
already in production. This is intended, and it has a cost.

**Some controls may be economically infeasible.** Maintaining a validated
baseline on an alternate provider, or making a high-volume human checkpoint
genuinely effective, may not be affordable. The framework's answer is to record
the decision rather than record nominal compliance.

**No quantitative thresholds are supplied.** Tier boundaries, monitoring
thresholds, review time expectations, and change classification lines are all
institution-specific. Any figure offered here would be arbitrary. This means
the framework cannot be applied mechanically.

**Validation does not eliminate residual risk.** Behavioural validation
establishes what a system did on a corpus under a configuration. Generative
systems can fail on inputs resembling those they handle correctly. Residual
risk after validation is larger for these systems than for conventional models.

**Four problems are named and not solved.** Foundation model validation,
residual risk on unlike inputs, reversal of irreversible actions, and the
economics of effective oversight. See `framework/09`.

## Currency

**Sources verified 17 August 2026.** Every section carries that date.

This repository is maintained manually. There is no automated source monitoring
and no commitment to ongoing maintenance.

The agencies have signalled a request for information addressing model risk
management and banks' use of AI, including generative and agentic AI. As of the
verification date it had not been issued. **If it has been issued since, or if
guidance has followed it, parts of this repository may be superseded.** Verify
current source status before relying on anything here.

## On the reliability of this document

An earlier draft of this work was built on SR 11-7 without verifying its
status. SR 11-7 had been superseded four months previously by SR 26-2, which
did not merely replace it but moved generative and agentic AI outside scope
entirely — the premise of this repository.

That error was caught by checking primary sources. It is recorded here — once, deliberately — because a reader is entitled to know that the discipline
this repository advocates was adopted after a failure rather than before one.
