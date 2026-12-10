# PF-E7 — Collateral, margin calls and shortfall

> Milestone: [Phase 3 — Network Pricing Framework](../phase-3-pricing.md) · GitHub: not filed · Carries #76 (shortfall half) · Slice 2

Collateral is a refundable deposit in CC against a requirement in USD, sized from the commitment
alone, never from actual traffic (Spec §4.1, §4.2). When reported usage falls short of the
commitment, the shortfall is burned from the collateral (A.6). If the collateral's value falls
below 75% of the requirement, the committer has 7 days to top it up. A missed top-up forfeits all
of it, ends the discounts and loses the loyalty (Spec §4.5, A.5).

Every rule here runs on a clock, and Daml has no scheduler. PF-E7.6 decides what triggers them.

---

## PF-E7.1 — Locking collateral

**Context.** Collateral stays the committer's asset unless a top-up is missed (Spec §4.1). The
DSO must be able to burn it on forfeit or shortfall, and the commitment is open-ended. A
`TimeLock` needs a fixed `expiresAt`, while upstream `GovernanceLock` keeps CC locked under DSO
control. When an account has no tranches left, collateral can be added and removed freely
(A.5.3).

**Deliverable.** A collateral holding per traffic account, on the `GovernanceLock` pattern, with
deposit, top-up and withdraw choices. Withdrawal is allowed only above 125% of the requirement,
down to 100%, or freely when the account has no tranches.

**Acceptance.** Daml Script: deposit; withdraw above 125%; refused at 110%; free withdrawal after
the last tranche leaves. Wallets show the locked CC with its context.

**Depends on.** PF-E2.1.

**Refs.** Spec §4.1; A.5.2, A.5.3.

## PF-E7.2 — The collateral requirement

**Context.** The requirement, in USD, is the collateral level times each tranche's committed spend
over its remaining obligation: P · C · L_j · V(T_j) · T_j · remaining time (A.5.1). That is one
year for active volume, and steps down monthly for volume under notice. It falls as loyalty
builds. A.5 uses each tranche's own V(T_j) while pricing aggregates, and B.2 assumes the aggregate
(open question 5).

**Deliverable.** `collateralRequirement` for an account at a given time, using PF-E6.6's per-tranche
parameter values.

**Acceptance.** Daml tests: B.2's deposit app ($15.8m, falling to $6.3m after four years), the
collateral-level example ($20.0m, $23.7m), and scaling out ($394m), under the settled V rule.

**Depends on.** PF-E6.2, PF-E6.6.

**Refs.** Spec §4.2; A.5.1; B.2; open question 5.

## PF-E7.3 — Valuation, band and margin call

**Context.** Collateral is valued daily in USD (A.5.2). Between 75% and 125% nothing happens.
Below 75% a margin call gives 7 days to top up to 100%, and it is cancelled if a later daily
valuation is back above 75%. Evaluating that lazily needs the daily prices on-ledger, because
mining rounds are archived (open question 11).

**Deliverable.**
- A valuation that uses the current round's CC price and records a margin call with its
  deadline.
- Either a DSO-written daily price snapshot, or a history-free rule agreed with DA. One
  candidate: cancel on any evaluation above 75%, and check at the deadline.

**Acceptance.** Daml Script with a scripted CC price path: a 20% fall stays inside the band
(A.5's example). A deeper fall opens a call, a recovery cancels it, and a top-up closes it.

**Depends on.** PF-E7.2.

**Refs.** Spec §4.3; A.5.2; B.1; open question 11.

## PF-E7.4 — Forfeiture

**Context.** A missed margin call ends the commitment at the next rate: the discounts stop, the
loyalty is lost, and all the collateral is forfeited. It is burned at the rate the commitment
would have burned, so the burn does not spike; at minimum collateral that takes under eight
weeks (A.5). Bernhard's open comment calls this soft and proposes an immediate burn with no
traffic (open question 16).

**Deliverable.**
- Forfeit: tranches removed and discounts ended.
- The collateral moves to a burn-down holding that burns per elapsed time.

**Acceptance.** Daml Script: a missed deadline forfeits; the next round's rate has no commitment
terms; the burn-down empties on schedule.

**Depends on.** PF-E7.3, PF-E6.4.

**Refs.** Spec §4.5; A.5; Appendix C ("why forfeit all the collateral"); open question 16.

## PF-E7.5 — Shortfall burn

**Context.** If effective throughput E is below the committed throughput T, the account is in
shortfall. The shortfall is priced at the average committed price
P_S = P · C · Σ(L_j · V(T_j) · T_j) / T and burned from collateral. S = (T − E) · period · P_S,
with no traffic balance credited (A.6). The test runs every discount round. This plan reads
"period" as the round length (open question 3). The Specification and other appendices still
credit traffic (open question 2). Notice does not pause the test (A.6.7).

**Deliverable.**
- A shortfall step per round, run with the report or by PF-E7.6's settle.
- It burns from collateral and records the burn. Repeated shortfalls drive the collateral into
  a margin call.

**Acceptance.** Daml Script: B.2's "slow start". At 10 TPS committed and 5 TPS used, the margin
call comes after about six weeks, recomputed for the no-credit rule.

**Depends on.** PF-E7.1, PF-E7.2, PF-E3.3.

**Refs.** Spec §4.4; A.6; B.2; open questions 2 and 3.

## PF-E7.6 — Who triggers the timed rules

**Context.** Margin-call deadlines, shortfall steps, forfeit burn-down, notice expiry and the
monthly step-down all need something to run them. Running each one from DSO automation per
account makes SV load grow with the number of accounts, and opening an account is
permissionless with no minimum commitment. Most rules can run lazily when the account is next
touched. The shortfall is the exception: the accounts that need it most are the ones that stopped
reporting (open question 10).

**Deliverable.**
- A design note, then the implementation. A `TrafficAccount_Settle` choice anyone can call
  catches every rule up to now, and every report calls it.
- DSO delegate automation calls it only for accounts untouched for more than N rounds.
- A recommendation to DA on a minimum commitment or an opening fee.

**Acceptance.**
- LocalNet: an account that stops reporting still gets its shortfall burned and its margin call.
- SV automation load with 1,000 idle accounts stays within a stated budget.

**Depends on.** PF-E7.3, PF-E7.4, PF-E7.5.

**Refs.** A.5, A.6; open question 10.
