---
id: renew-loan
kind: flow
owners:
  engineering: null
  runtime: { ops_team: null, ops_head: null, hotline: null }
---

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
