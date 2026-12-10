# PF-E9 — Rollout, migration and acceptance

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Slices 1–3

The CIP expects phased delivery and leaves the end of interim discounts to the SVs (Spec §9).
Existing dedicated synchronizers must need no action: one paying the list price starts getting
the volume price automatically, and one with an interim discount keeps it until the SVs end it
(Spec §10, Backwards compatibility). A.1 also says a synchronizer without a traffic account cannot
burn or earn, so the move to traffic accounts has to happen for them (open question 21). This
epic covers moving off the CIP-0132 paymaster model, the interim-discount sunset, the upgrade path, end-to-end acceptance per slice, and feeding the
CIP's inconsistencies back to its authors.

---

## PF-E9.1 — Ending interim discounts by SV vote

**Context.** CIP-0129 ended interim discounts when the pricing curve went live. This CIP changes
that: the SVs decide by vote, per synchronizer, when each interim discount and each
after-the-fact paymaster arrangement ends (Spec §9.2). Time under an interim discount does not
count toward loyalty (Spec §9.3). On fork main there is no on-ledger discount: a
`DedicatedSynchronizer` carries a paymaster and max activity weights, and the paymaster buys at
the list price. What the interim terms are under CIP-0132 is open question 21.

**Deliverable.**
- Once question 21 is settled: interim terms on the registration (an appended `Optional` field
  if they are a price discount), and a vote action that ends them at a stated time, after which
  the synchronizer's rounds use the volume price.
- While interim terms run, the round rate applies them instead of the volume price.

**Acceptance.** Daml Script: a synchronizer on interim terms keeps them until the vote's time,
then pays the volume price. A commitment opened during the interim starts its loyalty at
opening.

**Depends on.** PF-E3.4; open question 21.

**Refs.** Spec §9.2, §9.3; Backwards compatibility.

## PF-E9.2 — Migrating paymaster synchronizers to traffic accounts

**Context.** Under P2-E10 each `DedicatedSynchronizer` has a paymaster that buys traffic for the
whole synchronizer, every member has unlimited traffic, and the paymaster pays from the 10-minute
traffic report (#147, #151, #152). A traffic account generalizes that. Existing synchronizers must
need no action (Spec §10), so the migration can't wait for both operators to sign.

**Deliverable.**
- DSO automation, or the upgrade's vote, that gives every registered synchronizer a traffic
  account operated by its paymaster, a link slot (PF-E2.2) and a link to that account. The
  synchronizer operator (PF-E2.6) defaults to the paymaster, so the link has both signatures by
  construction.
- Traffic already purchased for the synchronizer is credited to the account.
- The old paymaster purchase path is retired after a stated overlap, decided with the SVs
  (Spec §9.2).

**Acceptance.** LocalNet: a Phase 2 synchronizer migrates mid-operation without a gap in
traffic, and its next round is debited from the account.

**Depends on.** PF-E2.2, PF-E2.6, PF-E4.1.

**Refs.** Spec §9.2, §10; Backwards compatibility; A.1; #147; open question 21.

## PF-E9.3 — Upgrade and release plan

**Context.** Each slice is a set of Daml changes that must be SCU-safe against current Splice:
appended `Optional` fields and new templates, with a new variant constructor rather than a new
field on an existing one. Daml lands on an earlier release train than the apps. Upstream target
is canton-network/splice `main`.

**Deliverable.** Per slice: package list, version bumps, the release each lands in, and an
upgrade test from the previous release.

**Acceptance.** Upgrade test green per slice; plan reviewed with DA.

**Depends on.** None.

**Refs.** Spec §9.

## PF-E9.4 — End-to-end acceptance per slice

**Context.** The milestone's exit criteria are end-to-end. They need the two-synchronizer
LocalNet and the four-node dedicated synchronizer from Phase 2.

**Deliverable.** One scenario per slice, scripted and run in CI, with the governance parameters
shortened (rounds of minutes, windows and notice of hours) so the timed rules run on LocalNet;
the launch values are covered by Daml Script with simulated time:
- slice 1: link, run above 1 TPS, report and debit, rewards;
- slice 2: commit, shortfall, margin call, forfeit;
- slice 3: one commitment over two synchronizers, a parameter change with grace.

**Acceptance.** All three scenarios green. Every figure is checked against the B.2 examples in
Daml Script, recomputed where a settled open question changes them.

**Depends on.** Each slice's leaves.

**Refs.** Milestone exit criteria; B.2.

## PF-E9.5 — CIP feedback: inconsistencies and recomputed examples

**Context.** The draft's Appendix A was rewritten without updating the Specification, Appendix B,
Appendix C or Known limitations. A.4 also has formula typos (open questions 1–7 and 18–21).
Fixing these before the CIP is posted saves implementation churn.

**Deliverable.** A feedback note for the authors (Yiannis, Shaul, Bernhard). It lists each
inconsistency with the readings and the one this plan follows (the Specification's), and
recomputes the B.2 worked examples where the readings differ.

**Acceptance.** Note sent, and each item's resolution recorded in the milestone's open
questions.

**Depends on.** None.

**Refs.** Milestone open questions 1–7 and 18–21.
