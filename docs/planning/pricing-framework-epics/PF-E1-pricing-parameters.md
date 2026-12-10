# PF-E1 — Pricing parameters, math and governance

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Slice 1 (E1.4: slice 3)

Every number in the CIP is an on-chain governance parameter that the SVs change by a 2/3 vote
(Spec §8.1). This epic puts them on-ledger as one record behind one vote action, adds the
fixed-point functions the formulas need (the volume curve, the collateral factor, loyalty), and
exposes them in the SV UI. Every other epic reads its numbers from here.

---

## PF-E1.1 — Pricing parameters as governed config

**Context.** Spec §7 lists the pricing parameters and B.1 the operational ones. They have to change
by vote without a Daml upgrade. The pattern on fork main is `DedicatedSynchronizerConfig`: one
record with a `Patchable` instance, changed by one vote action that patches only the fields the
vote names.

**Deliverable.**
- A `NetworkPricingConfig` record. Pricing: the list price (a reference to the Global
  Synchronizer's price under CIP-0084, not a copy), the volume knee (1 TPS), the volume halving
  base (½ per decade), the commitment discount (0.5), the minimum commitment (none at launch,
  Spec §7; open question 10), the minimum and maximum collateral (20%,
  100%), the collateral factor per doubling (0.75), the loyalty step and cap (15%, 60%) and the
  notice period (1 year). Operational: the discount round length (1h), the reporting latency
  (7d), the throughput windows (7, 30, 90 days), the collateral band (75%, 125%), the margin
  call period (7d), the step-down cadence (monthly), the forfeit burn-down schedule (A.5's "rate the
  commitment would have burned"; PF-E7.4), the loyalty accrual, shortfall-test and
  collateral-valuation cadences (daily, weekly, daily in B.1; see open questions 3 and 4), the
  rate offset (A.2.3: one discount round), and the typical transaction size (16.7 KB, used only
  to convert between TPS and traffic; open question 7).
- Per-account overrides of the reporting latency (A.1: "or overrides per traffic accounts"),
  set by vote.
- Where it lives: a field on `AmuletConfig` or its own DSO-signed contract. `AmuletConfig`'s
  schedule is no longer used ("The schedule is no longer used"; its `ensure` requires no future
  values), so neither option gets history for free. Decide in the PR, with PF-E1.4's history in
  mind.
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
- Test vectors from Spec §7's price table and B.2, plus points between the decades (for example
  50 TPS, B.2's uneven example) where the curve is continuous.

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

**Context.** A.8.1: for a year after each change, committed volume gets "whichever of the old and
new values is better". With several changes in a year, that is the best value in force at any
time in the trailing year since the tranche started. It needs every pricing parameter's past
values with the time each was approved, kept for at least the notice period. Nothing on-ledger
keeps config history today. Only slice 3 (PF-E6.6) uses it.

**Deliverable.** An on-ledger history of `NetworkPricingConfig` versions with approval times,
pruned once a version is older than the notice period plus margin, and a lookup "best value of
parameter p in force between max(t, now − 1 year) and now, for a tranche started at t".

**Acceptance.** Daml Script: a price goes 60 → 50 → 55 within a year. A tranche committed before
the first change pays 50 until a year after the rise to 55; one committed between the changes
pays 50 likewise; one committed after both pays 55.

**Depends on.** PF-E1.1. Consumed by PF-E6.6. Slice 3.

**Refs.** Spec §5.3; A.8.
