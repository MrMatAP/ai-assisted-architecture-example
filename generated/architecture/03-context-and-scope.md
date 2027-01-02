# 3. Context and Scope

<!-- arc42 §3 Context and Scope: Delimit the system from its communication partners. The context diagram and the partner table follow from the model; explain the business context here. -->

# Context and scope

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
which systems outside Library lending it relies on: the city resident register, to decide who may borrow, the regional
union catalogue, for the titles it lends, the city identity provider and the library staff directory, to know who is
signing in, the city payment service, which holds the fees patrons owe, the city's message broker, which carries
the loan events, and the city mail relay, which sends the reminders. You know what passes between them and
Library lending, and what stays outside the library's control.

## Business context

Take a person who lives in the city and asks for a library card at the desk. The librarian does not judge where the
person lives. `membership`, the part of Library lending that owns library cards, asks the city resident register
whether the person is listed and issues a resident card if the register confirms it. Two years later, at renewal, it
asks again.

The same person later opens the patron portal to renew a book. They do not get a library password. The portal sends
them to the city identity provider, where they sign in with the account they already hold with the city, and the
portal then shows the loans of their card.

The library relies on seven systems it does not build:

- **City resident register.** The city's authoritative source of residency, used so that the desk and the portal apply
  the same rule rather than each librarian judging residency case by case as the desk does today
- **City identity provider.** The city's sign-in for residents and guests, used so that the library keeps no passwords
  for adults
- **Library staff directory.** The library's own directory of staff accounts, used to sign librarians in to the desk
  tooling
- **Regional union catalogue.** The region's bibliographic catalogue, used so that titles are maintained once for the
  region rather than by each library
- **City payment service.** The city's payment platform, used so that the library builds no ledger of its own for the
  fees patrons owe
- **City message broker.** The city's managed broker, used so that the library runs no messaging platform of its own
  for loan events and lost-copy events
- **City mail relay.** The city's existing mail relay, used so that the library runs no mail servers of its own to send
  reminders

What the person then borrows is described at two levels. A *title* is a work in one edition, with author, title,
edition and subjects. Patrons search for titles. A *copy* is one physical item of a title, with its own barcode and one
home *branch*. The desk lends copies, and librarians maintain them. Library lending keeps both titles and copies, but
they come from different places.

The person borrows a copy at the desk or at a self-service kiosk for 21 days, and may bring it back to any branch. If
it comes back late or damaged, or is lost, the fee is not kept by the library: it becomes a charge in the city's
payment platform, which the patron pays there.

### City resident register

The city resident register belongs to the city, not the library, and the library cannot change how it works. It offers
the library two things:

- **Residency queries.** `membership` queries the register when a person signs up for a resident card and at every
  renewal. On a child's 16th birthday it also needs the register to confirm residency before the child card becomes an
  adult card.
- **The nightly move-out file.** Every night the register publishes a file of every resident who left the city. Most
  people in it are not patrons. `membership` reads the file and matches it against active resident cards.

The register already publishes the move-out file and offers no live feed, so the library learns of a move out of the
city only through the next nightly file.

| **Exchange** | **When** | **What `membership` Keeps** |
| --- | --- | --- |
| Residency query | Sign-up and renewal of a resident card, and a child card's 16th birthday | The result and its date, nothing else from the register |
| Move-out file | Every night | For a holder of an active resident card only, "left the register on <date>"; the file itself is deleted within 7 days |

What `membership` does with these data, and why it keeps so little, is explained in
[Crosscutting concepts](08-crosscutting-concepts.md#privacy-of-eligibility-data).

### When the register is unavailable

Because the register is outside the library's control, it can be down while the desk is open. During such an outage the
desk issues provisional resident cards valid for 30 days, so that no new resident is turned away. Library operations
receives alerts when register checks keep failing or the move-out file is late; see
[Quality requirements](10-quality-requirements.md#alerting-without-night-on-call) for the thresholds.

### City identity provider

The city identity provider also belongs to the city and is outside the library's control. A person's account there is
their *city identity*: either a resident account, or a guest account that the city issues to anyone with a verified
e-mail address. Commuters and teachers who live elsewhere use a guest account, so no adult needs an account with the
library.

`patron-portal` signs adult patrons in through the provider with OpenID Connect, using the authorization code flow with
Proof Key for Code Exchange (PKCE). Guardians and responsible teachers sign in the same way, with their own city
identity. The provider issues no accounts to anyone under 16, which is why children sign in differently; see
[Crosscutting concepts](08-crosscutting-concepts.md#authentication-and-identity).

| **Exchange** | **When** | **What The Library Takes** |
| --- | --- | --- |
| Patron sign-in | Every sign-in to `patron-portal` with a city identity | The subject identifier, display name and verified e-mail address, nothing else |

That the city issues guest accounts to non-residents at no cost and without a residency check is still an assumption,
to be confirmed in writing with the city identity service; see
[Risks and technical debt](11-risks-and-technical-debt.md#commuters-can-sign-in-only-if-the-city-issues-guest-accounts).

### When the city identity provider is unavailable

While the provider is down, `patron-portal` keeps offering catalogue search without sign-in and shows a banner, children
keep signing in with their guardian-linked accounts, and the desk works as usual. Lending does not stop. The banner
comes on and goes off automatically; see
[Quality requirements](10-quality-requirements.md#patrons-learn-of-a-provider-outage-from-the-library).

### Library staff directory

Librarians do not sign in with their city identity. The desk tooling signs them in with the library staff directory
over OpenID Connect, and their role in the desk tooling comes from their groups in the directory. Staff accounts and the
process for staff who leave already live in the directory, so a librarian's access ends when they leave the library.

### Regional union catalogue

The regional union catalogue is the bibliographic catalogue maintained for the region. It supplies every title except
local titles. `catalogue`, the part of Library lending that owns titles and copies, imports its titles once a night,
and each run either applies completely or not at all.

The union catalogue is outside the library's control. Its records are maintained regionally, so a wrong author or a
missing subject is corrected there and not in Library lending. Imported fields are never edited locally, and the next
nightly import would overwrite such an edit anyway. The union catalogue holds no copies, and the import never touches
the replacement price that librarians set on each copy.

### City payment service

The city payment service is the city's payment platform. Like the register, it belongs to the city and is outside the
library's control. The city already runs it, so the library builds no ledger of its own: the payment service takes
payment, and `lending`, the part of Library lending that owns loans, raises and cancels charges in it.

| **Exchange** | **When** | **What the Payment Service Receives** |
| --- | --- | --- |
| Late fee | Once, when an overdue copy comes back, on adult cards only | Charge id and amount |
| Replacement charge | When a librarian marks a presumed-lost copy lost | Charge id and amount |
| Damage charge | When a librarian judges a returned copy damaged at the desk | Charge id and amount |
| Cancellation | When a lost copy comes back within a year | The cancellation of that loan's replacement charge |

A charge carries the charge id and the amount only, never a card number, name or title. The payment service belongs to
the city and must not learn what a resident reads. See
[Crosscutting concepts](08-crosscutting-concepts.md#privacy-of-charges).

`lending` calls the payment service over HTTPS with a JSON body, through the service's published REST API v3. The
service's own OpenAPI document, `https://developer.city.example/payments/v3/openapi.json`, describes it, and the city
owns it. The library wrote no contract of its own for this boundary: the model records the URL as the
*realization* of the relationship, the place where the published contract lives. `lending` pins v3, read on
2027-01-02, and uses the charge id as the idempotency key, so a retried call raises no second charge (ADR-32, point 9).
The pinned version is recorded in the description of the relationship, never in the URL (ADR-79, point 10).

`lending` also needs to know when a charge is settled, because a returned loan gives up its card number on the day its
open charge is paid or cancelled, or 180 days after return at the latest. Two exchanges tell it:

| **Exchange** | **When** | **What `lending` Receives** |
| --- | --- | --- |
| Charge-state webhook | When the payment service sees a charge paid or cancelled | Charge id, state and a timestamp, nothing else |
| Nightly reconciliation | Every night, after the overdue run and before the erasure runs | The state of every open charge on a returned loan, asked for by `lending` |

The webhook is an HTTPS-only POST with a JSON body, signed with HMAC-SHA256 in the header `X-Payment-Signature` with a
shared secret that Library operations rotates yearly. The payment service's published webhook description,
`https://developer.city.example/payments/v3/webhooks.html`, describes the callback and is the realization of that
relationship; the city owns it, and the version is again v3, read on 2027-01-02. `lending` receives the call at
`/v1/webhooks/payment-state`, which its own API contract declares (see
[Building block view](05-building-block-view.md#how-lending-talks-to-its-neighbours)). It is the payment service's
standard integration, already used for parking and waste fees.
The payment service retries a lost webhook for 72 hours; the reconciliation catches what is still missing after that,
so that a lost notification cannot keep a card number on a loan. Neither exchange carries a card number. The receiving
endpoint declares only the charge id, the amount or state, and the timestamp; any other field in a callback, a card
number included, is dropped on receipt and never logged or stored (ADR-79, point 13). A city write-off arrives as a
cancellation.

Unpaid fees do not stop anyone from borrowing, so the payment service is never on the checkout path. While it is down,
`lending` keeps the charges in its ordered outbox and delivers them once the service answers again; see
[Crosscutting concepts](08-crosscutting-concepts.md#the-ordered-outbox).

### City message broker

The loan events of `lending` and the lost-copy events of `catalogue` travel through a message broker that the city's IT
department already runs. It speaks AMQP 0-9-1 over TLS, and the library uses two exchanges on it: `loan-events` and
`copy-events`. The library did not build it and does not patch it. The city's IT department runs and patches the
broker, and Library operations owns only the queues, bindings and dead-letter replay of the library's own components.

The broker keeps a message that nobody has consumed or replayed for 7 days at most and is not backed up, because a
queued message holds a card number. What this means in practice is explained in
[Crosscutting concepts](08-crosscutting-concepts.md#interfaces-and-the-broker-without-patron-data). A named city
contact and an escalation path for a broker outage are still to be recorded, and so is the library's access to the
broker's queue depth; see [Risks and technical debt](11-risks-and-technical-debt.md#the-broker-belongs-to-the-city).

The library's own contracts describe what the two exchanges carry. Each is an AsyncAPI document whose payload objects
admit no field beyond those declared, and the broker must not log message bodies, because a card number is patron
identity; see [Building block view](05-building-block-view.md#how-lending-talks-to-its-neighbours).

### City mail relay

Reminders reach patrons as e-mails and letters, and the library sends neither itself. The city already runs a mail
relay, and `notifier`, the part of Library lending that delivers reminders, hands its messages to it. The relay belongs
to the city and is outside the library's control. The library runs no mail servers.

| **Exchange** | **When** | **What the Relay Receives** |
| --- | --- | --- |
| E-mail | As each reminder falls due | The recipient's address and message text with a due date and a number of items |
| Letter batch | Once a day, with a cut-off at 06:00 | The recipients' names and postal addresses and one message each, with the same content |

The 06:00 cut-off lets the 07:00 morning check see whether the batch went out. A message never names a title or author,
also not in a subject line or on an envelope, because e-mail travels in clear text and letters are opened by others at
home. The relay therefore sees addresses and names, but never what anyone reads.

Because the relay sees addresses and names, the city is the processor, and the processing agreement is with the city. It
must exist before `notifier` hands messages over. The library requires that the relay keeps nothing beyond its own
delivery logs, for at most 30 days. The city has not yet stated in any document the library holds whether the relay
keeps messages or logs, or for how long, so that requirement is not a confirmed fact. `notifier` treats a delivery as
failed when the relay reports a bounce or a rejection, or gives no accepted answer within 24 hours. How `notifier` then
retries and what the desk does is described in [Building block view](05-building-block-view.md#notifier).

The city has published no document for the relay, and none is known. The exchange is therefore described by a *Contract
Proposal* in prose, `drafted/contracts/city-mail-relay/city-mail-relay.md`, which the owner of `notifier` writes because
that owner alone knows what is sent. It says that the relay receives the recipient's address and the message text, and
no title, author or other reading history. It also records the missing statement about retention as an open point, and
Privacy does not approve the contract until the city gives that statement. The proposal stands until a URL to a
published city document replaces it in the model (ADR-79, point 9). The model names SMTP (Simple Mail Transfer
Protocol) as the protocol of the exchange.

### Librarians and patrons

Librarians maintain the library's own holdings. They add and change copies, set and correct each copy's replacement
price, mark copies as in repair, lost or withdrawn, and put them back on shelf, including copies that arrive back at
their home branch after a return elsewhere. When an item such as a donation or a local pamphlet is missing from the
union catalogue, a librarian creates a *local title* for it so that it can still be lent. At the desk, librarians check
out and return copies, renew loans, judge damage and work the desk worklist.

Patrons check out and return copies and renew loans themselves at self-service kiosks, and return copies through book
drops, which are scanned when the branch next opens. In `patron-portal` they see and renew their loans, which the
portal does through `lending`, and look for titles and see which branches hold a copy on the shelf.

The generated context diagram shows librarians using `membership`, `lending` and `catalogue`, and patrons using
`lending` and `patron-portal`. It does not yet show patrons searching `catalogue`.

## Scope

Library lending has these parts so far:

- **`membership`** decides who may borrow: it owns the kinds of library card, their states and the eligibility rules,
  and applies the same rules at the desk, at kiosks and in the portal. It also holds the card links and
  guardian-linked accounts that decide which cards a signed-in person reaches.
- **`patron-portal`** is where patrons see and renew their loans. It signs patrons in and asks `membership` which cards
  they may act on.
- **`lending`**, the part that owns loans, asks `membership` whether a card may borrow now.
- **`notifier`** delivers the reminders among the loan events `lending` publishes, by e-mail or letter through the city
  mail relay. It keeps no contact data: it asks `membership` for the recipient and the address at the moment it sends.

`catalogue` decides what can be lent:

- **Inside Library lending:** copies with their barcodes, home branches, shelf marks (where a copy stands on the
  shelves), replacement prices and states, and local titles, which exist only here; and imported titles, held
  read-only and replaced only by the nightly import
- **Outside Library lending:** maintaining and correcting the bibliographic records of titles, which happens in the
  regional union catalogue

`lending` decides who has which copy:

- **Inside Library lending:** loans, their due dates, renewals and states, the loan limits per card, the loan events
  that drive reminders and suspensions, and which fees are raised and when
- **Outside Library lending:** fee balances and payment, which belong to the city payment service

What is kept of a closed card, a guardian link and a manual suspension is set by architecture decision record (ADR) 6;
see [Crosscutting concepts](08-crosscutting-concepts.md#retention-periods).

Not yet decided:

- How reservations are placed and served, on which a renewal's open-reservation check depends (issue #8)

How patrons are reminded is no longer open: ADR-9 sets it, see [Building block view](05-building-block-view.md#notifier).

> **Learn more**
> The decisions behind this page are ADR-3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> ADR-4,
> [Lending owns loans, lent for 21 days and returned at any branch](../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md),
> ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> ADR-6,
> [Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md),
> ADR-7,
> [Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md),
> ADR-9,
> [Reminders reveal no reading history and their delivery records are erased on fixed periods](../adr/0009-reminders-reveal-no-reading-history-and-their-delivery-records-are-erased-on-fixed-periods.md),
> ADR-29,
> [Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days](../adr/0029-lending-learns-of-payments-by-webhook-and-nightly-check-and-a-returned-loan-keeps-its-card-number-at-most-180-days.md),
> ADR-32,
> [Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker](../adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md),
> and ADR-79,
> [Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4](../adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md).
> The terms are defined in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Building block view](05-building-block-view.md) for what `membership`, `patron-portal`, `catalogue`, `lending`
  and `notifier` own and how they depend on one another
- See [Runtime view](06-runtime-view.md) for how a patron signs in and links a card, and how a copy is borrowed and
  returned and a loan renewed
- See [Crosscutting concepts](08-crosscutting-concepts.md) for how register, commuter-proof and charge data are kept
  private, how sign-in works, and
  [how imported and local titles are handled](08-crosscutting-concepts.md#imported-titles-are-read-only)
- See [Quality requirements](10-quality-requirements.md) for retention, alerting, capacity and sign-in targets
- See [Risks and technical debt](11-risks-and-technical-debt.md) for the dependence on the city identity provider, and
  what depending on the union catalogue and the city payment service means

[![Library lending: system context](../diagrams/context.svg)](../diagrams/context.png)

| Partner | Direction | What | Protocol | Inside |
|---|---|---|---|---|
| City identity provider | out | The portal signs patrons in with OpenID Connect (authorization code flow with PKCE) and receives only the subject identifier, display name and verified e-mail address. | HTTPS | Patron portal |
| City mail relay | out | Notifier hands e-mails to the relay as they fall due and one letter batch a day with a cut-off at 06:00. A message carries a due date and a number of items, never a title or author, also not in a subject line or on an envelope. The library requires that the relay keeps nothing beyond its own delivery logs, for at most 30 days; the city has not confirmed it. | SMTP | Notifier |
| City payment service | in | The payment service tells lending through a signed webhook when a charge is paid or cancelled, carrying only charge id and state and no card number, so that lending can erase the card number from the returned loan. We build against the city's published version v3, read on 2027-01-02. | HTTPS | Lending |
| City payment service | out | Lending raises and cancels late, replacement and damage charges carrying only charge id and amount, and never a card number, name or title. Every night lending also asks for the state of each open charge on a returned loan, by charge id, to catch what the webhook missed. We build against the city's published version v3, read on 2027-01-02. | HTTPS | Lending |
| City resident register | out | Membership queries the register at sign-up, at renewal and on a child card's 16th birthday, and consumes its nightly move-out file. |  | Membership |
| Librarian | in | The librarian sets and corrects a copy's replacement price, marks copies lost, in repair or withdrawn, and scans copies arriving at their home branch back on shelf. |  | Catalogue |
| Librarian | in | At the desk, the librarian checks out, renews and returns copies, lends unchecked loans while membership is down, records damage and works the desk worklist of presumed-lost and re-checked loans. |  | Lending |
| Librarian | in | At the desk, the librarian issues and renews library cards for patrons, records commuter proof and suspends cards or lifts suspensions by hand. |  | Membership |
| Library staff directory | out | The desk tooling signs librarians in with OpenID Connect against the staff directory and takes their role from directory groups. | HTTPS | Membership |
| Patron | in | At a self-service kiosk the patron checks out, renews and returns copies, and drops copies in a book drop for return at the first scan. |  | Lending |
| Patron | in | Patrons, guardians and responsible teachers sign in with their city identity, children with a guardian-linked account, to see and renew loans; anyone may search the catalogue without signing in. |  | Patron portal |
| Regional union catalogue | out | Catalogue imports titles nightly from the regional union catalogue, all-or-nothing per run. |  | Catalogue |

[← Constraints](02-constraints.md) · [Contents](../index.md) · [Solution Strategy →](04-solution-strategy.md)

---

*Architecture v1.1.54. Generated from the sources; do not edit.*
