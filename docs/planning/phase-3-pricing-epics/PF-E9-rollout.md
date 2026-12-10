# PF-E9 — Rollout, migration and acceptance

> Milestone: [Phase 3 — Network Pricing Framework](../phase-3-pricing.md) · GitHub: not filed · Slices 1 and 2

The CIP expects phased delivery and leaves the end of interim discounts to the SVs (Spec §9).
Existing dedicated synchronizers must need no action: one paying the list price starts getting
the volume price automatically, and one with an interim discount keeps it until the SVs end it
(Backwards compatibility). This epic covers moving off the Phase 2 paymaster model, the
interim-discount sunset, the upgrade path, end-to-end acceptance per slice, and feeding the
CIP's inconsistencies back to its authors.

---

## PF-E9.1 — Ending interim discounts by SV vote

**Context.** CIP-0129 ended interim discounts when the pricing curve went live. This CIP changes
that: the SVs decide by vote, per synchronizer, when each interim discount and each paymaster
arrangement ends (Spec §9.2). Time under an interim discount does not count toward loyalty
(Spec §9.3).

**Deliverable.**
- A vote action that ends a synchronizer's interim discount at a stated time, after which its
  rounds use the volume price.
- While the discount runs, the round rate uses it instead of the volume price.

**Acceptance.** Daml Script: a synchronizer with an interim discount pays it until the vote's
time, then the volume price. A commitment opened during the interim starts its loyalty at
opening.

**Depends on.** PF-E3.4; the P2 governance discount.

**Refs.** Spec §9.2, §9.3; Backwards compatibility.

## PF-E9.2 — Migrating paymaster synchronizers to traffic accounts

**Context.** Under P2-E10 each registered synchronizer has a paymaster that buys traffic for the
whole synchronizer, every member has unlimited traffic, and the paymaster pays from the 10-minute
traffic report (#147, #151, #152). A traffic account generalizes that.

**Deliverable.**
- A one-step migration: the paymaster becomes the account operator, the link is created with
  both operators' consent, and purchases already made are credited to the account.
- The old paymaster purchase path is retired after a stated overlap.

**Acceptance.** LocalNet: a Phase 2 synchronizer migrates mid-operation without a gap in
traffic, and its next round is debited from the account.

**Depends on.** PF-E2.2, PF-E4.1.

**Refs.** Backwards compatibility; #147.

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

**Deliverable.** One scenario per slice, scripted and run in CI:
- slice 1: link, run above 1 TPS, report and debit, rewards;
- slice 2: commit, shortfall, margin call, forfeit;
- slice 3: one commitment over two synchronizers, a parameter change with grace.

**Acceptance.** All three scenarios green, with every figure checked against the corrected B.2
examples.

**Depends on.** Each slice's leaves.

**Refs.** Milestone exit criteria; B.2.

## PF-E9.5 — CIP feedback: inconsistencies and corrected examples

**Context.** The draft's Appendix A was rewritten without updating the Specification, Appendix B,
Appendix C or Known limitations. A.4 also has formula typos (open questions 1–7). Fixing these
before the CIP is posted saves implementation churn.

**Deliverable.** A feedback note for the authors (Yiannis, Shaul, Bernhard). It lists each
inconsistency with the two readings and the one this plan follows, and recomputes the B.2 worked
examples under the current A.4 and A.6.

**Acceptance.** Note sent, and each item's resolution recorded in the milestone's open
questions.

**Depends on.** None.

**Refs.** Milestone open questions 1–7.
