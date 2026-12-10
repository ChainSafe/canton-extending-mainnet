# PF-E2 — Traffic accounts and synchronizer links

> Milestone: [Network Pricing Framework](../pricing-framework.md) · GitHub: not filed · Slice 1

The CIP's core object is the Dedicated Synchronizer Traffic Account on the Global Synchronizer
(A.1). It holds the traffic that pays for one or more dedicated synchronizers, is charged by
anyone burning CC, and is debited when usage is reported. Commitments and collateral hang off it
(PF-E6, PF-E7). A dedicated synchronizer without a traffic account cannot burn CC or earn
rewards.

The CIP-0132 paymaster model (P2-E10, #147) is the first form of it: the paymaster named in a
synchronizer's `DedicatedSynchronizer` registration pays for the whole synchronizer through
`AmuletRules_BuyMemberTraffic` with a `PaymasterTrafficPurchase`, as a `MemberTraffic` with an
empty member id. This epic generalizes that into an account with an operator, links and a
balance that reports debit. The registration has no synchronizer-operator party today, and A.1
needs one (PF-E2.6).

---

## PF-E2.1 — Traffic account template and charging it

**Context.** A.1: traffic accounts "are charged in bytes by burning CC entirely equivalently to
how validator traffic accounts are charged", and anyone can charge one. The balance unit is open
question 1 (traffic credits, not bytes).

**Deliverable.**
- A `TrafficAccount` template: DSO signatory, an `operator`, the linked synchronizers (through
  PF-E2.2), the collateral level (PF-E6), and no mutable balance on the template itself (see
  PF-E2.4).
- Charging it: `AmuletRules_BuyMemberTraffic` (the CIP-0132 paymaster path) accepts a traffic
  account as the target, burns CC at the list price, records the purchase and mints the burn's
  `ValidatorRewardCoupon` as today.
- Opening an account is permissionless and self-serve (Spec §2.7).

**Acceptance.**
- Daml Script: open an account; a third party charges it; the purchase is visible to the
  operator; the CC is burned at the list price.
- The token-standard purchase path gets matching memo keys and tests, as every purchase-path change does.

**Depends on.** PF-E1.1.

**Refs.** A.1; Spec §2.7, §6.1.

## PF-E2.2 — Linking a synchronizer to a traffic account

**Context.** Each dedicated synchronizer is linked to exactly one traffic account, by mutual
signature of the account operator and the synchronizer operator (A.1, A.7.2). Uniqueness cannot
come from contract keys: Canton 3 keys are non-unique, which is why `GovernanceLock` uses
`lookupNByKey` and merges duplicates (open question 9). A nonconsuming choice on the
`DedicatedSynchronizer` can't give uniqueness either, since it can run twice. A consuming one
would archive the registration, which purchases reference by contract id.

**Deliverable.**
- A DSO-signed `SynchronizerLinkSlot` per synchronizer, created with the registration (and by
  PF-E9.2 for synchronizers registered before this ships). It records the linked account, if
  any.
- A propose/accept flow between the two operators. Accepting consumes the slot and recreates it
  with the account set, so two links to one synchronizer conflict on the same contract.
- A dedicated synchronizer with no link cannot charge, report or earn rewards.

**Acceptance.**
- Daml Script: link with both signatures; a second account cannot link the same synchronizer,
  even in concurrent transactions; one operator alone cannot link it.
- A purchase that references the `DedicatedSynchronizer` still succeeds across a link change.

**Depends on.** PF-E2.1, PF-E2.6.

**Refs.** A.1; A.7.1, A.7.2; Spec §3.4.

## PF-E2.3 — Unlinking: mutual now, unilateral after a year

**Context.** Breaking the link is immediate if both sides sign, and takes a year's notice from
either side alone (Spec §3.4, A.1, A.7.3). Otherwise an operator could leave and strand a committer whose
commitment was sized on that traffic.

**Deliverable.** A mutual unlink choice; a unilateral notice choice that records the effective
time; a choice that completes the unlink once notice has run, callable by anyone. Each consumes
and recreates the link slot.

**Acceptance.** Daml Script: mutual unlink takes effect at once; unilateral notice takes effect
only after the notice period; tranches, loyalty and collateral are unchanged by either (A.7.5).

**Depends on.** PF-E2.2.

**Refs.** A.1; A.7.3, A.7.5.

## PF-E2.4 — Account balance: credits, debits and contention

**Context.** Charges (anyone, any time), report debits (hourly, per synchronizer, up to 7 days
late), shortfall burns and collateral operations all touch the account. A single balance field
makes every one of them conflict. `MemberTraffic` avoids this by appending one contract per
purchase and merging them later (`MergeMemberTrafficContractsTrigger`). A debit has to consume
balance, though, and so races both the merge and other debits.

**Deliverable.**
- A balance representation and debit protocol with a written contention analysis. Options:
  append-only credit contracts, with each report naming the credits it consumes; or a balance
  contract per synchronizer, with debits serialized per synchronizer. The account never goes
  negative (A.1).
- When the balance is short, the report burns CC in the same transaction (A.1).

**Acceptance.**
- Daml Script: concurrent charge and report on one account both succeed, or the loser fails
  with a retryable error the automation handles.
- A report on an empty account burns CC in the same transaction, or fails if no CC is given.

**Depends on.** PF-E2.1.

**Refs.** A.1; open question 12.

## PF-E2.5 — Delegates

**Context.** A synchronizer operator "or their delegate" reports usage (A.1, Spec §6.4). The
committer does not have to be the party that pays (Spec §2.6).

**Deliverable.** A delegation from the synchronizer operator to a reporting party, and from the
account operator to a committing party; both revocable.

**Acceptance.** Daml Script: a delegate reports and commits; after revocation it cannot.

**Depends on.** PF-E2.2.

**Refs.** A.1; Spec §2.6, §6.4.

## PF-E2.6 — Synchronizer operator on the registration

**Context.** A.1: "Each dedicated synchronizer has an operator and each traffic account has an
operator", and linking needs both to sign (A.7.2). The `DedicatedSynchronizer` registration on
fork main names only a `paymaster`; nobody on it speaks for the synchronizer. Reporting (PF-E4.1)
and delegation (PF-E2.5) also need that party.

**Deliverable.**
- An `operator : Optional Party` appended to `DedicatedSynchronizerConfig` (SCU-safe), set by the
  registration and update votes, observer on the registration. `None` falls back to the
  paymaster, so existing registrations keep working.
- SV UI fields for it in the registration and update vote forms.

**Acceptance.** Daml Script: register with an operator; update it by vote; a registration without
one resolves to its paymaster. Upgrade test from the previous release.

**Depends on.** None.

**Refs.** A.1; A.7.2; CIP-0132.
