# 6. Runtime View

<!-- arc42 §6 Runtime View: The behaviour of the building blocks as runtime scenarios. Every flow of the model is drawn below. -->

# Runtime view

This page is for library staff, engineers and the city's privacy and operations people, and Library operations in
particular. After reading it, you know what happens, step by step, when a patron borrows and returns a copy and renews
a loan, what changes when a building block is down, and what the nightly overdue run does while the branches are
closed. You also know how the nightly reconciliation and the payment service's webhook tell `lending` that a charge is
settled, how a loan event travels from `lending` to its consumers, how a patron signs in to `patron-portal`, how a
card is linked to a city identity, how a child signs in with a guardian-linked account, what still works while the city
identity provider is down and how a librarian signs in to the desk tooling.

The three loan flows and the patron sign-in (`patron-sign-in`) are flows of the model and are drawn below this text.
Card linking and the child's sign-in are variations of the patron sign-in. The nightly overdue run, the provider outage
and the librarian sign-in are not flows of the model, so they are described here in words only.

## Borrow book

A patron brings a copy to a self-service kiosk, or to the desk, where a librarian scans it. The portal offers no
checkout, because it has no copy in hand. Desk and kiosk go through the same `lending` operation, in this order:

1. The card and the copy are scanned.
2. `lending` asks `membership` whether the card may borrow now.
3. `lending` checks the card's loan limit: 20 open loans on an adult card, 10 on a child card, 60 on an institutional
   card.
4. `lending` looks up the copy by barcode in `catalogue`. The copy must be on shelf, or in transit when it is in hand.
5. `lending` records the loan, due 21 days later.
6. `lending` has `catalogue` set the copy on loan, through its ordered outbox.

The patron waits for steps 2 to 5 only. `membership` and `catalogue` answer in sequence, so their budgets of 300 and
200 milliseconds (ms) and `lending`'s own 100 ms make up the 600 ms a whole desk checkout may take; see
[Quality requirements](10-quality-requirements.md#a-checkout-at-the-desk-feels-instant).

A scan of a copy that already has an open loan creates no second loan and shows the librarian the copy's current
state.

### While membership is down

A kiosk refuses the checkout. At the desk, the librarian checks the physical card and lends anyway, and `lending` marks
the loan *unchecked*. One card gets at most 5 unchecked loans a day. When `membership` answers again, `lending` re-checks
every unchecked loan and puts those of cards that may not borrow on the desk worklist.

### While catalogue is down

Once the loan is recorded, the patron leaves with the copy. The change to *on loan* waits in the outbox and is retried
until `catalogue` accepts it.

How the copy lookup of step 4 works while `catalogue` is unreachable is not yet settled. Architecture decision record
(ADR) 4 says that `lending` still records checkouts during a `catalogue` outage, but not how it checks the copy without
that lookup. This is an open point, as is the renewal during a `membership` outage below.

## Return book

A copy can come back at any branch: at the desk, at a kiosk or through a book drop, which is scanned when the branch
next opens.

1. The copy is scanned. The first scan closes the loan and records the return branch. A book-drop return is dated to
   the last day the branch was open before the scan, so the patron is not charged for nights nobody could scan the
   drop.
2. `lending` has `catalogue` set the copy on shelf when it is back at its home branch, or *in transit* when it was
   returned elsewhere.
3. `lending` publishes the returned event. `membership` lifts the card's suspension at once if no other loan of the
   card is more than 14 days overdue and no other cause holds.
4. If the loan was overdue, `lending` raises the late fee once in the city payment service: 0.20 per opening day
   overdue, capped at 6.00, and never on a child or institutional card.
5. A copy in transit travels to its home branch, where a librarian's arrival scan in `catalogue` puts it back on shelf.
6. If a late fee was raised, the patron may later pay it, or the city cancels or writes it off. The city payment
   service then sends `lending` a signed webhook with the charge id and its new state, and `lending` erases the card
   number from the returned loan that day. If the webhook is lost, the nightly reconciliation finds the settlement;
   see [Settling a late fee](#settling-a-late-fee).

Steps 2 to 4 go through the ordered outbox, so the returned event never reaches `membership` before the day-14 event
of the same loan, and an outage of `catalogue`, `membership`, `notifier` or the city payment service never stops a
return. A second scan of the same copy, or a scan of a copy with no open loan, changes nothing and shows the librarian
the copy's current state.

### Settling a late fee

A returned loan keeps its card number while a charge on it is open, so `lending` must learn when the charge is settled:

1. The patron pays in the city payment service, or the city cancels or writes off the charge.
2. The payment service calls the webhook of `lending` with the charge id, the state and a timestamp, signed with the
   shared secret.
3. `lending` checks the signature over the raw body, in constant time, before it parses anything, and then checks the
   timestamp. A badly signed webhook is refused with 401 and counted, and its body is never logged. A webhook older
   than 5 minutes is refused as well, so a recorded one cannot be replayed. Only then does `lending` update the loan.
   One for an unknown or anonymised loan is acknowledged and ignored. A duplicate or retry changes nothing.
4. The card number is erased from the returned loan on that day, which leaves an anonymised loan with no loan id.

The payment service retries a webhook for 72 hours. What is still missing then is found by the nightly reconciliation,
which asks for the state of every open charge on a returned loan; see
[The nightly overdue run](#the-nightly-overdue-run). If a charge is still open 180 days after the return, the card
number is erased anyway and the debt is tracked by the payment service alone.

### Damage

Damage is judged only at the desk. The librarian closes the loan, sets the copy in repair or withdrawn in `catalogue`,
and may raise a damage charge of at most the copy's replacement price. A damaged copy returned at a kiosk is caught at
shelving and handled the same way within 3 days.

### A lost copy comes back

A copy whose loan is lost and that comes back within a year turns its loan into returned. `lending` cancels the
replacement charge and keeps the late fee, up to the cap.

> **Note**
> A lost copy is *lost* in `catalogue`, and only a librarian moves a copy from *lost* back to *on shelf*. ADR-4 does
> not say whether the return of such a copy sets its state through `lending` or leaves it to a librarian.

## Renew loan

A patron renews at a kiosk, at the desk, or in `patron-portal`, either signed in with their city identity or, for a
child card, with a guardian-linked account. Children renew their own loans. In the portal the patron first signs in
(see [Patron sign-in](#patron-sign-in)), and the portal then renews through `lending`. Every channel goes through one
`lending` operation:

1. The patron asks to renew a loan, at a kiosk, at the desk or in `patron-portal`, which passes the request to
   `lending`.
2. `lending` asks `membership` whether the card may borrow now.
3. `lending` refuses the renewal if the card may not borrow now, if the loan has been renewed twice already, if it is
   more than 7 days overdue, or if the title has an open reservation.
4. Otherwise `lending` sets the due date to 21 days from today.

A renewal changes no copy state, so `catalogue` is not involved. While `catalogue`, `notifier` or the city payment
service is down, the renewal is recorded all the same.

Two points are still open:

- The open-reservation check depends on how reservations are placed and served, decided in
  [issue #8](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/8).
- What a renewal does while `membership` is unreachable is not decided by ADR-4. The unchecked loans of the desk cover
  checkouts only.

## The nightly overdue run

Every night, while the branches are closed, `lending` runs the overdue run. It is the first job of the night: the
reconciliation of open charges, the erasure runs and the nightly backup follow it (see
[Crosscutting concepts](08-crosscutting-concepts.md#nightly-erasure-runs)), so it must finish within 30 minutes.

1. For each open loan that has reached a reminder date, `lending` publishes the due-in-3-days event, or the overdue
   event of day 1, 7 or 14. `notifier` delivers the reminders (see [A reminder reaches the patron](#a-reminder-reaches-the-patron)),
   and `membership` suspends the card on the day-14 event.
2. Each loan 42 days overdue becomes *presumed lost* and goes on the desk worklist of the copy's home branch. A
   presumed-lost loan still counts as overdue and keeps the suspension.

Later, when a librarian marks the copy lost in `catalogue`, `catalogue` tells `lending`. The loan becomes lost, and
`lending` publishes the lost event and raises a replacement charge of the copy's replacement price plus 5.00. A return
of the copy, or the librarian's lost marking, clears the suspension.

Every event is keyed by loan id, event kind and due date; see [A loan event reaches its consumers](#a-loan-event-reaches-its-consumers).
A second overdue run on the same night therefore changes
nothing: no reminder is sent twice, no charge is raised twice, and no loan moves to presumed lost or onto the desk
worklist a second time.

If the run has not finished by 06:00, an alert reaches Library operations. Operations has no night on-call, so the
alert is picked up at the 07:00 morning check, which re-runs a failed run before the branches open. See
[Crosscutting concepts](08-crosscutting-concepts.md#a-re-runnable-overdue-run).

Straight after the overdue run, `lending` runs the reconciliation: it asks the city payment service for the state of
every open charge on a returned loan and settles those whose webhook never arrived. It must finish within 10 minutes for
up to 5,000 open charges. The erasure runs do not wait for it: if it has failed or is not finished when they start, an
alert is raised and they go on. At the morning check, operations sees whether it finished and re-runs it by hand; a
re-run changes nothing already settled.

## A loan event reaches its consumers

Take a loan whose due date passed 14 days ago. The overdue run of `lending` publishes its day-14 event:

1. `lending` publishes the event, carrying the card number, loan id, event kind and due date, to the exchange
   `loan-events` of the city's broker. It carries a W3C traceparent as an AMQP header.
2. The broker puts a copy into the durable queue of each consumer bound to that event kind. `membership` takes the
   day-14, returned and lost events, and `notifier` takes the reminders.
3. Events of one loan are routed by loan id to a single active consumer, so they are handled in order.
4. The consumer handles the event. `membership` suspends the card. `notifier` asks `membership` for the
   recipient and the address at the moment it sends, because the event holds no name or contact details.
5. If handling fails, the broker delivers it again. After 5 failed attempts it moves the message to the dead-letter
   queue of that queue.

Delivery is at-least-once, so a consumer may see the same event twice. It recognises the event by loan id, event kind
and due date and changes nothing the second time.

An alert reaches Library operations when a dead-letter queue holds a message for 15 minutes. Once the owner of the
consumer has fixed the cause, Operations replays the dead letters by the owner's runbook entry; see
[Quality requirements](10-quality-requirements.md#a-loan-event-gets-stuck).

The broker deletes a message that nobody has consumed or replayed after 7 days. A message that waits longer than that,
for example over a long holiday closure, is gone and cannot be replayed. The owner of each consumer writes a runbook
entry for replaying the dead-letter queue of its queue (ADR-32, point 21).

A lost copy comes the other way. When a librarian marks a copy lost, `catalogue` publishes an event, carrying the copy
and no patron data, to the exchange `copy-events`, and `lending` consumes it and turns the loan lost.

## A reminder reaches the patron

Take the guardian of a child card with a loan whose day-7 overdue event `notifier` has just taken from its queue:

1. `notifier` checks its delivery record for the event key (loan id, event kind, due date). If the key is already
   there, it stops: a repeat of any event key is refused, also after a restore.
2. `notifier` asks `membership`, over HTTPS, for the recipient of the card's reminders, the channel, the address or
   postal address and the opt-out flag. For a child card `membership` answers with the guardian's data, never a
   child's. For an institutional card it answers with the responsible teacher at the school's address.
3. If the event is a "due in 3 days" reminder and the card has opted out, `notifier` sends nothing. Every overdue
   reminder is sent whatever the flag says.
4. `notifier` builds the message: the due date, the number of items and a pointer to `patron-portal`, and no title or
   author, not in the subject line and not on the envelope.
5. `notifier` hands an e-mail to the city mail relay when it falls due, or a letter to the next daily batch, whose
   cut-off is 06:00. It holds the address only in the outbound message until the relay accepts it.
6. `notifier` writes the delivery record once the outcome is known: event key, channel, time and outcome, and no
   address or name. For an e-mail that is when the relay answers; for a letter it is only after the next daily batch.
   It logs one line with the event key, channel and outcome.

If the relay reports a bounce or a rejection, or gives no accepted answer within 24 hours, the delivery failed.
`notifier` retries for 24 hours and then puts the card on the desk worklist with the outcome "address bounced" and no
address in the entry. The desk asks for a new address or switches the patron to letter. The entry is a reason to act
before the delivery record is erased; see
[Reminders that reveal no reading history](08-crosscutting-concepts.md#reminders-that-reveal-no-reading-history).

If `notifier` is down, the event waits in `lending`'s ordered outbox and the reminder goes late, not never. A
"due in 3 days" reminder is sent only up to its due date. After a missed night `notifier` catches up at the next run,
rate-limited so that it does not swamp the relay.

## Patron sign-in

Take a patron who holds a resident card and has linked it before. They open the portal to renew a book:

1. The patron chooses to sign in at `patron-portal`.
2. The portal sends them to the city identity provider, which signs them in with OpenID Connect (authorization code
   flow with Proof Key for Code Exchange, PKCE). The portal receives the subject identifier, display name and verified
   e-mail address, and nothing else.
3. The portal asks `membership` for the card link of that subject identifier and for any cards that name it as
   guardian or responsible teacher.
4. The portal shows the patron the cards they reach, and they renew their book.

A guardian and a responsible teacher sign in the same way, with their own city identity. In step 3 `membership` returns
the child cards the guardian co-signs and the institutional card that names the teacher, alongside their own card if
they hold one. A guardian sees only the open loans and fees of each child card, never its returned loans.

The session then ends after 30 minutes idle or 8 hours in total, or after 5 minutes idle on one of the library's public
terminals.

## Card linking at the first sign-in

A patron who signs in for the first time has no card link yet. After step 2 above:

1. `membership` finds no card link for the subject identifier, so the portal asks the patron for their card number and
   date of birth.
2. `membership` checks them against its cards. The link is made only if they match an active card that has an e-mail
   address on record.
3. `membership` stores the card link and sends a link notice to the e-mail address on the card within 5 minutes. The
   notice names the date and time of the link and how to report a link the patron did not make.
4. The patron continues as in a normal sign-in.

If the card number and date of birth do not match, the attempt counts as failed. After 5 failed attempts within 24
hours, for the same city identity or for the same card, the card can be linked only at the desk. A card without an
e-mail address on record, and a patron who has lost their link, also link at the desk.

If a patron reports a link they did not make, the desk removes it the same day.

## Sign-in with a guardian-linked account

A child under 16 cannot hold a city identity, so their guardian creates a guardian-linked account for the child card: a
username and a 6-digit PIN (personal identification number).

1. The child enters their username and PIN at `patron-portal`.
2. The portal checks them against `membership`, which holds the PIN only as a salted hash.
3. The child sees their loans and may renew them and search the catalogue. They cannot change personal data or link
   cards.

Five wrong PINs lock the account for 15 minutes, and only the guardian or the desk can reset the PIN. While the child
card is suspended, the child can still sign in but only read. On the day the child card becomes an adult card the
account closes, and the teenager then links their own city identity.

## When the city identity provider is down

The provider is outside the library's control. When more than 20% of sign-ins fail for 5 minutes, or the provider does
not answer for 2 minutes, an alert fires. Throughout the outage, children keep signing in with their guardian-linked
accounts, which do not depend on the provider, and the desk works as usual, because librarians sign in with the library
staff directory. Then:

1. `patron-portal` turns on a banner automatically and keeps offering catalogue search without sign-in.
2. Library operations raises a ticket with the city's identity service desk at once during staffed hours
   (07:00–19:00), and at the morning check otherwise.
3. The banner goes off on its own when the provider answers again.

## Librarian sign-in

A librarian opens the desk tooling and signs in with their staff account in the library staff directory, over OpenID
Connect. Their role in the desk tooling comes from their directory groups, and their access ends when the directory's
leavers process removes them.

> **Learn more**
> The loan flows come from ADR-4,
> [Lending owns loans, lent for 21 days and returned at any branch](../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md);
> the place of the overdue run in the nightly order comes from ADR-6,
> [Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md);
> the sign-in scenarios come from ADR-7,
> [Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md);
> the settlement of a charge and the reconciliation come from ADR-29,
> [Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days](../adr/0029-lending-learns-of-payments-by-webhook-and-nightly-check-and-a-returned-loan-keeps-its-card-number-at-most-180-days.md);
> and the path of a loan event and the checks on the webhook come from ADR-32,
> [Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker](../adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md).
> Their requirements are in the flow specifications [Borrow book](../specs/flows/borrow-book.md),
> [Return book](../specs/flows/return-book.md), [Renew loan](../specs/flows/renew-loan.md) and
> [patron sign-in](../specs/flows/patron-sign-in.md), and in the
> [`lending` component specification](../specs/components/lending.md).

## Related pages

- See [Building block view](05-building-block-view.md) for what `lending`, `membership`, `patron-portal`, `catalogue`
  and `notifier` each own, and the loan rules in full
- See [Crosscutting concepts](08-crosscutting-concepts.md) for the ordered outbox, the copy states, the privacy of
  charges, and [the rules behind sign-in](08-crosscutting-concepts.md#authentication-and-identity)
- See [Quality requirements](10-quality-requirements.md) for the response times, capacity and alerts behind these
  flows, and [how the sign-in targets are tested](10-quality-requirements.md#sign-in)
- See [Risks and technical debt](11-risks-and-technical-debt.md) for what is still open about loans and the dependence
  on the city identity provider

### Borrow book

A patron checks out a copy at a self-service kiosk, or a librarian at the desk; lending records the loan for 21 days.

[![Borrow book](../diagrams/flow-borrow-book.svg)](../diagrams/flow-borrow-book.png)

| # | Step | From | To |
|---|---|---|---|
| 1 | Scan the card and the copy at a kiosk or at the desk | Patron | Lending |
| 2 | Ask whether the card may borrow now | Lending | Membership |
| 3 | Look up the copy by barcode, on shelf or in transit | Lending | Catalogue |
| 4 | Record the loan, then have catalogue set the copy on loan through the outbox | Lending | Catalogue |

Spec: [borrow-book](../specs/flows/borrow-book.md)

### Patron sign-in

A patron signs in to the patron portal with their city identity and reaches the cards they answer for: their own through its card link, child and institutional cards through being named on them in membership.

[![Patron sign-in](../diagrams/flow-patron-sign-in.svg)](../diagrams/flow-patron-sign-in.png)

| # | Step | From | To |
|---|---|---|---|
| 1 | The patron chooses to sign in at the portal. | Patron | Patron portal |
| 2 | The portal sends the patron to the city identity provider and receives the subject identifier, display name and verified e-mail address. | Patron portal | City identity provider |
| 3 | The portal asks membership for the card link of the subject identifier and the cards naming it as guardian or responsible teacher; at the first sign-in it links a card by card number and date of birth and membership sends the link notice. | Patron portal | Membership |

Spec: [patron-sign-in](../specs/flows/patron-sign-in.md)

### Renew loan

A patron renews a loan in the patron portal, through a guardian-linked account, at a kiosk or at the desk; lending extends it to 21 days from today, at most twice.

[![Renew loan](../diagrams/flow-renew-loan.svg)](../diagrams/flow-renew-loan.png)

| # | Step | From | To |
|---|---|---|---|
| 1 | Ask to renew a loan in the portal | Patron | Patron portal |
| 2 | Renew through the one lending operation every channel uses | Patron portal | Lending |
| 3 | Ask whether the card may borrow now | Lending | Membership |

Spec: [renew-loan](../specs/flows/renew-loan.md)

### Return book

A copy is returned at any branch, at the desk, at a kiosk or in a book drop; lending closes the loan at the first scan and the copy goes back on shelf or in transit to its home branch.

[![Return book](../diagrams/flow-return-book.svg)](../diagrams/flow-return-book.png)

| # | Step | From | To |
|---|---|---|---|
| 1 | Scan the copy at a kiosk, at the desk or from the book drop | Patron | Lending |
| 2 | Close the loan and have catalogue set the copy on shelf, or in transit when returned away from its home branch | Lending | Catalogue |
| 3 | Publish the returned event so that membership can lift a suspension | Lending | Membership |
| 4 | Raise the late fee once, if the loan was overdue | Lending | City payment service |
| 5 | Scan a copy in transit back on shelf when it arrives at its home branch | Librarian | Catalogue |
| 6 | Learn that the late fee was paid or cancelled, so that the card number can be erased from the returned loan | City payment service | Lending |

Spec: [return-book](../specs/flows/return-book.md)

[← Building Block View](05-building-block-view.md) · [Contents](../index.md) · [Deployment View →](07-deployment-view.md)

---

*Architecture v1.1.50. Generated from the sources; do not edit.*
