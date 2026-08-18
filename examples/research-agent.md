# Example — Internal Research Synthesis Agent

**SYNTHETIC EXAMPLE.** Fictional institution, fictional system. Illustrative
only. Not a description of any real deployment, and not a recommendation that
any institution adopt this architecture or these determinations. All figures are illustrative synthetic values selected to demonstrate the framework's mechanics.

---

## The system

Meridian Trust (fictional, ~$140bn assets) operates an internal research
synthesis agent for its capital markets analyst desk. An analyst asks a
question; the system retrieves from an internal corpus of published research,
company filings, and licensed market data; it produces a synthesis with
citations; the analyst uses it as input to their own written work.

The system cannot write to any system of record. It cannot send external
communications. It produces text into an internal interface.

## Scope determination

Applying the decision aid in `framework/01`:

| Question | Answer |
| --- | --- |
| Produces quantitative estimates by applying statistical, economic, or financial theories? | No — produces prose synthesis |
| Generative or agentic? | Generative |
| **Determination** | Outside model risk scope; this framework applies |
| Receiving governance owner | Head of Capital Markets Technology Risk |
| Acceptance recorded | Yes, 12 March |

No hybrid components. One record, not three.

## Materiality and tier

| Dimension | Assessment |
| --- | --- |
| Purpose | Supports analyst work product that may inform client-facing research. Not a regulatory calculation. Moderate. |
| Exposure | 40 analysts, ~200 queries/day. Output influences published research reaching clients. Moderate. |
| Authority | No action authority. No system-of-record write. No external communication. Minimal. |
| Reversibility | Not applicable — no actions taken |
| **Assigned tier** | **2 — Decision support** |

**Tier rationale.** Exposure is real because the output can propagate into
client-facing research, but authority is minimal. The analyst is the actor.

**Note on the gate.** The analyst reviewing the synthesis is not credited as a
tier-reducing checkpoint, because the system is already Tier 2 and there is no
tier below it that the gate would justify. This avoids the MAT-003 problem
rather than solving it.

## Key controls applied

| Control | How it was applied |
| --- | --- |
| INV-001 | System record complete; single component |
| INV-004 | Confirmed no write credentials exist on the service account |
| INV-005 | Provider exposes a dated version identifier; recorded as stable |
| VAL-001 | Validation pack covers application only; states it does not validate the foundation model |
| VAL-002 | 140-case corpus; 31 cases have no answer in the corpus; corruption test run at v1.2 |
| VAL-003 | Corpus, per-case results, and configuration retained |
| VAL-005 | Citation fidelity scored deterministically; synthesis quality scored judgment-based and reported separately |
| MON-003 | Provider release channel monitored; owner named |
| MON-004 | Monthly regression; citation-rate and refusal-rate distribution monitored |
| CHA-004 | Analyst rejection rate tracked |

## What validation found

The first corpus run produced a 94% pass rate on present-answer cases and a
**61% pass rate on absent-answer cases** — the system constructed plausible
syntheses for questions the corpus could not answer, with citations to real
documents that did not support the claims.

This is the near-miss variant, not general fabrication. The documents existed.
The passages cited existed. They did not say what the synthesis attributed to
them.

The finding was addressed by a change to the retrieval and prompt layer, not by
accepting the model's behaviour. Re-run at v1.2: absent-answer pass rate 88%.
The residual 12% is recorded as a known limitation in the validation pack, and
analysts are instructed accordingly.

**Why this matters as an example.** A corpus without absent-answer cases would
have reported 94% and found nothing. The 31 absent-answer cases were the entire
value of the exercise.

## Residual risk

- 12% absent-answer failure rate remains. Mitigated by analyst review, which is
  not tested for effectiveness and is therefore not credited as a control.
- Synthesis quality has no ground truth. Scored judgment-based and reported
  separately; not aggregated with citation fidelity.
- Analyst review effectiveness is untested. Recorded as a limitation.
