---
id: ADR-4
date: 2026-12-29
issue: 4
author: MrMatAP
claimed_by: MrMatAP
contributors: [imfeldma-machine, { name: Olu, via: imfeldma-machine }]
introduces: [lending, borrow-book, return-book, renew-loan, notifier, city-payment-service]
changes: [catalogue]
removes: []
concerns: [membership, patron-portal, patron, librarian]
---

# Lending owns loans, lent for 21 days and returned at any branch

Membership decides who may borrow and the catalogue owns copies, but nothing yet records who has which copy, until when, and what happens when it comes back late, lost or damaged. Desk, kiosks and the portal must follow one set of loan rules, keep lending when a dependency is down, and leave fees to the city's payment platform without telling it what residents read.

1. `lending` owns loans and is the single source of truth for who has which copy; `catalogue` only mirrors the copy states on loan, in transit and on shelf. One owner per fact keeps checkout and return testable.
2. The loan period is 21 days for every card kind. One rule is simpler to explain at the desk and to test than one per kind.
3. A card may hold at most 20 open loans on an adult card (resident or commuter), 10 on a child card and 60 on an institutional card, and `lending` enforces the limit. Lending owns the loans, so it counts them; `membership` only answers whether the card may borrow now.
4. Checkout happens at the desk and at self-service kiosks through one `lending` operation: ask `membership` whether the card may borrow now, check the limit, look up the copy in `catalogue` (on shelf, or in transit when the copy is in hand), record the loan, then have `catalogue` set the copy on loan. The portal cannot check out because it has no copy in hand.
5. A loan can be renewed twice, each time to 21 days from the day of renewal, at the desk, at a kiosk, in `patron-portal` or by a guardian-linked account, all through one `lending` operation. Children renew their own loans (#7) and every channel must follow the same rules.
6. A renewal is refused while the title has an open reservation, while the card may not borrow now, or once the loan is more than 7 days overdue. Reserved titles must reach the next patron, and a short grace avoids desk visits for patrons who notice late.
7. A copy can be returned at any branch, at the desk, at a kiosk or in a book drop, and `lending` closes the loan at the first scan and records the return branch. Patrons should not need to travel to the branch they borrowed from.
8. Copies get a sixth state, *in transit*, amending #5: `lending` has `catalogue` set it when a copy is returned at a branch other than its home branch, and a librarian's arrival scan at the home branch sets it back on shelf. This keeps one writer per transition, as #5 requires, and keeps each branch's collection at home.
9. A book-drop return is dated to the last day the branch was open before the scan. Patrons are not charged for nights when nobody could scan the drop.
10. `lending` publishes loan events (due in 3 days, overdue on day 1, 7 and 14, returned, lost) and `notifier` delivers the reminders among them; `membership` consumes the day-14, returned and lost events and keeps a card suspended while any of its loans is more than 14 days overdue, lifting the suspension once none is and no other cause holds (#3 point 9). A loan event to `notifier` carries only the loan id, event kind, due date and card number, the card number used only to find the recipient; reminder texts carry no card number and no barcode, and until #9 decides otherwise no title either (for example "1 item is due on 12 March, see the portal"). Lending decides when to remind, the notifier how, and `membership` alone decides the card state; a presumed-lost loan is still overdue and keeps the suspension. A reminder names no book by default, so that #9 can allow it on purpose rather than the notifier's builders adding it by habit.
11. Fees are owned by `city-payment-service`: `lending` raises and cancels charges against a card number, and the payment service holds balances and takes payment. The city already runs a payment platform, so the library builds no ledger.
12. The late fee is 0.20 per copy per opening day overdue, capped at 6.00 per copy, raised once when the copy comes back, and never charged on child or institutional cards. One charge per loan keeps the payment traffic small and the rule easy to explain.
13. Unpaid fees do not block borrowing; only the overdue and lost rules of #3 suspend a card. A payment-service outage must never stop a checkout.
14. A loan 42 days overdue becomes *presumed lost* and goes to the home branch's desk worklist; when a librarian marks the copy lost in `catalogue`, the loan becomes lost and `lending` raises a replacement charge of the copy's replacement price (point 15) plus 5.00. Only librarians set copies lost (#5).
15. Each copy carries a replacement price, amending #5: a librarian sets it when adding the copy and only librarians change it in `catalogue`, never the nightly import; copies migrated without one get 25.00, and `lending` reads the price from `catalogue` when it raises a replacement or damage charge. The price belongs to the physical copy, which librarians already maintain in `catalogue`.
16. A lost copy returned within a year turns its loan into returned, cancels the replacement charge and keeps the late fee up to the cap. Patrons who find a book should be encouraged to bring it back.
17. Damage is judged only at the desk: the librarian closes the loan, sets the copy in repair or withdrawn, and may raise a damage charge up to the replacement price; damaged kiosk returns are caught at shelving and handled the same way within 3 days. A kiosk cannot judge damage.
18. A scan of a copy with no open loan changes nothing in `lending` and shows the librarian the copy's current state. Double scans and stray copies must not create or close loans.
19. The loan record holds loan id, copy barcode, card number, checkout branch and channel, checkout date, due date, renewal count, return date and branch, and state, and no other patron data. How long closed loans are kept is decided in #6.
20. While `membership` is unreachable, kiosks refuse checkouts and the desk may lend after checking the physical card, marking the loan *unchecked*, at most 5 unchecked loans per card per day; `lending` re-checks unchecked loans when `membership` answers and puts those of cards that may not borrow on the desk worklist. A membership outage must not close the desk, nor let a stolen card empty a branch.
21. While `catalogue`, `notifier` or `city-payment-service` is unreachable, `lending` still records checkouts, renewals and returns and delivers state changes, events and charges from an ordered outbox, retrying until each is accepted. The copy is in hand, so the loan record is the truth and the others catch up.
22. Requirement: a charge that `lending` raises in `city-payment-service` carries only the loan id, card number, fee kind (late, replacement or damage), amount and date, and no title, author, barcode or branch; success when no charge in the payment service can be traced to a title without access to `lending`. The payment service belongs to the city and must not learn what a resident reads; the desk explains a charge through its loan id.
23. Requirement: `lending` logs every checkout, renewal, return and loan state change with loan id, barcode and card number but no other personal data, emits metrics for checkouts, renewals and returns per branch and channel, open and overdue loans by age, unchecked loans, outbox backlog and age, and copies in transit for more than 7 days, and traces every checkout and return through `membership` and `catalogue`; success when any disputed loan or fee can be explained from logs alone. Desk staff and operations must be able to answer "why was I charged" and "where is this copy".
24. Requirement: an alert reaches Library operations when checkout or return errors exceed 5% for 5 minutes, the oldest outbox entry is older than 15 minutes, or the nightly overdue run has not finished by 06:00; the error-rate and outbox alerts go to the on-duty phone during staffed hours (07:00–19:00 on opening days) and wait for the morning check outside them, the overdue-run alert is picked up at the 07:00 morning check, which re-runs a failed run before the branches open, and the desk switches to unchecked loans while `membership` is down; the alerts of `lending`, including the erasure-run alerts of #6, carry aggregates only, never a card number, barcode, title or record id; the nightly overdue run can be re-run safely, keying each loan event by loan id, event kind and due date, so that no reminder is sent twice and no charge is raised twice; success when no branch stops lending because a dependency is down, no alert text in a test of its condition holds a card number, barcode or title, and a second overdue run on the same night changes nothing. Operations has no night on-call, so alerts wait for the morning unless the desk is open, and the morning check must be able to repeat a run without harm.
25. Requirement: `lending` handles about 1.2 million loans a year and 120,000 open loans, peaks of 20 checkouts and returns per second at 99.5% availability during opening hours, its own part of a checkout within 100 ms and a whole desk checkout within 600 ms at the 95th percentile, and the nightly overdue run within 30 minutes; success when these hold in a load test at twice the peak. Checkout waits on `membership` (300 ms, #3) and `catalogue` (200 ms, #5) in sequence and must still feel instant.

## Considered Options

- Floating collection (a copy's home becomes the branch it was returned to): rejected because it drains small branches into the central one.
- Per-kind loan periods: rejected because one 21-day period is simpler and class sets are renewable.
- Refusing renewal from the first overdue day: rejected because it creates desk visits for patrons who notice a day late.
- Blocking borrowing on unpaid fees: rejected because it puts `city-payment-service` on the checkout path.
- Daily late-fee charges: rejected because one charge per loan at return is enough and far less traffic.
- Refusing every checkout while `membership` is down: rejected because a register or service outage would close the desk.
- Lending sending e-mails itself: rejected because channels and opt-outs belong in one place, the notifier.
- Lifting suspensions by a nightly sweep in `membership`: rejected because a patron who returns the book would stay blocked until the next morning.
- A flat replacement fee per title kept in `lending`: rejected because prices differ per copy and librarians already maintain copies in `catalogue`.
- Charge descriptions naming the title or barcode: rejected because the city's payment service would learn what residents read.
- Reminders naming the title by default: rejected because a reminder seen by someone else reveals what the patron reads; #9 may allow it on purpose.
- Paging a night on-call when the overdue run fails: rejected because operations has no night on-call and a re-run at the 07:00 check still finishes before the branches open.

## Consequences

- `catalogue` gains the copy state *in transit* and a replacement price per copy, amending ADR-5; its writer rule gains `lending` as the writer of *in transit* and the librarian's arrival scan as the way back to *on shelf*.
- Every checkout waits on `membership` and `catalogue` in sequence, so their response times of ADR-3 and ADR-5 bound the desk; everything after the loan is recorded goes through the outbox and never blocks the desk.
- "A second overdue run on the same night changes nothing" also covers the 42-day move to *presumed lost*: a re-run must not put a loan on the desk worklist twice, and the tests of point 24 cover that case.
- The nightly overdue run comes first in the nightly order of ADR-6, before the erasure runs and the backup, so it must finish within its 30 minutes.
- The open-reservation check that refuses a renewal waits for the decision on #8, and the channels, opt-outs and recipients of reminders for #9; `lending` only publishes the events.
