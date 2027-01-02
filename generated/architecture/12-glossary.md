# 12. Glossary

<!-- Terms of Library lending, one per entry: **Term**: definition. -->

**Adult card**: a resident or commuter card, the library cards held by patrons aged 16 or over in their own name. Only
an active adult card lets its holder act as guardian, and a child card becomes one on the 16th birthday.

**Anonymised loan**: a returned loan whose card number has been erased, kept for statistics with copy, branches,
channel and the checkout and return month only, and no loan id, whether the loan was returned or lost. In a small
branch, the copy, branch and exact day together can point at one person; a month cannot, and a kept loan id would join
the loan to a charge in `city-payment-service`.

**Branch**: a library location that holds copies; each copy has exactly one home branch.

**Card link**: the stored pairing of a city identity's subject identifier with exactly one library card number, held by
`membership`. One identity per card and one card per identity keeps "who is this patron" unambiguous.

**City identity**: a person's account at `city-identity-provider`, either a resident account or a guest account that
the city issues to anyone with a verified e-mail address. Commuters and teachers who live elsewhere use a guest
account, so no adult needs a local account.

**Contract Proposal**: the contract of a boundary as this architecture proposes it, kept under
`drafted/contracts/<provider-id>/` and handed to the engineer to realize. The engineer may depart from it when
realizing it; only a change of protocol, of the contract's owner or of the relationship is challenged.

**Contract Realization**: the place where the realized or published contract lives, such as the URL of the city
payment service's published API. It replaces a proposal once the contract is published.

**Contract test**: a test in the provider's build that fails when a message or payload departs from the contract, for
example a fifth field in a loan event or an example that carries a field its schema does not declare (ADR-32, ADR-79).

**Copy**: one physical item of a title, identified by a unique barcode and belonging to one home branch. Every loan
refers to a copy, never to a title. The desk scanner reads barcodes, so every loan needs one unambiguous item.

**Delivery record**: the record `notifier` keeps per reminder, holding the event key (loan id, event kind, due date),
channel, time and outcome (accepted, bounced, failed), and never an address, a name, a title, a barcode or a loan's
copy. It answers "you never told me" disputes without becoming a second reading history.

**Erasure journal**: the list of records erased by the nightly erasure runs, holding only record id, rule and date
erased, never the erased values. It lets a restore re-apply erasures without becoming a copy of the erased data.

**Guardian**: the adult patron who co-signs a child card and is liable for its loans. A child card is suspended while
its guardian's card is suspended or closed, so liability is never without a holder.

**Guardian-linked account**: a sign-in for a child card, made of a username and a 6-digit PIN, created and revocable by
the child's guardian and held by `membership` with the PIN stored only as a salted hash. `city-identity-provider`
issues no accounts under 16, yet children want to see and renew their own loans.

**Library card**: the membership of one patron, of one kind (resident, commuter, child or institutional) and in one
state (active, suspended, expired or closed). The kind fixes the eligibility check and the state says whether the
patron may borrow now.

**Loan**: the lending of one copy to one library card from checkout to return, with a due date, a renewal count and a
state (open, returned, presumed lost or lost). A loan refers to a copy and to a card, never to a title or a person.

**Local title**: a title a librarian creates for an item missing from the union catalogue, flagged as local and replaced
by the union record when one appears, matched by International Standard Book Number (ISBN) or by a librarian, and
keeping its copies. Donations and local pamphlets must still be lendable.

**Open charge**: a charge raised by `lending` that is not yet paid in full, cancelled by `lending` or written off by the
city (reported as cancelled); a partial payment leaves it open. A returned loan keeps its card number while a charge on
it is open, but never beyond 180 days after return.

**Patron**: a person or institution holding a valid library card. Borrowing rights attach to the card, so one term
covers people and schools alike.

**Reading history**: the returned loans that still carry a card number. The term names what the retention rules of
ADR-6 protect, as distinct from loan statistics.

**Service message**: a message a patron cannot opt out of, namely the overdue reminders (day 1, 7 and 14) and the
closing notice of the move-out grace period. The day-14 one announces a suspension, and a patron must be told before
being blocked.

**Title**: a bibliographic work in one edition, identified by its regional union catalogue record id (or ISBN for a
local title), with author, title, edition and subjects. Patrons look for titles, so search and display work on titles.

[← Risks and Technical Debt](11-risks-and-technical-debt.md) · [Contents](../index.md)

---

*Architecture v1.1.55. Generated from the sources; do not edit.*
