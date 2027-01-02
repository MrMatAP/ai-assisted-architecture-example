# Lending

Owns loans and is the single source of truth for who has which copy. Checks out, renews and returns copies, enforces loan limits, publishes loan events, raises charges in the city payment service, learns by webhook and a nightly check when they are paid, and delivers all of it to the other services through an ordered outbox.

[![Lending](../../diagrams/element-lending.svg)](../../diagrams/element-lending.png)

## User stories
- **US-1** As a patron, I want to borrow a book at the desk or a kiosk, so that I can take it home for three weeks.
  - *From:* #4
- **US-2** As a patron, I want to renew my loan in the portal, so that I can keep reading without a trip to the library.
  - *From:* #4
- **US-3** As a patron, I want to return a book at any branch or book drop, so that I can return it where it suits me.
  - *From:* #4
- **US-4** As a patron, I want my card unblocked as soon as I return a long-overdue book, so that I can borrow again without a desk visit.
  - *From:* #4
- **US-5** As a librarian, I want to lend at the desk while the membership check is down, so that patrons are not sent home.
  - *From:* #4
- **US-6** As a librarian, I want to record damage and mark a presumed-lost copy lost, so that the patron is charged fairly and the copy is not offered for loan.
  - *From:* #4
- **US-7** As an operations engineer, I want to re-run a failed overdue run at the morning check, so that patrons get each reminder once and the branches open on time.
  - *From:* #4
- **US-8** As an operations engineer, I want erasure runs I can re-run safely and see on a dashboard, so that late erasures and backups that did not wait for them are caught at the morning check.
  - *From:* #6
- **US-9** As a patron, I want my card number taken off a returned loan as soon as I pay its fee, so that the library keeps no reading history for a debt I have settled.
  - *From:* #29
- **US-10** As a patron, I want a returned loan anonymised after 180 days even if I still owe on it, so that an unpaid fee never turns into a permanent reading history.
  - *From:* #29
- **US-11** As an operations engineer, I want a nightly reconciliation and an alert when it finds what the webhook missed, so that lost payment notifications are caught before they delay an erasure.
  - *From:* #29
- **US-12** As an engineer, I want each boundary of `lending` to name its protocol and a specification I can open, so that I can build and test my side without asking the other team.
  - *From:* #32
- **US-13** As an operations engineer, I want the interfaces to emit traces and alert on dead letters, so that a stuck loan event is found before a patron notices.
  - *From:* #32
- **US-14** As a patron, I want a loan event to reach every consumer at least once and in order, so that my due date and notices are right.
  - *From:* #32
- **US-15** As a patron, I want my name, contact details and loans kept out of messages and logs and deleted from the broker within 7 days, so that what the library erased stays erased.
  - *From:* #32

## Requirements
- **R-1** `lending` owns loans and is the single source of truth for who has which copy. A loan record holds loan id, copy barcode, card number, checkout branch and channel, checkout date, due date, renewal count, return date and branch, and state (open, returned, presumed lost, lost), and no other patron data.
  - *Success:* the loan store's schema holds exactly these fields, and no name, address, contact detail or title is stored by `lending`.
  - *From:* ADR-4
- **R-2** Checkout at the desk and at kiosks is one operation: ask `membership` whether the card may borrow now, check the limit of 20 open loans on an adult card, 10 on a child card and 60 on an institutional card, look up the copy in `catalogue` (on shelf, or in transit when in hand), record the loan with a due date 21 days ahead, then have `catalogue` set the copy on loan.
  - *Success:* a test card of each kind is refused at its limit plus one, every loan is due 21 days after checkout, and desk and kiosk give the same result.
  - *From:* ADR-4
  - *Satisfies:* borrow-book/R-1
- **R-3** A loan can be renewed twice, each time to 21 days from the day of renewal, in every channel through one operation; a renewal is refused while the title has an open reservation, while the card may not borrow now, or once the loan is more than 7 days overdue.
  - *Success:* a third renewal and one test per refusal cause are refused in every channel.
  - *From:* ADR-4
  - *Satisfies:* renew-loan/R-1, renew-loan/R-2
- **R-4** A return at any branch, desk, kiosk or book drop closes the loan at the first scan and records the return branch; `lending` has `catalogue` set the copy on shelf at its home branch or in transit elsewhere; a book-drop return is dated to the last day the branch was open before the scan; a scan of a copy with no open loan changes nothing and shows the copy's current state.
  - *Success:* a double scan, a stray copy and a return at another branch each behave as stated in a test.
  - *From:* ADR-4
  - *Satisfies:* return-book/R-1, return-book/R-2
- **R-5** `lending` publishes loan events (due in 3 days, overdue on day 1, 7 and 14, returned, lost), each keyed by loan id, event kind and due date, in order per loan; `notifier` delivers the reminders among them and `membership` consumes the day-14, returned and lost events. A presumed-lost loan stays overdue.
  - *Success:* a test loan produces each event once, a returned event never reaches `membership` before the same loan's day-14 event, and a returned copy lifts the suspension its day-14 event caused.
  - *From:* ADR-4
  - *Satisfies:* return-book/R-4
- **R-6** Fees are charges in `city-payment-service`, raised and cancelled by `lending` against a card number: one late fee per loan at return of 0.20 per opening day overdue, capped at 6.00, never on child or institutional cards; unpaid fees never block borrowing.
  - *Success:* test returns produce the late fees of return-book/R-3, and a checkout succeeds with `city-payment-service` down and with unpaid charges on the card.
  - *From:* ADR-4
  - *Satisfies:* return-book/R-3
- **R-7** A loan 42 days overdue becomes *presumed lost* and goes to the home branch's desk worklist; when a librarian marks the copy lost in `catalogue`, the loan becomes lost and `lending` raises a replacement charge of the copy's replacement price plus 5.00; a lost copy returned within a year turns its loan into returned, cancels the replacement charge and keeps the late fee up to the cap.
  - *Success:* a test loan moves to presumed lost on day 42 and appears on the worklist once, marking it lost raises price plus 5.00, and returning it within a year cancels that charge.
  - *From:* ADR-4
- **R-8** Damage is judged only at the desk: the librarian closes the loan, sets the copy in repair or withdrawn, and may raise a damage charge up to the copy's replacement price; damaged kiosk returns are handled the same way within 3 days.
  - *Success:* a damage charge above the replacement price is refused, and no kiosk path raises a damage charge.
  - *From:* ADR-4
- **R-9** While `membership` is unreachable, kiosks refuse checkouts and the desk may lend *unchecked* loans after checking the physical card, at most 5 per card per day; unchecked loans are re-checked when `membership` answers, and those of cards that may not borrow go to the desk worklist.
  - *Success:* as in borrow-book/R-3.
  - *From:* ADR-4
  - *Satisfies:* borrow-book/R-3
- **R-10** While `catalogue`, `notifier` or `city-payment-service` is unreachable, `lending` still records checkouts, renewals and returns, and delivers copy-state changes, events and charges from an ordered outbox, retrying until each is accepted.
  - *Success:* with each dependency stopped in turn during a test day, no checkout, renewal or return fails, and after recovery every change arrives once and in order.
  - *From:* ADR-4
- **R-11** A charge that `lending` raises in `city-payment-service` carries only the charge id and the amount, and no card number, name, title, author, barcode or branch.
  - *Success:* no charge in the payment service can be traced to a patron or a title without access to `lending`.
  - *From:* ADR-4, ADR-32
- **R-12** `lending` logs every checkout, renewal, return and loan state change with loan id, barcode and card number but no other personal data; emits metrics for checkouts, renewals and returns per branch and channel, open and overdue loans by age, unchecked loans, outbox backlog and age, and copies in transit for more than 7 days; and traces every checkout and return through `membership` and `catalogue`.
  - *Success:* any disputed loan or fee can be explained from logs alone, within the 30-day application-log retention of ADR-6.
  - *From:* ADR-4, ADR-6
- **R-13** An alert reaches Library operations when checkout or return errors exceed 5% for 5 minutes, the oldest outbox entry is older than 15 minutes, or the nightly overdue run has not finished by 06:00. The error-rate and outbox alerts go to the on-duty phone during staffed hours (07:00–19:00 on opening days) and wait for the morning check outside them; the overdue-run alert is picked up at the 07:00 morning check, which re-runs a failed run before the branches open. The alerts carry aggregates only, never a card number, barcode or title.
  - *Success:* no branch stops lending because a dependency is down, and each alert fires in a test of its condition, and no alert text in that test holds a card number, barcode or title.
  - *From:* ADR-4
- **R-14** The nightly overdue run can be re-run safely: each loan event is keyed by loan id, event kind and due date, so no reminder is sent twice, no charge is raised twice and no loan is put on the desk worklist twice.
  - *Success:* a second overdue run on the same night changes nothing, including the 42-day move to presumed lost.
  - *From:* ADR-4
- **R-15** `lending` handles about 1.2 million loans a year and 120,000 open loans, peaks of 20 checkouts and returns per second at 99.5% availability during opening hours, its own part of a checkout within 100 ms at the 95th percentile, and the nightly overdue run within 30 minutes.
  - *Success:* these hold in a load test at twice the peak.
  - *From:* ADR-4
  - *Satisfies:* borrow-book/R-2
- **R-16** The card number is erased from a returned loan 30 days after return, or, while a charge on that loan is open, on the day the charge is paid or cancelled and at the latest 180 days after return, leaving an *anonymised loan* with copy, branches, channel and checkout and return month only and no loan id; a lost or presumed-lost loan keeps its card number for 1 year after it became lost and then drops its card number and loan id as well; the *unchecked* marker and its re-check result are dropped 30 days after the re-check.
  - *Success:* test loans of each kind hold no card number one day after their date, a returned loan with an unpaid charge holds none one day after its 180th day, and no anonymised loan, returned or lost, holds a loan id.
  - *From:* ADR-6, ADR-29
  - *Satisfies:* return-book/R-5
- **R-17** `lending` runs one nightly erasure run, after the overdue run and before the nightly backup, that erases and anonymises what fell due under R-16, writes each erasure to the erasure journal (record id, rule, date, never the erased values) and removes journal entries older than 35 days; its application logs are kept 30 days.
  - *Success:* a test record past its date is erased within 3 days, and a second run on the same night leaves every record and the journal unchanged.
  - *From:* ADR-6
- **R-18** After every restore the erasure journal is replayed and the erasure run follows at once, before the desk tooling reopens.
  - *Success:* each quarterly restore test ends with the journal replayed, the run finished and no erased record back in the restored copy.
  - *From:* ADR-6
- **R-19** The erasure run writes one log line with run id, start and end time and counts per rule, no card numbers, and emits metrics for records erased per rule, records past their erasure date and not yet erased, the age of the oldest such record, run duration, when the last successful run finished and when the journal was last replayed; an alert reaches Library operations, picked up at the 07:00 morning check, when the run fails or has not finished by 06:00, when the backup starts at 05:00 while it is still going, or when a record is past its erasure date; these alerts carry counts only, never a card number or record id.
  - *Success:* the morning check can tell from metrics alone whether last night's run succeeded, and a backup forced at 05:00 during a test run raises the alert, whose text holds no card number or record id.
  - *From:* ADR-6, ADR-4
- **R-20** The erasure run handles about 4,000 erasures a night and up to 15,000 within 15 minutes, catches a missed night up without a manual step, and warns the morning check when it takes more than 10 minutes.
  - *Success:* a load test over a three-night backlog of 45,000 finishes within 15 minutes, repeated whenever an erasure rule changes.
  - *From:* ADR-6
- **R-21** At the desk a librarian sees a card's current loans only, after scanning or typing its number; returned loans still carrying the card number are shown only after "patron present" is recorded, end with the card or after 5 minutes idle, and every such look-up goes to the audit log without the loans viewed.
  - *Success:* a desk session idle for 5 minutes, or one without "patron present", shows no returned loan.
  - *From:* ADR-6
- **R-22** `lending` takes the state of a charge from a signed webhook of `city-payment-service` (HTTPS, JSON body, HMAC signature, shared secret rotated yearly) that carries only charge id, state and a timestamp: it is idempotent on charge id and state, one failing its signature is refused with 401 and counted, one for an unknown or anonymised loan is acknowledged, logged and otherwise ignored, and a card number in a payload is dropped before it is logged or stored. An *open charge* is one raised by `lending` that is not yet paid in full, cancelled by `lending` or written off by the city (reported as cancelled).
  - *Success:* a duplicate, a retried and a badly signed webhook, one for an unknown loan and one carrying a card number each behave as stated in a test, and the card number appears in no log, metric or loan record.
  - *From:* ADR-29
  - *Satisfies:* return-book/R-5
- **R-23** Every night, after the overdue run and before the erasure run, `lending` asks `city-payment-service` for the state of every open charge on a returned loan; the erasure run does not wait for it, and it can be re-run safely by hand at the morning check.
  - *Success:* a settlement whose webhook was withheld is found by the next reconciliation, a second reconciliation on the same night changes nothing, and the erasure run starts on time with a reconciliation that failed.
  - *From:* ADR-29
  - *Satisfies:* return-book/R-5
- **R-24** Once a loan is anonymised `lending` no longer raises, cancels or explains its charges; the desk explains such a charge from what `city-payment-service` shows (fee kind, amount, date, loan id), never from a title.
  - *Success:* in a test, a charge on an anonymised loan cannot be raised, cancelled or explained from `lending`, and the desk's explanation names no title.
  - *From:* ADR-29
- **R-25** `lending` logs every webhook and reconciliation result with charge id, loan id, state and signature outcome but no card number, keeping those loan ids only within the 30-day log retention; emits metrics for webhooks received, rejected and duplicate, reconciliation duration and finish time, settlements found only by reconciliation, open charges on returned loans by age and loans anonymised under the 180-day cap; and traces the webhook path to the loan update. Operations must see whether settlements arrive without reading loan data.
  - *Success:* any settled charge can be traced from webhook or reconciliation to the erasure of its card number from logs and metrics alone, within the 30-day log retention of ADR-6.
  - *From:* ADR-29
- **R-26** An alert reaches Library operations when more than 10 webhooks fail their signature within 15 minutes (on-duty phone during staffed hours, otherwise the 07:00 morning check), when the reconciliation fails or has not finished before the erasure run starts (morning check), or when more than 5% of the settlements of the last 7 days were found only by reconciliation (an operations ticket to the payment service's support desk); alerts and ticket text carry counts only, never a card number, loan id or title. At the morning check operations sees whether last night's reconciliation finished and re-runs it by hand, without reading loan data.
  - *Success:* each alert fires in a test of its condition, no alert or ticket text holds a card number, loan id or title, and a test re-run after a failed night finishes and changes nothing already settled.
  - *From:* ADR-29
- **R-27** The webhook endpoint takes about 250 webhooks a day and peaks of 5 per second at 99.5% availability during opening hours, relying on the payment service's 72-hour retries outside them; the reconciliation checks up to 5,000 open charges within 10 minutes, between the overdue run and the erasure run.
  - *Success:* a load test at twice these figures holds.
  - *From:* ADR-29
- **R-28** The boundaries of `lending` follow the specifications named in ADR-32, as ADR-79 amends them: the contracts are Contract Proposals under `drafted/contracts/<provider-id>/` with the major version inside each document, owned by the providing component (`lending` provides `lending-api` and `loan-events`, and consumes the proposals of `membership` and `catalogue`; the city payment service's published contracts are its realizations), and the loan events on the topic exchange `loan-events` over AMQP 0-9-1 with TLS; delivery is at-least-once, in order per loan by routing on loan id, consumers are idempotent on (loan id, event kind, due date), and a message is dead-lettered after 5 failed attempts.
  - *Success:* each provider's build runs a contract test that validates its specification and its example messages, and a duplicate or retried message changes nothing in a test.
  - *From:* ADR-32, ADR-79
  - *Satisfies:* return-book/R-4
- **R-29** A loan event carries the card number, loan id, event kind and due date and never the patron's name, contact details or title; a message not consumed or replayed is deleted from the broker after 7 days and the broker is not backed up.
  - *Success:* the contract test fails any example message or schema with a field outside that list, a test message left in a dead-letter queue is gone on day 8, and a replay never restores a message that the nightly erasure of ADR-6 has already anonymised.
  - *From:* ADR-32
- **R-30** The calls and handlers at the boundaries of `lending` log and measure status, latency and retries and carry a W3C traceparent (an AMQP header for events); logs hold the card number (30 days) but no name, contact details, title, payment card number, or webhook or event body; the APIs of `lending`, `membership` and `catalogue` that it calls accept only authenticated, authorised callers, and desk and kiosk sessions keep the 5-minute idle and "patron present" rules of ADR-6.
  - *Success:* a loan can be followed across `lending` and its neighbours by trace id alone, a log scan after the load test finds none of the excluded data, a call without credentials is refused and a kiosk session idle for 5 minutes is ended.
  - *From:* ADR-32
- **R-31** The webhook endpoint of R-22 checks the signature over the raw body, in constant time, before anything is parsed, rejects a failure and logs it without the body, rejects an event whose timestamp is older than 5 minutes, and accepts both the old and the new secret during a rotation.
  - *Success:* a wrong signature, a body altered after signing and a replay at 6 minutes are rejected, and a rotation test loses no webhook.
  - *From:* ADR-32
  - *Satisfies:* return-book/R-5
- **R-32** An alert reaches Library operations when a dead-letter queue holds a message for 15 minutes, a queue holds more than 1,000 messages for 15 minutes, or the synchronous error rate exceeds 5% for 10 minutes (on-duty phone during staffed hours, otherwise the 07:00 morning check); the synchronous APIs reach 99.5% availability during opening hours and about 2,000 loan events a day are published within 5 seconds at the 99th percentile.
  - *Success:* each alert fires in a test of its condition and a load test at twice these figures holds.
  - *From:* ADR-32

## Notes
- The open-reservation check of R-3 depends on the decision on #8. The channels and recipients of reminders are decided in ADR-9.
- What a renewal does while `membership` is unreachable is not decided by ADR-4 (see renew-loan).
- Rotating the webhook's shared secret yearly is a runbook item for operations; R-31 (ADR-32) requires that it loses no webhook, with the old and the new secret both accepted during an overlap.
- `lending` reads a copy's replacement price from `catalogue` (catalogue R-8) when it raises a replacement or damage charge.

## Flows

- [Borrow book](../flows/borrow-book.md): steps 1, 2, 3, 4; satisfies borrow-book/R-1, borrow-book/R-2, borrow-book/R-3
- [Renew loan](../flows/renew-loan.md): steps 2, 3; satisfies renew-loan/R-1, renew-loan/R-2
- [Return book](../flows/return-book.md): steps 1, 2, 3, 4, 6; satisfies return-book/R-1, return-book/R-2, return-book/R-3, return-book/R-4, return-book/R-5

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| Catalogue tells lending when a librarian marks a copy lost, in repair or withdrawn, so that lending turns its loan lost or closes it and raises the charge. | Catalogue | Lending | AMQP |
| The payment service tells lending through a signed webhook when a charge is paid or cancelled, carrying only charge id and state and no card number, so that lending can erase the card number from the returned loan. We build against the city's published version v3, read on 2027-01-02. | City payment service | Lending | HTTPS |
| Lending publishes the overdue day-14, returned and lost events in order per loan; membership consumes them to suspend a card and to lift the suspension once no loan is more than 14 days overdue. | Lending | Membership | AMQP |
| Lending publishes the due-in-3-days and overdue day 1, 7 and 14 events, each keyed by loan id, event kind and due date and carrying only those and the card number, and the notifier delivers them as reminders with no card number, barcode or title. | Lending | Notifier | AMQP |
| Lending raises and cancels late, replacement and damage charges carrying only charge id and amount, and never a card number, name or title. Every night lending also asks for the state of each open charge on a returned loan, by charge id, to catch what the webhook missed. We build against the city's published version v3, read on 2027-01-02. | Lending | City payment service | HTTPS |
| Lending looks up a copy by barcode at checkout, reads its replacement price for a charge, and has catalogue set the copy on loan, in transit or on shelf, through its ordered outbox. | Lending | Catalogue | HTTPS |
| Lending asks membership whether a card may borrow now at every checkout and renewal, and re-checks unchecked loans once membership answers again. | Lending | Membership | HTTPS |
| At the desk, the librarian checks out, renews and returns copies, lends unchecked loans while membership is down, records damage and works the desk worklist of presumed-lost and re-checked loans. | Librarian | Lending |  |
| At a self-service kiosk the patron checks out, renews and returns copies, and drops copies in a book drop for return at the first scan. | Patron | Lending |  |
| The portal shows a signed-in patron's open loans and renews them through the same lending operation as the desk and kiosks, also for a guardian-linked account; it never checks out. | Patron portal | Lending | HTTPS |

## Contracts

| Contract | Provider | Relationships | Realization |
|---|---|---|---|
| [catalogue-api.openapi.yaml](../../../drafted/contracts/catalogue/catalogue-api.openapi.yaml) | Catalogue | lending-uses-catalogue | *Not yet provided* |
| [copy-events.asyncapi.yaml](../../../drafted/contracts/catalogue/copy-events.asyncapi.yaml) | Catalogue | catalogue-reports-lost-copies-to-lending | *Not yet provided* |
| [lending-api.openapi.yaml](../../../drafted/contracts/lending/lending-api.openapi.yaml) | Lending | patron-portal-uses-lending | *Not yet provided* |
| [loan-events.asyncapi.yaml](../../../drafted/contracts/lending/loan-events.asyncapi.yaml) | Lending | lending-publishes-loan-events-to-membership, lending-publishes-loan-events-to-notifier | *Not yet provided* |
| [membership-api.openapi.yaml](../../../drafted/contracts/membership/membership-api.openapi.yaml) | Membership | lending-uses-membership | *Not yet provided* |
| *Published by the provider* | City payment service | lending-raises-charges-in-city-payment-service | [https://developer.city.example/payments/v3/openapi.json](https://developer.city.example/payments/v3/openapi.json) |
| *Published by the provider* | City payment service | city-payment-service-reports-charge-state-to-lending | [https://developer.city.example/payments/v3/webhooks.html](https://developer.city.example/payments/v3/webhooks.html) |

## Controls and disciplines

*None.*

## Decisions

- [ADR-3](../../../drafted/adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md): Library cards of four kinds, owned by membership, decide who may borrow
- [ADR-4](../../../drafted/adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch
- [ADR-6](../../../drafted/adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md): Patron data is kept for fixed periods and erased nightly
- [ADR-9](../../../drafted/adr/0009-reminders-reveal-no-reading-history-and-their-delivery-records-are-erased-on-fixed-periods.md): Reminders reveal no reading history and their delivery records are erased on fixed periods
- [ADR-29](../../../drafted/adr/0029-lending-learns-of-payments-by-webhook-and-nightly-check-and-a-returned-loan-keeps-its-card-number-at-most-180-days.md): Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days
- [ADR-32](../../../drafted/adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md): Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker
- [ADR-79](../../../drafted/adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md): Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4

## Owners

| Role | Owner |
|---|---|
| Engineering | @MrMatAP |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [drafted/specs/components/lending.md](../../../drafted/specs/components/lending.md) · [Contents](../../index.md)

---

*Architecture v1.1.55. Generated from the sources; do not edit.*
