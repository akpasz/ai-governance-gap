# Sources

Every material regulatory assertion in this repository traces to an entry in
`source-register.yaml`.

## How to read the register

The `status` field is the important one:

- **current** — in force as of `last_verified`
- **superseded** — replaced; cited only to record that fact
- **rescinded** — withdrawn by the issuer
- **announced** — signalled but not issued
- **context** — informative, not authoritative for this framework

## Verification discipline

Regulatory citations in this repository were retrieved from the issuing
agency's own site rather than from secondary coverage. Where a secondary
source informed the analysis, the primary source was checked before the
claim was written.

The rationale for this discipline is recorded once, in `LIMITATIONS.md`. The
register exists so that a stale citation is detectable rather than silent.

## Maintenance and its limits

This register is maintained manually. There is no automated monitoring, and
no commitment to ongoing maintenance is made or implied.

The repository states its verification date prominently in every section. A
reader should treat any section as reflecting sources as of that date and
verify current status independently before relying on it.

**Sources most likely to change first:**

1. The agencies' planned request for information on AI and model risk
   management. If issued, this repository requires review.
2. Any guidance following that request.
3. Provider terms and available evidence, which are outside this register
   entirely and age faster than anything in it.

## If you find a stale citation

Open an issue. See `CONTRIBUTING.md`. A citation found to be stale is a
higher-priority contribution than a substantive disagreement, because it is
verifiable and the fix is unambiguous.
