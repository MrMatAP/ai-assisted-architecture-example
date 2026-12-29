<!-- arc42 §6 Runtime View: The behaviour of the building blocks as runtime scenarios. Every flow of the model is drawn below. -->

# Runtime view

This page is for library staff, engineers and Library operations. After reading it, you know what happens, step by
step, when a patron borrows and returns a copy and renews a loan, what changes when a building block is down, and what the
nightly overdue run does while the branches are closed.

The three loan flows are drawn from the model below this text. The nightly overdue run is not a flow of the model, so
it is described here in words only.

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
(ADR) 4 says that `lending` still records checkouts during a `catalogue` outage, but not how it checks the copy without that lookup. This is an
open point, as is the renewal during a `membership` outage below.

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

Steps 2 to 4 go through the ordered outbox, so the returned event never reaches `membership` before the day-14 event
of the same loan, and an outage of `catalogue`, `membership`, `notifier` or the city payment service never stops a
return. A second scan of the same copy, or a scan of a copy with no open loan, changes nothing and shows the librarian
the copy's current state.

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

A patron renews at a kiosk, at the desk, in `patron-portal` or through a guardian-linked account. Children renew their
own loans. Every channel goes through one `lending` operation:

1. The patron asks to renew a loan.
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
erasure runs and the nightly backup follow it (see
[Crosscutting concepts](08-crosscutting-concepts.md#nightly-erasure-runs)), so it must finish within 30 minutes.

1. For each open loan that has reached a reminder date, `lending` publishes the due-in-3-days event, or the overdue
   event of day 1, 7 or 14. `notifier` delivers the reminders, and `membership` suspends the card on the day-14 event.
2. Each loan 42 days overdue becomes *presumed lost* and goes on the desk worklist of the copy's home branch. A
   presumed-lost loan still counts as overdue and keeps the suspension.

Later, when a librarian marks the copy lost in `catalogue`, `catalogue` tells `lending`. The loan becomes lost, and
`lending` publishes the lost event and raises a replacement charge of the copy's replacement price plus 5.00. A return
of the copy, or the librarian's lost marking, clears the suspension.

Every event is keyed by loan id, event kind and due date. A second overdue run on the same night therefore changes
nothing: no reminder is sent twice, no charge is raised twice, and no loan moves to presumed lost or onto the desk
worklist a second time.

If the run has not finished by 06:00, an alert reaches Library operations. Operations has no night on-call, so the
alert is picked up at the 07:00 morning check, which re-runs a failed run before the branches open. See
[Crosscutting concepts](08-crosscutting-concepts.md#a-re-runnable-overdue-run).

> **Learn more**
> The flows come from ADR-4,
> [Lending owns loans, lent for 21 days and returned at any branch](../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md);
> the place of the overdue run in the nightly order comes from ADR-6,
> [Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md).
> Their requirements are in the flow specifications [Borrow book](../specs/flows/borrow-book.md),
> [Return book](../specs/flows/return-book.md) and [Renew loan](../specs/flows/renew-loan.md), and in the
> [`lending` component specification](../specs/components/lending.md).

## Related pages

- See [Building block view](05-building-block-view.md) for what `lending`, `membership`, `catalogue` and `notifier`
  each own, and the loan rules in full
- See [Crosscutting concepts](08-crosscutting-concepts.md) for the ordered outbox, the copy states and the privacy of
  charges
- See [Quality requirements](10-quality-requirements.md) for the response times, capacity and alerts behind these flows
- See [Risks and technical debt](11-risks-and-technical-debt.md) for what is still open about loans
