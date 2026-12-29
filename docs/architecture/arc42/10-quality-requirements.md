# 10. Quality Requirements

<!-- arc42 §10 Quality Requirements: Quality requirements as scenarios. Flow budgets follow from the flow specs. -->

# Quality requirements

This page is for library staff, engineers, testers and the city's privacy and operations people. After reading it, you
know the quality targets `membership`, `catalogue`, `lending` and `patron-portal` must meet and how each is shown to
hold.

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
  kept (ADR-6, point 13)
- **Why:** Operations needs to explain any block a patron disputes

### Alerting without night on-call

Library operations has no night on-call, so an alert outside staffed hours waits for the morning unless the desk is
open. Staffed hours are 07:00–19:00 on opening days.

#### A stale move-out file

- **Scenario:** The move-out file is more than 36 hours old
- **Response:** An alert reaches Library operations, picked up at the morning check if it fires outside staffed hours
- **Why:** Library operations has no night on-call, so the alert waits for the morning unless the desk is open

#### Failing register checks

- **Scenario:** Register checks fail for more than 15 minutes during opening hours
- **Response:** An alert goes to the on-duty phone, and while the register is down the desk issues provisional
  resident cards valid for 30 days
- **Measure:** No new resident is turned away because of a register outage
- **Why:** The city resident register is outside the library's control

An outage of the city identity provider raises its own alert, which turns the portal banner on without anyone turning it on by hand;
see [Patrons learn of a provider outage from the library](#patrons-learn-of-a-provider-outage-from-the-library).

### Capacity and response time

- **Scenario:** At peak, patrons borrow at the desk and in the portal, causing 20 eligibility checks per second
- **Response:** `membership` serves about 60,000 cards, is available 99.5% of opening hours and answers 95% of
  eligibility checks within 300 ms
- **Measure:** These targets hold in a load test at twice the peak, 40 checks per second
- **Why:** Every loan at the desk and in the portal waits on this check

### A checkout at the desk feels instant

- **Scenario:** A librarian scans a copy's barcode at the desk during a busy hour
- **Response:** `catalogue` answers the copy lookup by barcode
- **Measure:** 95% of lookups answer within 200 ms, even at peak load
- **Why:** Checkout calls `membership` and `catalogue` one after the other, so each call has to be fast for the desk to
  feel instant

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

- **Scenario:** A patron borrows and returns a copy, at the desk or by self-checkout in the portal
- **Response:** `catalogue` records the change with `lending` as the actor, with the staff account when it happens at
  the desk, and its logs, traces and metrics carry no card number, patron id, name or loan id
- **Measure:** A test checkout and return with a known card number leaves no trace of that card number, or of any
  patron id, in `catalogue`'s logs, traces, metric labels or stored data
- **Why:** Librarians and operations must be able to explain where a copy went without `catalogue` learning who
  borrowed it

> **Learn more**
> The `membership` scenarios are requirements 12 to 16 of architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> also listed in the [membership component specification](../specs/components/membership.md). The `catalogue`
> scenarios come from ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> and appear as requirements R-4 to R-6 in the [catalogue component specification](../specs/components/catalogue.md).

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
- **Response:** The erasure journal is replayed, then both erasure runs follow at once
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
  in [Risks and technical debt](11-risks-and-technical-debt.md#a-late-erasure-may-be-a-privacy-breach)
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
- See [Building block view](05-building-block-view.md) for why every loan and every sign-in waits on `membership`
- See [Runtime view](06-runtime-view.md) for sign-in, card linking and a provider outage step by step
- See [Context and scope](03-context-and-scope.md) for the city resident register, the city identity provider and the
  regional union catalogue
- See [Risks and technical debt](11-risks-and-technical-debt.md) for the escalation path and the risks these scenarios
  watch

*No flow budgets yet.*

[← Architecture Decisions](09-architecture-decisions.md) · [Contents](../index.md) · [Risks and Technical Debt →](11-risks-and-technical-debt.md)

---

*Architecture v1.0.10. Generated from the sources; do not edit.*
