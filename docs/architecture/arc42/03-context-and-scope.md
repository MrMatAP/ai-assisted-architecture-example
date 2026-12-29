# 3. Context and Scope

<!-- arc42 §3 Context and Scope: Delimit the system from its communication partners. The context diagram and the partner table follow from the model; explain the business context here. -->

# Context and scope

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
which systems outside the library the lending system relies on: the city resident register, to decide who may borrow,
and the regional union catalogue, for the titles it lends. You know what passes between them and the lending system,
and what stays outside the library's control.

## Business context

Take a person who lives in the city and asks for a library card at the desk. The librarian does not judge where the
person lives. `membership`, the part of the lending system that owns library cards, asks the city resident register
whether the person is listed and issues a resident card if the register confirms it. Two years later, at renewal, it
asks again.

The register is the city's authoritative source of residency. The library uses it so that the desk and the portal apply
the same rule, rather than each librarian judging residency case by case as the desk does today.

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

`membership` decides who may borrow: it owns the kinds of library card, their states and the eligibility rules. It
applies the same rules at the desk and in the portal. `lending`, the part of the lending system that handles loans,
asks it whether a patron may borrow now.

`catalogue` decides what can be lent:

- **Inside the lending system:** copies with their barcodes, home branches, shelf marks (where a copy stands on the
  shelves) and states, and local titles, which exist only here; and imported titles, held read-only and replaced only
  by the nightly import
- **Outside the lending system:** maintaining and correcting the bibliographic records of titles, which happens in the
  regional union catalogue

Not yet decided:

- What `lending` does when `membership` is unreachable, and the loan limits per card kind (issue #4)
- What is kept of a closed card and of a guardian link, and how manual suspension reasons are recorded (issue #6)
- How a child and a responsible teacher sign in (issue #7)

> **Learn more**
> The decisions behind this page are architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> and ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md).
> The terms are defined in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Building block view](05-building-block-view.md) for what `membership` owns and how `lending` uses it, and for
  the `catalogue` component that imports titles and owns copies
- See [Crosscutting concepts](08-crosscutting-concepts.md) for how register and commuter-proof data are kept private,
  and [how imported and local titles are handled](08-crosscutting-concepts.md#imported-titles-are-read-only)
- See [Quality requirements](10-quality-requirements.md) for retention, alerting and capacity targets
- See [Risks and technical debt](11-risks-and-technical-debt.md) for what depending on the union catalogue means

[![Library lending: system context](../diagrams/context.svg)](../diagrams/context.png)

| Partner | Direction | What | Protocol | Inside |
|---|---|---|---|---|
| City resident register | out | Membership queries the register at sign-up, at renewal and on a child card's 16th birthday, and consumes its nightly move-out file. |  | Membership |
| Librarian | in | At the desk, the librarian issues and renews library cards for patrons, records commuter proof and suspends cards or lifts suspensions by hand. |  | Membership |
| Regional union catalogue | out | Catalogue imports titles nightly from the regional union catalogue, all-or-nothing per run. |  | Catalogue |

[← Constraints](02-constraints.md) · [Contents](../index.md) · [Solution Strategy →](04-solution-strategy.md)

---

*Architecture v1.0.7. Generated from the sources; do not edit.*
