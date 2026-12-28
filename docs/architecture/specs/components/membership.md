# Membership

Owns library cards: their kinds, states and eligibility. Answers whether a patron may borrow now, checks residency against the city resident register and applies its nightly move-out file.

[![Membership](../../diagrams/element-membership.svg)](../../diagrams/element-membership.png)

# Membership

Owns library cards: their kinds (resident, commuter, child, institutional), their states (active, suspended, expired,
closed) and the eligibility rules that follow from them. `lending` asks it whether a patron may borrow now and never
decides eligibility itself.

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

## Flows

*Takes part in no flow yet.*

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| At the desk, the librarian issues and renews library cards for patrons, records commuter proof and suspends cards or lifts suspensions by hand. | Librarian | Membership |  |
| Membership queries the register at sign-up, at renewal and on a child card's 16th birthday, and consumes its nightly move-out file. | Membership | City resident register |  |

## Controls and disciplines

*None.*

## Decisions

- [ADR-3](../../../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md): Library cards of four kinds, owned by membership, decide who may borrow
- [ADR-6](../../../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md): Patron data is kept for fixed periods and erased nightly

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [docs/specs/components/membership.md](../../../specs/components/membership.md) · [Contents](../../index.md)

---

*Architecture v1.0.5. Generated from the sources; do not edit.*
