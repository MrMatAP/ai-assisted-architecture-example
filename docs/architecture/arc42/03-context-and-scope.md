# 3. Context and Scope

<!-- arc42 §3 Context and Scope: Delimit the system from its communication partners. The context diagram and the partner table follow from the model; explain the business context here. -->

# Context and scope

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
which systems outside the lending system it relies on: the city resident register, to decide who may borrow, the
regional union catalogue, for the titles it lends, and the city identity provider and the library staff directory, to
know who is signing in. You know what passes between them and the lending system, and what stays outside the library's
control.

## Business context

Take a person who lives in the city and asks for a library card at the desk. The librarian does not judge where the
person lives. `membership`, the part of the lending system that owns library cards, asks the city resident register
whether the person is listed and issues a resident card if the register confirms it. Two years later, at renewal, it
asks again.

The same person later opens the patron portal to renew a book. They do not get a library password. The portal sends
them to the city identity provider, where they sign in with the account they already hold with the city, and the
portal then shows the loans of their card.

The library relies on four systems it does not build:

- **City resident register.** The city's authoritative source of residency, used so that the desk and the portal apply
  the same rule rather than each librarian judging residency case by case as the desk does today
- **City identity provider.** The city's sign-in for residents and guests, used so that the library keeps no passwords
  for adults
- **Library staff directory.** The library's own directory of staff accounts, used to sign librarians in to the desk
  tooling
- **Regional union catalogue.** The region's bibliographic catalogue, used so that titles are maintained once for the
  region rather than by each library

What the person then borrows is described at two levels. A *title* is a work in one edition, with author, title,
edition and subjects. Patrons search for titles. A *copy* is one physical item of a title, with its own barcode and one
home *branch*. The desk lends copies, and librarians maintain them. The lending system keeps both titles and copies, but
they come from different places.

### City resident register

The city resident register belongs to the city, not the library, and the library cannot change how it works. It offers
the library two things:

- **Residency queries.** `membership` queries the register when a person signs up for a resident card and at every
  renewal. On a child's 16th birthday it also needs the register to confirm residency before the child card becomes an
  adult card.
- **The nightly move-out file.** Every night the register publishes a file of every resident who left the city. Most
  people in it are not patrons. `membership` reads the file and matches it against active resident cards.

The register already publishes the move-out file and offers no live feed, so the library learns of a move out of the
city only through the next nightly file.

| **Exchange** | **When** | **What `membership` Keeps** |
| --- | --- | --- |
| Residency query | Sign-up and renewal of a resident card, and a child card's 16th birthday | The result and its date, nothing else from the register |
| Move-out file | Every night | For a holder of an active resident card only, "left the register on <date>"; the file itself is deleted within 7 days |

What `membership` does with these data, and why it keeps so little, is explained in
[Crosscutting concepts](08-crosscutting-concepts.md#privacy-of-eligibility-data).

### When the register is unavailable

Because the register is outside the library's control, it can be down while the desk is open. During such an outage the
desk issues provisional resident cards valid for 30 days, so that no new resident is turned away. Library operations
receives alerts when register checks keep failing or the move-out file is late; see
[Quality requirements](10-quality-requirements.md#alerting-without-night-on-call) for the thresholds.

### City identity provider

The city identity provider also belongs to the city and is outside the library's control. A person's account there is
their *city identity*: either a resident account, or a guest account that the city issues to anyone with a verified
e-mail address. Commuters and teachers who live elsewhere use a guest account, so no adult needs an account with the
library.

`patron-portal` signs adult patrons in through the provider with OpenID Connect, using the authorization code flow with
Proof Key for Code Exchange (PKCE). Guardians and responsible teachers sign in the same way, with their own city
identity. The provider issues no accounts to anyone under 16, which is why children sign in differently; see
[Crosscutting concepts](08-crosscutting-concepts.md#authentication-and-identity).

| **Exchange** | **When** | **What The Library Takes** |
| --- | --- | --- |
| Patron sign-in | Every sign-in to `patron-portal` with a city identity | The subject identifier, display name and verified e-mail address, nothing else |

That the city issues guest accounts to non-residents at no cost and without a residency check is still an assumption,
to be confirmed in writing with the city identity service; see
[Risks and technical debt](11-risks-and-technical-debt.md#commuters-can-sign-in-only-if-the-city-issues-guest-accounts).

### When the city identity provider is unavailable

While the provider is down, `patron-portal` keeps offering catalogue search without sign-in and shows a banner, children
keep signing in with their guardian-linked accounts, and the desk works as usual. Lending does not stop. The banner
comes on and goes off automatically; see
[Quality requirements](10-quality-requirements.md#patrons-learn-of-a-provider-outage-from-the-library).

### Library staff directory

Librarians do not sign in with their city identity. The desk tooling signs them in with the library staff directory
over OpenID Connect, and their role in the desk tooling comes from their groups in the directory. Staff accounts and the
process for staff who leave already live in the directory, so a librarian's access ends when they leave the library.

### Regional union catalogue

The regional union catalogue is the bibliographic catalogue maintained for the region. It supplies every title except
local titles. `catalogue`, the part of the lending system that owns titles and copies, imports its titles once a night,
and each run either applies completely or not at all.

The union catalogue is outside the library's control. Its records are maintained regionally, so a wrong author or a
missing subject is corrected there and not in the lending system. Imported fields are never edited locally, and the next
nightly import would overwrite such an edit anyway. The union catalogue holds no copies.

### Librarians and patrons

Librarians maintain the library's own holdings. They add and change copies, mark them as in repair, lost or withdrawn,
and put them back on shelf. When an item such as a donation or a local pamphlet is missing from the union catalogue,
a librarian creates a *local title* for it so that it can still be lent. Patrons look for titles and see which branches
hold a copy of a title on the shelf. Librarians and patrons are in the model, but their use of `catalogue` is not yet,
so the generated context diagram does not show it.

## Scope

The lending system has these parts so far:

- **`membership`** decides who may borrow: it owns the kinds of library card, their states and the eligibility rules,
  and applies the same rules at the desk and in the portal. It also holds the card links and guardian-linked accounts
  that decide which cards a signed-in person reaches.
- **`patron-portal`** is where patrons see and renew their loans. It signs patrons in and asks `membership` which cards
  they may act on.
- **`lending`**, the part that handles loans, asks `membership` whether a patron may borrow now.

`catalogue` decides what can be lent:

- **Inside the lending system:** copies with their barcodes, home branches, shelf marks (where a copy stands on the
  shelves) and states, and local titles, which exist only here; and imported titles, held read-only and replaced only
  by the nightly import
- **Outside the lending system:** maintaining and correcting the bibliographic records of titles, which happens in the
  regional union catalogue

Not yet decided:

- What `lending` does when `membership` is unreachable, the loan limits per card kind, and how `lending` records a
  renewal made with a guardian-linked account (issue #4)

> **Learn more**
> The decisions behind this page are architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> and ADR-7,
> [Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md).
> The terms are defined in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Building block view](05-building-block-view.md) for what `membership` and `patron-portal` own, and for the
  `catalogue` component that imports titles and owns copies
- See [Runtime view](06-runtime-view.md) for how a patron signs in and links a card
- See [Crosscutting concepts](08-crosscutting-concepts.md) for how register and commuter-proof data are kept private,
  how sign-in works, and [how imported and local titles are handled](08-crosscutting-concepts.md#imported-titles-are-read-only)
- See [Quality requirements](10-quality-requirements.md) for retention, alerting, capacity and sign-in targets
- See [Risks and technical debt](11-risks-and-technical-debt.md) for the dependence on the city identity provider and
  what depending on the union catalogue means

[![Library lending: system context](../diagrams/context.svg)](../diagrams/context.png)

| Partner | Direction | What | Protocol | Inside |
|---|---|---|---|---|
| City identity provider | out | The portal signs patrons in with OpenID Connect (authorization code flow with PKCE) and receives only the subject identifier, display name and verified e-mail address. | HTTPS | Patron portal |
| City resident register | out | Membership queries the register at sign-up, at renewal and on a child card's 16th birthday, and consumes its nightly move-out file. |  | Membership |
| Librarian | in | At the desk, the librarian issues and renews library cards for patrons, records commuter proof and suspends cards or lifts suspensions by hand. |  | Membership |
| Library staff directory | out | The desk tooling signs librarians in with OpenID Connect against the staff directory and takes their role from directory groups. | HTTPS | Membership |
| Patron | in | Patrons, guardians and responsible teachers sign in with their city identity, children with a guardian-linked account, to see and renew loans; anyone may search the catalogue without signing in. |  | Patron portal |
| Regional union catalogue | out | Catalogue imports titles nightly from the regional union catalogue, all-or-nothing per run. |  | Catalogue |

[← Constraints](02-constraints.md) · [Contents](../index.md) · [Solution Strategy →](04-solution-strategy.md)

---

*Architecture v1.0.10. Generated from the sources; do not edit.*
