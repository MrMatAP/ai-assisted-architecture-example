# 5. Building Block View

<!-- arc42 §5 Building Block View: The static decomposition into building blocks. The overview and the black-box table follow from the model; explain the rationale here. -->

# Building block view

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know why
one building block, `membership`, decides who may borrow and which cards a signed-in person reaches, another,
`catalogue`, owns titles, copies and their states, and a third, `lending`, owns loans; how `notifier` turns the
loan events into reminders that reveal no reading history; what each owns, and what `patron-portal` and the rest of Library lending may ask of them. You also know
the protocol and specification of each boundary of `lending`, and how loan events travel between the building blocks.

## Membership

A patron borrows a book at the desk or at a self-service kiosk. Before the loan goes through, `lending` asks
`membership` one question: may this card borrow now? `membership` answers from the patron's library card. `lending`
never works out the answer itself. It asks the same question when a patron renews a loan, whatever the channel.

A library card is the membership of one patron, of one kind and in one state. The kind fixes how eligibility is
checked; the state says whether the patron may borrow now.

### Card kinds

| **Kind** | **Issued to** | **Eligibility check** |
| --- | --- | --- |
| Resident | An adult listed in the city resident register | The register, at sign-up and every renewal |
| Commuter | An adult who works or studies in the city but lives elsewhere | A librarian checks proof of employment or enrolment |
| Child | A person under 16, with a guardian | The guardian holds an active adult card, co-signs and is liable for the child's loans |
| Institutional | A school in the city | The school is in the city and names a responsible teacher |

Commuters are about 8% of today's cardholders, which is why a residents-only rule was rejected. The age of 16 matches
today's card rules and the school-leaving age.

### Card states

A card is active, suspended, expired or closed. `membership` moves it between states on these facts:

- **Validity.** A card is valid for 2 years, which halves the desk visits of today's yearly renewal. At renewal,
  residents are checked against the register again and commuters show fresh proof. During a register outage the desk
  issues provisional resident cards valid for 30 days; see
  [Context and scope](03-context-and-scope.md#when-the-register-is-unavailable).
- **Suspension.** A card is suspended while any of its loans is more than 14 days overdue or while it is reported
  lost, and becomes active again on its own once the cause clears. A child card is also suspended while its guardian's
  card is suspended or closed. Librarians may suspend a card or lift a suspension by hand, with a recorded reason.
- **Coming of age.** On the 16th birthday a child card becomes an adult card that day if the register confirms
  residency; otherwise the card is flagged for the desk.
- **Moving out.** When the nightly move-out file lists the holder of an active resident card, the card stays active
  for 60 days and the patron receives one e-mail or letter offering to turn it into a commuter card at the desk. After
  60 days without proof of work or study in the city, the card is suspended so that loans can only be returned, and it
  closes once no loan is open.
- **Closure.** A card closes on the patron's request, after a move out of the city as above, or 2 years after expiry
  with no open loan.

`membership` learns about overdue loans from the loan events `lending` publishes. It takes the day-14 overdue, returned
and lost events, suspends a card on the first and lifts the suspension as soon as no loan of the card is more than 14
days overdue and no other cause holds. A presumed-lost loan still counts as overdue and keeps the suspension; a return
of the copy, or a librarian marking it lost, clears it. A patron who returns a long-overdue book can borrow again at
once, without a desk visit.

### Who may act on a card

`membership` also decides which cards a signed-in person reaches, so that the portal never works this out on its own,
as architecture decision record (ADR) 7 sets out. It holds two kinds of record for this:

- **Card links.** A card link pairs a city identity's subject identifier with exactly one library card number. One
  identity per card and one card per identity keeps "who is this patron" unambiguous.
- **Guardian-linked accounts.** A guardian-linked account is a sign-in for a child card: a username and a 6-digit PIN
  (personal identification number), created and revoked by the child's guardian. `membership` stores the PIN only as a
  salted hash.

A guardian or responsible teacher reaches a child or institutional card because `membership` names them on it, never
through a second card link. Being named on the card already says who may act on it.

Librarians sign in to the desk tooling of `membership` with the library staff directory, and their role comes from
their directory groups; see [Context and scope](03-context-and-scope.md#library-staff-directory).

## Patron portal

`patron-portal` is where patrons, guardians, responsible teachers and children with a guardian-linked account see and
renew their loans. Anyone may search the catalogue there without signing in. The portal renews loans through the same
`lending` operation as the desk and kiosks, also for a guardian-linked account, and never checks out.

The portal keeps no passwords. It signs adults in through the city identity provider and takes only the subject
identifier, display name and verified e-mail address. It then asks `membership` for the cards that identity reaches,
creates card links at the first sign-in, and checks a child's username and PIN against `membership`. What a signed-in
person sees depends on how they reach the card:

| **Who** | **Reaches** | **May** |
| --- | --- | --- |
| Patron with a city identity | Their own card, through its card link | See and renew their loans |
| Guardian | Each child card they co-sign | See the card's open loans and fees, never returned loans |
| Responsible teacher | Their school's institutional card | Act on the card for the class sets |
| Child with a guardian-linked account | Their own child card | View loans, renew and search; never change personal data or link cards |

A guardian loses all access to a child card on the day it becomes an adult card, and the guardian-linked account closes
that day. From 16 the card and its history belong to the teenager alone, who then links their own city identity.

The steps of a sign-in are described in [Runtime view](06-runtime-view.md), and the rules behind them in
[Crosscutting concepts](08-crosscutting-concepts.md#authentication-and-identity).

## Why one owner of eligibility

`membership` owns card kinds, states and eligibility in one place, so the desk, the kiosks and the portal apply the same
rules. Deciding eligibility inside `lending` was rejected because the channels would drift apart. For the same reason
`membership`, not the portal, holds card links and guardian-linked accounts.

The price is a dependency: `lending` makes one eligibility call to `membership` for every checkout and every renewal,
and every sign-in to `patron-portal` asks `membership` which cards it reaches. The eligibility check has its own targets
in [Capacity and response time](10-quality-requirements.md#capacity-and-response-time), and sign-in has its own in
[Sign-in](10-quality-requirements.md#sign-in). When `membership` cannot be reached, the desk can still lend; see
[Lending](#lending) below.

Lifting suspensions by a nightly sweep in `membership` was rejected, because a patron who returns the book would stay
blocked until the next morning. `membership` reacts to the returned event instead.

`membership` depends in turn on the city resident register, an external system it queries and whose move-out file it
reads, and on the library staff directory for librarians' sign-in. `patron-portal` depends on the city identity
provider; see [Context and scope](03-context-and-scope.md).

## Catalogue

`catalogue` owns titles, copies, copy states and each copy's replacement price. It is their single source of truth.

### Responsibilities

- Import titles nightly from the regional union catalogue, all-or-nothing per run
- Keep local titles and replace each one with the union record when one appears, keeping its copies
- Let librarians add, change and withdraw copies: barcode, home branch, shelf mark (where the copy stands on the
  shelves), replacement price and state
- Accept the states *on loan*, *in transit* and *on shelf* from `lending` at checkout and return, and every other
  change from librarians, including the arrival scan that puts a copy back on shelf at its home branch
- Tell `lending` when a librarian marks a copy lost, in repair or withdrawn
- Look up a copy by its barcode, and show patrons which branches hold a copy of a title on the shelf
- Log every copy state change and report metrics on copies and imports

`catalogue` does not edit imported fields, and it never deletes a copy because an import dropped or merged its title.
It keeps the copies and flags the title for a librarian instead.

### Replacement price

Every copy carries a replacement price: what it costs to replace that physical item. A librarian sets it when adding
the copy, and only librarians change it; the nightly import never touches it. Copies migrated without one get 25.00.
`lending` reads the price when it raises a replacement or damage charge. A flat fee per title kept in `lending` was
rejected, because prices differ per copy and librarians already maintain copies in `catalogue`.

### Neighbours

- **Regional union catalogue:** the external source of titles, read by the nightly import
- **`lending`:** looks up copies at checkout, reads replacement prices, and sets copies on loan, in transit or on shelf
  through its ordered outbox. `catalogue` in turn tells `lending` when a librarian marks a copy lost, in repair or
  withdrawn, so that `lending` can turn the loan lost or close it.
- **Librarians:** the only people with a write path for copies and replacement prices. Patrons and other components
  have no write path, apart from the state changes `lending` makes.

## Why one owner of copy state

`catalogue` is the only store of a copy's state, and each change of state has one kind of writer. `lending` changes it
only through `catalogue`; it never keeps a copy state of its own. If both `lending` and `catalogue` held a copy's state,
the desk and the portal could disagree about whether a copy is available.
[One owner for copy state](08-crosscutting-concepts.md#one-owner-for-copy-state) gives the full reasoning and the
writer of each state.

## Lending

`lending` owns loans and is the single source of truth for who has which copy. A *loan* is the lending of one copy to
one library card, from checkout to return. `catalogue` only mirrors what follows from it, by holding the copy on loan,
in transit or on shelf. One owner per fact keeps checkout and return testable.

### Responsibilities

- Check out copies at the desk and at kiosks, renew loans in every channel and return copies at any branch, each
  through one operation that every channel uses
- Enforce the loan limits per card: 20 open loans on an adult card (resident or commuter), 10 on a child card and 60 on
  an institutional card
- Run the nightly overdue run, which publishes the due-in-3-days and overdue events and moves loans 42 days overdue to
  *presumed lost*
- Publish loan events: due in 3 days, overdue on day 1, 7 and 14, returned and lost
- Raise and cancel late, replacement and damage charges in the city payment service
- Take the state of a charge from the payment service's signed webhook, and check every open charge on a returned loan
  in a nightly reconciliation
- Lend *unchecked* loans at the desk while `membership` cannot be reached, and re-check them once it answers
- Keep the desk worklist of presumed-lost loans and of re-checked loans whose card may not borrow
- Deliver copy-state changes, events and charges to the other components through one ordered outbox

### The loan record

A loan holds its loan id, copy barcode, card number, checkout branch and channel, checkout date, due date, renewal
count, return date and branch, and state, and no other patron data: no name, address or title. Its state is *open*,
*returned*, *presumed lost* or *lost*.

| **Rule** | **What It Says** | **Why** |
| --- | --- | --- |
| Loan period | 21 days for every card kind | One rule is simpler to explain at the desk and to test than one per kind |
| Renewals | At most two, each to 21 days from the day of renewal | Every channel follows the same rules |
| Renewal refused | While the title has an open reservation, while the card may not borrow now, or once the loan is more than 7 days overdue | Reserved titles must reach the next patron; a short grace avoids desk visits |
| Return | At any branch, at the desk, at a kiosk or in a book drop; the first scan closes the loan | Patrons need not travel to the branch they borrowed from |
| Book drop | Dated to the last day the branch was open before the scan | Patrons are not charged for nights nobody could scan the drop |
| Late fee | 0.20 per opening day overdue, capped at 6.00 per copy, raised once at return, never on child or institutional cards | One charge per loan keeps payment traffic small |
| Presumed lost | 42 days overdue; the loan goes to the home branch's desk worklist | Only librarians set copies lost |
| Lost | When a librarian marks the copy lost; a replacement charge of the copy's replacement price plus 5.00 | The charge matches what the copy costs to replace |
| Found within a year | The loan becomes returned, the replacement charge is cancelled, the late fee stays up to the cap | Patrons who find a book should be encouraged to bring it back |
| Damage | Judged only at the desk; a damage charge of at most the replacement price | A kiosk cannot judge damage |

Unpaid fees never block borrowing; only the overdue and lost rules of `membership` suspend a card. Damaged copies
returned at a kiosk are caught at shelving and handled at the desk within 3 days. A scan of a copy with no open loan
changes nothing in `lending` and shows the librarian the copy's current state, so double scans and stray copies never
create or close loans. How long closed loans are kept is set by ADR-6 as amended by ADR-29; see
[Crosscutting concepts](08-crosscutting-concepts.md#retention-periods).

### Neighbours

- **`membership`:** asked at every checkout and renewal whether the card may borrow now; receives the day-14 overdue,
  returned and lost events
- **`catalogue`:** asked for the copy at checkout and for its replacement price; told to set the copy on loan, in
  transit or on shelf; tells `lending` when a librarian marks a copy lost, in repair or withdrawn
- **`notifier`:** receives the loan events and delivers the reminders among them
- **City payment service:** the external platform where `lending` raises and cancels charges, and which tells
  `lending` by webhook when a charge is paid or cancelled; see
  [Context and scope](03-context-and-scope.md#city-payment-service)
- **`patron-portal`:** shows a signed-in patron's open loans and renews them through the same `lending` operation as
  the desk and kiosks, also for a guardian-linked account; it never checks out
- **Patrons and librarians:** patrons check out and return copies and renew loans at kiosks, and drop copies in book
  drops; librarians do the same at the desk, lend unchecked loans, record damage and work the desk worklist

### When a neighbour is down

A checkout waits on `membership` and then on `catalogue`. Everything after the loan is recorded goes through the
ordered outbox and never holds up the desk.

- **`membership` unreachable:** kiosks refuse checkouts. The desk may lend after checking the physical card, marking
  the loan *unchecked*, at most 5 unchecked loans per card per day. When `membership` answers again, `lending` re-checks
  every unchecked loan and puts those of cards that may not borrow on the desk worklist. A membership outage must not
  close the desk, nor let a stolen card empty a branch.
- **`catalogue`, `notifier` or the city payment service unreachable:** `lending` still records checkouts, renewals and
  returns. The copy is in hand, so the loan record is the truth, and the others catch up from the outbox.

What a renewal does while `membership` is unreachable is not decided; ADR-4 covers only desk checkouts.

### How lending learns that a charge is settled

`lending` exposes a webhook endpoint for the city payment service, `/v1/webhooks/payment-state`, declared in its API
contract. A webhook carries a charge id, a state and a timestamp, nothing else, and `lending` checks its signature
before it looks at anything. A webhook that fails the check, or whose timestamp is too old, is refused (a bad signature
with 401) and counted. One for an unknown or anonymised loan is acknowledged, logged and otherwise ignored. A retry or a duplicate
changes nothing, because the endpoint is idempotent on charge id and state.

Every night `lending` also runs a reconciliation: after the overdue run and before the erasure runs it asks the payment
service for the state of every open charge on a returned loan. It finds the settlements whose webhook was lost after
the payment service's 72 hours of retries. The erasure run does not wait for it. When the reconciliation has failed or
has not finished, an alert is raised and the erasure run goes on, so that a failing payment service never delays other
erasures.

An *open charge* is one that `lending` raised and that is not yet paid in full, cancelled by `lending` or written off by
the city, which the payment service reports as cancelled. A partial payment leaves it open. Once a loan is anonymised,
`lending` no longer raises, cancels or explains its charges; see
[Privacy of charges](08-crosscutting-concepts.md#privacy-of-charges).

### How lending talks to its neighbours

Every boundary of `lending` names a protocol and a specification, so an engineer can build and test one side without
asking the team on the other (ADR-32).

| **Boundary** | **Protocol** | **Contract, owned by** |
| --- | --- | --- |
| `lending` asks `membership` | HTTPS, JSON body | `drafted/contracts/membership/membership-api.openapi.yaml`, `membership` |
| `lending` asks `catalogue`, and sets copy states | HTTPS, JSON body; copy-state changes from the outbox are idempotent PUTs | `drafted/contracts/catalogue/catalogue-api.openapi.yaml`, `catalogue` |
| `patron-portal`, desk and kiosks use `lending` | HTTPS, JSON body | `drafted/contracts/lending/lending-api.openapi.yaml`, `lending` |
| Loan events to `membership` and `notifier` | AMQP 0-9-1 with TLS, exchange `loan-events` | `drafted/contracts/lending/loan-events.asyncapi.yaml`, `lending` |
| `catalogue` reports lost copies to `lending` | AMQP 0-9-1 with TLS, exchange `copy-events` | `drafted/contracts/catalogue/copy-events.asyncapi.yaml`, `catalogue` |
| `lending` raises charges | HTTPS, JSON body, payment service REST API v3 | The payment service's OpenAPI document, the city (v3, read on 2027-01-02) |
| The payment service reports a charge state | HTTPS POST, signed in `X-Payment-Signature` | The payment service's webhook description, the city (v3, read on 2027-01-02) |

The two boundaries of `notifier` are not boundaries of `lending` and are described in [Notifier](#notifier).

A contract that the library writes for its own boundary is a *Contract Proposal*: a document in this repository, under
`drafted/contracts/<provider-id>/`, that states what the providing component offers and what its consumers may rely on.
ADR-79 placed these documents there and amended ADR-32 in this one respect; the other decisions of ADR-32 stand.

The providing component owns each proposal, and its owner drafts it. `lending` provides two of the five proposals,
`membership` one and `catalogue` two. The desk and the kiosks use the same API as the portal, so there is one contract
to test.

The major version is kept inside each document rather than in a file name. A breaking change becomes a new major version
that runs side by side with the old one until every consumer has moved.

Each provider's build runs a *contract test*: a test that validates the provider's specification and its example
messages against the rules of the contract. The proposals go no further than a client, a stub and a contract test need.
Every operation or channel has its request and response or message schema, its declared error responses (status codes
and error body) per operation, and one example message.

An engineer may depart from a proposal when building against it, with no challenge and no change to the proposal. Only
a change of protocol, of the contract's owner or of the relationship is a challenge (ADR-76).

Two boundaries have no proposal of the library's own:

- **The city payment service.** The city publishes the contract, which the model records as a *realization*: the URL of
  a contract published outside the repository. The model points to the city's URLs and pins v3, read on 2027-01-02. The
  library only writes what it declares itself: the charge wrapper and the receiving endpoint
  `/v1/webhooks/payment-state`, which belongs to the `lending` API contract.
- **The city mail relay.** No published document is known, so `notifier` records a prose proposal; see
  [Sending through the city mail relay](#sending-through-the-city-mail-relay).

The rules that keep patron data out of these contracts are in
[Contracts are closed and public](08-crosscutting-concepts.md#contracts-are-closed-and-public).

Loan events go on one topic exchange, `loan-events`, of the city's managed broker. `membership` and `notifier` each
have their own durable queue, bound to the event kinds that component consumes, so a slow consumer never holds back the
other. Lending publishes with the routing key `loan.<eventKind>`; `membership` binds the kinds `overdueDay14`,
`returned` and `lost`, and `notifier` the four reminders. Delivery is at-least-once, and order per loan is kept per
queue, because lending publishes the events of a loan in order and each queue has a single active consumer. Consumers are idempotent on loan id, event kind and due date, so duplicates and retries, which are normal, change
nothing. A message is dead-lettered after 5 failed attempts. `catalogue` reports a lost copy as an event on the
exchange `copy-events` of the same broker; the event carries the copy and no patron data.

Kafka for the loan events was rejected, because the city already runs the broker and the volume, about 2,000 events a
day, is small. A synchronous call for lost copies was rejected, because it would need an outbox in `catalogue` too.
Calls and handlers are logged, measured and traced, and the privacy rules of the events are in
[Crosscutting concepts](08-crosscutting-concepts.md#interfaces-and-the-broker-without-patron-data).

## Why lending owns loans

Before ADR-4, nothing recorded who has which copy, until when, and what happens when it comes back late, lost or
damaged. Giving that to one component lets the desk, the kiosks and the portal follow one set of loan rules. `lending`
counts open loans, so it enforces the limits; `membership` only answers whether the card may borrow now.

Fees are deliberately left outside: the city already runs a payment platform, so the library builds no ledger, and
blocking borrowing on unpaid fees was rejected because it would put the payment service on the checkout path.

Copies stay at home. A floating collection, where a copy's home becomes the branch it was returned to, was rejected
because it drains small branches into the central one. A copy returned elsewhere is therefore *in transit* until a
librarian scans it at its home branch.

## Notifier

`notifier` turns loan events into reminders for patrons. `lending` decides when a patron is reminded, by publishing the
due-in-3-days and overdue day 1, 7 and 14 events; `notifier` decides how.

The difficulty is what a reminder may say. E-mail travels in clear text and letters are opened by others at home, so a
reminder that named a title would tell a whole household, or anyone reading the mail, what a patron reads. The simplest
reminder, "your book *Title* is due", is therefore rejected. A reminder names the due date and the number of items,
never a title or author, and points to `patron-portal` for the list, for example "3 items are due on 12 March, see the
portal". The same holds for an e-mail subject line and for the outside of a letter's envelope. It also names no card
number or barcode.

### Channels and recipients

`notifier` delivers by e-mail and by letter only: e-mail when the card holds an address, a letter otherwise. The desk
records the choice at sign-up and the patron can change it in `patron-portal`. Both channels need nothing beyond what
`membership` already holds. There is no SMS, because it would need a phone number the library does not collect. A later
channel needs its own decision that names the data it adds.

| **Card** | **Who is reminded** | **Where** |
| --- | --- | --- |
| Adult (resident or commuter) | The cardholder | The address or postal address on the card |
| Child | The guardian, for every reminder; the child receives none | The guardian's address or postal address; `notifier` is never given a child's own contact data |
| Institutional | The responsible teacher named on the card | The school's address on the card |

The guardian is liable for a child's loans, as the [card kinds](#card-kinds) show. `membership` owns the recipient, the channel and the
address, and gives them to `notifier` at send time.

### What a patron may switch off

A patron may opt out of the "due in 3 days" reminder only, by a flag on the card that `membership` owns, so the flag is
erased with the card. Every overdue reminder (day 1, 7 and 14) and the closing notice of the move-out grace period are
*service messages*: a patron cannot opt out of them. Opting out of every reminder was rejected, because the day-14
reminder announces a suspension and the patron must be told before being blocked. The contact data is never used for
marketing or newsletters.

### What notifier keeps

`notifier` keeps no copy of contact data. At send time it asks `membership` for the recipient, the channel, the address
or postal address and the opt-out flag, and holds the answer only in the outbound message until the relay accepts it. A
second store of addresses would need its own erasure and could drift from `membership`, which is why a copy was
rejected.

What `notifier` keeps is the *delivery record* of each reminder: the event key (loan id, event kind, due date), channel,
time and outcome (accepted, bounced or failed), and never an address, a name, a title, a barcode or a loan's copy. The
record has two jobs:

- It is the guard against duplicates. `notifier` refuses a second message for the same event key, also after a restore.
- It answers a "you never told me" dispute without becoming a second reading history. Library operations alone reads
  it, and only to investigate a reported failure.

Delivery records are erased on fixed periods, from 30 days after an accepted delivery to 60 or 90 days for a failed one
whose desk worklist entry is still open. The periods, their reasons and the nightly erasure run are in
[Reminders that reveal no reading history](08-crosscutting-concepts.md#reminders-that-reveal-no-reading-history).

### Sending through the city mail relay

`notifier` does not send mail itself. It hands e-mails to the city mail relay as they fall due and one letter batch a
day, with a cut-off at 06:00 so that the 07:00 morning check can see whether it went out; see
[City mail relay](03-context-and-scope.md#city-mail-relay). A delivery failed when the relay reports a bounce or a
rejection, or when there is no accepted answer within 24 hours. `notifier` then retries for 24 hours and afterwards puts
the card on the desk worklist with the outcome "address bounced" and no address in the entry. The desk asks the patron
for a new address or switches the patron to letter. In week 6 the desk worklist reminds the desk of every open "address
bounced" entry, so that a case is handled, or consciously left open, before the delivery record is erased.

| **Boundary** | **Protocol** | **Contract** |
| --- | --- | --- |
| `notifier` asks `membership` for the recipient and address | HTTPS | `drafted/contracts/membership/membership-api.openapi.yaml`, shared with `lending` |
| `notifier` hands messages to the city mail relay | SMTP | `drafted/contracts/city-mail-relay/city-mail-relay.md`, a prose proposal |

The prose proposal states that the relay receives the recipient's address and the message text, and no title, author or
other reading history. The city has not said whether the relay keeps messages or logs, or for how long. That is an open
point in the proposal, nothing is assumed, and Privacy does not approve the contract until the city states it; see
[The city mail relay is outside our control](11-risks-and-technical-debt.md#the-city-mail-relay-is-outside-our-control).

### When notifier is down

`lending` keeps its ordered outbox, so reminders go late, not never. A "due in 3 days" reminder is sent only up to its
due date; overdue reminders are always sent. After a missed night
`notifier` catches up without a manual step, rate-limited so that it does not swamp the city mail relay. It plans for
4,000 reminders a night and up to 15,000 within 30 minutes. The alerts and the signals the morning check reads are in
[Logging and observability without personal data](08-crosscutting-concepts.md#logging-and-observability-without-personal-data).

Letting `lending` send e-mails itself was rejected, because channels and opt-outs belong in one place.

## Not yet decided

These questions are left to later issues or still open:

- What a renewal does while `membership` is unreachable (open in ADR-4)
- How the copy lookup of a checkout works while `catalogue` is unreachable (open in ADR-4)
- How a returned lost copy's state follows the return, since only a librarian moves a copy from *lost* back to
  *on shelf* (open in ADR-4)
- How reservations are placed and served, which the renewal check depends on (issue #8)

How patrons are reminded is no longer open: ADR-9 sets the channels, recipients, opt-outs and content of a reminder.

What is kept of a closed card, a guardian link and a manual suspension is no longer open: ADR-6 sets it, see
[Crosscutting concepts](08-crosscutting-concepts.md#retention-periods).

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
> The requirements are collected in the component specifications of
> [`membership`](../specs/components/membership.md), [`patron-portal`](../specs/components/patron-portal.md),
> [`catalogue`](../specs/components/catalogue.md), [`lending`](../specs/components/lending.md) and
> [`notifier`](../specs/components/notifier.md), and the terms in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register, the city identity provider, the
  library staff directory, the regional union catalogue, the city payment service and the city mail relay
- See [Runtime view](06-runtime-view.md) for how a sign-in passes through `patron-portal` and `membership`, and how
  these building blocks work together when a copy is borrowed and returned, a loan is renewed, and in the nightly
  overdue run
- See [Crosscutting concepts](08-crosscutting-concepts.md) for what `membership` keeps of each check, how sign-in
  works, the rules on titles, copies and copy states, the ordered outbox and the privacy of charges
- See [Quality requirements](10-quality-requirements.md) for the targets `membership`, `patron-portal`, `catalogue` and
  `lending` must meet

[![Library lending: building blocks](../diagrams/overview.svg)](../diagrams/overview.png)

| Component | Responsibility | Parts | Spec |
|---|---|---|---|
| Catalogue | Owns titles, copies, copy states and each copy's replacement price and is their single source of truth; mirrors the states on loan, in transit and on shelf that lending sets, and imports titles nightly from the regional union catalogue. |  | [catalogue](../specs/components/catalogue.md) |
| Lending | Owns loans and is the single source of truth for who has which copy. Checks out, renews and returns copies, enforces loan limits, publishes loan events, raises charges in the city payment service, learns by webhook and a nightly check when they are paid, and delivers all of it to the other services through an ordered outbox. |  | [lending](../specs/components/lending.md) |
| Membership | Owns library cards: their kinds, states and eligibility. Answers whether a patron may borrow now, checks residency against the city resident register and applies its nightly move-out file. Holds card links to city identities, guardian-linked accounts with salted PIN hashes and failed link attempts, and sends the notice of every new card link. |  | [membership](../specs/components/membership.md) |
| Notifier | Delivers reminders to patrons from the loan events lending publishes, by e-mail or letter only; decides how a patron is reminded, while lending decides when. A message names a due date and a number of items, never a title. It keeps no contact data, asking membership for the address at send time, and holds only delivery records, erased on fixed periods. |  | [notifier](../specs/components/notifier.md) |
| Patron portal | Where patrons, guardians, responsible teachers and children with a guardian-linked account see and renew their loans. Signs patrons in through the city identity provider, keeps no passwords, and offers catalogue search without sign-in while the provider is down. |  | [patron-portal](../specs/components/patron-portal.md) |

### Contracts

| Contract | Provider | Relationships | Realization |
|---|---|---|---|
| [catalogue-api.openapi.yaml](../../drafted/contracts/catalogue/catalogue-api.openapi.yaml) | Catalogue | lending-uses-catalogue | *Not yet provided* |
| [copy-events.asyncapi.yaml](../../drafted/contracts/catalogue/copy-events.asyncapi.yaml) | Catalogue | catalogue-reports-lost-copies-to-lending | *Not yet provided* |
| [city-mail-relay.md](../../drafted/contracts/city-mail-relay/city-mail-relay.md) | City mail relay | notifier-sends-messages-through-city-mail-relay | *Not yet provided* |
| [lending-api.openapi.yaml](../../drafted/contracts/lending/lending-api.openapi.yaml) | Lending | patron-portal-uses-lending | *Not yet provided* |
| [loan-events.asyncapi.yaml](../../drafted/contracts/lending/loan-events.asyncapi.yaml) | Lending | lending-publishes-loan-events-to-membership, lending-publishes-loan-events-to-notifier | *Not yet provided* |
| [membership-api.openapi.yaml](../../drafted/contracts/membership/membership-api.openapi.yaml) | Membership | lending-uses-membership, notifier-uses-membership | *Not yet provided* |
| *Published by the provider* | City payment service | lending-raises-charges-in-city-payment-service | [https://developer.city.example/payments/v3/openapi.json](https://developer.city.example/payments/v3/openapi.json) |
| *Published by the provider* | City payment service | city-payment-service-reports-charge-state-to-lending | [https://developer.city.example/payments/v3/webhooks.html](https://developer.city.example/payments/v3/webhooks.html) |

[← Solution Strategy](04-solution-strategy.md) · [Contents](../index.md) · [Runtime View →](06-runtime-view.md)

---

*Architecture v1.1.54. Generated from the sources; do not edit.*
