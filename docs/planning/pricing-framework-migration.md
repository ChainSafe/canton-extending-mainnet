# Migration: Phase 3 issues → Network Pricing Framework plan

> Maps every issue under the **Phase 3 — Full Pricing Model** milestone (#6), plus the
> related issues outside it, onto [pricing-framework.md](pricing-framework.md). Nothing here has
> been applied on GitHub yet.
>
> Dispositions follow [reconciliation.md](reconciliation.md):
> - **carries:** keep the issue open; retitle it to the new slug, rewrite the body from the epic
>   file, and move it to the new milestone.
> - **superseded:** close as not planned, with a comment pointing at the new plan item.
> - **keep:** unaffected, or outside this plan.
> - **new:** file from the epic file.

## Milestone

| Item | Disposition |
|---|---|
| New milestone "Network Pricing Framework" | **new**. Description: the goal paragraph and a link to `pricing-framework.md`. No due date; the CIP's Q3 2027 is an estimate, not a deadline. |
| Milestone #6 "Phase 3 — Full Pricing Model" | Close once empty, with a description pointing at the new milestone. |
| Tracker | **new** "[TRACKER] Network Pricing Framework", like #107, listing the nine epics and the open design questions. |

## Epics under milestone #6

| Old | Title | Disposition | New |
|---|---|---|---|
| #69 | [P3-E8] Consumption reporting (enforcement) | **carries** | PF-E4 "Usage reporting and debit". The report becomes the billing event. |
| #73 | [P3-E1] Transaction-class characterization | **superseded** | Not in the CIP; it has a single list price and no classes. |
| #74 | [P3-E2] Tiered per-synchronizer pricing | **superseded** | Not in the CIP. Its "one rate function" idea lives on in PF-E3.4. |
| #75 | [P3-E3] Discount curves | **carries** | PF-E3 "Discount rounds, throughput and the volume rate". The duration discount becomes loyalty in PF-E6.2. Utility discounts are dropped. |
| #76 | [P3-E4] Commitments & staking | **carries** | PF-E6 "Commitments: tranches, loyalty and the discount formula". Its bond, shortfall and termination scope moves to the new epic PF-E7. Fixed durations become open-ended tranches with notice. |
| #77 | [P3-E5] Org-internal cap | **superseded** | Not in the CIP. |
| #78 | [P3-E6] App-reward distribution for dedicated syncs | **carries** | PF-E5 "Reward attribution at report time". Open question 1 in phase-3.md (burn-weighting) is answered by the CIP: activity is weighted by the discounted debit (A.9.4). |
| #79 | [P3-E7] Outage settlement | **keep, pending DA** | Open question 17: the reporting latency may subsume FR-3. Close as superseded if DA agrees; otherwise it stays a standalone epic in the new milestone. |
| #66 | [P2-E3] Flat platform fee (closed) | **no action** | Already closed as not planned. |

## Leaves under milestone #6

| Old | Title | Disposition | New |
|---|---|---|---|
| #94 | [P3-E8.1] Per-synchronizer report state + report choice | **carries** | PF-E4.1 "Report choice: debit at the round's rate". Rewrite: bytes per discount round, debit, reward recording. |
| #95 | [P3-E8.2] Cadence parametrization + validation rules | **carries** | PF-E4.2 "Report validation". The cadence itself moves to PF-E3.1. |
| #96 | [P3-E8.3] Reconciliation view | **carries** | PF-E4.5 "Reconciliation view: reported usage vs burn". |
| #111 | [P3-E8.4] Per-synchronizer purchased traffic total | **carries** | PF-E8.1. Body stands; add the traffic-account total. See note 1. |
| #130 | [P3-E8.5] Per-synchronizer burn total | **carries** | PF-E8.2. Body stands; add collateral burns. See note 1. |
| #131 | [P3-E8.6] Serve per-synchronizer purchase and burn totals from Scan | **carries** | PF-E8.3. Body stands. See note 1. |
| #116 | [P3] Traffic bought before a member joins the dedicated synchronizer is never granted | **superseded** | A bug in the prepaid model's reconcile trigger. `ReconcileDedicatedSequencerTrafficTrigger` is already gone from fork main, and P2-E10 gives every member unlimited traffic (#151). Closed 2026-12-10; #160 only retires the model in the tracker and docs. |
| #87–#90 | [P2-E3.x] flat fee leaves (closed) | **no action** | Already closed. |

## Related issues outside milestone #6

| Issue | Title | Disposition | Relation |
|---|---|---|---|
| #152 | [P2-E10.5] Traffic report API on the sync operator app | **keep** (Phase 2) | PF-E4.3 aggregates its 10-minute intervals into discount rounds. |
| #163 | [P2-E10.16] Record a paymaster's activity through the CIP-0104 hook | **keep** (Phase 2) | PF-E5.1 moves recording from purchase to report for traffic accounts. |
| #147 | [P2-E10] DSync paymaster support | **keep** (Phase 2) | PF-E9.2 migrates paymaster synchronizers to traffic accounts. |
| #160 | [P2-E10.13] Retire the prepaid model in the tracker and docs | **keep** (Phase 2) | Unrelated to #116 closing, since the trigger is already gone. |
| #2 | [Cross-cutting] DA coordination, CIP & pricing analysis | **keep** | PF-E9.5 (CIP feedback) and PF-E5.4 (smoothing analysis) report through it. |
| #19–#22, #43–#46 | WS2 epics and leaves (closed) | **no action** | Already superseded by the old P3 epics. Add a one-line comment on #21 and #46 pointing at PF-E6/PF-E7, since those are what readers search for. |
| #47 | [E10-1] Extension reward reporting + expansion (Daml PoC), closed as completed | **no action** | The PoC lives on fork branch `phase-3/extension-reward-poc`; PF-E5.2 starts from it. |

## New issues to file

Everything else in the epic files: the epics PF-E1, PF-E2, PF-E7, PF-E8 and PF-E9, and every leaf
not listed as carried above:

| Epic | New leaves |
|---|---|
| PF-E1 | E1.1, E1.2, E1.3, E1.4 |
| PF-E2 | E2.1, E2.2, E2.3, E2.4, E2.5, E2.6 |
| PF-E3 | E3.1, E3.2, E3.3, E3.4 |
| PF-E4 | E4.3, E4.4 |
| PF-E5 | E5.1, E5.2, E5.3, E5.4 |
| PF-E6 | E6.1, E6.2, E6.3, E6.4, E6.5, E6.6 |
| PF-E7 | E7.1, E7.2, E7.3, E7.4, E7.5, E7.6 |
| PF-E8 | E8.4, E8.5, E8.6, E8.7 |
| PF-E9 | E9.1, E9.2, E9.3, E9.4, E9.5 |

That is 5 new epics, 41 new leaves and 10 carried issues (4 epics, 6 leaves): 47 leaves in all.

Labels: a new `pricing-framework` label on everything, replacing `phase-3` on the carried issues. `area:daml-amulet` for PF-E1 to PF-E3, E4.1 and E4.2, PF-E5
and PF-E6, and PF-E7. `area:daml-governance` for E2.6 and E9.1. `area:scala-sv` for DSO automation (E3.4, E7.6). `area:scala-scan` for
PF-E8.1 to PF-E8.5. `area:pricing` on the epics. `gated:digital-asset` on leaves waiting on an
open design question.

## Notes

1. **#111, #130 and #131 say "Phase 2, grant Milestone 2" in their bodies** but sit in the
   old Phase 3 milestone (#6). If that grant milestone is a Phase 2 obligation, they belong back under
   Phase 2 (epic #70) rather than PF-E8. Decide before migrating.
2. **Order of operations.** Create the milestone and tracker, then file the new epics, retitle
   and move the carried issues, then file the new leaves as sub-issues, then close the
   superseded issues, and finally close milestone #6. Record the slug → issue mapping in each
   epic file header as it is filed (README convention).
3. **The CIP is a draft.** File the slice 1 epics and leaves first. Slice 2 and 3 leaves can wait
   for the CIP's next revision, since open questions 2 to 7 and 18 to 20 change their acceptance
   criteria.
4. **Fork main, not the submodule pin.** The leaves are written against fork `main`
   (`DedicatedSynchronizer`, `PaymasterTrafficPurchase`), which tracks upstream splice `main`.
   The `splice/` submodule pin here is older.
