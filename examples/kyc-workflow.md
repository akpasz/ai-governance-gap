# Example — KYC Periodic Review Workflow (Hybrid)

**SYNTHETIC EXAMPLE.** Fictional institution, fictional system. Illustrative
only. Not a description of any real deployment. The determinations shown are
one defensible reading and not the only one. All figures are illustrative synthetic values selected to demonstrate the framework's mechanics; none derives from any actual deployment.

---

## The system

Northgate Bank (fictional, ~$310bn assets) operates a periodic KYC review
workflow with three stages:

1. **Document extraction.** A generative component reads customer-supplied
   documents and unstructured correspondence, extracting entity relationships,
   beneficial ownership indicators, and jurisdictional exposure into structured
   features.
2. **Risk scoring.** A gradient-boosted customer risk model consumes those
   features alongside transactional and reference data, producing a numerical
   customer risk rating.
3. **Disposition.** Ratings above a threshold route to an analyst. Ratings
   below are recorded and the review closes automatically.

This is the hybrid architecture the framework treats at length. It is included
as an example because it is the case institutions find hardest.

## Scope determination — three components, three answers

| Component | Determination | Reasoning |
| --- | --- | --- |
| Document extraction (generative) | **Outside model risk scope** | Generative. Excluded by the revised guidance. Routed to Financial Crime Technology Risk; acceptance recorded. |
| Customer risk model (GBM) | **In model risk scope** | Non-generative, non-agentic AI producing quantitative estimates. Remains in the model inventory under existing MRM governance. |
| Auto-close disposition logic | **Outside scope — deterministic** | Threshold rule with no underlying statistical theory. Routed to standard technology governance. |

**The framework's position applied.** The risk model does not cease to be an
in-scope model because a generative component supplies its inputs. The
generative component is not brought into scope by feeding it. This is the
framework's interpretation, not an agency determination, and Northgate's second
line could reasonably have reached a different conclusion.

Note that the prior BSA/AML interagency statement that would have informed this
determination was superseded in April 2026. Institutions with BSA/AML model
governance built on it should confirm what now applies.

## The three records

| Record | Owner |
| --- | --- |
| Component: document extraction | Financial Crime Technology Risk |
| Component: customer risk model | Model Risk Management (existing inventory entry) |
| **Interface: extraction → risk model** | Head of Financial Crime Analytics |
| Escalation authority | Chief Risk Officer delegate for Financial Crime |

The interface owner does not own either component. They own the boundary.

## Materiality and tier

| Dimension | Assessment |
| --- | --- |
| Purpose | Supports BSA/AML obligations. Regulatory purpose. High. |
| Exposure | 2.1m customers on an 18-month cycle. High. |
| Authority | Auto-close writes a disposition to the KYC system of record without human review for below-threshold cases. Material. |
| Reversibility | A closed review can be reopened. But the review was recorded as complete in a regulatory-facing record for a period. Partially reversible. |
| **Assigned tier** | **4 — Autonomous execution** |

**Why Tier 4 rather than Tier 3.** Below-threshold cases close without a
per-instance human gate, and the action writes to a record with regulatory
significance. The threshold routing is a rule, not a checkpoint.

## What interface validation found

The risk model had been validated eighteen months earlier on historical
structured data of high completeness. The generative extractor produces
features with a materially different profile: an approximately 4% rate of null
or low-confidence extractions on correspondence-heavy files.

The model's preprocessing substituted population medians for nulls — reasonable
behaviour for occasional missing data, and the source of a systematic downward
bias in risk ratings for exactly the file type most likely to warrant scrutiny.

**Neither component was defective.** The extractor performed to specification.
The model performed to specification. The failure lived entirely in the
interface, and neither component owner was responsible for it.

This is VAL-004. It was found because the interface was validated as an object,
by an owner whose remit was the boundary.

## Key controls applied

| Control | How it was applied |
| --- | --- |
| INV-002 | Three linked records maintained; no collapsed hybrid record |
| VAL-004 | Interface validated; upstream failure modes tested against downstream handling |
| MAT-003 | Analyst review of above-threshold cases tested: 40 seeded errors, 27 detected. Gate not credited as tier-reducing on that evidence. |
| MON-001 | Reconstruction record captured per disposition: extractor version, prompt version, model version, feature values, threshold, timestamp |
| MON-002 | Extractor provider does not offer a durable version identifier beyond 90 days; recorded as a limitation, accepted by CRO delegate, remediation target set |
| TPR-003 | Contingency tested: manual extraction fallback, capacity 12% of volume; documented as insufficient for sustained outage |
| CHG-005 | Disablement tested. Auto-close authority revocable in 11 minutes without stopping extraction or scoring. |

## Residual risk

- Manual fallback covers 12% of volume. A sustained provider outage exceeding
  roughly four days produces a review backlog with regulatory implications.
  Accepted, with a documented remediation programme.
- Analyst detection rate of 68% on seeded errors is below expectation. The gate
  is not credited in tiering, and the finding is open.
- Version reconstruction beyond 90 days is unavailable. Accepted at CRO-delegate
  level with a remediation target.

## What this example is not

It is not a claim that this architecture is compliant with anything, that these
determinations are correct for any real institution, or that a real system
would produce these figures. It illustrates the framework's mechanics on the
architecture that most exercises them.
