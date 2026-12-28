# 10. Quality Requirements

<!-- arc42 §10 Quality Requirements: Quality requirements as scenarios. Flow budgets follow from the flow specs. -->

# Quality requirements

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know the
quality targets `membership` must meet and how each is shown to hold.

## Overview

| **Quality** | **Target** | **Shown To Hold When** |
| --- | --- | --- |
| Retention | Move-out file deleted within 7 days | 8 days after any run, no non-patron from the file remains |
| Data minimisation | Outcome of a check only, never the evidence | No card record shows an address or a document image |
| Observability | Every state change logged with its cause | Each state change is traced to its cause from logs alone |
| Alerting | Alert on a move-out file over 36 hours old or 15 minutes of register failures | No new resident is turned away by a register outage |
| Capacity | 20 checks per second, 95% within 300 milliseconds (ms), 99.5% available | Targets hold in a load test at twice the peak |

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
- **Measure:** Each state change can be traced to its cause from logs alone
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

### Capacity and response time

- **Scenario:** At peak, patrons borrow at the desk and in the portal, causing 20 eligibility checks per second
- **Response:** `membership` serves about 60,000 cards, is available 99.5% of opening hours and answers 95% of
  eligibility checks within 300 ms
- **Measure:** These targets hold in a load test at twice the peak, 40 checks per second
- **Why:** Every loan at the desk and in the portal waits on this check

> **Learn more**
> These scenarios are requirements 12 to 16 of architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> also listed in the [membership component specification](../specs/components/membership.md).

## Related pages

- See [Crosscutting concepts](08-crosscutting-concepts.md) for the privacy and logging rules behind these scenarios
- See [Building block view](05-building-block-view.md) for why every loan waits on `membership`
- See [Context and scope](03-context-and-scope.md) for the city resident register

*No flow budgets yet.*

[← Architecture Decisions](09-architecture-decisions.md) · [Contents](../index.md) · [Risks and Technical Debt →](11-risks-and-technical-debt.md)

---

*Architecture v1.0.2. Generated from the sources; do not edit.*
