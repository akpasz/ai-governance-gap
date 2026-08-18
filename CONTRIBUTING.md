# Contributing

Contributions are welcome, in a specific order of usefulness.

## 1. Stale or incorrect citations — highest priority

If a source cited here has been superseded, rescinded, amended, or is
mischaracterised, open an issue with the primary source URL.

This is the most valuable contribution because it is verifiable, the fix is
unambiguous, and the failure mode it prevents is the one that has already
occurred once in this project's history. See `sources/README.md`.

## 2. Substantive disagreement with a framework position

Four positions are interpretations a competent reviewer could reject. They are
listed in `LIMITATIONS.md`.

Disagreement is welcome and useful. To be actionable, an issue should identify
the specific claim, state the alternative reading, and explain what supports
it — ideally with reference to primary sources.

The framework will not resolve disagreement by making the language vaguer. If
an alternative reading is stronger, the position changes. If both are
defensible, the section will say so and state which it adopts and why.

## 3. Controls that fail in practice

If a control here is unworkable in a real institution — the evidence cannot be
produced, the owner cannot exist, the frequency is unachievable — that is worth
reporting. A control that cannot operate is worse than no control, because it
generates nominal compliance.

Please describe the practical obstacle rather than proposing a weaker control.

## 4. Near-misses

The near-miss sections carry most of what is useful here. If you have seen
evidence that looked sufficient and was not, that is a contribution.

Do not include anything identifying an institution, system, vendor, or
individual. Describe the pattern.

## What will not be accepted

- Anything identifying a real institution, system, or individual
- Real customer, transaction, or confidential data
- Vendor or product promotion, including comparative claims
- Content asserting that any control here is a regulatory requirement
- Claims about supervisory expectations not traceable to a primary source
- Expansion for its own sake — a section that cannot meet the evidentiary
  standard in the framework should be shorter, not padded

## House rules for text

- Every regulatory claim traces to a primary source and is labelled SOURCE
- Interpretations are labelled INTERPRETATION and attributed to the framework
- Recommendations are labelled PROPOSED CONTROL and never phrased as
  requirements or expectations
- Examples are synthetic and labelled as such
- No citation markup or tool artifacts in repository files
- Sections carry a verification date

## Language audit — run before any merge

```
grep -rn "must\|shall\|required\|requires\|expects\|compliance\|compliant\|regulatory requirement\|supervisory expectation" --include="*.md" --include="*.yaml" .
```

Classify every hit as one of: (A) a direct regulatory statement inside SOURCE
material, (B) framework interpretation, (C) a proposal inside a PROPOSED
CONTROL section, or (D) ordinary English or a negation. Obligation verbs are
permitted only in (A) and (C). Anything else is a finding, not a style
preference: it silently converts a proposal into a requirement, which is the
single failure this repository's conventions exist to prevent.

## Licence

Contributions are accepted under CC BY 4.0, the licence of this repository.
