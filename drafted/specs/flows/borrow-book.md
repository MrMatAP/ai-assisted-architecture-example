---
id: borrow-book
kind: flow
owners:
  engineering: null
  runtime: { ops_team: null, ops_head: null, hotline: null }
---

## User stories
- **US-1** As a patron, I want to borrow a book at the desk or a kiosk, so that I can take it home for three weeks.
  - *From:* #4
- **US-2** As a librarian, I want to lend at the desk while the membership check is down, so that patrons are not sent home.
  - *From:* #4

## Requirements
- **R-1** A checkout at the desk or at a kiosk runs through one `lending` operation, in this order: ask `membership` whether the card may borrow now, check the card's loan limit, look up the copy in `catalogue` (on shelf, or in transit when the copy is in hand), record the loan with a due date 21 days ahead, then have `catalogue` set the copy on loan. The portal offers no checkout.
  - *Success:* the same test checkout gives the same result at the desk and at a kiosk, a card at its limit or one that may not borrow is refused in both, and no checkout operation is reachable from `patron-portal`.
  - *From:* ADR-4
- **R-2** A whole desk checkout takes at most 600 ms at the 95th percentile, of which `lending`'s own part at most 100 ms, at peaks of 20 checkouts and returns per second.
  - *Success:* these hold in a load test at twice the peak, with `membership` and `catalogue` at their own budgets of 300 ms and 200 ms.
  - *From:* ADR-4
- **R-3** While `membership` is unreachable, kiosks refuse checkouts and the desk may lend after checking the physical card, marking the loan *unchecked*, at most 5 unchecked loans per card per day; unchecked loans are re-checked once `membership` answers, and those of cards that may not borrow go to the desk worklist.
  - *Success:* with `membership` down in a test, the desk lends 5 unchecked loans on one card and refuses the sixth that day, a kiosk refuses, and after recovery a suspended test card's unchecked loans appear on the worklist.
  - *From:* ADR-4

## Failure handling

- `membership` unreachable: kiosks refuse; the desk lends *unchecked* loans as in R-3.
- `catalogue` unreachable after the loan is recorded: the copy-state change waits in `lending`'s ordered outbox and is retried until `catalogue` accepts it; the patron leaves with the copy.
- A scan of a copy that already has an open loan creates no second loan and shows the librarian the copy's current state.

## Notes
- `patron-portal` cannot check out, because it has no copy in hand; it renews only (renew-loan).
