# 10. Quality Requirements

<!-- arc42 §10 Quality Requirements: Quality requirements as scenarios. Flow budgets follow from the flow specs. -->

# Quality requirements

This page is for library staff, engineers, testers and the city's privacy and operations people. After reading it, you
know the quality targets `membership`, `catalogue`, `lending` and `patron-portal` must meet and how each is shown to
hold, including the targets for the interfaces of `lending` and the loan events on the city's broker.

## Overview

| **Quality** | **Target** | **Shown To Hold When** |
| --- | --- | --- |
| Retention | Move-out file deleted within 7 days | 8 days after any run, no non-patron from the file remains |
| Data minimisation | Outcome of a check only, never the evidence | No card record shows an address or a document image |
| Observability | Every state change logged with its cause | Each state change is traced to its cause from logs alone |
| Alerting | Alert on a move-out file over 36 hours old or 15 minutes of register failures | No new resident is turned away by a register outage |
| Capacity | 20 checks per second, 95% within 300 milliseconds (ms), 99.5% available | Targets hold in a load test at twice the peak |
| Copy lookup | 95% of lookups by barcode within 200 ms at peak | Target holds in a load test at twice the peak |
| Catalogue capacity | About 400,000 titles and 650,000 copies, 20 copy state changes per second, 99.5% available | Targets hold in a load test at twice the peak |
| Import resilience | Each nightly import applies completely or not at all | A failed import never blocks a checkout or a return |
| Import alerting | Alert on an import over 36 hours old or one flagging over 1% of titles | Library operations learns of a quiet or disruptive union catalogue |
| Copy history | Every copy state change logged with barcode, cause and actor | A copy's state history is reconstructed from logs alone, within the 30 days logs are kept |
| Copy history privacy | No card number, patron id, name or loan id in `catalogue`'s logs, traces or metrics; the patron is never the actor | A test checkout and return with a known card number leaves no trace of it or of any patron id in `catalogue` |
| Restorability | No restore brings erased data back | Each quarterly restore test ends with no erased record in the restored copy |
| Erasure health | Last night's erasure runs judged from metrics alone | The morning check tells from metrics alone whether the runs succeeded |
| Late erasure | Caught at the morning check, escalated at 3 days | A test record past its date is erased within 3 days |
| Erasure capacity | 15,000 erasures within 15 minutes | A three-night backlog of 45,000 finishes within 15 minutes |
| Desk access | Reading history only with the patron present | An idle or unconfirmed session shows no returned loan |
| Loan capacity | About 1.2 million loans a year and 120,000 open loans, 20 checkouts and returns per second, 99.5% available | Targets hold in a load test at twice the peak |
| Checkout time | 95% of `lending`'s own part of a checkout within 100 ms, and of whole desk checkouts within 600 ms | Targets hold in a load test at twice the peak |
| Lending resilience | Checkouts, renewals and returns go on while `catalogue`, `notifier` or the city payment service is down; the desk lends unchecked loans while `membership` is down | No branch stops lending because a dependency is down |
| Lending alerting | Alert on over 5% checkout or return errors for 5 minutes, an outbox entry over 15 minutes old, or an overdue run unfinished at 06:00 | Each alert fires in a test of its condition, and no alert text in that test holds a card number, barcode or title |
| Overdue run | Finishes within 30 minutes and can be re-run safely | A second overdue run on the same night changes nothing |
| Charge privacy | A charge carries the charge id and the amount only, never a card number, name or title | No charge can be traced to a title without access to `lending` |
| Anonymised loans | An anonymised loan keeps no loan id, returned or lost | A test anonymised loan, returned and lost, holds no loan id |
| Card-number cap | A returned loan holds no card number beyond 180 days after return | A test returned loan with an unpaid charge holds none one day after its 180th day |
| Payment privacy | Neither webhook nor reconciliation response carries a card number, and `lending` drops one that arrives | A test webhook carrying a card number leaves no trace of it in logs, metrics or the loan store |
| Settlement observability | Every webhook and reconciliation result logged without a card number, with metrics and a trace | A settled charge is traced from webhook or reconciliation to the erasure of its card number from logs and metrics alone, within the 30 days logs are kept |
| Payment alerting | Alert on over 10 failed signatures in 15 minutes, a failed or unfinished reconciliation, or over 5% of settlements found only by reconciliation | Each alert fires in a test of its condition, and no alert or ticket text holds a card number, loan id or title |
| Webhook and reconciliation capacity | About 250 webhooks a day, peaks of 5 per second at 99.5% availability; up to 5,000 open charges reconciled within 10 minutes | Targets hold in a load test at twice these figures |
| Interface contracts | Every boundary of `lending` names a protocol and a specification; each provider's build runs a contract test | A contract test validates each specification and its example messages, and a duplicate or retried message changes nothing |
| Event privacy | A loan event holds card number, loan id, event kind and due date only | The contract test fails any example message or schema with another field |
| Broker retention | An unconsumed or unreplayed message is deleted after 7 days; the broker is not backed up | A test message left in a dead-letter queue is gone on day 8, and a replay never restores an anonymised record |
| Interface observability | Every call and handler logged, measured and traced; no name, contact, title, payment card number or body in logs | A loan is followed by trace id alone, and a log scan after the load test finds none of the excluded data |
| Interface alerting | Alert on a dead letter held 15 minutes, a queue over 1,000 messages for 15 minutes, or over 5% synchronous errors for 10 minutes | Each alert fires in a test of its condition |
| Interface capacity | Synchronous APIs 99.5% available in opening hours; about 2,000 loan events a day published within 5 seconds at the 99th percentile | Targets hold in a load test at twice these figures |
| Webhook authenticity | Signature checked over the raw body, in constant time, before parsing; timestamp older than 5 minutes refused | A wrong signature, an altered body and a replay at 6 minutes are rejected, and a rotation test loses no webhook |
| Certificates and runbooks | Every certificate has an owner and a 30-day expiry alert; every queue has a replay runbook entry | A certificate set to expire in 29 days raises the alert, and every queue has an entry before hand-off |
| Loan observability | Every checkout, renewal, return and loan state change logged with loan id, barcode and card number, and no other personal data | Any disputed loan or fee is explained from logs alone, within the 30 days logs are kept |
| Card-link security | No sixth failed link attempt in 24 hours; a notice for every new link within 5 minutes | A sixth wrong attempt is refused in a test and every new link sends a notice |
| Guardian view | Open loans and fees of co-signed child cards only | No returned loan and nothing of any adult card is shown |
| Child view | Open loans and fees of the child's own card only | A guardian-linked sign-in shows no returned loan |
| Who reaches a card | One card link per identity and per card; PINs hashed and locked after five wrong tries; attempt records gone after 24 hours | A second link and a sixth PIN in the lock are refused in a test, no PIN is stored in clear, and a test attempt record is gone after 24 hours |
| Sign-in observability | Every disputed sign-in or link explained without personal data | Explained from logs alone; a log sample of every event type holds no personal data in clear |
| Provider outage | Banner up automatically when the city identity provider fails | Banner up within 10 minutes of an outage, at any hour the portal is available |
| Sign-in capacity | 5 sign-ins per second, the library's part 95% within 1 second, 99.5% available 07:00–23:00 | Targets hold in a load test at twice the peak |

## Quality scenarios

### Retention of the move-out file

- **Scenario:** The nightly move-out file arrives, listing every resident who left the city
- **Response:** `membership` matches it against active resident cards, keeps nothing of entries that match no card,
  keeps of a match only "left the register on <date>" until the card becomes a commuter card or closes, and deletes
  the file within 7 days of receipt
- **Measure:** 8 days after any run, no record of a non-patron from the file exists anywhere in `membership` or its
  logs
- **Why:** Most people in the file are not patrons

### Data minimisation

- **Scenario:** A resident is checked against the register, or a librarian checks a commuter's proof
- **Response:** For a register check, `membership` stores only the result and its date. For commuter proof, it stores
  only the kind (employment or enrolment), the expiry date and who checked it. Each record is kept until the next
  renewal replaces it or the card closes.
- **Measure:** No card record shows an address or an image of a document, and no card shows more than one register
  result or commuter proof
- **Why:** Proving eligibility needs the outcome of a check, not the evidence behind it

### Observability

- **Scenario:** A patron disputes a block on their card
- **Response:** `membership` has logged every state change with cause, actor and card number but no other personal
  data, emits metrics for active cards by kind, suspensions, register-check failures and the age of the last move-out
  file, and traces every eligibility check
- **Measure:** Each state change can be traced to its cause from logs alone, within the 30 days application logs are
  kept under point 13 of architecture decision record (ADR) 6
- **Why:** Operations needs to explain any block a patron disputes

### Alerting without night on-call

Library operations has no night on-call, so an alert outside staffed hours (07:00–19:00 on opening days) waits for the
morning check unless the desk is open.

#### A stale move-out file

- **Scenario:** The move-out file is more than 36 hours old
- **Response:** An alert reaches Library operations, picked up at the morning check if it fires outside staffed hours
  (07:00–19:00 on opening days)
- **Why:** Library operations has no night on-call, so the alert waits for the morning unless the desk is open

#### Failing register checks

- **Scenario:** Register checks fail for more than 15 minutes during opening hours
- **Response:** An alert goes to the on-duty phone, and while the register is down the desk issues provisional
  resident cards valid for 30 days
- **Measure:** No new resident is turned away because of a register outage
- **Why:** The city resident register is outside the library's control

#### Checkouts or returns fail

- **Scenario:** More than 5% of checkouts or returns fail for 5 minutes
- **Response:** An alert reaches Library operations. The alert goes to the on-duty phone during staffed hours
  (07:00–19:00 on opening days) and waits for the morning check outside them. It carries aggregates only, no card
  number, barcode or title.
- **Measure:** The alert fires in a test of its condition, and its text holds no card number, barcode or title
- **Why:** No branch may stop lending, and operations has no night on-call, so the alert waits for the morning unless
  the desk is open

#### A dependency is down and the outbox grows

- **Scenario:** `catalogue`, `notifier` or the city payment service is unreachable, and the oldest entry in `lending`'s
  ordered outbox is older than 15 minutes
- **Response:** Checkouts, renewals and returns go on, and the waiting changes are retried until each is accepted. An
  alert reaches Library operations. The alert goes to the on-duty phone during staffed hours (07:00–19:00 on opening
  days) and waits for the morning check outside them. It carries aggregates only, no card number, barcode or title.
- **Measure:** With each dependency stopped in turn during a test day, no checkout, renewal or return fails, and after
  recovery every change arrives once and in order; the alert fires in a test of its condition, and its text holds no
  card number, barcode or title
- **Why:** The copy is in hand, so the loan record is the truth and the others catch up

#### Membership is down

- **Scenario:** `membership` cannot answer whether a card may borrow
- **Response:** Kiosks refuse checkouts, and the desk switches to *unchecked* loans after checking the physical card,
  at most 5 per card per day. When `membership` answers again, `lending` re-checks the unchecked loans and puts those
  of cards that may not borrow on the desk worklist.
- **Measure:** With `membership` down in a test, the desk lends 5 unchecked loans on one card and refuses the sixth
  that day, a kiosk refuses, and after recovery a suspended test card's unchecked loans appear on the worklist. No
  branch stops lending because a dependency is down.
- **Why:** A membership outage must not close the desk, nor let a stolen card empty a branch

#### The overdue run has not finished by 06:00

- **Scenario:** The nightly overdue run has failed, or is still going at 06:00
- **Response:** An alert reaches Library operations and is picked up at the 07:00 morning check, which re-runs a failed
  run before the branches open
- **Measure:** A second overdue run on the same night changes nothing: no reminder is sent twice, no charge is raised
  twice, and the 42-day move to *presumed lost* happens once, so no loan is on the desk worklist twice
- **Why:** Operations has no night on-call, so the morning check must be able to repeat a run without harm. Paging a
  night on-call was rejected, because a re-run at 07:00 still finishes before the branches open.

#### Payment webhooks or the reconciliation go wrong

- **Scenario:** More than 10 webhooks fail their signature within 15 minutes, the nightly reconciliation fails or has
  not finished before the erasure run starts, or more than 5% of the settlements of the last 7 days were found only by
  reconciliation
- **Response:** An alert reaches Library operations. A failed-signature alert goes to the on-duty phone during staffed
  hours and otherwise waits for the 07:00 morning check. A failed or unfinished reconciliation waits for the morning
  check, which re-runs it by hand. Too many settlements found only by reconciliation open an operations ticket with the
  payment service's support desk. Alert and ticket text carry counts only.
- **Measure:** Each alert fires in a test of its condition, no alert or ticket text holds a card number, loan id or
  title, and a test re-run after a failed night finishes and changes nothing already settled
- **Why:** Operations has no night on-call. A 7-day window keeps one quiet night from raising noise.

#### A loan event gets stuck

- **Scenario:** A consumer of loan events fails, so that a message is dead-lettered after 5 attempts, a queue holds more
  than 1,000 messages for 15 minutes, or more than 5% of synchronous calls fail for 10 minutes
- **Response:** An alert reaches Library operations: the on-duty phone during staffed hours (07:00–19:00 on opening
  days) and the 07:00 morning check otherwise. Once the owner of the consumer has fixed the cause, Operations replays the
  dead letters by the runbook entry of that queue.
- **Measure:** Each alert fires in a test of its condition, and the alerts read the broker's queue depth and
  dead-letter counts. A message that waits longer than 7 days is gone and cannot be replayed. Every queue has a runbook
  entry for replaying its dead-letter queue before hand-off (ADR-32, point 21).
- **Why:** A stuck loan event should be found before a patron notices. The broker belongs to the city, so the
  broker's figures reach the library's monitoring only when the city grants access; see
  [Risks and technical debt](11-risks-and-technical-debt.md#the-broker-belongs-to-the-city).

An outage of the city identity provider raises its own alert, which turns the portal banner on without anyone turning
it on by hand; see
[Patrons learn of a provider outage from the library](#patrons-learn-of-a-provider-outage-from-the-library).

### Capacity and response time

- **Scenario:** At peak, patrons borrow at the desk and at kiosks and renew in every channel, causing 20 eligibility
  checks per second
- **Response:** `membership` serves about 60,000 cards, is available 99.5% of opening hours and answers 95% of
  eligibility checks within 300 ms
- **Measure:** These targets hold in a load test at twice the peak, 40 checks per second
- **Why:** Every checkout and every renewal waits on this check

### A checkout at the desk feels instant

- **Scenario:** A librarian scans a card and a copy's barcode at the desk during a busy hour
- **Response:** `membership` answers the eligibility check within 300 ms, `catalogue` answers the copy lookup by
  barcode within 200 ms, and `lending` does its own part within 100 ms
- **Measure:** At the 95th percentile, `lending`'s own part takes at most 100 ms and the whole desk checkout at most
  600 ms, at peaks of 20 checkouts and returns per second; 95% of copy lookups answer within 200 ms. These hold in a
  load test at twice the peak.
- **Why:** Checkout calls `membership` and `catalogue` one after the other, so each call has to be fast for the desk to
  feel instant

### Lending carries the loans at peak load

- **Scenario:** A busy year at all branches, with checkouts and returns at their peak rate
- **Response:** `lending` handles about 1.2 million loans a year and 120,000 open loans, takes peaks of 20 checkouts
  and returns per second, is available 99.5% of opening hours, and finishes the nightly overdue run within 30 minutes
- **Measure:** These targets hold in a load test at twice the peak
- **Why:** The overdue run comes first in the night, before the erasure runs and the backup, so it must keep to its
  30 minutes

### The catalogue carries the whole collection at peak load

- **Scenario:** Checkouts, returns and librarians change copy states at the peak rate
- **Response:** `catalogue` holds the whole collection of all 6 branches, about 400,000 titles and 650,000 copies,
  takes 20 copy state changes per second and is available 99.5% of opening hours
- **Measure:** These targets hold in a load test at twice the peak
- **Why:** Every checkout and return changes a copy's state in `catalogue`

### A nightly import fails

- **Scenario:** The import from the regional union catalogue stops halfway through a night's run
- **Response:** Because each run applies completely or not at all, the titles from the previous successful import stay
  in place, and checkouts and returns go on as normal
- **Measure:** A failed import never blocks a checkout or a return
- **Why:** The union catalogue is outside the library's control

### The union catalogue goes quiet or changes a lot at once

- **Scenario:** The last successful import is more than 36 hours old, or a single import flags more than 1% of titles
  for a librarian
- **Response:** An alert reaches Library operations, picked up at the morning check if it fires outside staffed hours
  (07:00–19:00 on opening days); see [Alerting without night on-call](#alerting-without-night-on-call)
- **Why:** The union catalogue is outside the library's control, and a mass change needs a librarian's attention

### A librarian asks where a copy went

- **Scenario:** A copy is missing from the shelf, and a librarian or operations wants to know what happened to it
- **Response:** `catalogue` has logged every copy state change with barcode, cause and actor, and traced every state
  change that `lending` requested. It also reports copies per state and branch, import duration, records added,
  changed and flagged per import, and the age of the last successful import.
- **Measure:** The state history of any copy can be reconstructed from the logs alone, within the 30 days application
  logs are kept (ADR-6)
- **Why:** Librarians and operations must be able to explain where a copy went

### A copy's history does not reveal who borrowed it

- **Scenario:** A patron borrows and returns a copy, at the desk or at a self-service kiosk
- **Response:** `catalogue` records the change with `lending` as the actor, with the staff account when it happens at
  the desk, and its logs, traces and metrics carry no card number, patron id, name or loan id
- **Measure:** A test checkout and return with a known card number leaves no trace of that card number, or of any
  patron id, in `catalogue`'s logs, traces, metric labels or stored data
- **Why:** Librarians and operations must be able to explain where a copy went without `catalogue` learning who
  borrowed it

### A disputed loan or fee is explained from the logs

- **Scenario:** A patron asks the desk "why was I charged?", or a librarian asks "where is this copy?"
- **Response:** `lending` has logged every checkout, renewal, return and loan state change with loan id, barcode and
  card number but no other personal data, emits metrics for checkouts, renewals and returns per branch and channel,
  open and overdue loans by age, unchecked loans, outbox backlog and age, and copies in transit for more than 7 days,
  and has traced every checkout and return through `membership` and `catalogue`
- **Measure:** Any disputed loan or fee can be explained from logs alone, within the 30 days application logs are kept
  (ADR-6)
- **Why:** Desk staff and operations must be able to answer both questions

### A charge does not reveal what a resident reads

- **Scenario:** `lending` raises a late, replacement or damage charge in the city payment service
- **Response:** The charge carries only the charge id and the amount, and never a card number, name or title
- **Measure:** No charge in the payment service can be traced to a title without access to `lending`
- **Why:** The payment service belongs to the city and must not learn what a resident reads

### A settled charge frees the card number, and no unpaid one keeps it for ever

- **Scenario:** A patron pays or the city cancels a charge on a returned loan, or the charge stays unpaid
- **Response:** The webhook, or failing that the nightly reconciliation, tells `lending`, which erases the card number
  that day. A returned loan is anonymised at the latest 180 days after return whatever its charge, and an anonymised
  loan, returned or lost, keeps no loan id.
- **Measure:** A test returned loan with an unpaid charge holds no card number one day after its 180th day, and a test
  anonymised loan, returned and lost, holds no loan id (ADR-29, points 5 and 6)
- **Why:** An unpaid fee must not turn into a permanent reading history, and a kept loan id would join the charge back
  to a copy

### Settlements are visible without loan data

- **Scenario:** Operations wants to know whether payments reach `lending`
- **Response:** `lending` logs every webhook and reconciliation result with charge id, loan id, state and signature
  outcome but no card number, emits metrics for webhooks received, rejected and duplicate, reconciliation duration and
  finish time, settlements found only by reconciliation, open charges on returned loans by age and loans anonymised under
  the 180-day cap, and traces the webhook path to the loan update. A card number in a payload is dropped before it is
  logged or stored.
- **Measure:** A settled charge is traced from webhook or reconciliation to the erasure of its card number from logs and
  metrics alone, within the 30 days logs are kept, and a test webhook carrying a card number leaves no trace of it
  (ADR-29, points 8 and 9)
- **Why:** Operations must see whether settlements arrive without reading loan data

### Loan events keep patron data out of the broker

- **Scenario:** `lending` publishes loan events that queue at the broker, fail and wait in a dead-letter queue, and
  are replayed after a fix
- **Response:** Each event carries the card number, loan id, event kind and due date, and never the patron's name,
  contact details or title. The broker deletes a message not consumed or replayed after 7 days, and is not backed up.
  Logs never hold an event body.
- **Measure:** The contract test fails any example message or schema with another field, a test message left in a
  dead-letter queue is gone on day 8, a replay never restores a message that the nightly erasure has already
  anonymised, and a log scan after the load test finds no name, contact, title, payment card number, or webhook or event
  body (ADR-32, points 14, 15 and 17)
- **Why:** What the library erased must stay erased, and queues and dead letters would otherwise outlive the 30 days
  of logs and 35 days of backups

### A forged or replayed webhook is refused

- **Scenario:** Someone sends the webhook endpoint a wrong signature, a body altered after signing, or a recorded
  webhook sent again later
- **Response:** `lending` checks the signature over the raw body, in constant time, before it parses anything, refuses
  the call and logs it without the body, and refuses an event whose timestamp is older than 5 minutes.
- **Measure:** A wrong signature, an altered body and a replay at 6 minutes are all rejected in a test, and a secret
  rotation with an overlap of old and new loses no webhook (ADR-32, points 16 and 20)
- **Why:** The webhook decides when a card number is erased, so it must not be forged or replayed

### The webhook and the reconciliation fit their window

- **Scenario:** About 250 webhooks arrive a day, with peaks of 5 per second, and the reconciliation runs between the
  overdue run and the erasure run
- **Response:** The endpoint is available 99.5% of opening hours and relies on the payment service's 72-hour retries
  outside them. The reconciliation checks up to 5,000 open charges within 10 minutes.
- **Measure:** These hold in a load test at twice these figures (ADR-29, point 11)
- **Why:** The work must fit between the overdue run and the erasure run

> **Learn more**
> The `membership` scenarios are requirements 12 to 16 of ADR-3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> also listed in the [membership component specification](../specs/components/membership.md). The `catalogue`
> scenarios come from ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> and appear as requirements R-4 to R-6 in the [catalogue component specification](../specs/components/catalogue.md).
> The `lending` scenarios are requirements 22 to 25 of ADR-4,
> [Lending owns loans, lent for 21 days and returned at any branch](../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md),
> and appear as requirements R-9 to R-15 in the [lending component specification](../specs/components/lending.md) and
> in the flow specification [borrow-book](../specs/flows/borrow-book.md). The payment scenarios are requirements R-22
> to R-27 of the same specification and come from ADR-29,
> [Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days](../adr/0029-lending-learns-of-payments-by-webhook-and-nightly-check-and-a-returned-loan-keeps-its-card-number-at-most-180-days.md);
> R-16 and the flow specification [return-book](../specs/flows/return-book.md) hold the card-number cap. The interface
> scenarios are requirements R-28 to R-32 of the same specification and come from ADR-32,
> [Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker](../adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md).

## Sign-in

These scenarios test how patrons sign in to `patron-portal`, described in
[Crosscutting concepts: Authentication and identity](08-crosscutting-concepts.md#authentication-and-identity).
`patron-sign-in` is the patron sign-in flow, shown step by step in
[Runtime view: Patron sign-in](06-runtime-view.md#patron-sign-in). The scenarios come from ADR-7, points 17 to 23.
A card link is the pairing of a city identity with one library card; a link notice is the e-mail sent to the card's
address whenever a new card link is made.

### Linking someone else's card is neither guessable nor silent

- **Scenario:** Someone tries card numbers and dates of birth at the first sign-in, or links a card
- **Response:** `patron-sign-in` refuses a sixth failed link attempt within 24 hours, per city identity or per card,
  after which the card links only at the desk. Every new card link sends a link notice to the e-mail address on the
  card within 5 minutes.
- **Measure:** A sixth wrong attempt within 24 hours is refused in a test, and the patron receives a notice for every
  new link (ADR-7, point 17)
- **Why:** Card numbers and birth dates are easy to come by, and a wrong link exposes a patron's reading history

### A guardian sees only what they are liable for

- **Scenario:** A guardian signs in to `patron-portal`
- **Response:** The portal shows only the open loans and fees of the child cards the guardian co-signs
- **Measure:** It shows no returned loan and nothing of any adult card, including a former child card after its 16th
  birthday (ADR-7, point 18)
- **Why:** The guardian needs what they answer for, not the child's reading history

### A child's own sign-in shows no reading history

- **Scenario:** A child signs in to `patron-portal` with their guardian-linked account
- **Response:** The portal shows only the open loans and open fees of the child's card
- **Measure:** It shows no returned loan, in a test with a child card that has returned loans (ADR-7, point 22)
- **Why:** The guardian can reset the PIN at any time, so the child account must not become a way round the guardian
  view

### Membership enforces who reaches a card

- **Scenario:** Someone tries to link a second card to their city identity, links a card that is already linked,
  guesses a child's PIN, or leaves failed link attempts behind
- **Response:** `membership` holds at most one card link per city identity and per card, stores PINs only as a salted
  hash, locks a guardian-linked account for 15 minutes after five wrong PINs, and erases each failed attempt record 24
  hours after the attempt or when the card is linked at the desk
- **Measure:** A second link for the same identity or card and a sixth PIN within the lock are refused in a test, no
  stored record holds a PIN in clear, and a test attempt record is gone 24 hours after the attempt (ADR-7, point 23)
- **Why:** `membership` holds what decides who reaches a card, so its rules must be testable where they live

### A failed sign-in is explained without personal data

- **Scenario:** A patron asks why they cannot sign in, or disputes a sign-in or a card link
- **Response:** `patron-portal` has logged every sign-in, failure, card link, refused link attempt, lock and link
  notice with a keyed hash of the subject identifier and of the card number, and none of the fields listed in
  [Logging and observability without personal data](08-crosscutting-concepts.md#logging-and-observability-without-personal-data);
  it emits metrics for sign-ins, failures by cause, refused link attempts, provider latency and locked accounts, and
  traces each sign-in through to `membership`
- **Measure:** Any disputed sign-in or link can be explained from the logs alone, within the 30 days application logs
  are kept, and a log sample of every event type holds none of the excluded fields, checked in the test suite (ADR-7,
  point 19; ADR-6, point 13)
- **Why:** Operations must answer "why can't I sign in" without seeing personal data

### Patrons learn of a provider outage from the library

- **Scenario:** More than 20% of sign-ins fail for 5 minutes, or the city identity provider does not answer for 2
  minutes
- **Response:** An alert fires and the portal banner comes on automatically; it goes off when the provider answers
  again. Library operations raises a ticket with the city's identity service desk at once during staffed hours
  (07:00–19:00), and at the morning check otherwise.
- **Measure:** The banner is up within 10 minutes of a provider outage at any hour the portal is available (ADR-7,
  point 20)
- **Why:** Patrons should learn of an outage from the library, not by failing, and Library operations has no night
  on-call to turn the banner on by hand

### Sign-in holds at evening and term-start peaks

- **Scenario:** At peak, patrons sign in at 5 sign-ins per second
- **Response:** `patron-sign-in` is available 99.5% of the time from 07:00 to 23:00, and the library's part of a
  sign-in, excluding the city identity provider, completes within 1 second at the 95th percentile
- **Measure:** These targets hold in a load test at twice the peak, 10 sign-ins per second (ADR-7, point 21)
- **Why:** Evening and term-start peaks must not lock patrons out

> **Learn more**
> [ADR-7: Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> states each requirement with the reason behind it; the
> [patron sign-in flow specification](../specs/flows/patron-sign-in.md) and the
> [patron-portal component specification](../specs/components/patron-portal.md) list them too.

## Privacy and data retention

These scenarios test the retention rules described in
[Crosscutting concepts: Privacy and data retention](08-crosscutting-concepts.md#privacy-and-data-retention). They come
from ADR-6, points 22 to 26. The morning check is Library operations' check at 07:00 each morning.

### Restores never bring erased data back

- **Scenario:** A backup is restored
- **Response:** The erasure journal is replayed, then the erasure runs of `lending` and `membership` follow at once.
  `notifier` also replays its delivery record; ADR-9 does not place its erasure run in this order, so that is not
  decided.
- **Measure:** A quarterly restore test runs this whole procedure, and each test ends with the journal replayed, both
  runs finished and no erased record back in the restored copy (ADR-6, point 22)
- **Why:** A backup never restored is a hope, not a backup

### Erasure health is visible from metrics alone

- **Scenario:** The nightly erasure runs of `lending` and `membership` finish, fail or overrun
- **Response:** Each run writes one log line with run id, start and end time and counts per rule, with no card numbers.
  It emits metrics for records erased per rule, records past their erasure date and not yet erased, the age of the
  oldest such record, run duration, when the last successful run finished and when the journal was last replayed.
- **Measure:** The morning check can tell from metrics alone whether last night's runs succeeded (ADR-6, point 23)
- **Why:** Operations must see erasure health without opening logs

### Late erasures are caught and escalated

- **Scenario:** An erasure run fails or has not finished by 06:00, the nightly backup starts at 05:00 while a run is
  still going, or a record is past its erasure date
- **Response:** An alert reaches Library operations and is picked up at the morning check, then escalated as described
  in [Risks and technical debt](11-risks-and-technical-debt.md#a-late-erasure-may-be-a-privacy-breach). The alerts of
  `lending`'s erasure run carry counts only, never a card number or the id of an erased record (ADR-4, point 24).
- **Measure:** All of the following hold (ADR-6, point 24):
  - A test record past its date is erased within 3 days
  - A second run on the same night leaves every record and the erasure journal unchanged
  - A backup forced at 05:00 while a test erasure run is still going raises the alert
  - A test record held 3 days past its date produces a notice to the privacy expert the same day
- **Why:** A late erasure may be a privacy breach, but one night late is not an emergency

### Erasure runs fit before the backup

- **Scenario:** An erasure run meets about 4,000 erasures on a normal night, or a backlog after a missed night
- **Response:** The run handles up to 15,000 erasures within 15 minutes and catches a missed night up without a manual
  step. The morning check is warned when a run takes more than 10 minutes.
- **Measure:** A load test over a three-night backlog of 45,000 erasures finishes within 15 minutes, repeated whenever
  an erasure rule changes (ADR-6, point 25)
- **Why:** The runs must fit before the backup

### Reading history stays at the desk with the patron

- **Scenario:** A desk session is left idle, a hotline or desk session has no recorded "patron present", or a patron
  asks the desk for their data
- **Response:** The session shows no returned loan, and the desk answers the request
- **Measure:** A desk session left idle for 5 minutes, and any hotline or desk session without a recorded "patron
  present", shows no returned loan, and a test access request at the desk is answered completely within 30 days
  (ADR-6, point 26)
- **Why:** The patron at the desk is the consent, and an idle screen must not show the history to the next person

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> states each requirement with the reason behind it.

## Related pages

- See [Crosscutting concepts](08-crosscutting-concepts.md) for the privacy, retention, sign-in and logging rules behind
  these scenarios, and [the rules on copy state history in logs](08-crosscutting-concepts.md#copy-state-history-without-patron-data)
- See [Building block view](05-building-block-view.md) for why every checkout, every renewal and every sign-in waits on
  `membership`, and what `lending` does when a neighbour is down
- See [Runtime view](06-runtime-view.md) for the checkout, return and renewal flows and the nightly overdue run, and for
  sign-in, card linking and a provider outage step by step
- See [Context and scope](03-context-and-scope.md) for the city resident register, the city identity provider, the
  regional union catalogue and the city payment service
- See [Risks and technical debt](11-risks-and-technical-debt.md) for the escalation path and the risks these scenarios
  watch

| Requirement | Scenario | Measure |
|---|---|---|
| borrow-book/R-1 | A checkout at the desk or at a kiosk runs through one `lending` operation, in this order: ask `membership` whether the card may borrow now, check the card's loan limit, look up the copy in `catalogue` (on shelf, or in transit when the copy is in hand), record the loan with a due date 21 days ahead, then have `catalogue` set the copy on loan. The portal offers no checkout. | the same test checkout gives the same result at the desk and at a kiosk, a card at its limit or one that may not borrow is refused in both, and no checkout operation is reachable from `patron-portal`. |
| borrow-book/R-2 | A whole desk checkout takes at most 600 ms at the 95th percentile, of which `lending`'s own part at most 100 ms, at peaks of 20 checkouts and returns per second. | these hold in a load test at twice the peak, with `membership` and `catalogue` at their own budgets of 300 ms and 200 ms. |
| borrow-book/R-3 | While `membership` is unreachable, kiosks refuse checkouts and the desk may lend after checking the physical card, marking the loan *unchecked*, at most 5 unchecked loans per card per day; unchecked loans are re-checked once `membership` answers, and those of cards that may not borrow go to the desk worklist. | with `membership` down in a test, the desk lends 5 unchecked loans on one card and refuses the sixth that day, a kiosk refuses, and after recovery a suspended test card's unchecked loans appear on the worklist. |
| renew-loan/R-1 | A loan can be renewed twice, each time to 21 days from the day of renewal, at the desk, at a kiosk, in `patron-portal` or by a guardian-linked account, all through one `lending` operation. | a third renewal is refused in every channel, and the same renewal gives the same due date in every channel. |
| renew-loan/R-2 | A renewal is refused while the title has an open reservation, while the card may not borrow now, or once the loan is more than 7 days overdue. | one test per cause is refused in every channel, and a loan 7 days overdue on a card that may borrow is renewed. |
| return-book/R-1 | A copy can be returned at any branch, at the desk, at a kiosk or in a book drop; `lending` closes the loan at the first scan and records the return branch, and has `catalogue` set the copy on shelf at its home branch or in transit elsewhere, until the librarian's arrival scan at the home branch sets it on shelf. | a test return at another branch closes the loan at the first scan, shows the copy in transit until the arrival scan at home, and a second scan of the same copy changes nothing. |
| return-book/R-2 | A book-drop return is dated to the last day the branch was open before the scan. | a copy due on a Saturday, dropped after closing and scanned when the branch next opens, is dated that Saturday and raises no late fee. |
| return-book/R-3 | An overdue return raises one late fee of 0.20 per opening day overdue, capped at 6.00 per copy, never on child or institutional cards, as a charge carrying only loan id, card number, fee kind, amount and date. | test returns at 1, 10 and 40 opening days overdue raise 0.20, 2.00 and 6.00 once each; a child card and an institutional card raise none; no charge names a title, author, barcode or branch. |
| return-book/R-4 | A return publishes the returned event after the loan's earlier events, and `membership` lifts the card's suspension once no loan of the card is more than 14 days overdue and no other cause holds. | a test card suspended by a day-14 event is active again right after its only overdue copy is returned, without a desk visit. |
| return-book/R-5 | The card number leaves a returned loan on the day its late fee is paid or cancelled, and in any case 180 days after return, whatever the state of the charge; from then on the debt is tracked by `city-payment-service` alone. | a returned loan whose late fee was paid holds no card number the day after the payment, and one with an unpaid fee holds none one day after its 180th day. |

[← Architecture Decisions](09-architecture-decisions.md) · [Contents](../index.md) · [Risks and Technical Debt →](11-risks-and-technical-debt.md)

---

*Architecture v1.1.38. Generated from the sources; do not edit.*
