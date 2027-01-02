---
id: return-book
kind: flow
owners:
  engineering: null
  runtime: { ops_team: null, ops_head: null, hotline: null }
---

## User stories
- **US-1** As a patron, I want to return a book at any branch or book drop, so that I can return it where it suits me.
  - *From:* #4
- **US-2** As a patron, I want my card unblocked as soon as I return a long-overdue book, so that I can borrow again without a desk visit.
  - *From:* #4
- **US-3** As a librarian at a home branch, I want to scan copies arriving from other branches back on shelf, so that the catalogue shows where they are.
  - *From:* #4
- **US-4** As a patron, I want my card number taken off a returned loan as soon as I pay its fee, so that the library keeps no reading history for a debt I have settled.
  - *From:* #29
- **US-5** As a patron, I want a returned loan anonymised after 180 days even if I still owe on it, so that an unpaid fee never turns into a permanent reading history.
  - *From:* #29

## Requirements
- **R-1** A copy can be returned at any branch, at the desk, at a kiosk or in a book drop; `lending` closes the loan at the first scan and records the return branch, and has `catalogue` set the copy on shelf at its home branch or in transit elsewhere, until the librarian's arrival scan at the home branch sets it on shelf.
  - *Success:* a test return at another branch closes the loan at the first scan, shows the copy in transit until the arrival scan at home, and a second scan of the same copy changes nothing.
  - *From:* ADR-4
- **R-2** A book-drop return is dated to the last day the branch was open before the scan.
  - *Success:* a copy due on a Saturday, dropped after closing and scanned when the branch next opens, is dated that Saturday and raises no late fee.
  - *From:* ADR-4
- **R-3** An overdue return raises one late fee of 0.20 per opening day overdue, capped at 6.00 per copy, never on child or institutional cards, as a charge carrying only loan id, card number, fee kind, amount and date.
  - *Success:* test returns at 1, 10 and 40 opening days overdue raise 0.20, 2.00 and 6.00 once each; a child card and an institutional card raise none; no charge names a title, author, barcode or branch.
  - *From:* ADR-4
- **R-4** A return publishes the returned event after the loan's earlier events, and `membership` lifts the card's suspension once no loan of the card is more than 14 days overdue and no other cause holds.
  - *Success:* a test card suspended by a day-14 event is active again right after its only overdue copy is returned, without a desk visit.
  - *From:* ADR-4
- **R-5** The card number leaves a returned loan on the day its late fee is paid or cancelled, and in any case 180 days after return, whatever the state of the charge; from then on the debt is tracked by `city-payment-service` alone.
  - *Success:* a returned loan whose late fee was paid holds no card number the day after the payment, and one with an unpaid fee holds none one day after its 180th day.
  - *From:* ADR-29

## Failure handling

- `catalogue`, `notifier`, `membership` (for events) or `city-payment-service` unreachable: the loan is closed in `lending` all the same; the state change, events and charge wait in the ordered outbox and are retried until each is accepted, so a returned event never overtakes the day-14 event of the same loan.
- A scan of a copy with no open loan closes nothing and shows the librarian the copy's current state.
- A damaged copy returned at a kiosk is caught at shelving and handled at the desk within 3 days.

## Notes
- A lost copy returned within a year turns its loan into returned, cancels the replacement charge and keeps the late fee up to the cap (ADR-4 point 16).
