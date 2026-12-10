# Network Pricing Framework

> **Draft milestone, not filed.** It implements "CIP-TBD: Network Pricing Framework" (Yiannis
> Varelas, Shaul Kfir), the second CIP that CIP-0129 deferred. The CIP is a private draft that
> Appendix A was partly rewritten in, so its Specification and appendices still disagree in
> places (see [Open design questions](#open-design-questions)). This plan follows the draft **as
> read on 2026-12-09**, preferring Appendix A where the two conflict, and will be adjusted as the
> CIP settles. Section references below (`Spec §2.3`, `A.4`) are to that draft.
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
| Rollout | Interim-discount sunset by SV vote, migration off the Phase 2 paymaster model, end-to-end acceptance (Spec §9, Backwards compatibility) | [PF-E9](pricing-framework-epics/PF-E9-rollout.md) |

**Out of scope:** the Global Synchronizer's price, issuance and the reward split (unchanged per
Spec §10); decentralized collateral pools and yield products (Spec §4, deferred by the CIP);
BFT or SV-run usage reporting (Spec §6.4 mentions it as an option, not a requirement).

**Dropped from the old Phase 3 plan:** transaction classes, the 200/150/10¢ tiers, utility
discounts and the org-internal cap. None of them is in this CIP.

## Epics

| Epic | Title | Leaves | Slice |
|---|---|---|---|
| [PF-E1](pricing-framework-epics/PF-E1-pricing-parameters.md) | Pricing parameters, math and governance | 4 | 1 |
| [PF-E2](pricing-framework-epics/PF-E2-traffic-accounts.md) | Traffic accounts and synchronizer links | 5 | 1 |
| [PF-E3](pricing-framework-epics/PF-E3-discount-rounds.md) | Discount rounds, throughput and the volume rate | 4 | 1 |
| [PF-E4](pricing-framework-epics/PF-E4-usage-reporting.md) | Usage reporting and debit | 5 | 1 |
| [PF-E5](pricing-framework-epics/PF-E5-reward-attribution.md) | Reward attribution at report time | 4 | 1 |
| [PF-E6](pricing-framework-epics/PF-E6-commitments.md) | Commitments: tranches, loyalty and the discount formula | 6 | 2, 3 |
| [PF-E7](pricing-framework-epics/PF-E7-collateral-shortfall.md) | Collateral, margin calls and shortfall | 6 | 2 |
| [PF-E8](pricing-framework-epics/PF-E8-read-surfaces.md) | Scan, APIs, UI and docs | 7 | 1, 2 |
| [PF-E9](pricing-framework-epics/PF-E9-rollout.md) | Rollout, migration and acceptance | 5 | 1, 2 |

## Delivery slices

The CIP expects phased delivery (Spec §9: "Software development will set when each part goes
live"). Three slices, each shippable on its own:

1. **Volume pricing.** Traffic accounts, discount rounds, reporting with debit, rewards at
   report time, the volume curve. Every dedicated synchronizer gets the volume price
   automatically and nothing else changes for it (Backwards compatibility). Interim
   discounts keep running until the SVs end them.
2. **Commitments.** Tranches, loyalty, the commitment and collateral discounts, collateral,
   margin calls, shortfall, forfeiture, on a single synchronizer.
3. **Multi-synchronizer commitments and parameter grace.** One commitment across several
   synchronizers (the A.4 aggregation terms) and the year's grace for worse parameter
   changes (A.8).

```
PF-E1 (params, math) ─┬─► PF-E3 (rounds, E, volume rate) ─► PF-E4 (report + debit) ─► PF-E5 (rewards)
PF-E2 (accounts) ─────┘                                            │
                                                                   ▼
                       PF-E6 (tranches, A.4) ─► PF-E7 (collateral, shortfall)      slice 2
                       PF-E6.5 (multi-sync), PF-E6.6 (parameter grace)            slice 3
PF-E8 (read surfaces), PF-E9 (rollout, e2e): alongside each slice
```

## Phase 2 sockets this builds on

- **`RegisteredSynchronizer`** is DSO-signed and unique per synchronizer by governance. It anchors
  the synchronizer ↔ traffic account link, since Canton 3 contract keys are not unique (PF-E2.2).
- **The paymaster purchase path** (`DSyncTrafficPurchase`, `MemberTraffic` with an empty
  member id, P2-E10 #147) is the first form of a traffic account: one party paying for a whole
  synchronizer. PF-E2 generalizes it, and PF-E9.2 migrates it.
- **`MemberTraffic`'s append-then-merge pattern** (`MergeMemberTrafficContractsTrigger`) is the
  model for crediting a traffic account without contention (PF-E2.4).
- **The sync operator app's traffic report API** (#152, 10-minute intervals) is the source the
  report automation aggregates into discount rounds (PF-E4.3).
- **The CIP-0104 `ActivityRecorder` hook** (#163) is where activity is recorded. Phase 2 records it
  at purchase, and this milestone moves it to report time (PF-E5.1).
- **The P2 governance discount on the registration** is the interim discount Spec §9.2 keeps
  until an SV vote ends it (PF-E9.1).
- **Upstream `GovernanceLock`** (DSO-held locked CC) is the pattern for collateral (PF-E7.1).
- **The reward PoC** on the fork branch `phase-3/extension-reward-poc` (#133) is the starting
  point for per-app attribution (PF-E5.2).

## Open design questions

Settle before building the leaf named. Items 1–7 are inconsistencies in the CIP draft itself;
the rest are design choices it leaves to implementation.

1. **Traffic credits, not bytes** (A.9, PF-E4.1). A.9 says balances and reports are in bytes.
   Ratko notes the sequencer charges traffic credits (bytes plus base event cost and read/write
   scaling). The report must be in the same unit the dedicated sequencer charges.
2. **Shortfall: burn only, or credit traffic?** (PF-E7.5). A.6.4 now burns the shortfall with no
   traffic credited. The Overview, Spec §4.4, the B.2 "slow start" example, Appendix C and Known
   limitations still credit it. This plan follows A.6.
3. **Shortfall period** (PF-E7.5). A.6.2 runs the test every discount round over "the period
   which was used to calculate E". Read literally, that charges overlapping 7–90-day windows every
   hour. This plan assumes the discount round's own length; B.1 still says weekly.
4. **Loyalty granularity** (PF-E6.2). A.4 counts full completed years, while A.3 and B.1 accrue
   daily. A.4's `L_j = 1 − 15%·max(A_j, 4)` should read `min`.
5. **Collateral uses a per-tranche volume factor** (PF-E7.2). A.5 uses `V(T_j)` for each tranche,
   while pricing uses the aggregate. Growing in small tranches then needs more collateral than one
   large tranche, and B.2's $394m figure assumes the aggregate.
6. **Cancelling a whole tranche vs a proportional reduction** (PF-E6.3). A.3 cancels a tranche.
   Appendix C and the B.2 loyalty example take a reduction proportionally from every tranche.
   Bernhard's open TODO: "Doesn't deal with tranche starting points yet."
7. **Formula typos** (PF-E6.4). A.4's `D_i` uses an undefined `V_u` (read `V_i`), and A.6 sums over
   `k` but indexes `j`. B.2's uneven-synchronizer example uses the old rule and gives 15.4¢/12.9¢
   (≈15.0¢/12.7¢ under the new one).
8. **Who computes the round rate** (PF-E3.4). This plan has the rate computed once on-ledger,
   by DSO automation ahead of each round, and published as a contract that reports only
   fetch. The other option, each report computing it, runs `DA.Math` series on every report
   and leaves Scala to re-derive it without exact parity.
9. **Link uniqueness without contract keys** (PF-E2.2). "One traffic account per synchronizer"
   and "one commitment per synchronizer" must be enforced by a consuming choice on a single
   DSO-signed contract per synchronizer, not by keys.
10. **Who triggers timed rules, and spam** (PF-E7.6). Valuation, margin-call deadlines, the
    shortfall burn, forfeit burn-down and notice expiry all need a trigger. Plan: evaluate lazily
    on each report, add a permissionless settle choice, and keep DSO automation as the backstop
    for idle accounts. With no minimum commitment the backstop's load is unbounded, so a minimum
    or an opening fee needs deciding.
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
16. **Forfeiture strength** (PF-E7.4). Bernhard (open) says forfeited collateral burning down at
    the commitment's rate is too soft, and wants it burned with no traffic.
17. **Outage settlement** (#79). The 7-day reporting latency and A.1's "continue operating
    when burning is impossible" may subsume FR-3. Confirm with DA before closing #79.

## Exit criteria

1. **Slice 1:** on a two-synchronizer LocalNet, a dedicated synchronizer linked to a traffic
   account runs above 1 TPS, reports per discount round, and is debited at the volume price for
   its effective throughput. Its activity records are weighted by the discounted debit, and Scan
   shows the same rate the debit used.
2. **Slice 2:** a commitment at minimum collateral prices committed traffic at the A.4 rate.
   A shortfall burns from collateral, a CC price drop triggers a margin call, and a missed top-up
   forfeits the collateral and ends the discounts. Every number matches the corrected B.2 worked
   examples.
3. **Slice 3:** one commitment across two synchronizers reproduces B.2's "scaling out" and
   "uneven synchronizers" examples, and a worse parameter change reaches committed volume only
   after a year.
4. **All slices:** the Global Synchronizer's price and behaviour are unchanged, and all Daml
   changes are SCU-safe against current Splice.
