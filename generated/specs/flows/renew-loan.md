# Flow: Renew loan

A patron renews a loan in the patron portal, through a guardian-linked account, at a kiosk or at the desk; lending extends it to 21 days from today, at most twice.

[![Renew loan](../../diagrams/flow-renew-loan.svg)](../../diagrams/flow-renew-loan.png)

| # | Step | From | To | Protocol |
|---|---|---|---|---|
| 1 | Ask to renew a loan in the portal | Patron | Patron portal |  |
| 2 | Renew through the one lending operation every channel uses | Patron portal | Lending | HTTPS |
| 3 | Ask whether the card may borrow now | Lending | Membership | HTTPS |

## User stories
- **US-1** As a patron, I want to renew my loan in the portal, so that I can keep reading without a trip to the library.
  - *From:* #4

## Requirements
- **R-1** A loan can be renewed twice, each time to 21 days from the day of renewal, at the desk, at a kiosk, in `patron-portal` or by a guardian-linked account, all through one `lending` operation.
  - *Success:* a third renewal is refused in every channel, and the same renewal gives the same due date in every channel.
  - *From:* ADR-4
- **R-2** A renewal is refused while the title has an open reservation, while the card may not borrow now, or once the loan is more than 7 days overdue.
  - *Success:* one test per cause is refused in every channel, and a loan 7 days overdue on a card that may borrow is renewed.
  - *From:* ADR-4

## Failure handling

- `catalogue`, `notifier` or `city-payment-service` unreachable: the renewal is recorded all the same (ADR-4 point 21).
- `membership` unreachable: ADR-4 does not say; the unchecked fallback of borrow-book covers desk checkouts only. To be settled before hand-off.

## Notes
- The open-reservation check depends on the decision on #8.
- The model shows the portal channel; renewals at a kiosk or the desk run through `patron-interacts-with-lending` and `librarian-interacts-with-lending` into the same `lending` operation.

## Participating components

- [Lending](../components/lending.md)
- [Membership](../components/membership.md)
- [Patron portal](../components/patron-portal.md)

## Requirements and what satisfies them

| Requirement | Text | Satisfied by |
|---|---|---|
| R-1 | A loan can be renewed twice, each time to 21 days from the day of renewal, at the desk, at a kiosk, in `patron-portal` or by a guardian-linked account, all through one `lending` operation. | [lending/R-3](../components/lending.md) |
| R-2 | A renewal is refused while the title has an open reservation, while the card may not borrow now, or once the loan is more than 7 days overdue. | [lending/R-3](../components/lending.md) |

## Decisions

- [ADR-4](../../../drafted/adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [drafted/specs/flows/renew-loan.md](../../../drafted/specs/flows/renew-loan.md) · [Contents](../../index.md)

---

*Architecture v1.1.54. Generated from the sources; do not edit.*
