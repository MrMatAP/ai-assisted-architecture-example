# Membership

Owns library cards: their kinds, states and eligibility. Answers whether a patron may borrow now, checks residency against the city resident register and applies its nightly move-out file. Holds card links to city identities, guardian-linked accounts with salted PIN hashes and failed link attempts, and sends the notice of every new card link.

[![Membership](../../diagrams/element-membership.svg)](../../diagrams/element-membership.png)

# Membership

Owns library cards: their kinds (resident, commuter, child, institutional), their states (active, suspended, expired,
closed) and the eligibility rules that follow from them. `lending` asks it whether a patron may borrow now and never
decides eligibility itself. It also decides who reaches a card in `patron-portal`: it holds card links to city
identities, guardian-linked accounts for children and the failed link attempts, and sends the notice of every new card
link.

## User stories

- As a patron, I want to get a library card at the desk by showing that I live, work or study in the city, so that I
  can borrow books. *From:* #3
- As a guardian, I want to co-sign my child's card, so that my child can borrow books under my responsibility.
  *From:* #3
- As a librarian, I want to suspend or lift a suspension with a recorded reason, so that I can handle exceptions the
  rules do not foresee. *From:* #3
- As a responsible teacher, I want my school to hold an institutional card, so that my class can borrow sets of
  books. *From:* #3
- As a patron who moved out of the city but still works there, I want to turn my resident card into a commuter card,
  so that I keep borrowing without a new sign-up. *From:* #3
- As an operations engineer, I want erasure runs I can re-run safely and see on a dashboard, so that late erasures and
  backups that did not wait for them are caught at the morning check. *From:* #6
- As a librarian, I want to sign in to the desk tooling with my staff account, so that my access ends when I leave the
  library. *From:* #7

## Requirements

1. `membership` matches each move-out file against active resident cards, keeps nothing of entries that match no
   card, keeps of a match only "left the register on <date>" until the card becomes a commuter card or closes, and
   deletes the file within 7 days of receipt. Success when, 8 days after any run, no record of a non-patron from the
   file exists anywhere in `membership` or its logs. *From:* ADR-3
2. For a register check `membership` stores only the result and its date, never the address or other register
   fields; for commuter proof it records only the kind of proof (employment or enrolment), its expiry date and the
   librarian who checked it, never a copy or scan of the document. Each record is kept only until the next renewal
   replaces it or the card closes. Success when no card record shows an address or an image of a document, and no
   card shows more than one register result or commuter proof. *From:* ADR-3
3. `membership` logs every state change with cause, actor and card number but no other personal data, emits metrics
   for active cards by kind, suspensions, register-check failures and the age of the last move-out file, and traces
   every eligibility check. Success when each state change can be traced to its cause from logs alone. *From:* ADR-3
4. An alert reaches Library operations when the move-out file is more than 36 hours old, picked up at the morning
   check if it fires outside staffed hours (07:00–19:00 on opening days); an alert goes to the on-duty phone when
   register checks fail for more than 15 minutes during opening hours. During a register outage the desk issues
   provisional resident cards valid for 30 days. Success when no new resident is turned away because of a register
   outage. *From:* ADR-3
5. `membership` serves about 60,000 cards and peaks of 20 eligibility checks per second at 99.5% availability during
   opening hours, answering at the 95th percentile within 300 ms. Success when these hold in a load test at twice the
   peak. *From:* ADR-3
6. `membership` runs one nightly erasure run, after the overdue run and before the nightly backup, that erases what
   fell due under ADR-6 points 4 to 8 and 10 (closed-card data, state history, register-check result and commuter
   proof, guardian and card links, guardian-linked accounts, suspension notes), writes each erasure to the erasure
   journal and removes journal entries older than 35 days. Its application logs are kept 30 days, so requirement 3
   holds within that time. Success when a test record past its date is erased within 3 days and a second run on the
   same night leaves every record and the journal unchanged. *From:* ADR-6
7. After every restore the erasure journal is replayed and the erasure run follows at once, before the desk tooling
   reopens. Success when each quarterly restore test, running this whole procedure, ends with the journal replayed,
   the run finished and no erased record back in the restored copy. *From:* ADR-6
8. The erasure run writes one log line with run id, start and end time and counts per rule, no card numbers, and emits
   metrics for records erased per rule, records past their erasure date and not yet erased, the age of the oldest such
   record, run duration, when the last successful run finished and when the journal was last replayed. Success when
   the morning check can tell from metrics alone whether last night's run succeeded. *From:* ADR-6
9. An alert reaches Library operations when the erasure run fails or has not finished by 06:00, when the nightly
   backup starts at 05:00 while it is still going, or when a record is past its erasure date; at 3 days past or after
   two failed runs in a row Library operations tells the privacy expert the same day. Success when a backup forced at
   05:00 while a test run is still going raises the alert, and a test record held 3 days past its date produces a
   notice to the privacy expert the same day. *From:* ADR-6
10. The erasure run handles about 4,000 erasures a night and up to 15,000 within 15 minutes, catches a missed night up
    without a manual step, and warns the morning check when it takes more than 10 minutes. Success when a load test
    over a three-night backlog of 45,000 finishes within 15 minutes, repeated whenever an erasure rule changes.
    *From:* ADR-6
11. `membership` holds at most one card link per city identity and per card. Success when a second link for the same
    identity or the same card is refused in a test. *From:* ADR-7
12. `membership` stores a guardian-linked account's PIN only as a salted hash and locks the account for 15 minutes after
    five wrong PINs; only the guardian or the desk resets the PIN. Success when no stored record or log holds a PIN in
    clear and a sixth PIN within the lock is refused in a test. *From:* ADR-7
13. `membership` records each failed link attempt with the keyed hash of the card number and of the subject identifier
    only, never the date of birth entered, refuses a link after 5 failures within 24 hours per city identity or per
    card, and erases each attempt record 24 hours after the attempt or when the card is linked at the desk, whichever
    comes first, as it falls due rather than in the nightly erasure run. Success when a sixth attempt within 24 hours
    is refused in a test and a test attempt record is gone 24 hours after the attempt. *From:* ADR-7
14. `membership` consumes the overdue day-14, returned and lost events that `lending` publishes, keeps a card suspended
    while any of its loans is more than 14 days overdue, and lifts the suspension once none is and no other cause holds;
    a presumed-lost loan still counts as overdue. `membership` alone decides the card state. Success when a test card
    suspended by a day-14 event is active again right after its only overdue copy is returned or marked lost, without a
    desk visit. *From:* ADR-4
15. `membership` owns the flag that opts a card out of the "due in 3 days" reminder only, and the recipient, channel
    and address or postal address of each card's reminders; it gives them to `notifier` at send time and erases the
    flag with the card. Success when a test card that opted out has its flag gone with the card within the erasure
    run of ADR-6 and a test request from `notifier` for a child card answers with the guardian's address, never a
    child's. *From:* ADR-9

## Flows

- [Borrow book](../flows/borrow-book.md): steps 2
- [Patron sign-in](../flows/patron-sign-in.md): steps 3
- [Renew loan](../flows/renew-loan.md): steps 3
- [Return book](../flows/return-book.md): steps 3

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| Lending publishes the overdue day-14, returned and lost events in order per loan; membership consumes them to suspend a card and to lift the suspension once no loan is more than 14 days overdue. | Lending | Membership | AMQP |
| Lending asks membership whether a card may borrow now at every checkout and renewal, and re-checks unchecked loans once membership answers again. | Lending | Membership | HTTPS |
| At the desk, the librarian issues and renews library cards for patrons, records commuter proof and suspends cards or lifts suspensions by hand. | Librarian | Membership |  |
| Membership queries the register at sign-up, at renewal and on a child card's 16th birthday, and consumes its nightly move-out file. | Membership | City resident register |  |
| The desk tooling signs librarians in with OpenID Connect against the staff directory and takes their role from directory groups. | Membership | Library staff directory | HTTPS |
| At send time notifier asks membership for the recipient of a card's reminder (the guardian of a child card, the responsible teacher of an institutional card), the channel, the address or postal address and the due-in-3-days opt-out flag. It holds the answer only in the outbound message until it is accepted. | Notifier | Membership | HTTPS |
| The portal resolves a signed-in city identity to its card link and to the cards that name it as guardian or responsible teacher, creates card links, and checks guardian-linked accounts and their PINs. | Patron portal | Membership | HTTPS |

## Contracts

| Contract | Provider | Relationships | Realization |
|---|---|---|---|
| [loan-events.asyncapi.yaml](../../../drafted/contracts/lending/loan-events.asyncapi.yaml) | Lending | lending-publishes-loan-events-to-membership | *Not yet provided* |
| [membership-api.openapi.yaml](../../../drafted/contracts/membership/membership-api.openapi.yaml) | Membership | lending-uses-membership, notifier-uses-membership | *Not yet provided* |

## Controls and disciplines

*None.*

## Decisions

- [ADR-3](../../../drafted/adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md): Library cards of four kinds, owned by membership, decide who may borrow
- [ADR-4](../../../drafted/adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch
- [ADR-6](../../../drafted/adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md): Patron data is kept for fixed periods and erased nightly
- [ADR-7](../../../drafted/adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md): Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory
- [ADR-9](../../../drafted/adr/0009-reminders-reveal-no-reading-history-and-their-delivery-records-are-erased-on-fixed-periods.md): Reminders reveal no reading history and their delivery records are erased on fixed periods
- [ADR-32](../../../drafted/adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md): Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker
- [ADR-79](../../../drafted/adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md): Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [drafted/specs/components/membership.md](../../../drafted/specs/components/membership.md) · [Contents](../../index.md)

---

*Architecture v1.1.55. Generated from the sources; do not edit.*
