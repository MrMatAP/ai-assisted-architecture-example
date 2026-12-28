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

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [docs/specs/components/membership.md](../../../specs/components/membership.md) · [Contents](../../index.md)

---

*Architecture v1.0.3. Generated from the sources; do not edit.*
