# PF-E3 — Discount rounds, throughput and the volume rate

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Carries #75 · Slice 1

A dedicated synchronizer's price is fixed ahead of each discount round from its past reported
usage, so anyone can work out what a transaction costs when it is submitted (Spec §1.4, A.1,
A.2). This epic defines the rounds, keeps the usage history the throughput windows need,
computes effective throughput, and publishes the per-synchronizer rate for each round. In
slice 1 the rate is the volume price alone. PF-E6.4 extends the same function with the
commitment terms.

---

## PF-E3.1 — Discount rounds

**Context.** Discount rounds are SV-specified like Canton Coin rounds but slower: 1 hour at
launch (A.1, B.1). Usage is reported later, against the discount round it fell in, within the
reporting latency (7 days). Rewards come from the gSync round the report lands in. Spec §1.4
fixes only "fixed intervals (e.g., once an hour)", and B.1 sets hourly.

**Deliverable.**
- Round numbering derived from time and the configured length, with no per-round contract.
- A validity rule: a report for round r is accepted only between r's end and r's end plus the
  latency.

**Acceptance.** Daml tests: round boundaries across a length change; a report outside the
latency window is rejected.

**Depends on.** PF-E1.1.

**Refs.** A.1; B.1; Spec §1.4.

## PF-E3.2 — Reported usage history

**Context.** Effective throughput needs the average reported usage over the trailing 7, 30 and
90 days, by gSync round of reporting (A.2.2), for every linked synchronizer. Daml has no
queries, so the history must sit in contracts sized to be fetched in one transaction.

**Deliverable.**
- A per-synchronizer usage history in daily buckets over 90 days, kept as a ring, with a
  running total. Hourly buckets would be 2,160 entries.
- Written by the report (PF-E4.1), or folded in by the rate automation (PF-E3.4), so reports
  don't all contend on it. The PR chooses and justifies.
- A synchronizer younger than 7 days averages over its life so far (A.2.2.1).

**Acceptance.** Daml tests: windows computed over a synthetic history match a reference
computation; a 3-day-old synchronizer uses its lifetime average.

**Depends on.** PF-E3.1.

**Refs.** A.2.

## PF-E3.3 — Effective throughput

**Context.** E_i is the highest of synchronizer i's 7-, 30- and 90-day average reported usage;
E is the sum over the account's synchronizers (A.2, A.4). The volume discount is earned by each
synchronizer's own traffic and is never pooled across synchronizers (Spec §1.3). Only
commitments aggregate, and only for committed volume (PF-E6).

**Deliverable.** `effectiveThroughput` per synchronizer and per account from PF-E3.2's
history, in TPS through PF-E1.2's conversion.

**Acceptance.** Daml tests, including A.6.5's bursty venue: 50 TPS one week in four, idle
otherwise, gives about 11.7 TPS on the 30-day window.

**Depends on.** PF-E3.2, PF-E1.2.

**Refs.** A.2; A.4 (E_i, E); A.6.5.

## PF-E3.4 — Per-round rate, computed once and published

**Context.** The rate for round r is computed ahead of time, at r's start minus an offset of
one round (A.2.3), so the next round's price is known at the start of the current one. Computing
it once and publishing it means reports only fetch it, and Scan and quotes read the same number
(open question 8).

**Deliverable.**
- DSO delegate automation that, for each linked synchronizer and each round, creates a
  `DiscountRoundRate` contract: the synchronizer, the round, P · D_i, and the inputs used
  (E_i, the committed shares).
- In slice 1, D_i = V(E_i).
- Rates are kept for the reporting latency and archived after it, which is 168 per
  synchronizer at launch values.
- A published rate is never replaced, so a quote (PF-E8.5) always holds. A change to an
  account's terms (a new tranche, a raised collateral level, a forfeit) applies from the first
  rate computed after it, which at a one-round offset is the round after next.
- From slice 2, the automation settles the account (PF-E7.6) before computing its rates.

**Acceptance.**
- LocalNet: rates appear one round ahead and match a reference computation.
- A report for an old round fetches that round's rate.
- Rates older than the latency are gone.

**Depends on.** PF-E3.3, PF-E2.2.

**Refs.** A.2.3; A.4; Spec §1.1, §1.4.
