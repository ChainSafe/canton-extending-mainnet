# PF-E6 — Commitments: tranches, loyalty and the discount formula

> Milestone: [Phase 3 — Network Pricing Framework](../phase-3-pricing.md) · GitHub: not filed · Carries #75, #76 · Slices 2 and 3

A commitment is a guarantee, backed by collateral (PF-E7), that the synchronizers on a traffic
account will sustain at least a stated throughput for a year or more. In return, committed
traffic gets the commitment discount, the collateral discount and loyalty (Spec §2). It is
open-ended and self-serve, with no minimum. Increases are immediate; reductions take a year's
notice (Spec §5). In A.3 the commitment is the set of tranches on a traffic account, and the
collateral level is a property of the account.

Committing never makes traffic more expensive: committed volume uses the better of the
commitment's and the synchronizer's own volume factor (Spec §2.2, §2.8). Bernhard's open
comment says this may not hold in every aggregation case; PF-E6.5 tests it.

---

## PF-E6.1 — Tranches: open and increase

**Context.** Each tranche has a start time and a throughput, and is active (no end time) or
cancelled (an end time up to a year ahead) (A.3.3). A commitment starts with one tranche, and
each increase adds another with its own start time (Spec §2.2). The party committing does not
have to pay for the traffic (Spec §2.6).

**Deliverable.**
- Tranche state on the traffic account, or a `CommitmentTranche` contract per tranche. The PR
  justifies the choice against contention and contract size, and bounds the tranche count,
  for example by merging tranches with the same start month.
- An open/increase choice for the account operator or its delegate, which takes effect once
  PF-E7 confirms the extra collateral is posted (A.3.7).

**Acceptance.** Daml Script: open a commitment, increase it twice, and see three tranches with
their own start times. An increase without collateral does not take effect.

**Depends on.** PF-E2.1, PF-E7.1.

**Refs.** Spec §2.1, §2.5–§2.7; A.3.

## PF-E6.2 — Loyalty per tranche

**Context.** Each tranche earns 15% a year, up to 60%, and the commitment's loyalty is the average
over its tranches weighted by throughput (A.3.4, A.4: D_C = C · Σ(T_j · L_j) / T). An increase
earns loyalty from its own start, so nobody can grow a tiny old commitment into full loyalty
(Appendix C). Volume under notice stops ageing (Spec §5.2). A.4 counts full completed years
while A.3 and B.1 accrue daily, and A.4's formula has `max` for `min` (open question 4).

**Deliverable.** `loyaltyFactor` per tranche, computed from its start time and frozen age, never
stored as a running value. Daily versus yearly steps follow the CIP once fixed.

**Acceptance.** Daml tests reproduce B.2's "loyalty with an increase and a reduction" table
under whichever reduction rule PF-E6.3 settles.

**Depends on.** PF-E6.1, PF-E1.2.

**Refs.** A.3.4; A.4; Spec §2.3; open question 4.

## PF-E6.3 — Notice: cancelling tranches and lowering the collateral level

**Context.** Reducing or ending a commitment takes a year's notice, and notice cannot be
withdrawn (Spec §5.2). A.3 cancels a tranche, splitting it into a part that stays and a part
that leaves. Appendix C and B.2 take a reduction proportionally from every tranche. Bernhard's
open TODO says tranche start points are not handled yet (open question 6). Lowering the
collateral level also takes a year, keeping the higher discount and the locked collateral until
then (A.3.7). The commitment can still grow during the notice year (A.3.6).

**Deliverable.**
- A notice choice: reduce by an amount (or cancel tranches, per the settled rule), recording the
  end time.
- A completion step that removes the leaving part once the year is up.
- A collateral-level-lowering notice.

**Acceptance.** Daml Script: notice, increase during the notice year, and completion. Notice
cannot be withdrawn. The leaving part keeps its discounts until it leaves.

**Depends on.** PF-E6.1, PF-E6.2.

**Refs.** Spec §2.5, §5.2; A.3.5–A.3.7; Appendix C ("reducing a commitment newest volume
first"); open question 6.

## PF-E6.4 — The A.4 discount in the round rate (single synchronizer)

**Context.** PF-E3.4 publishes D_i = V(E_i) in slice 1. With commitments, synchronizer i's
traffic splits into a committed share and the rest. The committed share pays
D_C · V(E_i + T_C − T_C_i), where D_C = C · Σ(T_j · L_j) / T and C = 0.5 · 0.75^log₂(CL / 20%);
the rest pays V(E_i). On a single synchronizer that reduces to V(max(E_i, T_C)) for committed
volume, which is Spec §2.2's rule. Volume under notice gets D_C · V(E_i) (A.4). A.4's `V_u` is
read as `V_i` (open question 7).

**Deliverable.** The A.4 formula in the rate function, with the committed shares C_i and T_C_i
recorded on each `DiscountRoundRate` for audit.

**Acceptance.** Daml tests reproduce Spec §7's committed columns and B.2's "deposit app",
"growing past a commitment" and "changing the collateral level" examples.

**Depends on.** PF-E3.4, PF-E6.2.

**Refs.** Spec §2.2, §2.3; A.4; B.2; open question 7.

## PF-E6.5 — One commitment across several synchronizers

**Context.** One commitment can cover several synchronizers on the same account. Its committed
level is measured against their combined traffic, and every synchronizer gets the same committed
share (Spec §3.1, A.7.4). Committed volume gets a volume factor from the synchronizer's own
traffic plus the commitment allocated elsewhere, V(E_i + T_C − T_C_i). Traffic above the
commitment pays the synchronizer's own volume price (Spec §3.2). This is Ratko's
horizontal-scaling case, and Bernhard's "never more expensive" doubt.

**Deliverable.** The multi-synchronizer terms of A.4 in the rate function. A test suite that
states, and checks or refutes, "committing never makes traffic more expensive" for random
allocations.

**Acceptance.**
- Daml tests reproduce B.2's "scaling out" ($394m vs $598m collateral) and "uneven
  synchronizers" examples, the latter recomputed under the new rule.
- The property test's result is reported back to the CIP authors.

**Depends on.** PF-E6.4, PF-E2.2.

**Refs.** Spec §3; A.4; A.7; B.2; Appendix C ("why let a commitment cover several
synchronizers").

## PF-E6.6 — A year's grace for worse parameter changes

**Context.** A change that improves the terms applies to committed volume at once. A worse one
reaches already-committed volume a year after it is approved. List-price increases under
CIP-0084 count (Spec §5.3, A.8). Each parameter is judged on its own, so a tranche can be on a
mix of old and new values. A curve change can be better at some throughputs and worse at others
(open question 13). The collateral requirement uses the same values as the price (A.8.4).

**Deliverable.**
- The rate and requirement functions take each parameter from PF-E1.4's history: per tranche,
  the better of the value at commit time and the current value, until a year after the change.
- For the curve, the comparison is made at the account's current effective throughput.

**Acceptance.** Daml Script: a list-price rise leaves committed volume at the old price for a
year, while uncommitted traffic pays the new price at once. A list-price cut applies to both at
once.

**Depends on.** PF-E6.4, PF-E1.4.

**Refs.** Spec §5.3, §5.4; A.8; open question 13.
