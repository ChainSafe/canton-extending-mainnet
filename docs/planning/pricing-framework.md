# Network Pricing Framework

> **Draft milestone, not filed.** It implements "CIP-TBD: Network Pricing Framework" (Yiannis
> Varelas, Shaul Kfir), the second CIP that CIP-0129 deferred. The CIP is a private draft that
> Appendix A was partly rewritten in, so its Specification and appendices still disagree in
> places (see [Open design questions](#open-design-questions)). This plan follows the draft **as
> read on 2026-12-10** and will be adjusted as the CIP settles. Where the Specification and an
> appendix disagree, it follows the Specification: the CIP says its appendices "may be refined
> during implementation as long as they stay consistent with the Specification", and we expect
> the appendices to be brought in line. Section references below (`Spec §2.3`, `A.4`) are to
> that draft. The Specification's numbered lists restart in places; `Spec §2.4` means the
> fourth item of section 2.
>
> Target per the CIP: Q3 2027 for "a large part of it", phased; not a deadline.
>
> Supersedes the design-level [Phase 3 — Full Pricing Model](phase-3.md) plan. How the issues
> filed under that milestone move is in [pricing-framework-migration.md](pricing-framework-migration.md).
>
> **No phase number.** This milestone takes the place of our Phase 3, but CIP-0129 calls this
> work its own "Phase 2" (Q3 2027) and its "Phase 1" is our Phase 2. Naming the milestone after
> the CIP avoids two different Phase 2s.

## Goal

Any dedicated synchronizer gets the network's pricing on its own, on-chain, without asking the
SVs: an automatic volume discount from its own throughput, and further discounts for committing
to a throughput for at least a year and backing that commitment with CC collateral. Usage is
reported to the global synchronizer, debited at the discounted price and turned into reward
activity in one transaction, so reported usage, rewards and burn always agree.

## Scope

| Area | What the CIP asks for | Epic |
|---|---|---|
| Pricing parameters | Every number is an on-chain governance parameter, changeable by a 2/3 SV vote (Spec §7, §8) | [PF-E1](pricing-framework-epics/PF-E1-pricing-parameters.md) |
| Traffic accounts | One traffic account per dedicated synchronizer, linked by mutual consent, a year's notice to unlink; anyone can charge it by burning CC (A.1, A.7) | [PF-E2](pricing-framework-epics/PF-E2-traffic-accounts.md) |
| Discount rounds and throughput | Hourly discount rounds; effective throughput = highest of the 7/30/90-day averages of reported usage; the rate is fixed ahead of each round (Spec §1, A.1, A.2) | [PF-E3](pricing-framework-epics/PF-E3-discount-rounds.md) |
| Usage reporting | The operator reports bytes used per discount round; the account is debited at the discounted rate in the same transaction; reports may lag by up to 7 days (A.1, A.9) | [PF-E4](pricing-framework-epics/PF-E4-usage-reporting.md) |
| Rewards | Activity recorded at report time, weighted by the discounted debit; two default attribution models (Spec §6.4, A.9.4) | [PF-E5](pricing-framework-epics/PF-E5-reward-attribution.md) |
| Commitments | Open-ended tranches, a year's notice to cancel, loyalty per tranche, one commitment across several synchronizers, the A.4 discount formula, a year's grace on worse parameter changes (Spec §2, §3, §5, A.3, A.4, A.8) | [PF-E6](pricing-framework-epics/PF-E6-commitments.md) |
| Collateral and shortfall | CC collateral against a USD requirement, the 75/125% band, 7-day margin calls, forfeiture, the shortfall burn (Spec §4, A.5, A.6) | [PF-E7](pricing-framework-epics/PF-E7-collateral-shortfall.md) |
| Read surfaces | Scan, operator API, quotes, docs | [PF-E8](pricing-framework-epics/PF-E8-read-surfaces.md) |
| Rollout | Interim-discount sunset by SV vote, migration off the CIP-0132 paymaster model, end-to-end acceptance (Spec §9, Backwards compatibility) | [PF-E9](pricing-framework-epics/PF-E9-rollout.md) |

**Out of scope:** the Global Synchronizer's price, issuance and the reward split (unchanged per
Spec §10); decentralized collateral pools and yield products (Spec §4, deferred by the CIP);
BFT or SV-run usage reporting (Spec §6.4 mentions it as an option, not a requirement).

**Dropped from the old Phase 3 plan:** transaction classes, the 200/150/10¢ tiers, utility
discounts and the org-internal cap. None of them is in this CIP.

## Epics

| Epic | Title | Leaves | Slice |
|---|---|---|---|
| [PF-E1](pricing-framework-epics/PF-E1-pricing-parameters.md) | Pricing parameters, math and governance | 4 | 1, 3 |
| [PF-E2](pricing-framework-epics/PF-E2-traffic-accounts.md) | Traffic accounts and synchronizer links | 6 | 1 |
| [PF-E3](pricing-framework-epics/PF-E3-discount-rounds.md) | Discount rounds, throughput and the volume rate | 4 | 1 |
| [PF-E4](pricing-framework-epics/PF-E4-usage-reporting.md) | Usage reporting and debit | 5 | 1 |
| [PF-E5](pricing-framework-epics/PF-E5-reward-attribution.md) | Reward attribution at report time | 4 | 1 |
| [PF-E6](pricing-framework-epics/PF-E6-commitments.md) | Commitments: tranches, loyalty and the discount formula | 6 | 2, 3 |
| [PF-E7](pricing-framework-epics/PF-E7-collateral-shortfall.md) | Collateral, margin calls and shortfall | 6 | 2 |
| [PF-E8](pricing-framework-epics/PF-E8-read-surfaces.md) | Scan, APIs, UI and docs | 7 | 1, 2 |
| [PF-E9](pricing-framework-epics/PF-E9-rollout.md) | Rollout, migration and acceptance | 5 | 1–3 |

## Delivery slices

The CIP expects phased delivery (Spec §9: "Software development will set when each part goes
live"). Three slices, each shippable on its own:

1. **Volume pricing.** Traffic accounts, discount rounds, reporting with debit, rewards at
   report time, the volume curve. Every registered synchronizer gets a traffic account and link
   with no action from its operator (PF-E9.2). One on the CIP-0132 paymaster path keeps it until
   the SVs end it by vote, and pays the volume price from then (PF-E9.1, open question 21).
2. **Commitments.** Tranches, loyalty, the commitment and collateral discounts, collateral,
   margin calls, shortfall, forfeiture, on a single synchronizer.
3. **Multi-synchronizer commitments and parameter grace.** One commitment across several
   synchronizers (open question 18) and the year's grace for worse parameter changes (A.8).

```
PF-E1 (params, math) ─┬─► PF-E3 (rounds, E, volume rate) ─► PF-E4 (report + debit) ─► PF-E5 (rewards)
PF-E2 (accounts) ─────┘                                            │
                                                                   ▼
                       PF-E6 (tranches, A.4) ─► PF-E7 (collateral, shortfall)      slice 2
                       PF-E6.5 (multi-sync), PF-E6.6 + PF-E1.4 (grace)            slice 3
PF-E8 (read surfaces), PF-E9 (rollout, e2e): alongside each slice
```

## Phase 2 sockets this builds on

Checked against `canton-network/splice-multi-sync` `main` at `889d9aa4` (2026-12-10), which is
synced from upstream `canton-network/splice` `main`. The registration and paymaster purchase
landed upstream as splice #8709 and implement CIP-0132 (Dedicated Synchronizer Paymaster Model).
The `splice/` submodule pin in this repo is older and still has the pre-upstream names.

- **`DedicatedSynchronizer`** (`Splice.Amulet.DedicatedSynchronizer`) is DSO-signed and created,
  updated and archived only by SV vote (`SRARC_RegisterSynchronizer`,
  `SRARC_UpdateSynchronizerRegistration`, `SRARC_ArchiveSynchronizerRegistration`), so there is
  one per synchronizer id by governance. Its config holds the `paymaster` (an observer) and the
  max app and asset activity weights. It has **no synchronizer-operator party**, and an update
  archives and recreates it. PF-E2.2 adds the operator and anchors the account link on it
  without touching it on every link change.
- **The paymaster purchase path**: `AmuletRules_BuyMemberTraffic` with
  `optPaymasterTrafficPurchase : Optional PaymasterTrafficPurchase`, and the token-standard path
  through `ExternalPartyAmuletRules` with the `DedicatedSynchronizer` in the choice context. It
  creates a `MemberTraffic` with an empty member id for the synchronizer as a whole (P2-E10
  #147). It is the first form of a traffic account: one party paying for a whole synchronizer.
  PF-E2 generalizes it, and PF-E9.2 migrates it.
- **`MemberTraffic`'s append-then-merge pattern** (`MergeMemberTrafficContractsTrigger`) is the
  model for crediting a traffic account without contention (PF-E2.4).
- **The sync operator app's traffic report API** (#152, 10-minute intervals) is the source the
  report automation aggregates into discount rounds (PF-E4.3).
- **The CIP-0104 `ActivityRecorder` hook** (#163) records the paymaster's app and asset activity
  at purchase: the purchased bytes, scaled by the activity weights, capped at the registration's
  max. Upstream ships it as infrastructure only; its integration with app rewards is pending.
  This milestone moves recording to report time (PF-E5.1).
- **No interim discount exists on-ledger.** Fork main has no price discount on the registration;
  the only SV-set knobs are the max activity weights. What Spec §9.2's "interim discounts" are
  under CIP-0132, and so what PF-E9.1 ends, is open question 21.
- **Upstream `GovernanceLock`** (DSO-held locked CC) is the pattern for collateral (PF-E7.1).
- **The reward PoC** (#47) on the fork branch `phase-3/extension-reward-poc`, kept out of
  registration by #133, is the starting point for per-app attribution (PF-E5.2).

## Open design questions

Settle before building the leaf named. Items 1–7 and 18–21 are inconsistencies or gaps in the
CIP draft itself; the rest are design choices it leaves to implementation. Where the draft
disagrees with itself, the plan's default is the Specification's reading.

1. **Traffic credits, not bytes** (A.9, PF-E4.1). A.9 says balances and reports are in bytes.
   Ratko notes the sequencer charges traffic credits (bytes plus base event cost and read/write
   scaling). The report must be in the same unit the dedicated sequencer charges.
2. **Shortfall: credit traffic, or burn only?** (PF-E7.5). Spec §4.4 buys the shortfall "as
   traffic", and the Overview, the B.2 "slow start" example, Appendix C ("We accepted the
   trade-off") and Known limitations all credit it. Only A.6.4 burns with no traffic credited.
   This plan follows the Specification and credits the traffic account; the no-credit rule stays
   a switch until the CIP settles.
3. **Shortfall period** (PF-E7.5). A.6.2 runs the test every discount round over "the period
   which was used to calculate E". Read literally, that charges overlapping 7–90-day windows every
   hour. B.1 still says weekly. This plan assumes each test covers the time since the last one.
4. **Loyalty granularity** (PF-E6.2). A.4 counts full completed years, while A.3 and B.1 accrue
   daily. A.4's `L_j = 1 − 15%·max(A_j, 4)` should read `min`.
5. **Collateral uses a per-tranche volume factor** (PF-E7.2, PF-E7.5). A.5.1 and A.6.3's `P_S`
   use `V(T_j)` for each tranche. Spec §3.2 prices committed volume "at the level of the whole
   commitment", and A.8.4 says the requirement uses the same values as the price. Growing in
   small tranches then needs more collateral than one large tranche. B.2's $394m figure is a
   single 1,000 TPS tranche, so it fits either reading. This plan uses the aggregate `V(T)`.
6. **Which volume a reduction takes** (PF-E6.3). A.3.5 reduces a tranche, splitting it into a
   part that stays and a part that leaves. Appendix C (alternatives: "reducing a commitment newest
   volume first") and the B.2 loyalty example take a reduction proportionally from every tranche.
   This plan reduces every tranche proportionally, which is A.3.5 applied to all of them.
7. **Formula typos and stale text** (PF-E6.4, PF-E1.1). A.4's `D_i` uses an undefined `V_u`
   (read `V_i`) and its `C` uses an undefined `cp` (read `CL`). A.6.3 sums over `k` but indexes
   `j`. A.5.1's formula omits the collateral level its prose names. `D_C` divides by `T` and
   `D_i` by `E_i`, both of which can be 0. A.2.1's 16.7 KB and A.4's 16.66 kB disagree on the
   volume knee. A.3.7 and A.5 still say "next daily rate" for hourly rounds. Backwards
   compatibility still says balances "move to a single unit (Appendix A.8)", which A.9 dropped.
8. **Who computes the round rate** (PF-E3.4). This plan has the rate computed once on-ledger,
   by DSO automation ahead of each round, and published as a contract that reports only
   fetch. The other option, each report computing it, runs `DA.Math` series on every report
   and leaves Scala to re-derive it without exact parity.
9. **Link uniqueness without contract keys** (PF-E2.2). "One traffic account per synchronizer"
   and "one commitment per synchronizer" must be enforced by consuming a single DSO-signed
   contract per synchronizer, not by keys. The `DedicatedSynchronizer` itself can't be that
   contract, because purchases reference it and archiving it would fail them. Plan: a DSO-signed
   link slot per synchronizer, created at registration and consumed and recreated on link and
   unlink.
10. **Who triggers timed rules, and spam** (PF-E7.6). Valuation, margin-call deadlines, the
    shortfall burn, forfeit burn-down and notice expiry all need a trigger. Plan: evaluate lazily,
    at most once per account per round, through a permissionless settle choice, and keep DSO
    automation as the backstop for idle accounts. The rate automation settles every linked
    account once per round before computing its rates. With no minimum commitment the backstop's load
    is unbounded, so a minimum or an opening fee needs deciding.
11. **Margin-call recovery needs price history** (PF-E7.3). "Cancelled if back above 75% at any
    daily valuation" needs daily prices kept on-ledger, or a rule that doesn't depend on history.
12. **Post-paid scope** (PF-E4.1). Shaul intends post-paid use only for SV-approved paymasters.
    A.1 makes reporting after the fact the general model. This decides whether a synchronizer can
    run ahead of its burned balance for up to the reporting latency.
13. **"Better for the committer" when a curve changes** (PF-E6.6). A curve change can help at some
    throughputs and hurt at others (Ratko). Plan: compare pointwise at the account's current
    effective throughput; Shaul defers ambiguous cases to later CIPs.
14. **Smoothing rewards like discounts** (PF-E5.4). Bernhard: "We need to smooth rewards as much as
    we smooth discounts." Ratko: max-of-windows lets bursts lower the price.
15. **Discount at use on the dedicated synchronizer** (PF-E4.4). Ratko says the discount structure
    then belongs in the dedicated synchronizer's dynamic parameters. Bernhard expects the timing to
    be hard to align and some imprecision to be accepted.
16. **Forfeiture** (PF-E7.4). Shaul confirms forfeited collateral is burned with no traffic
    credited. A.5 burns it down at the commitment's rate; Bernhard (open) reads that as still
    yielding traffic and rewards: "I'd just burn it. No traffic, no rewards." This plan burns it
    down with no traffic and no activity, which meets his point; the schedule is a parameter.
17. **Outage settlement** (#79). The reporting latency (7 days at launch, A.1) may let a dedicated
    synchronizer keep running while it can't reach the Global Synchronizer, which would subsume
    FR-3. Confirm with DA before closing #79.
18. **Volume factor for committed traffic across several synchronizers** (PF-E6.5). Three
    readings give different prices for B.2's "uneven synchronizers" (10 and 90 TPS, one 50 TPS
    commitment). Spec §3.2 ("costs the same on several synchronizers as it would on one", from "the
    aggregate volume of all dedicated synchronizers covered") gives V(100), 12.5¢ on both. A.4's
    V(E_i + T_C − T_C_i) gives 15.0¢ and 12.7¢. B.2 itself gives 15.4¢ and 12.9¢. This plan follows
    the Specification: committed traffic uses V(max(E, T_C)) with E summed over the account, which
    is A.4's result on a single synchronizer.
19. **Tranches that start inside the throughput window** (PF-E6.4, PF-E7.2, PF-E7.5). Bernhard's
    open TODO: discounts and shortfall look back over up to 90 days, so "the formulas as written
    apply the discount of a tranche you set up today as if it has been active for the full 90
    days". A new or increased tranche is also tested for shortfall against throughput from before
    it existed. Candidate: weight each tranche by the part of the window it was active.
20. **Volume under notice loses the aggregate factor** (PF-E6.4). A.4 prices cancelled volume at
    D_C · V(E_i), while Spec §5.2 says volume under notice "keeps its discounts until it leaves".
    This plan keeps the factor it had (Spec), and stops only loyalty from ageing.
21. **Interim discounts and paymasters under CIP-0132** (PF-E9.1, PF-E9.2). Spec §9.2 lets the SVs
    end each interim discount and each after-the-fact paymaster arrangement by vote. Fork main has
    no on-ledger discount, only the registration's max activity weights. Spec §10 and Backwards
    compatibility also say an existing synchronizer "needs to do nothing", while A.1 says one
    without a traffic account "cannot burn CC or generate rewards". Plan: PF-E9.2 creates the
    account and link for every registered synchronizer automatically, with no other change. The
    synchronizer stays on the paymaster path, at its current price, until PF-E9.1's vote ends its
    arrangement and moves it to report-time debits. That delays the volume price for paymaster
    synchronizers until the vote, which Backwards compatibility promises at go-live; DA should
    confirm which wins.
22. **Validator rewards on the purchase burn** (PF-E5.1). Every traffic purchase still mints a
    `ValidatorRewardCoupon` for the buyer (unless the memo forfeits it). Under Spec §6.4's redirect
    model, validator activity goes to the synchronizer operator. Does the purchase coupon stay, or
    does validator activity move to report time with the rest?

## Exit criteria

Rules that run over days or a year (the throughput windows, margin calls, notice) are tested in
Daml Script with simulated time, and on LocalNet with shortened governance parameters.

1. **Slice 1:** on a two-synchronizer LocalNet, a dedicated synchronizer linked to a traffic
   account runs above 1 TPS, reports per discount round, and is debited at the volume price for
   its effective throughput. Its activity records are weighted by the discounted debit, and Scan
   shows the same rate the debit used.
2. **Slice 2:** a commitment at minimum collateral prices committed traffic at the A.4 rate.
   A shortfall is bought from collateral, a CC price drop triggers a margin call, and a missed
   top-up forfeits the collateral and ends the discounts. Every number matches the B.2 worked
   examples, recomputed where a settled open question changes them.
3. **Slice 3:** on a LocalNet with two dedicated synchronizers, one commitment covers both and
   prices them under question 18's settled rule, and a worse parameter change reaches committed
   volume only after a year. B.2's "scaling out" (four synchronizers) and "uneven
   synchronizers" examples are reproduced in Daml tests.
4. **All slices:** the Global Synchronizer's price and behaviour are unchanged, and all Daml
   changes are SCU-safe against current Splice.
