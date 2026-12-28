<!-- arc42 §10 Quality Requirements: Quality requirements as scenarios. Flow budgets follow from the flow specs. -->

# Quality requirements

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know the
quality targets `membership` and `catalogue` must meet and how each is shown to hold.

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
| Copy history | Every copy state change logged with barcode, cause and actor | A copy's state history is reconstructed from logs alone, within the log retention period |
| Copy history privacy | No card number, patron id, name or loan id in `catalogue`'s logs, traces or metrics; the patron is never the actor | A test checkout and return with a known card number leaves no trace of it or of any patron id in `catalogue` |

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
- **Measure:** The state history of any copy can be reconstructed from the logs alone, within the log retention period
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

## Related pages

- See [Crosscutting concepts](08-crosscutting-concepts.md) for the privacy and logging rules behind these scenarios,
  and [the rules on copy state history in logs](08-crosscutting-concepts.md#copy-state-history-without-patron-data)
- See [Building block view](05-building-block-view.md) for why every loan waits on `membership`
- See [Context and scope](03-context-and-scope.md) for the city resident register and the regional union catalogue
- See [Risks and technical debt](11-risks-and-technical-debt.md) for the risks these alerts and logs address
