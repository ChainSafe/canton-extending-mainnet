# PF-E4 — Usage reporting and debit

> Milestone: [Phase 3 — Network Pricing Framework](../phase-3-pricing.md) · GitHub: not filed · Carries #69, #94, #95, #96 · Slice 1

In this CIP the usage report is the billing event. The synchronizer operator, or its
delegate, reports the traffic used in each discount round, and one transaction debits the
traffic account at that round's discounted rate and records the reward activity (A.1, A.9).
The old P3-E8 plan had the report as an enforcement artifact only (`txCount`, `avgTps`); this
epic re-scopes it. Reported usage, rewards and burn then agree by construction (Overview,
consistency point 1). Reported and actual usage agree eventually, within the reporting
latency (consistency point 2).

The report is a trust boundary. The SVs cannot see a dedicated synchronizer's traffic, so the
measurement is the operator's report, with the same trust assumption as CIP-0129 (A.2.1).

---

## PF-E4.1 — Report choice: debit at the round's rate

**Context.** A.9.2: the synchronizer reports actual traffic per discount round; the round's
discount is applied, and the discounted amount is debited from the account. If the balance is
short, CC is burned in the same transaction (A.1). The unit must be what the dedicated
sequencer actually charges (open question 1).

**Deliverable.**
- A `TrafficAccount_ReportUsage` choice (or one on the link), controlled by the synchronizer
  operator or its delegate. It takes the synchronizer, the round, the traffic used, and
  optional CC inputs for a shortfall in the balance.
- It fetches the round's `DiscountRoundRate`, debits traffic × rate through PF-E2.4's protocol,
  writes usage history (PF-E3.2), and calls the reward recording (PF-E5.1).

**Acceptance.**
- Daml Script: a report debits the discounted amount.
- A report with too little balance and no CC fails; with CC, it burns the difference.
- A non-operator cannot report.
- An unlinked synchronizer cannot report.

**Depends on.** PF-E3.4, PF-E2.4, PF-E2.5.

**Refs.** A.1; A.9.2; Spec §6.2. Re-scopes #94.

## PF-E4.2 — Report validation: one report per round, within the latency

**Context.** A round is reported at most once per synchronizer, and only within the reporting
latency (PF-E3.1). Late and missing reports are signals in themselves (#95).

**Deliverable.**
- Per-synchronizer reporting state that rejects a second report for the same round.
- A staleness definition: a synchronizer whose latest reported round is older than N rounds is
  "silent", and Scan can query it.

**Acceptance.** Daml tests: a duplicate round is rejected; out-of-order reports within the
window are accepted; a silent synchronizer is flagged.

**Depends on.** PF-E4.1.

**Refs.** A.1; A.2.2.2. Re-scopes #95.

## PF-E4.3 — Report automation on the sync operator app

**Context.** The sync operator app already serves consumption per aligned 10-minute interval
(#152). Six intervals make one 1-hour discount round. The app aggregates intervals that have
ended into rounds and reports each round once.

**Deliverable.**
- A trigger on the sync operator app that reports every completed round within the latency,
  idempotent across restarts and LSUs.
- Configurable delay before reporting, to let the operator smooth across the latency window
  (A.1).

**Acceptance.**
- Integration test: traffic generated over three rounds is reported once per round, and the
  account is debited exactly.
- A restart mid-round neither drops nor duplicates a report.
- On the four-node synchronizer, every operator app agrees on the totals and only one reports.

**Depends on.** PF-E4.1, #152.

**Refs.** A.1; #152.

## PF-E4.4 — Dedicated synchronizer traffic parameters per discount round

**Context.** A.9.3: an operator that sells traffic to its own users can set the dedicated
synchronizer's traffic parameters to match the current discount round, so traffic on the
synchronizer and the account on the Global Synchronizer stay in step. Ratko says this puts
the discount structure into the dynamic synchronizer parameters. Bernhard expects the timing to
be hard and some imprecision to be accepted (open question 15). Under the Phase 2 paymaster
model members have unlimited traffic (#151), so this only matters to operators that meter their
users.

**Deliverable.** Design note, then optional automation on the sync operator app that reads
each round's rate and updates the dedicated synchronizer's traffic price, with a documented
tolerance.

**Acceptance.** LocalNet: a rate change in the next round reaches the dedicated synchronizer's
parameters within the tolerance.

**Depends on.** PF-E3.4.

**Refs.** A.9.3; open question 15.

## PF-E4.5 — Reconciliation view: reported usage vs burn

**Context.** Comparing reports with what was burned stays the governance check on a dishonest
operator (#96). In this CIP the debit already ties the two, so the check is: is reported usage
plausible given the synchronizer's members and activity? Is any synchronizer silent while its
members transact?

**Deliverable.** A Scan view per synchronizer: reported usage by round, debits, burns into the
account, silent periods; documentation of the governance response (offboard vote).

**Acceptance.** LocalNet: report, then read reconciled totals; a synthetic silent period shows.

**Depends on.** PF-E4.2; #111, #130, #131.

**Refs.** A.2.1. Re-scopes #96.
