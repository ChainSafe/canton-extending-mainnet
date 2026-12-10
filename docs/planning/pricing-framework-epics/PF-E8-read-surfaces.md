# PF-E8 — Scan, APIs, UI and docs

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Carries #111, #130, #131 · Slices 1 and 2

The CIP's promise is that "an operator can work out its price in advance from public parameters"
(Motivation) and that committed burn is "visible on-chain at least a year ahead" (Economic
impact). This epic makes that true for people who do not run a node: Scan serves the totals,
rates, accounts and commitments; operators get an API and UI to manage accounts and commitments;
and the docs explain both.

---

## PF-E8.1 — Per-synchronizer purchased traffic total

**Context.** Filed as #111 under grant Milestone 2: "any third party can read, per dedicated
synchronizer, what has been purchased and what has been burned". This is the purchased half.
Balances stay in traffic units under A.9, so the leaf stands as written.

**Deliverable.** As filed in #111. Once PF-E2 lands, also total per traffic account.

**Acceptance.** As filed.

**Depends on.** None for the filed scope; PF-E2.1 for the account total.

**Refs.** #111; grant Milestone 2.

## PF-E8.2 — Per-synchronizer burn total

**Context.** Filed as #130: the "what has been burned" half. `MemberTraffic` carries
`amuletSpent` and `usdSpent`, but Scan does not index them.

**Deliverable.** As filed in #130. Once PF-E2 lands, also the burns into a traffic account, and
shortfall and forfeit burns from its collateral (PF-E7.4, PF-E7.5).

**Acceptance.** As filed.

**Depends on.** None for the filed scope; PF-E7.5 for collateral burns.

**Refs.** #130.

## PF-E8.3 — Serve the totals from Scan

**Context.** Filed as #131: makes #111 and #130 readable without running a node, as a sibling of
`getMemberTrafficStatus`.

**Deliverable.** As filed in #131.

**Acceptance.** As filed.

**Depends on.** PF-E8.1, PF-E8.2.

**Refs.** #131.

## PF-E8.4 — Scan: rates, throughput, accounts and commitments

**Context.** Everything that sets a price should be readable: each round's rate and its inputs,
effective throughput, links, tranches, the collateral level and status, margin calls, and
silent synchronizers.

**Deliverable.** Scan store indexing of the PF-E2, E3, E6 and E7 contracts, plus read endpoints:
- the rate history for a synchronizer;
- an account with its links, tranches and loyalty;
- the collateral requirement, holding and band status;
- open margin calls and silent synchronizers.

**Acceptance.** Integration test: after each step (link, report, commit, increase, margin call,
forfeit), a Scan read matches the on-ledger contracts.

**Depends on.** PF-E3.4, PF-E4.1, PF-E6.1, PF-E7.3, PF-E7.4.

**Refs.** Spec §1.4; Economic impact.

## PF-E8.5 — Price quote

**Context.** The price is set at fixed intervals "so everyone can work out what a transaction
will cost when it is submitted" (Spec §1.4). With the rate published one round ahead, a quote is a read.

**Deliverable.** A Scan endpoint returning, for a synchronizer, the current and next round's
rate per MB and per typical transaction, with the volume, commitment and loyalty factors broken
out.

**Acceptance.** Integration test: the quote equals the rate the next report is debited at.

**Depends on.** PF-E3.4.

**Refs.** Spec §1.4.

## PF-E8.6 — Operator API and UI for accounts and commitments

**Context.** Account operators need to open an account and link synchronizers. Committers need to
commit, top up, give notice and watch margin calls. Phase 2 has no operator UI beyond the SV
votes, and the sync operator app has no HTTP API until #152.

**Deliverable.** API and UI on the sync operator app or the wallet, decided in a design note.
It covers account lifecycle, link propose/accept, commitments, collateral, notice and margin-call
alerts.

**Acceptance.** Frontend and integration tests for each flow: open an account, link and unlink,
commit and increase, give notice, top up after a margin call.

**Depends on.** PF-E2.3, PF-E6.3, PF-E7.3.

**Refs.** Spec §2.7.

## PF-E8.7 — Documentation

**Context.** The CIP's rules must be "easy to explain to a CFO, a finance team and their
auditors" (Motivation). Phase 2's operator docs live in cf-docs (#164).

**Deliverable.** cf-docs pages: pricing and discount rounds; reporting and debits; commitments,
collateral and margin calls, with the worked examples; and the migration from the paymaster
model.

**Acceptance.** Docs reviewed by DA and published with the slice they describe.

**Depends on.** The slice's leaves in PF-E1 to PF-E7 and PF-E8.1 to PF-E8.6. Not PF-E9.4.

**Refs.** #164.
