# Flow: Patron sign-in

A patron signs in to the patron portal with their city identity and reaches the cards they answer for: their own through its card link, child and institutional cards through being named on them in membership.

[![Patron sign-in](../../diagrams/flow-patron-sign-in.svg)](../../diagrams/flow-patron-sign-in.png)

| # | Step | From | To | Protocol |
|---|---|---|---|---|
| 1 | The patron chooses to sign in at the portal. | Patron | Patron portal |  |
| 2 | The portal sends the patron to the city identity provider and receives the subject identifier, display name and verified e-mail address. | Patron portal | City identity provider | HTTPS |
| 3 | The portal asks membership for the card link of the subject identifier and the cards naming it as guardian or responsible teacher; at the first sign-in it links a card by card number and date of birth and membership sends the link notice. | Patron portal | Membership | HTTPS |

# Patron sign-in

A patron signs in to `patron-portal` with their city identity through `city-identity-provider` and reaches the cards
they answer for: their own card through its card link, and child or institutional cards because `membership` names
them as guardian or responsible teacher. At the first sign-in the patron links their card by card number and date of
birth, and the card's e-mail address receives a notice of the new link.

## User stories

- As a patron, I want to sign in to the portal with my city identity, so that I need no extra password for the
  library. *From:* #7
- As a patron, I want an e-mail whenever my card is linked to a sign-in, so that I notice if someone else linked it.
  *From:* #7
- As a responsible teacher, I want to sign in with my city identity and act on my school's card, so that I can manage
  the class sets. *From:* #7

## Requirements

1. `patron-sign-in` refuses a sixth failed link attempt within 24 hours per city identity or per card, and sends a link
   notice to the card's e-mail address within 5 minutes of every new card link. Success when a sixth wrong attempt
   within 24 hours is refused in a test and the patron receives a notice for every new link. *From:* ADR-7
2. `patron-sign-in` handles peaks of 5 sign-ins per second at 99.5% availability from 07:00 to 23:00, and the library's
   part of a sign-in completes within 1 second at the 95th percentile, excluding the provider. Success when these hold
   in a load test at twice the peak. *From:* ADR-7

## Participating components

- [Membership](../components/membership.md)
- [Patron portal](../components/patron-portal.md)

## Requirements and what satisfies them

*No requirements yet.*

## Decisions

- [ADR-7](../../../drafted/adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md): Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [drafted/specs/flows/patron-sign-in.md](../../../drafted/specs/flows/patron-sign-in.md) · [Contents](../../index.md)

---

*Architecture v1.1.44. Generated from the sources; do not edit.*
