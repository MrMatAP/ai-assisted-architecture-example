---
id: ADR-3
date: 2026-12-28
issue: 3
author: MrMatAP
claimed_by: imfeldma-machine
contributors: [MrMatAP, { name: Olu, via: imfeldma-machine }]
introduces: [membership, city-resident-register, patron, librarian]
changes: []
removes: []
concerns: [lending]
---

# Library cards of four kinds, owned by membership, decide who may borrow

Today the desk issues cards by hand on yearly renewal, and residency, commuters, children and schools are judged case by case. The new lending system needs one rule for who may borrow, applied the same way at the desk and in the portal, with the city resident register as the source of residency.

1. A resident card is issued to an adult listed in the city resident register, checked against `city-resident-register` at sign-up and at every renewal. The register is the authoritative source of residency, so the desk does not judge it.
2. A commuter card is issued to an adult who works or studies in the city but lives elsewhere, after a librarian checks proof of employment or enrolment. About 8% of today's cardholders are commuters and must not lose access.
3. A child card is issued to a person under 16 only with a guardian who holds an active adult card, co-signs and is liable for the child's loans; the child card is suspended while the guardian's card is suspended or closed. The threshold matches today's card rules and gives a liable adult for every loan, and liability is never without a holder.
4. An institutional card is issued to a school in the city with a named responsible teacher. Someone must answer for the class sets the school borrows.
5. A card is valid for 2 years; residents are re-checked against the register and commuters show fresh proof at renewal. Two years halves the desk visits of the current yearly renewal.
6. A card is suspended while any of its loans is more than 14 days overdue or while it is reported lost, and returns to active automatically once the cause clears; librarians may also suspend or lift a suspension by hand with a recorded reason. Blocks must follow the facts without desk work, yet leave librarians room for judgement.
7. On the 16th birthday a child card becomes an adult card on the day if the register confirms residency, and is flagged for the desk otherwise. Teenagers keep borrowing without a visit in the common case.
8. When the move-out file lists the holder of an active resident card, the card stays active for 60 days and the patron receives one e-mail or letter saying they may turn it into a commuter card at the desk with proof of work or study in the city; after 60 days without that proof the card is suspended so that loans can only be returned, and it closes once no loan is open. Many people who move out still work in the city, and a grace period avoids blocking someone in the middle of a loan.
9. A card is closed on the patron's request, as in point 8 after a move out of the city, or 2 years after expiry with no open loan. Closure must be predictable; what is then kept is decided in #6.
10. `membership` owns card kinds, states and eligibility; `lending` only asks it whether a patron may borrow now and never decides eligibility itself. One owner keeps the rules consistent across desk and portal.
11. `membership` consumes the nightly move-out file of `city-resident-register` and queries the register at sign-up and renewal. The register publishes the file already and offers no live feed.
12. Requirement: `membership` matches each move-out file against active resident cards, keeps nothing of entries that match no card, keeps of a match only "left the register on <date>" until the card becomes a commuter card or closes, and deletes the file within 7 days of receipt; success when, 8 days after any run, no record of a non-patron from the file exists anywhere in `membership` or its logs. The file lists every resident who left the city, most of whom are not patrons.
13. Requirement: for a register check `membership` stores only the result and its date, never the address or other register fields, and for commuter proof the librarian records only the kind of proof (employment or enrolment), its expiry date and who checked it, never a copy or scan of the document; each record is kept only until the next renewal replaces it or the card closes; success when no card record shows an address or an image of a document, and no card shows more than one register result or commuter proof. Proving eligibility needs the outcome of a check, not the evidence behind it.
14. Requirement: `membership` logs every state change with cause, actor and card number but no other personal data, emits metrics for active cards by kind, suspensions, register-check failures and the age of the last move-out file, and traces every eligibility check; success when each state change can be traced to its cause from logs alone. Operations needs to explain any block a patron disputes.
15. Requirement: an alert reaches Library operations when the move-out file is more than 36 hours old, picked up at the morning check if it fires outside staffed hours (07:00–19:00 on opening days), and an alert goes to the on-duty phone when register checks fail for more than 15 minutes during opening hours; during a register outage the desk issues provisional resident cards valid for 30 days; success when no new resident is turned away because of a register outage. The register is outside our control, and operations has no night on-call, so alerts wait for the morning unless the desk is open.
16. Requirement: `membership` serves about 60,000 cards and peaks of 20 eligibility checks per second at 99.5% availability during opening hours, answering at the 95th percentile within 300 ms; success when these hold in a load test at twice the peak. Every loan at the desk and in the portal waits on this check.

## Considered Options

- Residents only: rejected because about 8% of today's cardholders are commuters who work or study in the city.
- Yearly card validity: rejected because it doubles desk visits without catching more moves than the nightly move-out file does.
- Guardian threshold at 18: rejected because 16 matches today's card rules and the school-leaving age.
- Eligibility decided inside lending: rejected because the desk and the portal would drift apart.
- Closing a resident card on the day the move-out file lists its holder: rejected because it blocks open loans and commuters who just moved.
- Keeping a scan of commuter proof for audits: rejected because the kind, expiry and checking librarian answer every audit question without holding identity documents.

## Consequences

- `lending` depends on one eligibility call to `membership` for every loan; what it does when `membership` is unreachable, and the loan limits per card kind, are settled in #4.
- What is kept of a closed card and of a guardian link, and manual suspension reasons as a fixed list with a short-lived note, are settled in #6.
- How a child and a responsible teacher sign in is settled in #7.
