# 5. Building Block View

<!-- arc42 §5 Building Block View: The static decomposition into building blocks. The overview and the black-box table follow from the model; explain the rationale here. -->

# Building block view

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know why
one building block, `membership`, decides who may borrow, what it owns and what the rest of the lending system may ask
of it.

## Membership

A patron borrows a book at the desk or in the portal. Before the loan goes through, `lending` asks
`membership` one question: may this patron borrow now? `membership` answers from the patron's library card. `lending`
never works out the answer itself.

A library card is the membership of one patron, of one kind and in one state. The kind fixes how eligibility is
checked; the state says whether the patron may borrow now.

### Card kinds

| **Kind** | **Issued to** | **Eligibility check** |
| --- | --- | --- |
| Resident | An adult listed in the city resident register | The register, at sign-up and every renewal |
| Commuter | An adult who works or studies in the city but lives elsewhere | A librarian checks proof of employment or enrolment |
| Child | A person under 16, with a guardian | The guardian holds an active adult card, co-signs and is liable for the child's loans |
| Institutional | A school in the city | The school is in the city and names a responsible teacher |

Commuters are about 8% of today's cardholders, which is why a residents-only rule was rejected. The age of 16 matches
today's card rules and the school-leaving age.

### Card states

A card is active, suspended, expired or closed. `membership` moves it between states on these facts:

- **Validity.** A card is valid for 2 years, which halves the desk visits of today's yearly renewal. At renewal,
  residents are checked against the register again and commuters show fresh proof. During a register outage the desk
  issues provisional resident cards valid for 30 days; see
  [Context and scope](03-context-and-scope.md#when-the-register-is-unavailable).
- **Suspension.** A card is suspended while any of its loans is more than 14 days overdue or while it is reported
  lost, and becomes active again on its own once the cause clears. A child card is also suspended while its guardian's
  card is suspended or closed. Librarians may suspend a card or lift a suspension by hand, with a recorded reason.
- **Coming of age.** On the 16th birthday a child card becomes an adult card that day if the register confirms
  residency; otherwise the card is flagged for the desk.
- **Moving out.** When the nightly move-out file lists the holder of an active resident card, the card stays active
  for 60 days and the patron receives one e-mail or letter offering to turn it into a commuter card at the desk. After
  60 days without proof of work or study in the city, the card is suspended so that loans can only be returned, and it
  closes once no loan is open.
- **Closure.** A card closes on the patron's request, after a move out of the city as above, or 2 years after expiry
  with no open loan.

## Why one owner of eligibility

`membership` owns card kinds, states and eligibility in one place, so the desk and the portal apply the same rules.
Deciding eligibility inside `lending` was rejected because the desk and the portal would drift apart.

The price is a dependency: `lending` makes one eligibility call to `membership` for every loan. That is why the
eligibility check has its own capacity and availability targets in
[Quality requirements](10-quality-requirements.md#capacity-and-response-time).

`membership` depends in turn on the city resident register, an external system it queries and whose move-out file it
reads; see [Context and scope](03-context-and-scope.md#city-resident-register).

## Not yet decided

These questions are left to later issues:

- What `lending` does when `membership` is unreachable, and the loan limits per card kind (issue #4)
- What is kept of a closed card and of a guardian link, and how manual suspension reasons are recorded (issue #6)
- How a child and a responsible teacher sign in (issue #7)

> **Learn more**
> The decision behind this page is architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md).
> The requirements on `membership` are collected in its
> [component specification](../specs/components/membership.md), and the terms in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register
- See [Crosscutting concepts](08-crosscutting-concepts.md) for what `membership` keeps of each check
- See [Quality requirements](10-quality-requirements.md) for the targets `membership` must meet

[![Library lending: building blocks](../diagrams/overview.svg)](../diagrams/overview.png)

| Component | Responsibility | Parts | Spec |
|---|---|---|---|
| Membership | Owns library cards: their kinds, states and eligibility. Answers whether a patron may borrow now, checks residency against the city resident register and applies its nightly move-out file. |  | [membership](../specs/components/membership.md) |

[← Solution Strategy](04-solution-strategy.md) · [Contents](../index.md) · [Runtime View →](06-runtime-view.md)

---

*Architecture v1.0.4. Generated from the sources; do not edit.*
