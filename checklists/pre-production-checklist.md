# Pre-Production Checklist

A working instrument, not a summary of the framework. Intended to be
completable in a single sitting by someone who has the system record and
validation pack in front of them.

Items are marked by the lowest tier at which they apply. Complete every item
at or below the system's assigned tier.

**An item that cannot be answered is a finding.** Recording it as complete
because it was asked is the failure this checklist exists to prevent.

---

## Scope and routing

- [ ] **T1** Scope determination recorded, with date and determiner
- [ ] **T1** Where out of scope for model risk: receiving governance owner named
- [ ] **T1** Receiving owner has recorded acceptance
- [ ] **T1** For hybrid workflows: each component has its own determination
- [ ] **T1** For contested determinations: counter-position and its advocate recorded

## Inventory

- [ ] **T1** System record complete to the depth required by tier
- [ ] **T1** Every material component recorded separately
- [ ] **T1** For hybrid workflows: three records exist (component, model, interface)
- [ ] **T1** Interface accountable owner named
- [ ] **T1** Escalation authority / tiebreaker named
- [ ] **T2** Permissions reconciled against production configuration; divergences resolved
- [ ] **T2** Version identifiers recorded, with stability assessed
- [ ] **T2** Where no stable version identifier exists: recorded as such, not proxied

## Materiality and tier

- [ ] **T1** Purpose and exposure assessed and recorded separately
- [ ] **T1** Authority assessed against effective configuration
- [ ] **T1** Tier assigned with rationale
- [ ] **T1** Reversibility assessed per action type
- [ ] **T2** Where a human gate reduces tier: gate effectiveness tested
- [ ] **T1** Shared dependencies identified; aggregate exposure assessed
- [ ] **T1** If assessed immaterial: expiry conditions defined and monitoring assigned

## Validation

- [ ] **T2** Validation pack states which object it covers and what it does not establish
- [ ] **T2** Foundation model characterisation records what could not be examined
- [ ] **T2** Corpus includes absent-answer cases
- [ ] **T2** Corpus includes adversarial cases, including injection via retrieved content
- [ ] **T2** Per-case discrimination rationale recorded
- [ ] **T2** Corruption test performed and detection confirmed
- [ ] **T2** Results reported separately by verification method
- [ ] **T2** Interface validated, including upstream failure behaviour
- [ ] **T2** Downstream validation used inputs representative of current upstream output
- [ ] **T2** Baseline retained: corpus, per-case results, full configuration
- [ ] **T4** Validation complete before first use, not in parallel

## Monitoring

- [ ] **T2** Provider change detection mechanism named, with owner
- [ ] **T2** Detection does not rely on notification alone
- [ ] **T2** Regression schedule defined against retained baseline
- [ ] **T2** Distribution monitoring configured with thresholds
- [ ] **T2** Each monitored dimension has a threshold, an owner, and a defined response
- [ ] **T2** Override and escalation rates tracked
- [ ] **T3** Reconstruction record captured at execution
- [ ] **T3** Sample reconstruction verified end to end
- [ ] **T2** Reproducibility limitations documented, risk accepted at appropriate level

## Oversight and challenge

- [ ] **T2** Each credited checkpoint has a documented independent signal
- [ ] **T2** Review time and volume recorded and realistic
- [ ] **T2** Reviewer authority to reject, and consequence of rejection, defined
- [ ] **T2** Reviewer performance measurement includes accuracy
- [ ] **T2** Qualifications from earlier stages survive to the review point
- [ ] **T3** Challenge function named, capability mapped against contestable areas
- [ ] **T3** Capability gaps recorded with remediation plan
- [ ] **T3** At least one substantive challenge recorded with its outcome

## Third party

- [ ] **T2** Provider evidence register complete
- [ ] **T2** Evidence sought and not obtained recorded as such
- [ ] **T2** Provider evaluations marked as provider self-characterisation
- [ ] **T2** Change notification obligation verified against executed agreement
- [ ] **T2** Data retention and training-use terms located and recorded
- [ ] **T2** Deprecation notice period recorded
- [ ] **T1** Provider concentration assessed; exposure accepted at appropriate level
- [ ] **T3** Contingency documented per dependency, with revalidation scope estimated
- [ ] **T4** Contingency tested

## Change, incident, disablement

- [ ] **T2** Change control covers prompts, corpora, permissions, not only code
- [ ] **T2** Change classification scheme mapped to institutional taxonomy
- [ ] **T2** Provider-initiated change path defined, with decision deadline
- [ ] **T2** AI-specific incident types in the incident taxonomy, with detection routes
- [ ] **T2** Route defined from incident to new validation case
- [ ] **T3** Disablement documented across available levels
- [ ] **T3** Invocation authority named, including out-of-hours alternate
- [ ] **T3** In-flight work and reversal handling defined
- [ ] **T4** Disablement tested; time to effect measured and recorded

---

## Sign-off

| Field | Value |
| --- | --- |
| System ID | |
| Assigned tier | |
| Items not satisfied (list) | |
| Findings accepted by, date, level | |
| Approved for production by, date | |
| Next review date | |

> Items not satisfied are recorded and accepted, or the system does not go to
> production. They are not left blank.
