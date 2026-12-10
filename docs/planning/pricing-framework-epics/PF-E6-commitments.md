# PF-E6 — Commitments: tranches, loyalty and the discount formula

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Carries #76 · Slices 2 and 3

A commitment is a guarantee, backed by collateral (PF-E7), that the synchronizers on a traffic
account will sustain at least a stated throughput for a year or more. In return, committed
traffic gets the commitment discount, the collateral discount and loyalty (Spec §2). It is
open-ended and self-serve, with no minimum. Increases are immediate; reductions take a year's
notice (Spec §5). In A.3 the commitment is the set of tranches on a traffic account, and the
collateral level is a property of the account.

Committing never makes traffic more expensive: committed volume uses the better of the
commitment's and the synchronizer's own volume factor (Spec §2.2, §2.4). Bernhard questioned
whether this holds with aggregation; Shaul's reply (the committed part gets half the price the
overage earns) makes it hold on one synchronizer, and the thread is resolved. PF-E6.5 tests the
aggregate case.

---

## PF-E6.1 — Tranches: open and increase

**Context.** Each tranche has a start time and a throughput, and is active (no end time) or
cancelled (an end time up to a year ahead) (A.3.3). A commitment starts with one tranche, and
each increase adds another with its own start time (Spec §2.3, §2.5; A.3.6). The party
committing does not have to pay for the traffic (Spec §2.6).

**Deliverable.**
- Tranche state on the traffic account, or a `CommitmentTranche` contract per tranche, using
  PF-E7.2's tranche record. The PR justifies the choice against contention and contract size,
  and bounds the tranche count, for example by merging tranches with the same start month.
- An open/increase choice for the account operator or its delegate. It takes optional CC inputs
  for the extra collateral, and fails unless the holding covers the new requirement (PF-E7.2) in
  the same transaction. There is no pending state, so an unfunded tranche can't age for loyalty
  or hold old terms under A.8.5 (Appendix C: "open a tiny commitment, wait four years"). The
  tranche starts at that transaction's time, and its terms apply from the first rate computed
  after it (PF-E3.4).
- Until slice 3 (PF-E6.5), opening a commitment on an account with more than one linked
  synchronizer fails, and so does linking a second synchronizer to an account with tranches.

**Acceptance.** Daml Script: open a commitment, increase it twice, and see three tranches with
their own start times. An increase without enough collateral fails; with CC inputs that cover
it, it succeeds. In slice 2, a commitment on a two-synchronizer account is rejected.

**Depends on.** PF-E2.1, PF-E7.1, PF-E7.2.

**Refs.** Spec §2.1, §2.5–§2.7; A.3.

## PF-E6.2 — Loyalty per tranche

**Context.** Each tranche earns 15% a year, up to 60%, and the commitment's loyalty is the average
over its tranches weighted by throughput (A.3.4, A.4: D_C = C · Σ(T_j · L_j) / T). An increase
earns loyalty from its own start, so nobody can grow a tiny old commitment into full loyalty
(Appendix C). Volume under notice stops ageing (Spec §5.2). A.4 counts full completed years
while A.3 and B.1 accrue daily, and A.4's formula has `max` for `min` (open question 4).

**Deliverable.** `loyaltyFactor` per tranche, computed from its start time and frozen age, never
stored as a running value. Daily versus yearly steps follow the CIP once fixed.

**Acceptance.** Daml tests: a tranche's loyalty at 0, 1, 2, 4 and 5 years, and B.2's increase
step (15%, down from 30%, after adding 100 TPS to a two-year-old 100 TPS tranche). The rest of
B.2's loyalty table, with the reduction, is PF-E6.3's acceptance.

**Depends on.** PF-E6.1, PF-E1.2.

**Refs.** A.3.4; A.4; Spec §2.3; open question 4.

## PF-E6.3 — Notice: cancelling tranches and lowering the collateral level

**Context.** Reducing or ending a commitment takes a year's notice, and notice cannot be
withdrawn (Spec §5.2). A.3.5 splits a reduced tranche into a part that stays and a part that
leaves. Appendix C and B.2 take a reduction proportionally from every tranche, which this plan
follows (open question 6). Lowering the collateral level also takes a year, keeping the higher
discount and the locked collateral until then (A.3.7). The commitment can still grow during the
notice year (A.3.6).

**Deliverable.**
- A notice choice: reduce by an amount, taken proportionally from every tranche, recording the
  end time of each leaving part.
- A completion step that removes the leaving part once the year is up.
- A collateral-level-lowering notice.

**Acceptance.** Daml Script: notice, increase during the notice year, and completion. Notice
cannot be withdrawn. The leaving part keeps its discounts until it leaves. B.2's "loyalty with an
increase and a reduction" table comes out as printed.

**Depends on.** PF-E6.1, PF-E6.2.

**Refs.** Spec §2.5, §5.2; A.3.5–A.3.7; B.2; Appendix C ("reducing a commitment newest volume
first"); open question 6.

## PF-E6.4 — The A.4 discount in the round rate (single synchronizer)

**Context.** PF-E3.4 publishes D_i = V(E_i) in slice 1. With commitments, synchronizer i's
traffic splits into a committed share and the rest. The committed share pays
D_C · V(E_i + T_C − T_C_i), where D_C = C · Σ(T_j · L_j) / T and C = 0.5 · 0.75^log₂(CL / 20%);
the rest pays V(E_i). On a single synchronizer that reduces to V(max(E_i, T_C)) for committed
volume, which is Spec §2.2's rule. A.4 prices volume under notice at D_C · V(E_i); this plan
keeps the factor it had, per Spec §5.2 (open question 20). A.4's `V_u` is read as `V_i`, `cp` as
`CL`, and a zero `T` or `E_i` gives no commitment terms (open question 7). How tranches that
started inside the throughput window count is open question 19.

**Deliverable.** The A.4 formula in the rate function, with the committed shares C_i and T_C_i
recorded on each `DiscountRoundRate` for audit.

**Acceptance.** Daml tests reproduce Spec §7's committed columns and B.2's "deposit app",
"growing past a commitment" and "changing the collateral level" examples.

**Depends on.** PF-E3.4, PF-E6.2.

**Refs.** Spec §2.2, §2.3, §5.2; A.4; B.2; open questions 7, 19 and 20.

## PF-E6.5 — One commitment across several synchronizers

**Context.** One commitment can cover several synchronizers on the same account. Its committed
level is measured against their combined traffic, and every synchronizer gets the same committed
share (Spec §3.1, A.7.4). Traffic above the commitment pays the synchronizer's own volume price
(Spec §3.2). For committed volume, Spec §3.2, A.4 and B.2 each give a different volume factor
(open question 18). This plan follows Spec §3.2: V(max(E, T_C)), with E summed over the
account's synchronizers, so committed volume "costs the same on several synchronizers as it
would on one". This is Ratko's horizontal-scaling case, and Bernhard's "never more expensive"
doubt.

**Deliverable.** The committed-volume factor of open question 18 in the rate function, with
A.4's and B.2's readings kept as test cases until the CIP settles. A test suite that
states, and checks or refutes, "committing never makes traffic more expensive" for random
allocations.

**Acceptance.**
- Daml tests reproduce B.2's "scaling out" example (6.25¢; $394m vs $598m collateral). For
  "uneven synchronizers" they give 12.5¢ on both under the Specification's reading, and the
  A.4 (15.0¢, 12.7¢) and B.2 (15.4¢, 12.9¢) readings as alternates.
- The property test's result is reported back to the CIP authors.

**Depends on.** PF-E6.4, PF-E2.2.

**Refs.** Spec §3; A.4; A.7; B.2; Appendix C ("why let a commitment cover several
synchronizers"); open question 18.

## PF-E6.6 — A year's grace for worse parameter changes

**Context.** A change that improves the terms applies to committed volume at once. A worse one
reaches already-committed volume a year after it is approved. List-price increases under
CIP-0084 count (Spec §5.3, A.8). Each parameter is judged on its own, so a tranche can be on a
mix of old and new values. A curve change can be better at some throughputs and worse at others
(open question 13). The collateral requirement uses the same values as the price (A.8.4).

**Deliverable.**
- The rate and requirement functions (PF-E6.4, PF-E7.2) take each parameter from PF-E1.4's
  history: per tranche, the best value in force at any time in the trailing year since the
  tranche started (A.8.1, A.8.5).
- For the curve, the comparison is made at the account's current effective throughput.

**Acceptance.** Daml Script: a list-price rise leaves committed volume at the old price for a
year, while uncommitted traffic pays the new price at once. A list-price cut applies to both at
once. A price that goes 60 → 50 → 55 within a year leaves committed volume at 50 until a year
after the rise.

**Depends on.** PF-E6.4, PF-E7.2, PF-E1.4.

**Refs.** Spec §5.3, §5.4; A.8; open question 13.
