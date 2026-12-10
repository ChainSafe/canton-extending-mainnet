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

## PF-E9.1 — Ending interim terms and paymaster arrangements by SV vote

**Context.** CIP-0129 ended interim discounts when the pricing curve went live. This CIP changes
that: the SVs decide by vote, per synchronizer, when each interim discount and each
after-the-fact paymaster arrangement ends (Spec §9.2). Time under an interim discount does not
count toward loyalty (Spec §9.3). On fork main there is no on-ledger discount: a
`DedicatedSynchronizer` carries a paymaster and max activity weights, and the paymaster buys at
the list price. What the interim terms are under CIP-0132 is open question 21.

**Deliverable.**
- A vote action that ends a synchronizer's CIP-0132 arrangement at a stated round. Until then
  it stays on the paymaster path: post-paid purchases, activity recorded at purchase. From that
  round its reports debit its traffic account at the round rate, and activity moves to report
  time (PF-E5.1).
- Once question 21 is settled: any interim price terms on the registration (an appended
  `Optional` field if they are a price discount), applied by the round rate until the same vote
  ends them.

**Acceptance.** Daml Script: a synchronizer keeps the paymaster path until the vote's round,
then reports are debited at the volume price and purchases record no activity. A commitment
opened during the interim starts its loyalty at opening.

**Depends on.** PF-E3.4, PF-E4.1, PF-E5.1, PF-E9.2; open question 21.

**Refs.** Spec §9.2, §9.3; Backwards compatibility.

## PF-E9.2 — Migrating paymaster synchronizers to traffic accounts

**Context.** Under P2-E10 each `DedicatedSynchronizer` has a paymaster that buys traffic for the
whole synchronizer, every member has unlimited traffic, and the paymaster pays from the 10-minute
traffic report (#147, #151, #152). A traffic account generalizes that. Existing synchronizers must
need no action (Spec §10), so the migration can't wait for both operators to sign.

**Deliverable.**
- DSO automation, or the upgrade's vote, that gives every registered synchronizer a traffic
  account operated by its paymaster, a link slot and a link, through PF-E2.2's DSO-only path.
  The DSO has no authority from the paymaster, so the account and link are DSO-signed with the
  paymaster as observer and operator; the operator can unlink or close it as any operator can.
- The account starts empty. Paymaster purchases are post-paid and already earned activity when
  bought, and their `MemberTraffic` is not a spendable balance (the SV reconcile trigger skips
  it), so crediting them would count the traffic twice.
- Migration changes nothing else: the synchronizer stays on the paymaster path until PF-E9.1's
  vote moves it.

**Acceptance.** LocalNet: every registered synchronizer gets an account and link with no action
from its operator; purchases and activity are unchanged until the vote; after it, the next round
is debited from the account.

**Depends on.** PF-E2.2, PF-E2.6.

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
LocalNet and the four-node dedicated synchronizer from Phase 2. LocalNet's `multi-sync` profile
runs the Global Synchronizer and one dedicated synchronizer, so slice 3 needs a second dedicated
one. B.2's four-synchronizer "scaling out" stays a Daml test.

**Deliverable.** One scenario per slice, scripted and run in CI, with the governance parameters
shortened (rounds of minutes, windows and notice of hours) so the timed rules run on LocalNet;
the launch values are covered by Daml Script with simulated time:
- slice 1: link, run above 1 TPS, report and debit, rewards;
- slice 2: commit, shortfall, margin call, forfeit;
- slice 3: a second dedicated synchronizer in LocalNet's `multi-sync` profile, one commitment
  over both, a parameter change with grace.

**Acceptance.** All three scenarios green. Every figure is checked against the B.2 examples in
Daml Script, recomputed where a settled open question changes them.

**Depends on.** The slice's leaves in PF-E1 to PF-E8, except PF-E8.7.

**Refs.** Milestone exit criteria; B.2.

## PF-E9.5 — CIP feedback: inconsistencies and recomputed examples

**Context.** The draft's Appendix A was rewritten, and in places it now disagrees with the
Specification, Appendix B, Appendix C and Known limitations. This plan follows the
Specification, and expects the appendices to be brought in line. A.4 also has formula typos (open questions 1–7 and 18–21).
Fixing these before the CIP is posted saves implementation churn.

**Deliverable.** A feedback note for the authors (Yiannis, Shaul, Bernhard). It lists each
inconsistency with the readings and the one this plan follows (the Specification's), and
recomputes the B.2 worked examples where the readings differ.

**Acceptance.** Note sent, and each item's resolution recorded in the milestone's open
questions.

**Depends on.** None.

**Refs.** Milestone open questions 1–7 and 18–21.
