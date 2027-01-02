# 11. Risks and Technical Debt

<!-- arc42 §11 Risks and Technical Debt: Known technical risks and technical debt, ordered by priority. Open deferrals follow from docs/deferrals.yml. -->

# Risks and Technical Debt

This section is for architects, Library operations and the privacy expert. It names the known risks, what keeps each in
check, who acts when it happens, and what is still open. Open deferrals, when there are any, are generated from
`docs/deferrals.yml`. The risks since ADR-32 are the city's message broker and how a charge is explained and billed.
ADR-9 adds the erasure of delivery records before a late dispute and the city mail relay, and ADR-79 adds that the
city has not stated what the relay keeps.

## Risks

### A late erasure may be a privacy breach

A record kept past its erasure date breaks the retention rules. There is no night on-call, so a failed or late run is
first seen at the morning check, Library operations' check at 07:00.

What keeps it in check, under point 24 of architecture decision record (ADR) 6:

1. An alert reaches Library operations when an erasure run fails or has not finished by 06:00, or when a record is past
   its erasure date
2. At 1 day past, the morning check re-runs the job and opens an operations ticket
3. At 3 days past, or after two failed runs in a row, Library operations tells the privacy expert the same day
4. The privacy expert decides whether it is a breach

A late erasure counts as a possible breach, but one night late is not an emergency.

### A backup forced at 05:00 lacks that night's journal entries

The nightly backup waits for the erasure runs of `lending` and `membership`, but starts at 05:00 at the latest so that a backup exists before the
branches open. If a run is still going at 05:00, the backup holds records whose erasure journal entries only the next
night's backup carries.

What keeps it in check (ADR-6, points 20, 24 and 25):

- A restore is always followed at once by the erasure runs of `lending` and `membership`, which erase again whatever is past its date, so a restore
  from such a backup still does not bring erased records back
- An alert reaches Library operations when the backup starts at 05:00 while an erasure run is still going
- Erasure runs are load-tested to finish a three-night backlog within 15 minutes, and the morning check is warned when a
  run takes more than 10 minutes

**Open:** the nightly erasure run of `notifier` (ADR-9, point 10) is not part of the backup ordering above. Whether the
backup waits for it, and what a restore does for it, is not decided; the replay of its delivery record is a restore
runbook step (ADR-9, point 11).

### Patron sign-in depends on the city identity provider

Adult patrons, guardians and responsible teachers can sign in to `patron-portal` only through the city identity
provider, which the library does not run or control. While it is down, they cannot see or renew their loans online.

What keeps it in check (ADR-7, points 15 and 20):

- `patron-portal` keeps offering catalogue search without sign-in, children keep signing in with their guardian-linked
  accounts, and the desk is unaffected because librarians sign in with the library staff directory
- An alert fires when more than 20% of sign-ins fail for 5 minutes or the provider does not answer for 2 minutes, and
  the portal banner comes on automatically, within 10 minutes of an outage at any hour
- Library operations raises a ticket with the city's identity service desk at once during staffed hours (07:00–19:00),
  and at the morning check otherwise

The library can tell patrons of an outage, but cannot shorten it.

### Commuters can sign in only if the city issues guest accounts

Commuters and teachers who live outside the city have no resident account with the city. ADR-7 assumes that the city
issues guest accounts to non-residents with a verified e-mail address, at no cost and without a residency check. This
is not yet confirmed.

What keeps it in check (ADR-7, point 2):

- The assumption is to be confirmed in writing with the city identity service, and hand-off of `patron-portal` waits
  for that confirmation
- If the city does not confirm it, a new issue decides how commuters sign in

If the city does not confirm it, commuters (about 8% of today's cardholders) and responsible teachers who live outside
the city have no way to sign in to the portal until the new issue is decided.

### A card is linked by someone else

A card link rests on the card number and date of birth, which are easy to come by. A wrong link would show a stranger
the patron's loans and reading history.

What keeps it in check (ADR-7, points 3 to 5 and 17):

- A link is made only to an active card with an e-mail address on record; other cards link at the desk
- After 5 failed attempts within 24 hours, per city identity or per card, the card links only at the desk
- Every new card link sends a notice to the e-mail address on the card within 5 minutes, and the desk removes a
  reported link the same day

Cards without an e-mail address, and cards locked after failed attempts, add desk work at first.

### Copies exist only in the catalogue

The library's copies, with their barcodes, home branches, shelf marks (where a copy stands on the shelves) and states,
exist only in `catalogue`. The regional union catalogue holds titles but no copies, so losing `catalogue`'s data cannot
be repaired by a fresh import. `catalogue` needs backups of its own.

**Open:** ADR-6 sets the nightly backups and quarterly restore tests for patron data, but no decision yet says how often
`catalogue` is backed up or how quickly it must be restored.

### The regional union catalogue is outside our control

Every title except local titles comes from the union catalogue. It can be unavailable, deliver an incomplete run, or
drop and merge many records at once. Several measures limit the effect:

- Each nightly import applies completely or not at all, so a failed run leaves the previous titles in place
- A failed import never blocks a checkout or a return
- An import never deletes a copy; a title that an import drops or merges keeps its copies and is flagged for a
  librarian
- Library operations are alerted when the last successful import is more than 36 hours old or one import flags more
  than 1% of titles

What remains: a wrong imported field stays wrong in Library lending until the union catalogue corrects it, because
imported fields are never edited locally. A large import change also creates work for librarians, who resolve the
flagged titles.

### Copy history can outlive the logs

The state history of a copy is reconstructed from logs, which are kept 30 days (ADR-6, point 12). Older history comes
from `catalogue`'s own records instead.

**Open:** how long `catalogue` keeps its own state history is not yet decided. Copy state changes with barcode and time
could be joined with `lending`'s loans to rebuild what a patron read, so the period needs the privacy expert.

### Every checkout depends on membership and catalogue

A checkout waits on `membership` and then on `catalogue`, so their response times bound the desk. Of their outages,
only a `membership` outage reaches the desk, which then switches to unchecked loans. ADR-4 says a `catalogue` outage
does not stop checkouts, but not how the copy is looked up then (see Open below); `catalogue` catches up from the
outbox. The other neighbours of `lending`, `notifier` and the city payment service, are never on the checkout path.

What keeps it in check (ADR-4, points 20, 21 and 24):

- While `catalogue`, `notifier` or the city payment service is unreachable, `lending` still records checkouts,
  renewals and returns, and delivers copy-state changes, events and charges from its ordered outbox once they answer
- An alert reaches Library operations when the oldest outbox entry is older than 15 minutes, or when checkout or return
  errors exceed 5% for 5 minutes. The error-rate and outbox alerts go to the on-duty phone during staffed hours
  (07:00–19:00 on opening days) and wait for the morning check outside them.
- While `membership` is down, the desk switches to *unchecked* loans, described below

**Open:** what a renewal does while `membership` is unreachable is not decided. ADR-4 covers desk checkouts only, and
the renewal flow must settle it before hand-off. How the copy lookup of a checkout works while `catalogue` is
unreachable is not settled either.

### Unchecked loans can go to cards that may not borrow

While `membership` is down, kiosks refuse checkouts and the desk lends after checking the physical card. Such a loan
is marked *unchecked*, and the card behind it may in fact be suspended, closed or stolen.

What keeps it in check (ADR-4, point 20):

- One card gets at most 5 unchecked loans a day, so a stolen card cannot empty a branch
- When `membership` answers again, `lending` re-checks every unchecked loan and puts those of cards that may not borrow
  on the desk worklist
- The metrics of `lending` count unchecked loans

### The city payment service is outside our control

Fees live in the city payment service, which belongs to the city. It can be down, and it must not learn what residents
read.

What keeps it in check (ADR-4, points 11, 13, 21 and 22; ADR-29):

- Unpaid fees never block borrowing, so the payment service is never on the checkout path
- Charges wait in the ordered outbox while the service is down and are delivered once it answers
- A charge carries only the charge id and the amount, never a card number, name or title (ADR-32, point 9)
- `lending` learns of a payment or cancellation from a signed webhook and checks every open charge on a returned loan
  again each night, so a lost webhook does not keep a card number on a loan
- A returned loan gives up its card number at the latest 180 days after return, so a charge that is never settled
  cannot keep a reading history
- An alert reaches Library operations when more than 10 webhooks fail their signature within 15 minutes, when the
  reconciliation fails or has not finished before the erasure run starts, or when more than 5% of the settlements of
  the last 7 days were found only by reconciliation. The erasure run does not wait for the reconciliation, so a failing
  payment service never delays other erasures.

What remains: once a loan is anonymised, `lending` holds nothing to explain its charge with, and a waiver is made in
the payment service's own tooling. A patron who disputes such a charge, at most 180 days after a return or 1 year after
a loss, therefore cannot be told which book it was for. This is accepted: keeping the loan id would undo the
anonymisation.

Library operations rotates the shared secret of the webhook yearly. ADR-32 requires that the rotation loses no webhook:
the old and the new secret are both accepted during an overlap.

### How a charge is explained and billed

A charge holds the charge id and the amount only (ADR-32, point 9).

**Open:** how the desk explains a charge to a patron, and how the city bills a patron when the charge carries no loan id
or card number, is for the engineers to settle.

### The broker belongs to the city

The loan events and lost-copy events pass through a broker that the city's IT department runs and patches. A broker
outage stops the events, though not the desk, which never waits on them.

What keeps it in check (ADR-32, points 12 and 19):

- Library operations owns the queues, bindings and dead-letter replay of the library's components, and the owner of
  each consumer writes a runbook entry for replaying its dead-letter queue before hand-off
- Alerts reach Library operations when a dead-letter queue holds a message for 15 minutes or a queue holds more than
  1,000 messages for 15 minutes
- A message that nobody has consumed or replayed is deleted after 7 days, and the broker is not backed up

**Open:** a named city contact and an escalation path for a broker outage are not recorded yet, and access for the
library's monitoring to the broker's queue depth and dead-letter counts is requested from the city and is outside the
library's control. The two alerts above read those figures, so they depend on that access.

A message that waits longer than 7 days, for example over a long holiday closure, is gone and cannot be replayed.

### Copies can stay in transit

A copy returned at a branch other than its home branch stays *in transit* until a librarian scans it on arrival at its
home branch. If that scan is missed, the copy stays in transit.

What keeps it in check: `lending` reports copies in transit for more than 7 days in its metrics (ADR-4, point 23).
No alert and no owner for that number has been decided.

### A delivery record may be erased before a late dispute

A patron may say "you never told me" after the delivery record of the reminder is gone. Without the record the desk
cannot tell whether the reminder went out. ADR-9 accepts that a case reported after the cap (day 60, or day 90 for an
institutional card) ends in "we cannot tell", and reopens the decision if the desk shows closure-related disputes
regularly arriving after day 60. The periods of the delivery records are: 30 days for an accepted record, and for a bounced or
failed record 7 days after its desk worklist entry is closed, or 60 days after the outcome while the entry is open (90
days for an institutional card). Olu, for operations, asked for 90 days for every such record, because 5 of about 40
disputes last year came between 46 and 90 days. The lead architect kept 60 days because a long default for every card
keeps a quarter of a year of patron data for about one case in eight, and gave institutional cards 90 days because
their late cases, after school holidays, are foreseeable.

What keeps it in check (ADR-9, points 8 and 9):

- The desk worklist reminds the desk in week 6 of every open "address bounced" entry, so that a case is handled or
  consciously left open before the cap
- A handled case needs no evidence, so the record is erased 7 days after its entry is closed
- The decision is reopened if the desk shows closure-related disputes regularly arriving after day 60

**Open:** ADR-9 names no owner for watching the desk's disputes and no number for "regularly".

### The city mail relay is outside our control

`notifier` sends every e-mail and letter through the city's mail relay, which the library does not run. A
relay outage makes reminders late, not never (ADR-9, point 19).

What keeps it in check (ADR-9, points 17 to 19 and 26):

- `lending` keeps its ordered outbox while `notifier` is down, so reminders go late, not never, and a missed night is
  caught up without a manual step, rate-limited so that it does not swamp the relay
- `notifier` retries a failed delivery for 24 hours and then puts the card on the desk worklist with no address in the
  entry
- An alert reaches Library operations when messages are older than 6 hours undelivered or bounces exceed 5% of a night,
  and the Head of library operations hears of an outage longer than a day
- The processing agreement with the city is required before hand-off, and the library requires that the relay keeps
  nothing beyond its own delivery logs, for at most 30 days

**Open:** the source states no city contact for a relay outage.

**Open:** the city has not stated whether the relay keeps messages or logs, or for how long. The 30 days above are what
the library requires, not what the city has said. The exchange is described only by a prose Contract Proposal,
`drafted/contracts/city-mail-relay/city-mail-relay.md`, because no published city document is known, and that proposal
records this as an open point. Nothing is assumed about what the relay keeps, and Privacy does not approve the contract
until the city states it (ADR-79, point 9). The owner of `notifier` asks the city for a written statement and records
the answer in the proposal. Until then, addresses and names may sit at the relay for longer than the library requires,
and the library cannot tell. A URL to a city document replaces the proposal once the city publishes one.

### What is still open about loans

ADR-4 leaves these to later decisions:

- **Reservations.** A renewal is refused while the title has an open reservation, but how reservations are placed and
  served is decided in [issue #8](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/8).
- **A lost copy that comes back.** Its loan becomes returned, but only a librarian moves a copy from *lost* back to
  *on shelf*, and ADR-4 does not say how the copy's state follows the return.

## Technical debt

None recorded.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> explains why the backup does not wait for the erasure runs however late they are.
> [ADR-7: Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> explains why sign-in relies on the city identity provider and how card linking is guarded.
> [ADR-9: Reminders reveal no reading history and their delivery records are erased on fixed periods](../adr/0009-reminders-reveal-no-reading-history-and-their-delivery-records-are-erased-on-fixed-periods.md)
> explains the periods of the delivery records, the dissent behind them and the city mail relay.
> [ADR-29: Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days](../adr/0029-lending-learns-of-payments-by-webhook-and-nightly-check-and-a-returned-loan-keeps-its-card-number-at-most-180-days.md)
> explains how `lending` learns of payments and why charges on anonymised loans cannot be explained by the library.
> [ADR-32: Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker](../adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md)
> explains the interfaces, the broker and the 7-day window.
> [ADR-79: Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4](../adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md)
> explains where the contracts live and why the mail relay contract awaits the city's statement. The
> Consequences of
> [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) are the source of the risks about copies
> and the union catalogue, and those of
> [ADR-4](../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md) of the risks about loans and
> their dependencies.

## Related pages

- See [Crosscutting Concepts](08-crosscutting-concepts.md#backups-and-restores) for how backups and restores handle
  erased records, and [the current copy states](08-crosscutting-concepts.md#one-owner-for-copy-state)
- See [Crosscutting Concepts](08-crosscutting-concepts.md#authentication-and-identity) for how patrons, children and
  librarians sign in
- See [Quality Requirements](10-quality-requirements.md#late-erasures-are-caught-and-escalated) for the tests behind
  the erasure alerts, and the alerting and observability targets of `catalogue`
- See [Quality Requirements](10-quality-requirements.md#sign-in) for the tests behind the sign-in alert and card-link
  limits, and [the lending alerts](10-quality-requirements.md#alerting-without-night-on-call)
- See [Context and Scope](03-context-and-scope.md) for the role of the regional union catalogue and the city payment
  service
- See [Runtime View](06-runtime-view.md) for the loan flows these risks touch, and
  [Building Block View](05-building-block-view.md#when-a-neighbour-is-down) for what `lending` does when a neighbour is
  down

*No open deferrals.*

[← Quality Requirements](10-quality-requirements.md) · [Contents](../index.md) · [Glossary →](12-glossary.md)

---

*Architecture v1.1.53. Generated from the sources; do not edit.*
