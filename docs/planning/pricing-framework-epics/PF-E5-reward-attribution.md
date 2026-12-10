# PF-E5 — Reward attribution at report time

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Carries #78 · Slice 1

Rewards work as in CIP-0129: activity on a dedicated synchronizer earns from the reward pool of
the gSync round in which it is reported, weighted by the CC actually debited after discounts
(Spec §6.4, A.9.4). "Traffic that is discounted 75% only earns 25% rewards as well." Phase 2
records a paymaster's activity at purchase, through the CIP-0104 `ActivityRecorder` hook (#163),
scaled by the registration's activity weights; this epic moves recording to the report, and adds per-app attribution under the two default
models Spec §6.4 names.

---

## PF-E5.1 — Record activity at report time, weighted by the debit

**Context.** The report transaction already has the debited amount, and the activity must be
weighted by it (A.9.4). Recording at report time also means burned-but-unused traffic earns no
reward, which matches Spec §6.2's "discounts are applied when traffic is used".

**Deliverable.**
- PF-E4.1's report records CIP-0104 activity through the `ActivityRecorder` hook, weighted by
  the debited amount.
- Recording at purchase is removed for traffic-account purchases.
- Whether the purchase burn's `ValidatorRewardCoupon` stays is open question 22: under the
  redirect model, validator activity belongs to the synchronizer operator.

**Acceptance.** Daml Script: at a 75% discount, a report records a quarter of the activity the
same traffic records at list price; a purchase alone records none.

**Depends on.** PF-E4.1; #163.

**Refs.** Spec §6.2, §6.4; A.9.4; open question 22.

## PF-E5.2 — Per-app attribution: transparent and redirect models

**Context.** Splice supports two models by default (Spec §6.4). In the first, featured app and
validator activity is attributed as if it ran on the Global Synchronizer. In the second, only
featured asset activity passes through, and all other activity goes to the synchronizer operator
or its delegate. The transparent model needs per-app entries in the report. A report naming many
apps runs into transaction size limits, so the reward PoC (`phase-3/extension-reward-poc`)
reported a Merkle root and revealed only the entries needed to mint.

**Deliverable.**
- A per-synchronizer attribution-model setting, chosen by the operator.
- For the redirect model, the report records activity for the operator or delegate, and asset
  activity for the asset parties.
- For the transparent model, either per-app entries within a size bound, or the PoC's
  commitment-tree scheme, decided in a design note first.

**Acceptance.** Daml Script for both models; a report at the size bound fits in one
transaction.

**Depends on.** PF-E5.1.

**Refs.** Spec §6.4; #78; the reward PoC (#47, #133) on fork branch `phase-3/extension-reward-poc`.

## PF-E5.3 — Activity never exceeds the debit

**Context.** Rewards on a dedicated synchronizer are "proportional to the amount of CC burned"
(Overview), and activity is "weighted by the amount debited" (A.9.4). Under both attribution
models, the activity a report records must therefore be bounded by what it debits. Minted
rewards also depend on each round's issuance, so the testable invariant is on activity, not on
minted CC.

**Deliverable.** An invariant check in the report: the activity it records, summed over all
parties and both activity kinds, is at most the debited amount times the configured weights.

**Acceptance.** Daml Script over a table of reports (discounts from 0% to 90%, both models,
several apps): recorded activity never exceeds the debit-weighted bound, and a report that would
exceed it fails.

**Depends on.** PF-E5.2.

**Refs.** Overview; A.9.4; Spec §6.4.

## PF-E5.4 — Reward smoothing vs discount smoothing

**Context.** The discount is smoothed by the max-of-windows rule, while rewards come from the
gSync round the report lands in. Reporting timing therefore moves both, and A.2.2.2 leaves
optimizing to operators. Bernhard: "We need to smooth rewards as much as we smooth discounts."
Ratko: bunching activity lowers the price (open question 14).

**Deliverable.** An analysis note with a simulation of the gaming strategies (burst
concentration, report timing within the latency), and a recommendation, for DA.

**Acceptance.** Note reviewed with DA; outcome recorded in the milestone's open questions.

**Depends on.** None.

**Refs.** Spec §1.2; A.2.2.2; open question 14.
