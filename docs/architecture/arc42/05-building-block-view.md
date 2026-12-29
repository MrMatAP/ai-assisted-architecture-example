# 5. Building Block View

<!-- arc42 §5 Building Block View: The static decomposition into building blocks. The overview and the black-box table follow from the model; explain the rationale here. -->

# Building block view

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know why
one building block, `membership`, decides who may borrow and which cards a signed-in person reaches, and another,
`catalogue`, owns titles, copies and their states; what each owns, and what `patron-portal` and the rest of the lending
system may ask of them.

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

### Who may act on a card

`membership` also decides which cards a signed-in person reaches, so that the portal never works this out on its own
(ADR-7). It holds two kinds of record for this:

- **Card links.** A card link pairs a city identity's subject identifier with exactly one library card number. One
  identity per card and one card per identity keeps "who is this patron" unambiguous.
- **Guardian-linked accounts.** A guardian-linked account is a sign-in for a child card: a username and a 6-digit PIN
  (personal identification number), created and revoked by the child's guardian. `membership` stores the PIN only as a
  salted hash.

A guardian or responsible teacher reaches a child or institutional card because `membership` names them on it, never
through a second card link. Being named on the card already says who may act on it.

Librarians sign in to the desk tooling of `membership` with the library staff directory, and their role comes from
their directory groups; see [Context and scope](03-context-and-scope.md#library-staff-directory).

## Patron portal

`patron-portal` is where patrons, guardians, responsible teachers and children with a guardian-linked account see and
renew their loans. Anyone may search the catalogue there without signing in.

The portal keeps no passwords. It signs adults in through the city identity provider and takes only the subject
identifier, display name and verified e-mail address. It then asks `membership` for the cards that identity reaches,
creates card links at the first sign-in, and checks a child's username and PIN against `membership`. What a signed-in
person sees depends on how they reach the card:

| **Who** | **Reaches** | **May** |
| --- | --- | --- |
| Patron with a city identity | Their own card, through its card link | See and renew their loans |
| Guardian | Each child card they co-sign | See the card's open loans and fees, never returned loans |
| Responsible teacher | Their school's institutional card | Act on the card for the class sets |
| Child with a guardian-linked account | Their own child card | View loans, renew and search; never change personal data or link cards |

A guardian loses all access to a child card on the day it becomes an adult card, and the guardian-linked account closes
that day. From 16 the card and its history belong to the teenager alone, who then links their own city identity.

The steps of a sign-in are described in [Runtime view](06-runtime-view.md), and the rules behind them in
[Crosscutting concepts](08-crosscutting-concepts.md#authentication-and-identity).

## Why one owner of eligibility

`membership` owns card kinds, states and eligibility in one place, so the desk and the portal apply the same rules.
Deciding eligibility inside `lending` was rejected because the desk and the portal would drift apart. For the same
reason `membership`, not the portal, holds card links and guardian-linked accounts.

The price is a dependency: `lending` makes one eligibility call to `membership` for every loan, and every sign-in to
`patron-portal` asks `membership` which cards it reaches. The eligibility check has its own targets in
[Capacity and response time](10-quality-requirements.md#capacity-and-response-time), and sign-in has its own in
[Sign-in](10-quality-requirements.md#sign-in).

`membership` depends in turn on the city resident register, an external system it queries and whose move-out file it
reads, and on the library staff directory for librarians' sign-in. `patron-portal` depends on the city identity
provider; see [Context and scope](03-context-and-scope.md).

## Catalogue

`catalogue` owns titles, copies and copy states. It is their single source of truth.

### Responsibilities

- Import titles nightly from the regional union catalogue, all-or-nothing per run
- Keep local titles and replace each one with the union record when one appears, keeping its copies
- Let librarians add, change and withdraw copies: barcode, home branch, shelf mark (where the copy stands on the
  shelves) and state
- Accept state changes from `lending` at checkout and return, and from librarians
- Look up a copy by its barcode, and show patrons which branches hold a copy of a title on the shelf
- Log every copy state change and report metrics on copies and imports

`catalogue` does not edit imported fields, and it never deletes a copy because an import dropped or merged its title.
It keeps the copies and flags the title for a librarian instead.

### Neighbours

- **Regional union catalogue:** the external source of titles, read by the nightly import. This is the only
  relationship `catalogue` has in the model so far.
- **`lending`:** calls `catalogue` at checkout and return. It is not yet part of the model; how a loan is recorded and
  returned is still open in [issue #4](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/4).
- **Librarians:** the only people with a write path for copies. Patrons and other components have no write path, apart
  from the state changes `lending` makes.

## Why one owner of copy state

`catalogue` is the only writer of a copy's state; `lending` changes it only by calling `catalogue` at checkout and at
return. If both `lending` and `catalogue` could write a copy's state, the desk and the portal could disagree about
whether a copy is available. [One owner for copy state](08-crosscutting-concepts.md#one-owner-for-copy-state) gives
the full reasoning.

## Not yet decided

This question is left to a later issue:

- What `lending` does when `membership` is unreachable, the loan limits per card kind, and how `lending` records a
  renewal made with a guardian-linked account (issue #4)

> **Learn more**
> The decisions behind this page are architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> and ADR-7,
> [Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md).
> The requirements are collected in the component specifications of
> [`membership`](../specs/components/membership.md), [`patron-portal`](../specs/components/patron-portal.md) and
> [`catalogue`](../specs/components/catalogue.md), and the terms in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register, the city identity provider, the
  library staff directory and the regional union catalogue
- See [Runtime view](06-runtime-view.md) for how a sign-in passes through `patron-portal` and `membership`
- See [Crosscutting concepts](08-crosscutting-concepts.md) for what `membership` keeps of each check, how sign-in
  works, and the rules on titles, copies and copy states
- See [Quality requirements](10-quality-requirements.md) for the targets `membership`, `patron-portal` and `catalogue`
  must meet

[![Library lending: building blocks](../diagrams/overview.svg)](../diagrams/overview.png)

| Component | Responsibility | Parts | Spec |
|---|---|---|---|
| Catalogue | Owns titles, copies and copy states and is their single source of truth; imports titles nightly from the regional union catalogue. |  | [catalogue](../specs/components/catalogue.md) |
| Membership | Owns library cards: their kinds, states and eligibility. Answers whether a patron may borrow now, checks residency against the city resident register and applies its nightly move-out file. Holds card links to city identities, guardian-linked accounts with salted PIN hashes and failed link attempts, and sends the notice of every new card link. |  | [membership](../specs/components/membership.md) |
| Patron portal | Where patrons, guardians, responsible teachers and children with a guardian-linked account see and renew their loans. Signs patrons in through the city identity provider, keeps no passwords, and offers catalogue search without sign-in while the provider is down. |  | [patron-portal](../specs/components/patron-portal.md) |

[← Solution Strategy](04-solution-strategy.md) · [Contents](../index.md) · [Runtime View →](06-runtime-view.md)

---

*Architecture v1.0.10. Generated from the sources; do not edit.*
