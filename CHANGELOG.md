# Changelog

Regulatory sources change. When they do, the change propagates:

```
source change → analysis → affected sections → control changes
→ template changes → version bump
```

Entries record what changed in the sources, not only what changed in the files.

Versioning starts at 0.1.0 deliberately. The repository's own limitations state
that AI-specific supervisory expectations are evolving, that a planned request
for information could materially change the landscape, and that several
controls are proposed rather than settled. A 1.0 label would imply a maturity
the document does not claim.

---

## [0.1.0] — 2026-08-17

Initial public release. Pre-publication review revisions are incorporated.

**Sources verified:** 17 August 2026

**Basis.** Built on SR 26-2 / OCC Bulletin 2026-13 (17 April 2026), which
supersedes SR 11-7 (2011) and SR 21-8 (2021) and states that generative and
agentic AI models are not within its scope.

**Contents.**
- Establishes a proposed governance baseline for generative and agentic AI in
  U.S. banking organizations
- Defines the three-record hybrid-system inventory model and interface
  accountability with explicit decision rights (shared responsibility,
  single-point accountability, named escalation authority)
- Extends the purpose-and-exposure materiality construct with an authority
  dimension (reversibility assessed as an attribute within it), with a
  non-numeric tier decision aid
- Defines the three-object validation model (foundation model characterisation,
  application validation, interface validation) with evaluator-discrimination
  and baseline-retention requirements
- Establishes provider-initiated change as a distinct change class, the strong
  evidentiary reconstruction posture, and three reconstruction states with
  mandatory escalation at State C
- Establishes challenge-capability and human-oversight effectiveness controls
- Defines third-party and foundation-model governance including a contingency
  position that runs against the direction of the revised guidance, marked
  as the framework's own
- Defines graduated disablement with default-to-restrict dispute handling and
  re-entry criteria
- 36 machine-readable proposed controls with per-control basis
  (adapted / proposed); claim register classifying material claims;
  source register with verification dates
- Synthetic KYC (hybrid) and research-agent examples

**Framework positions a reviewer could reasonably reject.** Recorded in
`LIMITATIONS.md`: hybrid scope, authority as a materiality dimension, the
strong evidentiary posture, and contingency notwithstanding its removal from
the guidance.

**Provisional, flagged for revision.** Tier boundaries (`framework/03`),
change classification thresholds (`framework/08`), control frequencies, and
severity conventions.

**Open at publication.** The agencies' planned request for information on AI
and model risk management had not been issued as of the verification date.

---

## Anticipated triggers for the next revision

| Trigger | Expected impact |
| --- | --- |
| RFI on AI and model risk management issued | Full review. `framework/01`, `framework/09`, and the central thesis most affected. |
| Guidance following that RFI | Potentially supersedes substantial parts of this repository. |
| Change to the definition of "model" or the AI scope exclusion | `framework/01` and `framework/02` rewritten; all determinations revisited. |
| Agency material on hybrid architectures | Would resolve or displace the framework's hybrid position. |
| Change to vendor or third-party expectations | `framework/07`, particularly the contingency position. |
| Revised third-party risk-management guidance (signalled in Fed leadership remarks, May 2026) | `framework/07` reviewed in full. |
