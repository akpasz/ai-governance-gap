# Control Baseline

Thirty-six proposed controls, consolidated from framework sections 02 through 08.
`control-matrix.yaml` is the machine-readable index. The full statement of each
control — its risk, evidence requirements, triggers, and rationale — is in the
framework section that defines it.

**Every control here is a PROPOSED CONTROL.** None is a regulatory requirement,
and none is asserted as a supervisory expectation. See `LIMITATIONS.md`.

## How controls scale by tier

Tiers are defined in `framework/03-materiality-and-risk-tiering.md` and are
provisional. Control tiering is cumulative: a Tier 3 system carries Tier 1, 2,
and 3 controls.

| Tier | Characterisation | Controls |
| --- | --- | --- |
| 1 — Assistive | Output consumed by a person. No action authority. | 8 |
| 2 — Decision support | Output informs a decision. A human acts. | 24 cumulative |
| 3 — Controlled execution | Can initiate action within bounds; human gate on material actions. | 30 cumulative |
| 4 — Autonomous execution | Can materially affect customers, transactions, records, or regulated processes without a per-instance gate. | 36 cumulative, several with testing requirements |

At Tier 4, three controls carry an explicit testing requirement, and an untested
control is treated as absent rather than as present-but-unverified: MAT-003
(gate effectiveness), TPR-003 (contingency), CHG-005 (disablement).

## Tier 1 — minimum controls

Applicable to every AI-enabled workflow, including those assessed immaterial.
Inventory is universal; materiality governs depth, not existence.

| ID | Objective |
| --- | --- |
| INV-001 | Authoritative inventory record for every AI-enabled workflow |
| INV-002 | Component-level governance identity preserved in hybrid workflows |
| INV-003 | Every out-of-scope determination has an accepted receiving owner |
| MAT-001 | Tier derived from separate materiality and authority assessments |
| MAT-002 | Tier reflects effective rather than intended authority |
| MAT-004 | Immaterial classifications carry monitored expiry conditions |
| MAT-005 | Materiality assessed in aggregate across shared dependencies |
| TPR-004 | Provider concentration visible and owned |

## Tier 2 — decision support

Adds validation, monitoring, oversight design, and vendor controls.

| ID | Objective |
| --- | --- |
| INV-004 | Recorded authority matches effective production configuration |
| INV-005 | Configuration records support point-in-time reconstruction |
| MAT-003 | Human gates credited in tiering are demonstrably effective |
| VAL-001 | Every validation record states its object and its limits |
| VAL-002 | Validation cases discriminate; verified by deliberate corruption |
| VAL-003 | Validation retains a baseline supporting change detection |
| VAL-004 | Interfaces validated as objects in their own right |
| VAL-005 | Verifiable and unverifiable assessment reported separately |
| MON-002 | Reproducibility limitations explicit, accepted, remediated |
| MON-003 | Detect provider-initiated change |
| MON-004 | Detect behavioural change absent a failure signal |
| MON-005 | Leading indicators trigger investigation |
| MON-006 | Anticipate forced migration on deprecation |
| CHA-003 | Credited oversight designed to be effective |
| CHA-004 | Oversight quality monitored as a control |
| CHA-005 | Material qualification survives across workflow stages |
| TPR-001 | Provider characterisation distinguished from institutional validation |
| TPR-002 | Assumed contractual protections verified as executed |
| TPR-005 | Limits of obtainable provider evidence recorded |
| CHG-001 | Full behavioural change surface under governance |
| CHG-002 | Change classified by consequence, not technical size |
| CHG-003 | Detected provider change routed through assessment and decision |
| CHG-004 | AI-specific failures enter incident management and feed validation |

## Tier 3 — controlled execution

Adds reconstruction, challenge capability, contingency, and disablement.

| ID | Objective |
| --- | --- |
| MON-001 | Consequential outputs reconstructible to system state |
| CHA-001 | Challenge capability assessed against contestable areas |
| CHA-002 | Challenge is substantive and evidenced |
| TPR-003 | Contingency for model unavailability, deprecation, withdrawal |
| CHG-005 | Graduated, exercisable disablement |

## Tier 4 — autonomous execution

No additional controls. The difference is evidentiary: at Tier 4, controls
requiring testing must have been tested, and validation must have completed
before first use rather than in parallel with it.

| Requirement | Control |
| --- | --- |
| Gate effectiveness tested against introduced error | MAT-003 |
| Contingency tested | TPR-003 |
| Disablement tested, with measured time to effect | CHG-005 |
| Adversarial validation completed pre-production | VAL-002 |
| Reconstruction record mandatory, not sampled | MON-001 |

## Controls most likely to fail on first application

Institutions applying this baseline to systems already in production should
expect findings rather than assurance from these five. Each requires evidence
that is rarely generated as a byproduct of ordinary operation.

| ID | Why it commonly fails |
| --- | --- |
| INV-004 | Documented permissions have never been reconciled against production configuration |
| MAT-003 | Human gates credited in tiering have never been tested against introduced error |
| VAL-002 | Validation suites have no per-case discrimination rationale and no corruption testing |
| VAL-003 | Validation produced a conclusion; the corpus and per-case results were not retained |
| MON-001 | Outputs are logged; the configuration that produced them is not |

This is intended. A baseline that every existing deployment already satisfies
would not be measuring anything.

## Control ownership summary

| Owner | Controls |
| --- | --- |
| System owner | INV-001, INV-004, INV-005, MON-001, MON-002, CHG-001, CHG-005 |
| Business owner | MAT-001, MAT-003, MON-005, CHA-003, CHA-004, CHG-004 |
| AI governance function | INV-002, MAT-004, MAT-005, MON-003, CHG-003, TPR-004 |
| Second line / challenge | INV-003, MAT-002, CHA-001, CHA-002, CHG-002 |
| Validation function | VAL-001, VAL-002, VAL-003, VAL-005, TPR-001 |
| Interface accountable owner | VAL-004, CHA-005 |
| Vendor relationship owner | MON-006, TPR-002, TPR-003, TPR-005 |

Role names are illustrative. Institutions should map these to their own
structure. What matters is that each control has one accountable owner, and
that the interface accountable owner (see `framework/02`) is a distinct
designation rather than a shared responsibility.
