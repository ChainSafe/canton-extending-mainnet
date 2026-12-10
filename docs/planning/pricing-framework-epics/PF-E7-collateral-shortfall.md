# PF-E7 — Collateral, margin calls and shortfall

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Slice 2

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
over its remaining obligation (A.5.1). That is one year for active volume, and steps down monthly
for volume under notice. It falls as loyalty builds. A.5.1 uses each tranche's own V(T_j); this
plan uses the commitment's aggregate V(T), per Spec §3.2 and A.8.4 (open question 5). An increase
in a tranche or in the collateral level takes effect only once the extra collateral is posted
(Spec §5.2, A.3.7), in the same transaction, so nothing is ever pending. Tranches that started
inside the throughput window are open question 19.

**Deliverable.**
- The tranche record shared with PF-E6 (throughput, start time, notice end time if any) and
  `collateralRequirement` over a list of them and a collateral level at a given time, with the
  current parameters and PF-E1.2's `loyaltyFactor`. PF-E6.6 later swaps in the per-tranche grace
  values.
- A raise-collateral-level choice that takes optional CC inputs and fails unless the holding
  covers the new requirement. The higher level applies from the first rate computed after it.

**Acceptance.**
- Daml tests: B.2's deposit app ($15.8m, falling to $6.3m after four years), the
  collateral-level example ($20.0m; $23.7m after raising to 40%), and scaling out ($394m).
- Daml Script: raising the level without the extra collateral fails; with it, it succeeds.

**Depends on.** PF-E2.1, PF-E1.2, PF-E7.1.

**Refs.** Spec §3.2, §4.2, §5.2; A.3.7; A.5.1; A.8.4; B.2; open questions 5 and 19.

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
loyalty is lost, and all the collateral is forfeited and burned (Spec §4.5). Shaul confirms the
burn credits no traffic. A.5 burns it down at the rate the commitment would have burned, so the
burn does not spike; at minimum collateral that takes under eight weeks. Bernhard (open) reads
the burn-down as still yielding traffic and rewards: "I'd just burn it. No traffic, no rewards."
(open question 16).

**Deliverable.**
- Forfeit: tranches removed and discounts ended.
- The collateral moves to a burn-down holding that burns per elapsed time, credits no traffic
  and records no reward activity. The schedule is a parameter, so an immediate burn is a value
  of it.

**Acceptance.** Daml Script: a missed deadline forfeits; the first rate computed after it has no
commitment terms; the burn-down empties on schedule; no traffic or activity results.

**Depends on.** PF-E7.3, PF-E6.4.

**Refs.** Spec §4.5; A.5; Appendix C ("why forfeit all the collateral"); open question 16.

## PF-E7.5 — Shortfall burn

**Context.** If effective throughput E is below the committed throughput T, the account is in
shortfall. The shortfall is priced at the average committed price
P_S = P · C · Σ(L_j · V(T_j) · T_j) / T and paid from collateral: S = (T − E) · period · P_S
(A.6.3; this plan uses V(T), open question 5). Spec §4.4 buys the shortfall "as traffic", so
the traffic is credited to the account; A.6.4 burns it with no credit (open question 2). The
test cadence and period are open question 3: this plan tests every discount round over the time
since the last test. Notice does not pause the test (A.6.7). New tranches and the window are
open question 19.

**Deliverable.**
- A shortfall step, run by PF-E7.6's settle at most once per account per round.
- It burns S from collateral, credits S / P of traffic to the account at face value (A.9.1:
  "at the current CC price, at face value"), and records the burn. Crediting (T − E) · period
  instead would discount the same traffic twice when it is later debited. Crediting is a
  switch, so the no-credit rule needs no code change. Repeated shortfalls drive
  the collateral into a margin call.

**Acceptance.** Daml Script: B.2's "slow start". At 10 TPS committed and 5 TPS used, about $0.76m
is taken each week, the same traffic is credited, and the margin call comes after the sixth
week.

**Depends on.** PF-E7.1, PF-E7.2, PF-E3.3.

**Refs.** Spec §4.4; A.6; B.2; Appendix C; open questions 2, 3, 5 and 19.

## PF-E7.6 — Who triggers the timed rules

**Context.** Margin-call deadlines, shortfall steps, forfeit burn-down, notice expiry and the
monthly step-down all need something to run them. Running each one from DSO automation per
account makes SV load grow with the number of accounts, and opening an account is
permissionless with no minimum commitment. Most rules can run lazily when the account is next
touched. The shortfall is the exception: the accounts that need it most are the ones that stopped
reporting (open question 10).

**Deliverable.**
- A design note, then the implementation. A `TrafficAccount_Settle` choice anyone can call
  catches every rule up to now, and runs at most once per account per round.
- Settle stays out of the report's transaction: an account covers several synchronizers that
  report independently, and settling inside each report would make them all contend on the
  account's collateral and margin state every hour (see PF-E2.4).
- PF-E3.4's rate automation settles each account once per round before it computes that
  account's rates, so an account that keeps reporting is settled too, and its next rate reflects
  any shortfall, margin call or forfeit.
- A backstop settles accounts that hold tranches or collateral but have no linked
  synchronizer, and so get no rates, once they are unsettled for N rounds.
- A recommendation to DA on a minimum commitment or an opening fee.

**Acceptance.**
- Daml Script with simulated time: an account that keeps reporting and one that stops both get
  their shortfall bought and their margin call; a second settle in the same round does nothing.
- LocalNet with shortened parameters: the backstop settles an idle account.
- SV automation load with 1,000 idle accounts stays within a stated budget.

**Depends on.** PF-E3.4, PF-E7.3, PF-E7.4, PF-E7.5.

**Refs.** A.5, A.6; open question 10.
