# PF-E1 — Pricing parameters, math and governance

> Milestone: [Phase 3 — Network Pricing Framework](../phase-3-pricing.md) · GitHub: not filed · Slice 1

Every number in the CIP is an on-chain governance parameter that the SVs change by a 2/3 vote
(Spec §8.1). This epic puts them on-ledger as one record behind one vote action, adds the
fixed-point functions the formulas need (the volume curve, the collateral factor, loyalty), and
exposes them in the SV UI. Every other epic reads its numbers from here.

---

## PF-E1.1 — Pricing parameters as governed config

**Context.** Spec §7 lists the pricing parameters and B.1 the operational ones. They have to change
by vote without a Daml upgrade, and Phase 2 left a socket for that: governance parameters as one
record behind one vote action (fork PR #35).

**Deliverable.**
- A `NetworkPricingConfig` record. Pricing: the list price (a reference to the Global
  Synchronizer's price under CIP-0084, not a copy), the volume knee (1 TPS), the volume halving
  base (½ per decade), the commitment discount (0.5), the minimum and maximum collateral (20%,
  100%), the collateral factor per doubling (0.75), the loyalty step and cap (15%, 60%) and the
  notice period (1 year). Operational: the discount round length (1h), the reporting latency
  (7d), the throughput windows (7, 30, 90 days), the collateral band (75%, 125%), the margin
  call period (7d), the step-down cadence (monthly) and the typical transaction size (16.7 KB,
  used only to convert between TPS and traffic).
- Where it lives: `AmuletConfig` (it then rides the existing config schedule) or its own
  DSO-signed contract. Decide in the PR; `AmuletConfig` is the default unless the per-parameter
  history in PF-E6.6 needs its own contract.
- A vote action to change it, with validation (ranges, monotonic windows, min ≤ max collateral).

**Acceptance.**
- Daml Script: an SV vote changes one parameter, and an invalid change is rejected with the
  failing check named.
- The launch values in Spec §7 and B.1 are the defaults.

**Depends on.** None.

**Refs.** Spec §7, §8; B.1; CIP-0129 (every value is a governance parameter).

## PF-E1.2 — Fixed-point pricing math

**Context.** The formulas need V(x) = ½^log₁₀(x) above the knee and K(c) = 0.5 · 0.75^log₂(c/0.2).
Splice has no transcendental functions on-ledger today. `DA.Math` provides `log` and `**` as
pure-Daml series approximations (`log` is a 10-term artanh series), deterministic but not exact.
Scala (Scan, UI, automation) must not re-derive the numbers independently, or the two drift.

**Deliverable.**
- One Daml module with `volumeFactor`, `collateralFactor`, `loyaltyFactor` and the TPS ↔ traffic
  conversion, parameterized by PF-E1.1's config. It is built either on `DA.Math` or on a governed
  breakpoint table interpolated in log space (`SteppedRate` is the existing table precedent);
  the PR records the choice and its error bound.
- A rounding policy: which direction each quantity rounds and at what precision, always in the
  network's favour for debits and the committer's for discounts, or as the PR decides and
  documents.
- Test vectors from Spec §7's price table and B.2, including the continuous point A.4 quotes
  (193 TPS → 0.205).

**Acceptance.**
- Daml tests reproduce every Spec §7 table cell to the cent shown.
- The Scala side reads computed values from the ledger and has no parallel implementation;
  a grep check in CI, or a reviewer note, until one exists.

**Depends on.** PF-E1.1.

**Refs.** Spec §7; A.4; open question 8. `DAML_STYLE.md` applies.

## PF-E1.3 — SV UI for the pricing parameters

**Context.** SVs vote on config through the SV UI's config-change builders. A new record needs
a form and a diff view, as the Phase 2 registration votes got (P2-E10.9, #156).

**Deliverable.** SV UI form and diff rendering for `NetworkPricingConfig` changes, in the same
builder as the other config votes.

**Acceptance.** Frontend test: propose a change, see the diff, vote; the change takes effect
after the threshold.

**Depends on.** PF-E1.1.

**Refs.** Spec §8.

## PF-E1.4 — Parameter history for the year's grace

**Context.** A.8 lets a committed volume keep the better of the old and new value of each
parameter for a year after a change. That needs every pricing parameter's past values with the
time each was approved, kept for at least the notice period. `AmuletConfig`'s schedule holds
future changes, not history.

**Deliverable.** An on-ledger history of `NetworkPricingConfig` versions with approval times,
pruned once a version is older than the notice period plus margin, and a lookup "value of
parameter p effective for a tranche committed at t, at time now".

**Acceptance.** Daml Script: two changes inside a year; the lookup returns the right value for
tranches committed before, between and after them.

**Depends on.** PF-E1.1. Consumed by PF-E6.6.

**Refs.** Spec §5.3; A.8.
