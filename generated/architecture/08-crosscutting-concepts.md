# 8. Crosscutting Concepts

<!-- arc42 §8 Crosscutting Concepts: Overall principles and solution ideas relevant across several parts of the system. Controls and discipline labels follow from the model. -->

# Crosscutting concepts

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
what `membership` keeps of the checks that decide who may borrow, how patrons, children and librarians sign in and
which cards each reaches, how logs explain a block, a failed sign-in or a fee without holding more personal data than
they need, how long patron data is kept and how it is erased, and who may see a patron's reading history. You also know
the rules that apply wherever titles and copies appear, how `lending` keeps the other building blocks up to date
through an ordered outbox, why its nightly overdue run can be repeated without harm, what the city payment service
learns about a charge, and how `lending` learns that a charge is paid or cancelled. You also know which rules keep
patron data out of the interfaces of `lending` and out of the city's message broker, and how the contracts of these
boundaries are kept closed and public.

## Privacy of eligibility data

A commuter shows a librarian an employment contract to get a card. The librarian records that the proof is of
employment, when it expires and who checked it. Nothing of the document itself is stored.

The same principle holds for every check: proving eligibility needs the outcome of a check, not the evidence behind
it.

### Register checks

For a check against the city resident register, `membership` stores only the result and its date. It never stores the
address or any other field of the register.

### Commuter proof

For commuter proof, the librarian records only the kind of proof (employment or enrolment), its expiry date and who
checked it. `membership` never keeps a copy or scan of the document. Keeping scans for audits was rejected, because the
kind, expiry and checking librarian answer every audit question without the library holding identity documents.

### The move-out file

The nightly move-out file lists every resident who left the city, and most of them are not patrons. `membership`
handles it as follows:

1. It matches the file against active resident cards.
2. It keeps nothing of entries that match no card.
3. Of a match, it keeps only "left the register on <date>", until the card becomes a commuter card or closes.
4. It deletes the file within 7 days of receipt.

Eight days after any run, no record of a non-patron from the file remains anywhere in `membership` or its logs.

### How long records are kept

A card shows at most one register result or commuter proof. Each record is kept only until the next renewal replaces
it or the card closes. What is kept of a closed card and of a guardian link is described under
[Privacy and data retention](#privacy-and-data-retention).

> **Learn more**
> The decision behind this section is architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md).

## Authentication and identity

A teacher who lives outside the city opens the patron portal. She signs in with a guest account at the city identity
provider, and the portal shows her own commuter card and her school's institutional card. She never chose a library
password, and the library learned only her subject identifier, display name and e-mail address. Her guest account
rests on an assumption the city has still to confirm in writing (ADR-7, point 2); see
[Risks and technical debt](11-risks-and-technical-debt.md#commuters-can-sign-in-only-if-the-city-issues-guest-accounts).

The principle behind it: the library keeps no passwords for adult patrons. Each group signs in where its accounts
already live, and `membership` decides which cards a signed-in person may act on (ADR-7).

| **Who** | **Signs In With** | **Into** |
| --- | --- | --- |
| Adult patron, guardian, responsible teacher | Their city identity at the city identity provider | `patron-portal` |
| Child under 16 | A guardian-linked account (username and personal identification number, PIN) held by `membership` | `patron-portal` |
| Librarian | Their staff account in the library staff directory | The desk tooling |

### City identity

A city identity is a person's account at the city identity provider: a resident account, or a guest account the city
issues to anyone with a verified e-mail address. Commuters and teachers who live elsewhere use a guest account. That
the city issues guest accounts to non-residents at no cost and without a residency check is an assumption still to be
confirmed in writing (ADR-7, point 2); see
[Risks and technical debt](11-risks-and-technical-debt.md#commuters-can-sign-in-only-if-the-city-issues-guest-accounts).
`patron-portal` signs them in with OpenID Connect, using the authorization code flow with Proof Key for Code Exchange
(PKCE), and keeps no passwords for adults. Building library passwords was rejected because the city already runs and
secures these accounts, and the library would have to secure and reset passwords itself.

### Minimal claims

From the city identity provider the library takes only three things: the subject identifier, the display name and the
verified e-mail address. The subject identifier is the provider's identifier for the person's account. Nothing else is needed to link and greet the patron, and less data is less to protect.

### Which cards a person reaches

A signed-in person reaches a card in one of two ways:

- **Through a card link.** A card link pairs one city identity's subject identifier with exactly one library card
  number, held by `membership`. One identity per card and one card per identity keeps "who is this patron"
  unambiguous.
- **By being named on the card.** A guardian reaches each child card they co-sign, and a responsible teacher reaches
  their school's institutional card, because `membership` names them on it. They never get a second card link, so a
  teacher who also holds a resident card still has one card link.

A guardian sees a child card's open loans and fees, because they are liable for them, and no returned loans: they need
what they answer for, not the child's reading history. On the day the child card becomes an adult card, the guardian
loses all access to it.

### Linking a card safely

Card numbers and birth dates are easy to come by, and a wrong link exposes a patron's reading history. Linking is
therefore limited and never silent:

- A card link is made at the first sign-in only when the card number and date of birth match an active card with an
  e-mail address on record. Other cards link at the desk.
- After 5 failed attempts within 24 hours, per city identity or per card, the card links only at the desk. `membership`
  records each attempt with the keyed hash of the card number and of the subject identifier only, never the date of
  birth entered, and erases it 24 hours after the attempt or when the card is linked at the desk, whichever comes first.
  It erases each record as it falls due, not in the nightly erasure run, which could not meet the 24 hours.
- Every new card link sends a notice to the e-mail address on the card, with the date and time and how to report a
  link the patron did not make. The desk removes a reported link the same day.

Linking by e-mail address was rejected because e-mail addresses change and are not on every card. A notice by letter
for cards without an e-mail address was rejected because it would arrive days after the link.

### Guardian-linked accounts

The city identity provider issues no accounts to anyone under 16, yet children want to see and renew their own loans.
A guardian-linked account fills this gap: a username and a 6-digit PIN, created and
revoked by the child's guardian and held by `membership`, which stores the PIN only as a salted hash.

- The child may view loans, renew and search, but never change personal data or link cards; the guardian stays in
  charge of the card
- The child sees the card's open loans and open fees, never returned loans: the guardian can reset the PIN at any
  time and so could see whatever the account shows, and a child card is never offered an opted-in history (ADR-6,
  point 3)
- While the child card is suspended, the account can still sign in but only reads, so the child can still see what is
  due and return it
- Five wrong PINs lock the account for 15 minutes, and only the guardian or the desk resets the PIN, so a 6-digit PIN
  cannot be guessed by trying
- The account closes on the day the child card becomes an adult card, and the teenager then links their own city
  identity

### Librarians

Librarians sign in to the desk tooling with the library staff directory over OpenID Connect, never with a city
identity, and their role comes from their directory groups. Staff accounts and the process for staff who leave already
live in the directory.

### Sessions

A portal session ends after 30 minutes idle or 8 hours in total. On the library's public terminals it ends after 5
minutes idle, because strangers share them.

> **Learn more**
> [ADR-7: Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> gives each rule with its reason and the options that were rejected.

## Logging and observability without personal data

When a patron disputes a block or asks "why can't I sign in", Library operations needs to explain it from the logs
alone, without seeing personal data.

`membership`:

- Logs every state change of a card with its cause, the actor and the card number, and no other personal data
- Emits metrics for active cards by kind, suspensions, register-check failures and the age of the last move-out file
- Traces every eligibility check

`patron-portal`:

- Logs every sign-in, failure, card link, refused link attempt, lock and link notice with a keyed hash (HMAC) of the
  subject identifier and of the card number. Both are short and predictable, so a plain hash could be reversed by
  trying every value; the key is kept outside the log store, where no one who reads the logs can read it.
- Never logs a name, e-mail address, date of birth, PIN or client IP address, nor the card number, subject identifier
  or guardian-linked username in clear (guardians often use the child's name). A log sample of every event type is
  checked for these fields in the test suite.
- To find a patron's events, operations has the key holder's tooling hash the card number the patron gives.
- Emits metrics for sign-ins, failures by cause, refused link attempts, provider latency and locked accounts
- Traces each sign-in through to `membership`

At the desk, a patron asks "why was I charged?", and a librarian asks "where is this copy?". Desk staff and operations
must be able to answer both from the logs alone. `lending` therefore:

- Logs every checkout, renewal, return and loan state change with the loan id, the barcode and the card number, and no
  other personal data
- Emits metrics for checkouts, renewals and returns per branch and channel, open and overdue loans by age, unchecked
  loans, the outbox backlog and the age of its oldest entry, and copies in transit for more than 7 days
- Traces every checkout and return through `membership` and `catalogue`

Operations must also see whether payment settlements arrive, without reading loan data. For the webhook and the nightly
reconciliation, `lending`:

- Logs every webhook and reconciliation result with the charge id, loan id, state and signature outcome, and never a
  card number. Loan ids of webhooks for anonymised loans are logged only within the 30-day log retention.
- Emits metrics for webhooks received, rejected and duplicate, reconciliation duration and finish time, settlements
  found only by reconciliation, open charges on returned loans by age and loans anonymised under the 180-day cap
- Traces the webhook path through to the loan update

A settled charge can therefore be followed from its webhook or reconciliation to the erasure of its card number from
logs and metrics alone, within the 30 days logs are kept.

Operations must also see whether last night's reminders went out, without searching through patron data. `notifier`:

- Logs one line per reminder with the event key, channel and outcome, and never an address, a name or a message body.
  Bounce details from a provider that contain an address are dropped before they are logged.
- Emits metrics for reminders sent, bounced and failed by channel, the age of the oldest undelivered message and the
  time of the last successful run
- Traces each reminder from `lending` to the provider

An alert reaches Library operations when messages are older than 6 hours undelivered or bounces exceed 5% of a night. It
waits for the 07:00 morning check, as there is no night on-call, and the Head of library operations hears of an outage
longer than a day.

The trace passes through `catalogue`, but the card number does not: `catalogue`'s own rules keep every patron key out
of its logs, traces and metrics (see [Copy state history without patron data](#copy-state-history-without-patron-data)).
The alerts of `lending`, its erasure-run and payment alerts included, carry aggregates only, never a card number,
barcode, title, loan id or the id of an erased record. A loan event to `notifier` carries only the loan id, event kind,
due date and card number, and a reminder names no card number, barcode, title or author (see
[Reminders that reveal no reading history](#reminders-that-reveal-no-reading-history)).

Application logs are kept 30 days, so a block, a sign-in, a card link, a loan or a fee is explained from logs alone
within that time; older disputes are explained from the retained records (see [Retention periods](#retention-periods)).
The alerts built on these metrics are described in
[Quality requirements](10-quality-requirements.md#alerting-without-night-on-call), and the sign-in alert in
[Patrons learn of a provider outage from the library](10-quality-requirements.md#patrons-learn-of-a-provider-outage-from-the-library).

## Titles and copies

Suppose a branch holds three copies of the same novel. One is on loan, one is in repair and one is on the shelf. A
patron searching for the novel finds a single title. The desk scans a barcode and lends one particular copy. If that
copy is lost later, the other two are not affected.

The rule behind the example is that a loan always refers to a copy, never to a title. Two copies of the same title are
lent, returned and lost independently. Search and display work on titles, because titles are what patrons look for.

- A **title** is a work in one edition. It is identified by its regional union catalogue record id, or by its
  International Standard Book Number (ISBN) for a local title.
- A **copy** is one physical item of a title. It is identified by a unique barcode and has exactly one home branch.

## One owner for copy state

`catalogue` is the single source of truth for titles, copies and copy states. `lending` changes a copy's state only by
asking `catalogue`, at checkout and return. No other component has a write path. Who has a copy is a different fact,
owned by `lending`: `catalogue` only mirrors it, by holding the copy *on loan*, *in transit* or *on shelf*.

A copy is in one of six states: *on shelf*, *on loan*, *in transit*, *in repair*, *lost* or *withdrawn*. *Withdrawn* is
terminal. Each change of state has exactly one kind of writer:

| **Writer** | **Sets** |
| :--------- | :------- |
| `lending`  | *On loan* at checkout; *on shelf* at a return at the copy's home branch; *in transit* at a return at any other branch |
| Librarian  | *In repair*, *lost* and *withdrawn*; *on shelf* after repair or loss, and by the arrival scan that ends *in transit* at the home branch |

Any change not in this table is rejected. Because `catalogue` is the only owner, the desk, the kiosks and the portal
cannot drift apart; because each change has one kind of writer, every transition can be tested.

*In transit* keeps each branch's collection at home. A copy returned at another branch stays *in transit* until a
librarian scans it on arrival at its home branch, and while it is in hand it can still be checked out. Copies in transit
for more than 7 days show up in the metrics of `lending`.

## Imported titles are read-only

Titles come from the regional union catalogue through a nightly import that applies completely or not at all. Imported
fields are never edited locally, because the union catalogue is where corrections belong, and the next import would
overwrite a local edit. The other way round holds too: the import never touches what librarians keep on a copy, such as
its replacement price.

An import never deletes a copy. When an import drops or merges a title that has copies, the copies stay attached and
the title is flagged for a librarian. A deletion that cascades from an external feed would break the loans in
`lending` that refer to those copies. Loans and their links to patrons live only in `lending`; `catalogue` holds no
loan reference or patron key.

### Local titles

A donation or a local pamphlet may be missing from the union catalogue but must still be lendable. A librarian then
creates a *local title*, identified by its ISBN and flagged as local. When a union record for it appears, the union
record replaces the local title, matched by ISBN or by a librarian, and every copy moves to the union title.

## Copy state history without patron data

Librarians and operations must be able to explain where a copy went, without `catalogue` learning who borrowed it.
`catalogue` therefore logs every copy state change with the barcode, the cause and the actor, and it traces every
state change that `lending` requests. The history of any copy within the log retention period can be reconstructed
from these logs. Where log retention is shorter than a copy's life, the older history comes from `catalogue`'s own
records.

The logs, traces and metrics of `catalogue` carry no patron data: no card number, patron id, name or loan id. A trace
of a checkout is where a card number would most easily slip in, as extra data attached to the trace or passed on from
`lending` with the request, so the rule covers traces as much as logs.

The actor is never the patron or their card:

| **Change**                                                     | **Actor**                                     |
| :------------------------------------------------------------- | :-------------------------------------------- |
| Checkout or return at the desk                                 | `lending`, with the staff account at the desk |
| Self-checkout or return at a kiosk                             | `lending`                                     |
| Any change by a librarian (repair, loss, withdrawal, on shelf) | The librarian's staff account                 |

A test checkout and return with a known card number shows the rule holds: afterwards, that card number and any patron
id appear nowhere in `catalogue`'s logs, traces, metric labels or stored data.

`catalogue`'s application logs are kept 30 days, like those of the other components (see
[Retention periods](#retention-periods)), so a copy's history is reconstructed from logs alone within that time. How
long `catalogue` keeps its own state history is not yet decided. The period matters for privacy, because copy state
changes with barcode and time could be joined with `lending`'s loans to rebuild what a patron read.

## The ordered outbox

A patron returns a long-overdue copy at a kiosk while `catalogue` is down. The loan is closed all the same, and the
patron walks away. `lending` still owes three messages: the copy state to `catalogue`, the returned event to
`membership`, and the late fee to the city payment service. They wait in `lending`'s ordered outbox.

Everything `lending` tells another building block after recording a loan goes through this outbox:

- Copy-state changes to `catalogue`
- Loan events to `notifier` and `membership`
- Charges and cancellations to the city payment service

`lending` delivers each entry in order and retries it until it is accepted. While `catalogue`, `notifier` or the city
payment service is unreachable, checkouts, renewals and returns therefore go on: the copy is in hand, so the loan
record is the truth and the others catch up. The order matters for suspensions. The returned event of a loan never
reaches `membership` before the day-14 event of the same loan, so a returned copy always lifts the suspension its
day-14 event caused.

After an outage every change arrives once and in order. The outbox's backlog and the age of its oldest entry are
metrics, and an alert reaches Library operations when the oldest entry is older than 15 minutes; see
[Quality requirements](10-quality-requirements.md#a-dependency-is-down-and-the-outbox-grows).

The eligibility check of `membership` is the exception. A checkout cannot wait for it in the outbox, because the
answer decides whether the loan is made at all. While `membership` is unreachable, the desk lends *unchecked* loans
instead; see
[Building block view](05-building-block-view.md#when-a-neighbour-is-down).

## A re-runnable overdue run

The overdue run is the first job of every night (see [Nightly erasure runs](#nightly-erasure-runs)). It publishes the
due-in-3-days and the day-1, day-7 and day-14 overdue events, and moves loans 42 days overdue to *presumed lost* and
onto the desk worklist of the copy's home branch. Operations has no night on-call, so a run that fails in the night
is first seen at the 07:00 morning check, which re-runs it before the branches open. A re-run must therefore do no
harm.

Every loan event is keyed by its loan id, event kind and due date, so a re-run recognises what an earlier run has
already done. `notifier` in turn never delivers the same event twice: it recognises each event by its loan id, event
kind and due date. As the key includes the due date, an event for a changed due date has a key of its own.

A second overdue run on the same night changes nothing: no reminder is sent twice, no charge is raised twice, and the
42-day move to *presumed lost* happens once, so no loan is on the desk worklist twice. The tests of the overdue run
cover each of these cases.

## Privacy of charges

The city payment service belongs to the city. It must hold what a patron owes without learning what the patron reads.
A charge that `lending` raises there carries only the charge id and the amount (ADR-32, point 9). It never carries a
card number, name or title. No charge in the payment service can be traced to a title without access to `lending`.
Charge descriptions naming the title or barcode were rejected for this reason. How the desk explains a charge, and how
the city bills a patron when the charge holds no loan id or card number, is open; see
[Risks and technical debt](11-risks-and-technical-debt.md#how-a-charge-is-explained-and-billed).

An *open charge* is one that `lending` raised and that is not yet paid in full, cancelled by `lending` or written off by
the city, which the payment service reports as cancelled. A partial payment leaves it open. A returned loan keeps its
card number until its open charge is paid or cancelled, and at most 180 days after return, whatever the state of the
charge. A lost loan keeps it for 1 year (see [Retention periods](#retention-periods)).

An anonymised loan keeps no loan id, whether it was returned or lost. From then on `lending` no longer raises,
cancels or explains the charge, and the debt is tracked by the payment service alone. A waiver is made in the payment
service's own tooling. The library cannot explain what it no longer holds, and must not try to. The risk this leaves
is in
[Risks and technical debt](11-risks-and-technical-debt.md#the-city-payment-service-is-outside-our-control).

### The charge-state webhook

`lending` learns that a charge is paid or cancelled from a signed webhook, and checks every open charge again each
night (see [Nightly erasure runs](#nightly-erasure-runs)). The relationship carries only the charge id, the state and
a timestamp: neither the webhook nor the reconciliation response is modelled with a card number, and if the payment
service sends one anyway, `lending` drops it before logging or storing. A test webhook carrying a card number leaves no
trace of it in logs, metrics or the loan store.

The webhook is idempotent on charge id and state, so retries and duplicates, which are normal, change nothing. One that
fails its signature is refused with 401 and counted; one for an unknown or anonymised loan is acknowledged, logged and
otherwise ignored. The payload carries the charge id, the state and a timestamp (ADR-32, points 10 and 16), and the
checks are these:

1. The signature is checked over the raw body, in constant time, before anything is parsed.
2. A failure is rejected and logged without the body.
3. An event whose timestamp is older than 5 minutes is rejected.

The endpoint declares only those three fields, and the contract test for it is described in
[Contracts are closed and public](#contracts-are-closed-and-public).

The shared secret behind the signature is rotated yearly by Library operations. ADR-32, point 20, makes the rotation
a requirement: the old and the new secret are both accepted during an overlap, so that no webhook is lost during the
change, and a rotation test shows it.

## Interfaces and the broker without patron data

A loan event leaves `lending` for two consumers. Suppose it carried the patron's name so that `notifier` could write a
reminder. The event would then sit in a queue, in a dead-letter queue after failures and in every log that recorded it,
and what the library erased from `lending` would live on elsewhere. ADR-32 closes that gap with these rules for every
relationship it covers:

- **Events carry four fields.** A loan event holds the card number, loan id, event kind and due date, and never the
  patron's name or contact details, nor the title. `notifier` asks `membership` for the contact at the moment it
  sends and holds it only until the message is accepted. The *contract test* of each provider, a test in its build that checks its
  specification and example messages against the rules of the contract, fails any example message or schema with a
  field outside the four; see
  [Contracts are closed and public](#contracts-are-closed-and-public).
- **Payments carry no card number.** A charge holds the charge id and the amount, and the webhook payload holds a
  charge id, a state and a timestamp.
- **The broker forgets after 7 days.** A message that nobody has consumed or replayed is deleted after 7 days, and the
  broker is not backed up. Queues and dead letters hold the card number, while ADR-6 allows only 30 days for logs and
  35 days for backups. A replay never restores a message that the nightly erasure has already anonymised.
- **Logs are narrow.** Logs may hold the card number for 30 days, and no name, contact, title, payment card number, or
  webhook or event body. A log scan after the load test finds none of them.
- **Only known callers.** The APIs of `lending`, `membership` and `catalogue` accept only authenticated, authorised
  callers. Desk and kiosk sessions keep the rules of ADR-6: 5 minutes idle, and "patron present" for reading history.
- **Everything is traced.** Every call and event handler logs and measures status, latency and retries, and carries a
  W3C traceparent, as an AMQP header for events, so a loan can be followed across `lending` and its neighbours by trace
  id alone.

### Running the interfaces

The city's IT department runs and patches the broker. Library operations owns the queues, bindings and dead-letter
replay of the library's components, and the owner of each consumer writes a short runbook entry for replaying the
dead-letter queue of its queue. Every certificate of the AMQP connections and the HTTPS calls has a named owner and an
expiry alert 30 days ahead.

A message that waits longer than 7 days, for example over a long holiday closure, is gone and cannot be replayed.

### Contracts are closed and public

A rule that lives only in prose is easy to break by adding one helpful field. The boundary contracts therefore state the
privacy rules in a form that a test can check. Each is a *Contract Proposal*: a document in this repository that states
what the providing component offers and what its consumers may rely on. They live in `drafted/contracts/<provider-id>/`; see
[How lending talks to its neighbours](05-building-block-view.md#how-lending-talks-to-its-neighbours) for where each
one is and who owns it. ADR-79 sets these rules for them:

- **Event payloads are closed.** In both AsyncAPI documents every payload object, nested ones included, declares
  `additionalProperties: false`, and no field uses `anyOf`, `oneOf` or a free-form `object` or `string`. The
  `loan-events` payload has exactly four required properties: card number, loan id, event kind (an enumeration) and
  due date. The `copy-events` payload has the copy and nothing that identifies a patron.
- **The contracts say why.** They state that a card number is patron identity and that, with the loan id and the due
  date, it is loan history. The broker must therefore not log message bodies.
- **The payment boundary is narrow.** The library's charge wrapper and its receiving endpoint `/v1/webhooks/payment-state`
  declare only the charge id, the amount or state, and a timestamp. Any other field in a callback is dropped unread on
  receipt and never logged, and the callback is still accepted with 204, not rejected. Neither the request nor the response to the city carries a card number. The charge id is the only
  link between a charge and a patron and stays inside `lending`.
- **Contracts and examples are public.** No real card number, patron name, e-mail address, host name, secret or HMAC
  key appears in any of them. The HMAC secret is named as a configuration item without a value or an example value.
  Example card numbers are synthetic and carry a reserved prefix that the card-number issuer can never hand out, and
  each contract names that prefix. The prefix is `XX`, and `membership`, which issues card numbers, never issues a
  number that starts with `XX`. The schema pattern of a card number would accept such a number, so the rule lies with
  the issuer; the next decision that touches `membership` carries it as a requirement with a test.

The contract tests prove the rules. For the events, the test fails when a payload carries a fifth field and when an
example carries a field its schema does not declare. For the payment boundary, the test sends a callback with an extra
field, a card number included, and shows that it is neither stored nor logged.

Operability does not change. The signals, alerts and availability of these boundaries stay as ADR-32 settled them, and
a contract stores nothing, so no retention period changes.

> **Learn more**
> The decisions behind these sections are ADR-3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> for the logging of `membership`; ADR-7,
> [Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md),
> for the logging of `patron-portal`; ADR-4,
> [Lending owns loans, lent for 21 days and returned at any branch](../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md),
> for the logging of `lending`, the ordered outbox, the overdue run and the privacy of charges; ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> for titles, copies and copy states; and ADR-29,
> [Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days](../adr/0029-lending-learns-of-payments-by-webhook-and-nightly-check-and-a-returned-loan-keeps-its-card-number-at-most-180-days.md),
> for the webhook, the reconciliation and the end of a charge's explainability; and ADR-32,
> [Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker](../adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md),
> for the interfaces, the broker and the privacy of events and logs; and ADR-79,
> [Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4](../adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md),
> for the closed and public contracts. Each lists its rejected alternatives. The
> 30-day retention comes from ADR-6,
> [Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md).
> The exact terms are in the [glossary](../../GLOSSARY.md).

## Reminders that reveal no reading history

A reminder is mail about a loan, and mail is read by more people than the patron. E-mail travels in clear text and
letters are opened at home by others. Take a patron with three loans due on 12 March. A reminder that named the titles
would tell every reader of the mailbox what the patron reads, and a store of such reminders at the library would be a
second reading history. ADR-9 therefore sets what a message may say and what `notifier` may keep.

### What a message may reveal

A message names the due date and the number of items, never a title or author, and points to `patron-portal` for the
list: "3 items are due on 12 March, see the portal". The rule covers the body, the subject line of an e-mail and the
outside of a letter's envelope. A loan event reaches `notifier` with a card number, and `notifier` uses it only to find
the recipient; no message carries it, nor a barcode.

The contact data follows the same care. `notifier` keeps no copy of it: it asks `membership` at send time and holds it
only in the outbound message until it is accepted. A child's own contact data is never given to `notifier`, as the
guardian receives every reminder for a child card. The contact data is never used for marketing or newsletters.

### Delivery records

A *delivery record* holds the event key (loan id, event kind and due date), the channel, the time and the outcome, and
never an address, a name, a title, a barcode or a loan's copy. It is kept for one purpose, investigating a reported
failure, and only Library operations can read it. It also guards against duplicates: `notifier` refuses a second
message for the same event key, also after a restore.

Each record is erased on a fixed period:

| **Record** | **Erased** |
| --- | --- |
| Accepted | 30 days after the outcome |
| Bounced or failed, desk worklist entry closed | 7 days after the entry is closed |
| Bounced or failed, entry still open | 60 days after the outcome |
| Bounced or failed, entry still open, institutional card | 90 days after the outcome |
| Pending message of a card that closes | With the card, within 30 days |
| Anonymous counts (sent, bounced, failed per channel and night; no event key and no card) | 13 months |
| The relay's own delivery logs | At most 30 days, as the library requires; the city has not confirmed it |
| `notifier` application logs | 30 days (see [Retention periods](#retention-periods)) |

The periods rest on evidence and on a disagreement. The library requires the relay to keep its own delivery logs for at
most 30 days, but the city has not confirmed this; see
[The city mail relay is outside our control](11-risks-and-technical-debt.md#the-city-mail-relay-is-outside-our-control).
30 days answers the disputes raised within that period, and a handled case needs no evidence. A flat 30 days for every
record was rejected, because a failed reminder is often reported after the relay's logs are gone, if the relay keeps
them that long. Of about 40 disputes last year, 5 came between 46 and 90 days, so the
longer period goes where the delay is built in, such as schools after holidays, and not to every card. A cap of 45 days
was rejected because 5 of the 40 disputes came later. Olu, for operations, wanted 90 days for every bounced or failed
record with an open entry, because a shorter cap ends such cases in "we cannot tell". The lead architect settled on 60
days, and 90 for institutional cards only, because a long default for every card keeps a quarter of a year of patron
data for about one case in eight. The decision is reopened if the desk shows closure-related disputes regularly
arriving after day 60; see [Risks and technical debt](11-risks-and-technical-debt.md#a-delivery-record-may-be-erased-before-a-late-dispute).

In week 6 the desk worklist reminds the desk of every open "address bounced" entry, so that a case is handled, or
consciously left open, before the cap, and not left to expire unnoticed.

The anonymous counts answer "did the night run", where the delivery record answers one patron's case.

### Erasing and restoring delivery records

`notifier` runs a nightly erasure run of its own, a third run beside those of `lending` and `membership`. ADR-9 does
not place it in the night's order, so whether the nightly backup waits for it is not decided. It erases what fell due, writes each erasure to an erasure journal like those of
`lending` and `membership`, holding no values, and catches a missed night up. A late erasure here is a breach like any
other (see [A late erasure may be a privacy breach](11-risks-and-technical-debt.md#a-late-erasure-may-be-a-privacy-breach)).
After a restore the delivery record is replayed like the erasure journal, and the replay is a step of the restore
runbook, so that the guard against duplicates survives the restore.

### Processors

If a provider sends mail or print on the library's behalf, it is a processor that sees addresses and names. It needs a
processing agreement before hand-off. The library requires that it keeps nothing beyond its own delivery logs, for at
most 30 days. The city has not confirmed what the relay keeps; see
[The city mail relay is outside our control](11-risks-and-technical-debt.md#the-city-mail-relay-is-outside-our-control).
The provider is the city mail relay, so the city is the processor and the agreement is with the city; see
[City mail relay](03-context-and-scope.md#city-mail-relay). The one e-mail or letter of the move-out notice goes
through `notifier` under the same rules, so that no second path for contact data exists.

> **Learn more**
> [ADR-9: Reminders reveal no reading history and their delivery records are erased on fixed periods](../adr/0009-reminders-reveal-no-reading-history-and-their-delivery-records-are-erased-on-fixed-periods.md)
> gives each rule with its reason, the rejected options and the dissent.

## Privacy and data retention

`membership`, `lending`, `patron-portal` and their logs hold who our patrons are and what they read. The library keeps
only what serves a purpose it can name, for as long as that purpose lasts, and erases the rest in nightly runs that need
no desk or operations work; Library operations checks at the morning check, its check at 07:00 each morning, that they
succeeded (ADR-6).

### Retention periods

Take a book returned on 1 March. Until 31 March the loan still carries the card number, so a librarian can settle an
"I returned that" question. On 31 March `lending` erases the card number, and the loan becomes an anonymised loan: it
keeps only copy, branches, channel and the checkout and return month for statistics, and no loan id. A month, unlike an
exact day, cannot point at one person in a small branch. If a charge on that loan is still open, the card number goes on
the day the charge is paid or cancelled instead, and at the latest 180 days after the return, whatever the state of the
charge (ADR-29).

The same idea, a fixed period tied to a purpose, applies to all patron data:

| **Data** | **Kept** | **Source (ADR-6 point unless stated)** |
|:--|:--|--:|
| Returned loan with card number (reading history) | 30 days after return; with an open charge, until it is paid or cancelled and at most 180 days after return | 1, amended by ADR-29 |
| Lost or presumed-lost loan with card number and loan id | 1 year after it became lost, whatever its charge state; the anonymised loan keeps no loan id | 2, amended by ADR-29 |
| Opted-in history in `patron-portal` | Until the patron opts out; then erased the same day | 3 |
| Name, date of birth, contact details, register-check result, commuter proof and state history of a closed card | Up to 30 days after closure | 4 |
| Tombstone of a closed card: the few fields kept after closure (card number, kind, closure date, closure reason) | 2 years after closure | 4 |
| State history entry of an open card | 2 years | 5 |
| Register-check result and commuter proof | Latest only, replaced at renewal, never beyond the card | 6 |
| Guardian link | Until the child card becomes an adult card or is closed | 7 |
| Card link | Until the card is closed or relinked | 8 |
| Guardian-linked account | Until it is revoked or closed | 8 |
| *Unchecked* marker and re-check result | 30 days after the re-check | 9 |
| Note on a manual suspension | Until the suspension is lifted | 10 |
| Messages in the broker, not consumed or replayed | 7 days; not backed up | ADR-32 point 15 |
| Accepted delivery record of `notifier` | 30 days after the outcome | ADR-9 point 8 |
| Bounced or failed delivery record | 7 days after its worklist entry closes; while the entry is open, 60 days after the outcome (90 days for an institutional card) | ADR-9 point 8 |
| Anonymous counts of `notifier` | 13 months | ADR-9 point 13 |
| Opt-out flag for the "due in 3 days" reminder | With the card, as its other data | ADR-9 point 6, ADR-6 point 4 |
| Application logs | 30 days | 12 |
| Audit log of reading-history look-ups | 1 year | 12 |
| Erasure journal entries | 35 days | 18 |
| Backups | 35 days | 20 |

A failed card-link attempt, kept in `membership` with hashed identifiers only, is erased 24 hours after the attempt or
when the card is linked at the desk, whichever comes first (ADR-7, point 4; see
[Linking a card safely](#linking-a-card-safely)).

A few rules shape these periods:

- A patron opting in to keep their own history makes an active choice in `patron-portal`. It is never pre-ticked and
  never offered on a child card or a guardian-linked account.
- The tombstone takes its closure reason from a fixed list (patron's request, left the register, expired). The card
  number is never reissued, so a late dispute can still be matched to the card.
- A manual suspension takes its reason from a fixed list (dispute, damaged card, suspected misuse, other), which stays
  in the card's state history. Its optional note is erased when the suspension is lifted and never written to a log,
  so free text about a patron does not outlive its purpose.

Disputes older than the 30 days of application logs are explained from the retained records: the card's state history
and, while the loan is not anonymised, the loan record. How the desk explains a charge is open; see
[Risks and technical debt](11-risks-and-technical-debt.md#how-a-charge-is-explained-and-billed). Where another decision promises that a case can be explained from logs alone, that promise holds within the 30
days.

### Nightly erasure runs

`lending` and `membership` each run one erasure run a night. The run erases and anonymises the records that have reached
their date under ADR-6 points 1 to 10, as amended by ADR-29 for returned and lost loans, writes each erasure to the
erasure journal, and removes journal entries older than 35 days. The erasure journal holds only record id, rule and
date erased, never the erased values. `notifier` runs a nightly erasure run of its own for its delivery records; see
[Erasing and restoring delivery records](#erasing-and-restoring-delivery-records).

Logs and backups fall outside the erasure runs. Application logs and the audit log are deleted from every log store and
its copies when their own period ends (point 12), and backups expire after 35 days (point 20).

The night runs in a fixed order:

1. The overdue run of `lending`, within 30 minutes (see [A re-runnable overdue run](#a-re-runnable-overdue-run))
2. The reconciliation of `lending`, which asks the city payment service for the state of every open charge on a
   returned loan, within 10 minutes
3. The erasure runs of `lending` and `membership`
4. The nightly backup, which starts once both erasure runs have finished, or at 05:00 at the latest

The erasure run does not wait for the reconciliation. When the reconciliation has failed or not finished, an alert
reaches Library operations and the erasure run goes on, so that a failing payment service never delays other erasures.
The morning check re-runs the reconciliation by hand, and a re-run changes nothing already settled.

A second run on the same night leaves every record and the journal unchanged, so a run can be repeated safely. A missed
night is caught up by the next run without a manual step.

### Backups and restores

Backups run nightly, are encrypted and are kept 35 days. The erasure journal is backed up on the same schedule and is
never copied into application logs.

After every restore, the erasure journal is replayed and both erasure runs follow at once, before the desk tooling
reopens. Because the runs erase again whatever is past its date, no restore brings an erased record back, not even
from a backup forced at 05:00 whose journal lacks that night's last erasures. A record leaves the live stores on its
due date and the backups at most 35 days later, when the last backup holding it expires. The journal replay and the
runs make a restore take up to 15 minutes longer. These statements cover the runs of `lending` and `membership`. `notifier` also
replays its delivery record after a restore, as a step of the restore runbook, and its place in the backup ordering is
not decided.

The [move-out file](#the-move-out-file) is kept out of backups so that its 7-day deletion holds in backups too: no
backup ever holds a non-patron from it. It lands in a staging area excluded from the backup, and only the result of the
matching ("left the register on <date>") enters the backed-up card records. A file lost before matching is requested
again from the register.

### Who sees reading history

Each channel shows a patron's data to a different person, under different conditions:

- **Patron in `patron-portal`:** sees their card record, open loans, open charges and, if opted in, their own history
- **Guardian in `patron-portal`:** sees the open loans and fees of each child card they co-sign, never its returned
  loans, and nothing of it once it becomes an adult card (ADR-7)
- **Child with a guardian-linked account in `patron-portal`:** sees the open loans and open fees of their own card,
  never its returned loans; from 16 they link their own city identity and may opt in to a history (ADR-7)
- **Librarian at the desk:** sees a card's current loans only (open loans, unchecked loans, open charges), after
  scanning or typing its number
- **Librarian with the patron present:** sees the card's reading history only while the patron stands at the desk and
  asks, after recording "patron present" in the desk tooling. This never includes an opted-in history, and the view
  ends when the card is closed in the desk tooling or after 5 minutes without activity.
- **Hotline:** never records "patron present" and never sees reading history; callers are pointed to `patron-portal` or
  the desk

Any other request from a patron for their data is answered by the desk within 30 days. It includes the audit entries
on their card: when and where their reading history was opened at the desk (branch and time, not the librarian's
name).

### Audit log

Every card look-up goes to the application log. Every reading-history look-up goes to the audit log with librarian,
branch, card number and time, never which loans were viewed, so the audit log does not become a second reading
history. Only the privacy expert and the Head of library operations read the audit log, and each read is itself
audited.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> gives every rule with its reason and the options that were rejected.

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register and its move-out file, the city
  identity provider, the library staff directory, the regional union catalogue, the city payment service and the city
  mail relay
- See [Building block view](05-building-block-view.md) for card kinds and states, what `patron-portal` shows, the
  `catalogue` component that applies the rules on titles and copies, and the loan rules of `lending`
- See [Runtime view](06-runtime-view.md) for sign-in, card linking and a provider outage step by step, and for the
  outbox and the overdue run at work in the loan flows
- See [Quality requirements](10-quality-requirements.md) for how these rules are tested, including sign-in, erasure,
  restore and desk access
- See [Risks and technical debt](11-risks-and-technical-debt.md) for what can still go wrong with sign-in, late
  erasures and forced backups, and what remains open about copies and loans

*No controls or discipline labels on elements.*

[← Deployment View](07-deployment-view.md) · [Contents](../index.md) · [Architecture Decisions →](09-architecture-decisions.md)

---

*Architecture v1.1.56. Generated from the sources; do not edit.*
