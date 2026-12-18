# Behavior-Preserving Simplification

A dedicated pass that answers one question: **can this be clearer or simpler
with zero behavior change?** It runs on two lenses over the same invariant —
**implementation clarity** (same behavior, clearer code) and **structural
clarity** (same behavior, clearer architecture).

Language-agnostic by contract. No language syntax, product path, or product
identifier belongs here.

## 0. The invariant: observable behavior is preserved

Every proposal in this category must preserve observable behavior: inputs
and outputs, persisted state, emitted events and their ordering, logs, error
semantics, and performance within tolerance.

- **Never smuggle a behavior change into a simplification.** If a
  "simplification" would alter behavior — even beneficially (removing a
  redundant record, tightening a stale set) — re-tag the finding (`[bug]` or
  `[necessity]`), state the delta explicitly, and let the author opt in.
- Every finding names its **safety net**: which existing tests pin the
  pinned behavior, or "no pin exists — add one before refactoring".
- Every Critical/Major finding adds to the evidence triple a **preservation
  argument**: what was checked to conclude the behavior is unchanged (all
  call sites enumerated, values proven identical, sets proven equivalent).

## 1. Lens A — implementation clarity (same behavior, clearer code)

Work from repeated *semantics*, not repeated text. For each shape, the test
that makes it a finding:

| Shape | Test (what makes it a finding) | Remedy |
| --- | --- | --- |
| Repeated semantic expression | The same predicate/derivation is computed at N sites, often with different spellings | Merge into one helper/closure; recomputed only where the value can actually change |
| Re-computation across a no-op window | A value is computed twice with nothing between that could change it | Compute once, name it, reuse |
| Multi-source literals or conditions | The same domain constant (status string, phase name, threshold, boolean condition combination) is written in ≥2 places that must stay in sync | One shared constant/property in the layer all sites already import |
| Inlined multi-concern block | A method segment does ≥3 distinguishable jobs (parse + decide + persist + log) with inline fallback chains | Extract named helpers so the outer method reads as a route table |
| Duplicated construction recipe | One kind of object is built by near-identical field-by-field blocks at ≥2 sites | One builder/factory; call sites become one-liners |
| Test harness copy-paste | Sibling test files duplicate stub/config/factory definitions | Shared harness module; a stub used by one file stays local |

A repeated expression is not just a clarity problem: **ask whether the sites
can disagree** (different field spellings, different evaluation points). If
they can, the duplication is a latent divergence — say so and cross-tag
`[bug]`. Divergent spellings of one concept are how two sites silently drift
and how latent bugs hide (one site keeps a filter the other drops).

## 2. Lens B — structural clarity (same behavior, clearer architecture)

Start from **concepts and owners**, not from the diff text.

### 2.1 Single owner per concept

For each domain concept in the change ("which items are pending", "who owns
this answer", "which records are paused"), enumerate every site that
computes or stores it. **More than one owner is a finding**: promote exactly
one owner — usually the data structure that holds the state — and make every
other site call it. Unification also unifies semantics: owner-candidates
often spell the concept with different fields, and the unified owner must
state which spelling is authoritative.

### 2.2 Contract objects over parallel parameters

N parameters that only make sense together (an owner id + its payload + an
exclusion set) should travel as one named type. Constructor parameter lists
shrink, and the invariant ("payload only valid with owner") moves from every
caller's burden into one docstring.

### 2.3 Derive from the producer's events, not side-channel scans

When a component already emits authoritative events carrying identity, the
downstream bookkeeping should consume those events — not re-derive the same
set by scanning the producer's internal storage. Side-channel re-derivation
duplicates knowledge, drifts, and can admit stale or foreign entries. If the
derived sets differ, that is a behavior delta: report it as such and let the
author decide.

### 2.4 One operation, not a flag-forked method

A boolean parameter that selects between two persistence or semantic
contracts inside one method is two operations sharing a name. Split them:
the caller states its intent, each method documents exactly one contract,
and fallback logic moves to the caller where the decision context lives.

### 2.5 Pure core, IO shell

A method that mixes a pure decision (merge, rewrite, compute) with
persistence and resequencing side effects: extract the pure part as a
function — unit-testable without infrastructure — leaving the IO method as
find-arguments + call + persist.

### 2.6 Shared contract for N consumers

When ≥3 independent consumers must agree on the same domain signal (event
type, phase name, predicate), define it once in the layer they all import.
Consumers reference the contract; none restates it.

### 2.7 Orphaned defenses

Guards, clears, and one-shot consumptions written to protect against a bug
that a later design change made unreachable: verify the unreachability
argument, then propose removal. If a test still exercises the defense, check
whether it passes only through an unfaithful stub that bypasses the real
contract — that stub is the real finding (cross-tag `[testing]`).

## 3. Finding shape

Each finding carries: location, the concept or shape involved, the proposed
owner/contract/extract, the preservation argument, the safety net, and a
risk grade from this ladder (report low-risk items first):

| Grade | Change | Preservation |
| --- | --- | --- |
| 1 | Pure extraction (helper, builder, pure function) | Identical by construction |
| 2 | Single-sourcing a literal/condition | Values proven identical |
| 3 | Contract-object threading | Call-site updates only |
| 4 | Ownership move (events over side-channel, one owner) | Identical only if all derived sets were already equivalent; a benign difference is a behavior delta |
| 5 | Removing an orphaned defense | Needs an explicit unreachability argument |

## 4. Severity

- **Major** when the shape is load-bearing: multi-owner concept,
  flag-forked persistence, orphaned defense, or a repeated expression whose
  sites can diverge (cross-tag `[bug]`).
- **Minor** for local clarity: inline-block extraction, re-computation that
  cannot diverge, harness consolidation.
- **Never Critical by definition** — behavior is preserved. If a proposed
  simplification would have a Critical consequence, it is not a
  simplification finding; re-tag it.

## 5. Boundary with `[conciseness]`

`[conciseness]` (in `scanning.md`) catches quantifiable near-identical
duplication while scanning the diff. This category is the deeper,
concept-driven pass: it starts from owners and contracts, uses duplication
as evidence, and proposes structural remedies. When one site carries both,
tag it `[simplification]` and cite the duplication as evidence — do not
double-report under both tags.

## 6. Traps

- **Rewriting to taste**: a finding must name the concept, owner, contract,
  or divergence risk — never "I would write it differently".
- **Premature abstraction**: shared code needs ≥2 real call sites and a name
  that is a domain concept, not a mechanism.
- **Asserted preservation**: the behavior-unchanged claim must be argued
  (sites enumerated, values and sets proven equal), not asserted.
- **Scope creep into re-architecture**: review the concepts the change
  actually touches; restructuring an entire module is out of scope unless
  asked.
- Do not report what the repository's automated formatting or lint checks
  already enforce.
